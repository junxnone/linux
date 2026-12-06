-----

| Title     | Linux Driver ListHash                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:08:07Z`                               |
| Updated @ | `2026-12-06T04:08:07Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/804) |

-----

# 内核链表与哈希表

内核大量使用**侵入式（intrusive）数据结构**：把 `list_head` 等节点**嵌入**到业务结构体里，通过
**`container_of`** 从节点还原结构体指针，**无需额外分配、类型通用**。这是读内核代码必须掌握的模式。

## 双向循环链表 list\_head

``` c
#include <linux/list.h>
struct my_item { int id; struct list_head node; };       // 节点嵌入结构体
static LIST_HEAD(my_list);                                // 声明并初始化表头（指向自己）

struct my_item *it = kmalloc(sizeof(*it), GFP_KERNEL);
it->id = 1;
list_add(&it->node, &my_list);                            // 头插
list_add_tail(&it->node, &my_list);                       // 尾插（队列）
list_del(&it->node);                                      // 删除（之后不要再用节点指针）
list_move(&it->node, &other_list);
if (list_empty(&my_list)) ...;

struct my_item *pos;
list_for_each_entry(pos, &my_list, node) { pr_info("%d\n", pos->id); }       // 遍历（只读）
struct my_item *tmp;
list_for_each_entry_safe(pos, tmp, &my_list, node) { list_del(&pos->node); kfree(pos); }   // 遍历中删除
list_first_entry(&my_list, struct my_item, node);
```

``` mermaid
flowchart LR
    H["表头 list_head"] <--> A["my_item 1 内含 node"]
    A <--> B["my_item 2 内含 node"]
    B <--> C["my_item 3 内含 node"]
    C <--> H
```

图中：链表只链接 `list_head` 节点本身；通过 `container_of(ptr, type,
member)`（`list_entry`）用**成员偏移倒推出外层结构体地址**，所以同一个结构体可以同时挂在多个链表（多个
`list_head` 成员）。

## container\_of

``` c
#define container_of(ptr, type, member) ((type *)((char *)(ptr) - offsetof(type, member)))
```

驱动里到处使用：从 `struct device *` 取外层 `struct my_dev`，`work_struct`
取包含它的结构体（`container_of(work, struct my_dev, work)`），见
[tasklet 与 workqueue](0378_Linux_Kernel_Workqueue.md)。

## 并发

`list_head` **本身无锁**：并发修改要用自旋锁/互斥锁保护；读多写少用 **RCU 变体**：

``` c
list_add_rcu(&it->node, &my_list);
list_for_each_entry_rcu(pos, &my_list, node) { ... }       // 读者在 rcu_read_lock() 内
list_del_rcu(&it->node); synchronize_rcu(); kfree(it);     // 等宽限期后释放，见 [RCU](0408_Linux_Kernel_Sync_RCU.md)
```

## 其他链表与队列

| 结构                              | 说明                                               |
| ------------------------------- | ------------------------------------------------ |
| `hlist_head/hlist_node`         | **单指针头**的双向链表（表头 8 字节而非 16），**专为哈希桶**设计          |
| `llist`（无锁单向）                   | 多生产者无锁入栈，见 [无锁队列](0766_Linux_Kernel_LockFree.md) |
| `kfifo`                         | 字节/元素 FIFO 环形缓冲，SPSC 无锁                          |
| `list_sort`                     | 归并排序链表（`list_sort(priv, head, cmp)`）             |
| `xarray` / `idr` / `radix tree` | 稀疏整数索引（取代 radix tree），文件页缓存、IDA 分配 ID            |
| `rbtree`                        | 红黑树（调度器、`vma`），`rb_node` 嵌入式                     |
| `maple tree`（6.1+）              | 取代 vma 红黑树                                       |

## 哈希表

``` c
#include <linux/hashtable.h>
DEFINE_HASHTABLE(my_ht, 6);                    // 2^6 = 64 个桶
struct entry { u32 key; struct hlist_node hnode; };

hash_add(my_ht, &e->hnode, e->key);            // 插入（key 经 hash_32 映射到桶）
struct entry *p;
hash_for_each_possible(my_ht, p, hnode, key) { if (p->key == key) { /* 命中 */ } }
hash_del(&e->hnode);
unsigned bkt; hash_for_each(my_ht, bkt, p, hnode) { ... }       // 遍历全部
// RCU 版本：hash_add_rcu / hash_for_each_possible_rcu / hash_del_rcu
```

`rhashtable`（可动态**扩缩容**、并发友好，网络 conntrack、nftables、`ila` 使用）：

``` c
struct rhashtable ht;
static const struct rhashtable_params params = { .key_len = sizeof(u32), .key_offset = offsetof(struct obj, key),
    .head_offset = offsetof(struct obj, node), .automatic_shrinking = true };
rhashtable_init(&ht, &params);
rhashtable_insert_fast(&ht, &o->node, params);
o = rhashtable_lookup_fast(&ht, &key, params);
```

## 选择

| 需求              | 结构                         |
| --------------- | -------------------------- |
| 小集合、顺序遍历        | `list_head`                |
| 按 key 查找，数量固定范围 | `hashtable.h`（静态桶数）        |
| 数量变化大，需自动扩缩     | `rhashtable`               |
| 按整数 ID 查找       | `xarray`/`idr`             |
| 有序/范围查询         | `rbtree` / maple tree      |
| 并发读多            | 对应 `_rcu` 版本               |
| 跨 CPU 高速传递      | `kfifo`、`llist`、`ptr_ring` |

## 常见错误

  - 删除后继续使用节点，或遍历中删除未用 `_safe` 版本 → 野指针/死循环。
  - 同一节点重复 `list_add` → 链表破坏（`CONFIG_DEBUG_LIST` 能发现，输出 `list_add
    corruption`）。
  - 忘记加锁；`list_del` 之后 `list_empty(&node)` 为假（用 `list_del_init`）。
  - 释放结构体前没从链表摘除。

<!-- end list -->

``` bash
# 内核选项：CONFIG_DEBUG_LIST=y、CONFIG_DEBUG_HLIST（部分）、KASAN 抓 UAF
dmesg | grep -E 'list_(add|del) corruption'
```

## Reference

  - [内核文档 list](https://docs.kernel.org/core-api/list.html)
  - [hashtable /
    rhashtable](https://docs.kernel.org/core-api/rhashtable.html)
