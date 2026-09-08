# MySQL (InnoDB) vs PostgreSQL 物理层加锁、Pin/Fix 时序与精确对等关系对照表

本对照表基于 **MySQL InnoDB 源码（`storage/innobase/`）** 与 **PostgreSQL 源码（`src/backend/storage/buffer/`）**，对比两者在缓冲池（Buffer Pool）管理、页面物理 Pin/Fix 引用计数、内容并发读写锁（Latch/Lock）以及物理原子操作时序上的底层机制与精准对应关系。

---

## 一、 核心执行流水线时序对比

```
【MySQL InnoDB】                                         【PostgreSQL】
1. mtr_start(&mtr)                                       1. (使用当前进程/ResourceOwner上下文)
      │                                                         │
      ▼                                                         ▼
2. buf_page_get_gen(..., rw_latch, &mtr)                 2. ReadBuffer(rel, blockNum)
   ├── ① 查 page_hash                                       ├── ① 查 SharedBufHash
   ├── ② buf_block_fix() -> buf_fix_count++ (Pin)           └── ② PinBuffer() -> refcount++ (Pin)
   ├── ③ rw_lock_s/x_lock() (加 Lock/Latch)                     │
   └── ④ mtr_memo_push(mtr, block, ...)                         ▼
      │                                                  3. LockBuffer(buf, BUFFER_LOCK_SHARE/EXCLUSIVE)
      ▼                                                     └── LWLockAcquire(&bufDesc->content_lock)
3. 读写 16KB 数据 (buf_block_get_frame)                         │
      │                                                         ▼
      ▼                                                  4. 读写 8KB 数据 (BufferGetPage)
4. mtr_commit(&mtr)                                             │
   ├── ① 写入 Redo Log                                          ▼
   ├── ② rw_lock_s/x_unlock() (释放 Lock/Latch)          5. LockBuffer(buf, BUFFER_LOCK_UNLOCK)
   └── ③ buf_block_unfix() -> buf_fix_count-- (Unpin)       └── LWLockRelease(&bufDesc->content_lock)
                                                                │
                                                                ▼
                                                         6. ReleaseBuffer(buf) [即 UnpinBuffer]
                                                            └── refcount-- (Unpin)
```

---

## 二、 精确对等关系对照表

| 执行阶段 | MySQL (InnoDB) 真实代码实现 | PostgreSQL 真实代码实现 | 底层实际发生的物理动作与作用 |
| :--- | :--- | :--- | :--- |
| **阶段 0：上下文准备** | `mtr_start(&mtr);`<br>*(清空 memo 数组与 log buffer)* | 隐式使用当前 Backend 进程上下文与 `CurrentResourceOwner` | 初始化本次操作的上下文/资源容器。 |
| **阶段 1：寻址 + Pin (防淘汰)** | `buf_page_get_gen()` 内部调用：<br>`buf_block_fix(block);` | `ReadBuffer()` 内部调用：<br>`PinBuffer(bufDesc);` | **原子操作**：<br>• MySQL: `buf_fix_count++`<br>• PG: `refcount++`<br>*(作用：锁死生命周期，禁止 LRU/时钟淘汰置换)* |
| **阶段 2：加锁 (防撕裂读写)** | `buf_page_get_gen()` 内部调用：<br>`rw_lock_s_lock(&block->lock);`<br>或 `rw_lock_x_lock(...)` | 显式调用：<br>`LockBuffer(buf, BUFFER_LOCK_SHARE);`<br>或 `LockBuffer(buf, BUFFER_LOCK_EXCLUSIVE);` | **加读写锁 / Latch**：<br>• MySQL: `block->lock (rw_lock)`<br>• PG: `bufDesc->content_lock (LWLock)`<br>*(作用：防止并发修改导致的半写入撕裂读/写冲突)* |
| **阶段 3：句柄托管与防泄漏** | `buf_page_get_gen()` 内部调用：<br>`mtr_memo_push(mtr, block, ...);` | 内部调用：<br>`ResourceOwnerRememberBuffer(CurrentResourceOwner, buf);` | 将 Pin/Lock 注册到托管容器，防止发生异常中断时泄漏。 |
| **阶段 4：内存数据读写** | `buf_block_get_frame(block)` | `BufferGetPage(buffer)` | 访问/解析内存中的 16KB / 8KB 数据块。 |
| **阶段 5：释放锁 (允许并发)** | `mtr_commit(&mtr)` 内部调用：<br>`rw_lock_s_unlock(&block->lock);`<br>或 `rw_lock_x_unlock(...)` | 显式调用：<br>`LockBuffer(buf, BUFFER_LOCK_UNLOCK);` | 释放 `rw_lock` / `content_lock`，允许其他并发读写。 |
| **阶段 6：Unpin (允许淘汰)** | `mtr_commit(&mtr)` 内部调用：<br>`buf_block_unfix(block);` | 显式调用：<br>`ReleaseBuffer(buf);` *(即 `UnpinBuffer`)* | **原子操作**：<br>• MySQL: `buf_fix_count--`<br>• PG: `refcount--`<br>*(作用：恢复页面的可淘汰与置换状态)* |
| **物理原子修改 (写操作专用)** | `mtr_commit(&mtr);`<br>*(将 m_log 中 Redo Log 聚合刷入 Log Buffer)* | `START_CRIT_SECTION();`<br>`XLogInsert(...);`<br>`END_CRIT_SECTION();` | **写 WAL/Redo 日志**：<br>保证 Crash 时物理页面修改要么全成功，要么全重放。 |

---

## 三、 两大数据库 API 设计哲学差异

### 1. MySQL InnoDB: **RAII 机制与“锁耦合（Latch Crabbing）”高度绑定**
* **一站式获取**：InnoDB 认为获取页面（`buf_page_get_gen`）的大多数场景都需要立即读写，因此将 **“Pin (`buf_fix_count++`) + Lock (`rw_lock`) + 注册到 `mtr`”** 打包在一个函数内。
* **B-Tree 遍历**：在 B-Tree 搜索遍历过程中，InnoDB 必须通过 `mtr` 栈（`m_memo`）实现跨层持有与释放 Latch。通过 `mtr_commit()` 实现退出时**自动、逆序、批量无遗漏地释放所有 Latch 和 `buf_fix_count`**。

### 2. PostgreSQL: **“长期 Pin”与“极短 Lock”解耦**
* **Pin 与 Lock 生命周期分离**：
  * **长期 Pin**：一个顺序扫描（Seq Scan）或索引扫描（Index Scan）进程可以一直持有页面的 Pin（`refcount > 0`）数毫秒甚至更久，期间读取几百行元组，防止页面被 Buffer Pool 淘汰；
  * **极短 Lock**：读取每行元组的几微秒内频繁调用 `LockBuffer(SHARE)` 与 `LockBuffer(UNLOCK)`，将页面的写锁及时让给并发的 `UPDATE`、`INSERT` 或 HOT Pruning 进程。
* **异常安全机制**：PG 通过内核级的 `ResourceOwner` 机制作为底层安全网。一旦事务发生 `elog(ERROR)` 异常退出，`ResourceOwner` 会自动统一扫描并释放所有遗留的 Pin 与锁。
