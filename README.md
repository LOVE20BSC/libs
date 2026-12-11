# 共享 Solidity 库

## OrderedHistoryIndex

`OrderedHistoryIndex` 按顺序保存状态变化点的键。新键必须大于最后一个键；允许在最新键上重写，较旧的键会回滚。值保存在使用该库的合约自己的类型化存储中。键递减属于调用方输入错误，而不是内部不变量遭到破坏，因此会以 `InvalidKeyOrder` 回滚（声明于 `src/interfaces/IOrderedHistoryIndexErrors.sol`），并同时携带两个键。这里不用 `assert`，因为真正的内部错误也会产生不带参数的 `Panic(0x01)`，调用方无法仅凭回滚数据分辨键顺序错误与库内部故障。

由于该索引只会追加，若写入一个超前于当前轮次的键，历史顶端会立即移动且无法撤回。之后任何小于该键的写入都会以 `InvalidKeyOrder` 回滚，中间轮次也就无法补写；`latest()` 以及由它派生的 `latestValue()` 会立刻报告这个未来键对应的值。因此，写入者必须从单调不递减的轮次来源取得键，仅检查“键大于上一次写入”并不足够。库无法强制执行这项约束，因为是否超前取决于调用者的轮次语义。

`nearest` 和 `latest` 返回 `(bool found, uint256 key)`。`found = false` 表示没有满足查询条件的已记录键，可能是索引为空，也可能是目标小于首个键。

这一标志不会传递到索引之外。类型化历史库会丢弃它，并在“该轮或更早没有记录”和“记录值恰好为默认值”两种情况下都返回类型默认值（`0`、`address(0)`、`""` 或空数组）。因此，无法通过 `RoundHistory*.value` / `values` 区分这两种情况。把 `value(round) == 0` 当作“没有记录”是错误的，因为合法记录的零值以及继承该零值的后续轮次也会返回 `0`。如果调用方必须区分，应查询该历史对应的索引本身，例如 `OrderedHistoryIndex.contains` 或同一 `History` 上的 `nearest`，而不要从返回值反推。

**接口：**

- `record(uint256 key)`：记录新键，必须大于或等于最后一个键。较旧键以 `InvalidKeyOrder(uint256 key, uint256 lastKey)` 回滚，参数依次是违规键和历史顶端键。聚合类型中的历史顶端指当前正在写入的特定历史的顶端，不一定是整个结构中的最新轮次。
- `contains(uint256 key)`：检查该键是否已有记录。
- `nearest(uint256 key)`：返回小于或等于目标的最大已记录键，以及 `found` 标志。
- `latest()`：返回最近记录的键，以及 `found` 标志。

## Pagination

所有集合读取函数共用的分页窗口。页面由 `(uint256 offset, uint256 limit, bool reverse)` 描述，并与真实总数一并返回。

**窗口语义：**

- `offset` 跳过读取方向起点一侧的条目。正向页面跳过较旧条目，反向页面跳过较新条目；相同的 `offset` 在两种方向会裁去集合的相反端。若 `offset` 超过集合长度，则返回空页面和真实总数，不回滚。
- `limit` 大于剩余条目数时，只返回剩余条目。
- `limit = 0` 返回空页面；没有单独计数器读取函数时，可用这个参数取得总数。
- `reverse = true` 表示从当前存储顺序的最新端向回遍历。

**接口：**

- `paginateIndices(uint256 total, uint256 offset, uint256 limit, bool reverse)`：只返回来源索引；调用方据此读取所需数据。当元素类型不是 `uint256` / `address`（例如结构体、平行数组或提取字段）时使用。
- `paginate(uint256[] storage items, uint256 offset, uint256 limit, bool reverse)`：返回 `uint256[]` 存储数组的分页内容。
- `paginate(address[] storage items, uint256 offset, uint256 limit, bool reverse)`：返回 `address[]` 存储数组的分页内容。
- `pageCount(uint256 total, uint256 offset, uint256 limit)`：只返回窗口大小，是各分页辅助函数共用的计算逻辑，适用于只需取得页面数量的调用方。
- `pageIndex(uint256 total, uint256 offset, uint256 i, bool reverse)`：返回请求窗口中第 `i` 个条目的位置，使用共用索引计算。前置条件是 `i < pageCount(total, offset, limit)`。分页辅助函数始终满足该条件，但直接调用方违反时不会经过校验：正向会未检查地返回 `offset + i`，可能指向集合范围之外；反向会返回 `total - 1 - offset - i`。当 `i > total - 1 - offset` 时才会下溢并产生 `Panic(0x11)`，此前可能静默指向错误但仍在范围内的位置。函数不会钳制输入，因此超出窗口的位置可能先读错数据，之后才回滚。

两个 `paginate` 重载都返回 `(page, total)`。窗口计算集中在 `pageCount` / `pageIndex`，两个重载各自只保留分配数组并复制条目的循环。

## Uint256Set

以 `uint256` 为键、无固定大小上限的集合，插入时去重，成员查询为 O(1)。删除采用 swap-and-pop：把末尾元素移到被删元素的位置。因此，`items` 的顺序在不同调用之间**不稳定**。删除后，同一个 `offset` 可能得到不同元素，`reverse` 表示“按当前存储顺序反向遍历”，不表示“按插入时间从新到旧”。枚举只能通过 `Pagination` 分页完成，没有全量集合 getter 或 `AtIndex` 入口。`contains` 和 `count` 是 O(1) 点查，不构成第二条枚举路径；`count` 返回与 `values` 相同的总数。

成员与位置共用一个映射 `indexPlusOne`，存储 `index + 1`，以 `0` 表示“不存在”。

**接口：**

- `add(uint256 value)`：插入；返回本次是否确实插入了元素。若元素已存在，则返回 `false` 且不改变状态。
- `remove(uint256 value)`：使用 swap-and-pop 删除；返回本次是否确实删除了元素。若元素不存在，则返回 `false`，状态不变且不回滚。
- `contains(uint256 value)`：O(1) 成员查询。
- `count()`：返回元素数量。
- `clear()`：删除所有元素，是清空集合的唯一正确方式，详见下文。操作成本为 O(n)，其中 n 是 `items` 的长度，因此只应用于规模已知较小的集合；大型集合遍历可能超过调用方的 gas 预算。
- `values(uint256 offset, uint256 limit, bool reverse)`：分页返回内容和真实总数。

提供 `clear()` 是因为不能通过 `delete` 重置存储结构。在 Solidity 中，`delete` 会清空动态数组，但保留 `indexPlusOne` 映射，使两种表示失去同步：`count()` 会返回零，而 `contains()` 仍可能返回 `true`，之后删除这个过期成员还会下溢。`clear()` 会先遍历 `items` 并逐项删除映射条目，然后才清空数组。

两个 `bool` 返回值表示集合操作是否实际改变状态。Group Chat 的成员名单和封禁名单按 `listed ? set.add(id) : set.remove(id)` 写入，并且只在返回 `true` 时发事件，而不是先查询成员状态。`add` 总会确保元素存在，因此返回值回答的是“这次调用是否改变了集合”，而不是“调用是否成功”。

## AddressSet

`AddressSet` 是按 `address` 键索引、与 `Uint256Set` 同构的集合，使用相同的哨兵编码、swap-and-pop 删除和仅分页枚举方式。它没有固定大小上限，以 `address` 为元素，成员查询为 O(1)，插入时去重。删除会把末尾元素移到被删元素的位置，因此 `items` 的顺序在不同调用之间**不稳定**。删除后，同一个 `offset` 可能得到不同元素，`reverse` 表示“按当前存储顺序反向遍历”，不表示“按插入时间从新到旧”。枚举只能通过 `Pagination` 分页完成，没有全量集合 getter 或 `AtIndex` 入口。`contains` 和 `count` 是 O(1) 点查，不构成第二条枚举路径；`count` 返回与 `values` 相同的总数。

成员与位置共用一个映射 `indexPlusOne`，存储 `index + 1`，以 `0` 表示“不存在”。

**接口：**

- `add(address value)`：插入；返回本次是否确实插入了元素。若元素已存在，则返回 `false` 且不改变状态。
- `remove(address value)`：使用 swap-and-pop 删除；返回本次是否确实删除了元素。若元素不存在，则返回 `false`，状态不变且不回滚。
- `contains(address value)`：O(1) 成员查询。
- `count()`：返回元素数量。
- `clear()`：删除所有元素，是清空集合的唯一正确方式，详见下文。操作成本为 O(n)，其中 n 是 `items` 的长度。
- `values(uint256 offset, uint256 limit, bool reverse)`：分页返回内容和真实总数。

提供 `clear()` 是因为不能通过 `delete` 重置存储结构。在 Solidity 中，`delete` 会清空动态数组，但保留 `indexPlusOne` 映射，使两种表示失去同步：`count()` 会返回零，而 `contains()` 仍可能返回 `true`，之后删除这个过期成员还会下溢。`clear()` 会先遍历 `items` 并逐项删除映射条目，然后才清空数组。

两个 `bool` 返回值与 `Uint256Set` 一样，表示操作是否实际改变状态。`add` 总会确保元素存在，因此返回值回答的是“这次调用是否改变了集合”，而不是“调用是否成功”。

## RoundHistory*

建立在 `OrderedHistoryIndex` 之上的完整历史记录系统。每种类型同时管理索引和对应类型的值存储。

### RoundHistoryUint256

跨轮次记录 `uint256` 值，并支持算术运算。

**接口：**

- `record(uint256 round, uint256 value)`：在指定轮次记录值。
- `value(uint256 round)`：取得指定轮次的值；若该轮没有精确记录，则采用最近的较早记录。
- `latestValue()`：取得最新记录的值。
- `increase(uint256 round, uint256 amount)`：在指定轮次生效的值上增加数量。`round` 必须大于或等于最近已记录轮次。重写最近轮次会覆盖该轮记录，较早轮次无论是否有记录都会以 `InvalidKeyOrder` 回滚。
- `decrease(uint256 round, uint256 amount)`：从指定轮次生效的值中扣除数量，遵守相同轮次限制；若当前值小于 `amount`，则回滚。

### RoundHistoryString

跨轮次记录 `string` 值。

**接口：**

- `record(uint256 round, string value)`：在指定轮次记录字符串。
- `value(uint256 round)`：取得指定轮次的字符串。
- `latestValue()`：取得最近记录的字符串。

### RoundHistoryAddress

跨轮次记录 `address` 值。它与 `RoundHistoryString` 一样，属于单值类型的历史库。此库保留用于类型对称性，但工作区内没有调用方导入它，`core`、`action` 和 `group-chat` 使用其他历史类型。它目前只由自身测试套件覆盖，应视为可用但尚未经过实际调用方验证。

**接口：**

- `record(uint256 round, address value)`：在指定轮次记录地址。
- `value(uint256 round)`：取得指定轮次的地址。
- `latestValue()`：取得最近记录的地址。

### RoundHistoryUint256Array

跨轮次记录 `uint256[]` 值，例如逐轮配置的二次分配收款人和比例。记录空数组也是有效记录，可明确清除该轮的值。没有记录的轮次会继承最近的较早记录；如果此前没有任何记录，`values()` 返回空数组。通过 `values()` 无法区分“明确清空”和“从未记录”，因为两种情况都返回空数组。清空是一项历史状态声明，但并不能从返回值观察到。

**接口：**

- `record(uint256 round, uint256[] values)`：记录该轮数组；重写最近轮次会覆盖该轮记录。
- `values(uint256 round)`：取得指定轮次的生效数组；若该轮没有记录，则采用最近的较早记录。
- `latestValues()`：取得最近一次记录的数组。

### RoundHistoryStringArray

跨轮次记录 `string[]` 值，继承与 `RoundHistoryUint256Array` 相同的历史语义。目前的调用方使用它保存 `remarks` 数组。

**接口：**

- `record(uint256 round, string[] values)`：记录该轮数组；重写最近轮次会覆盖该轮记录。
- `values(uint256 round)`：取得指定轮次的生效数组；若该轮没有记录，则采用最近的较早记录。
- `latestValues()`：取得最近一次记录的数组。

### RoundHistoryUint256Set

跨轮次记录 `uint256` 集合，取代存在于其他仓库中的旧版 `RoundHistoryAddressSet`，并以 `uint256` 为元素。该库维护三种历史：集合大小、`slot -> element`，以及 `element -> slot + 1`（`0` 表示“不属于集合”）。当前状态由这些历史的 `latestValue()` 推导，因此无需额外维护一份快照数组。映射之间仍须保持配对：`slotHistory` 和 `indexPlusOneHistory` 必须形成相同的双射。若两者分叉，不会自动回滚，正如前文 `remove` 说明所述。

写入要求 `round` 单调不递减，与 `RoundHistoryUint256` 相同。重写同一轮只保留该轮最终值。删除采用 swap-and-pop，因此顺序保证与 `Uint256Set` 相同：跨调用的 `offset` 不稳定，只能分页枚举。`contains` / `count` 通过最新记录查询，读取复杂度为 O(1)；`containsByRound` / `countByRound` 在精确轮次命中时复杂度为 O(1)，否则进行二分查找，复杂度为 O(log rounds)。这些入口都不是第二条枚举路径。

读取晚于最后一次写入的轮次时，会返回目标轮次及之前最近记录的值，因此没有写入的未来轮次看起来与当前状态相同。若调用方需要区分“尚未写入”，必须先根据自己的领域边界校验目标轮次。例如，Action 的 `ActionRoundAxis.currentJoinRound` 会检查加入轮是否已经开始，`ExecutorBase._checkJoinRound` 会拒绝未来轮次。该限制由调用方实现，不能依赖某个特定合约名称来推断。

**成本：** 在新轮次执行一次有效的 `add` 时，会向三种历史各追加一个键。每次追加写入四个存储字，即历史 `keys` 长度、新键、`recorded` 和 `valueByRound`，因此一次新增会触及十二个冷存储槽。按下文测得的每个冷槽约 24.6k gas 估算约为 295k gas，与空集合首次新增实测约 290k gas 接近。新轮次中的中间位置 `remove` 会记录五项历史（被移动元素的新位置与反向映射、空出的槽位、新集合大小、被删除元素的反向映射），触及二十个冷槽，实测约 362k gas。其中五项是重写 `keys` 长度，另有两项会向新 `valueByRound` 写入零值，因此这二十项并非都按首次新增的成本计费。作为对比，`Uint256Set` 的同一单次探测分别约为 71k / 38k gas。这些数据都不会被删除：每个元素和每个轮次的存储字会永久保留。预算写入量和分页大小时，应同时考虑这些成本，而不能仅参照普通集合。另一个细节是，`remove` 会把旧长度对应的槽位清零。公开读取不会观察这个写入，因为只读取 `count` 以下的槽位，而且复用槽位前会先覆盖它；保留清零操作是为了维持白盒不变量“所有 `count` 及以上的槽位都为空”。

两个 `bool` 返回值与普通集合一样，表示该轮集合是否实际变化，因此调用方可以写成 `listed ? set.add(round, id) : set.remove(round, id)`，并仅在集合状态改变时执行后续操作。该类型没有 `clear`。其他两种集合可以通过 `clear` 逐项清映射；但此处需要完整执行 n 次移除，因此调用方应按轮次创建新的 `Storage`，而不是清空现有结构。

`delete` 在这里也不是重置操作，不过其失效方式与两个普通集合不同。`Uint256Set` / `AddressSet` 将数组内嵌保存，因此 `delete` 会清空 `items`，却保留 `indexPlusOne`。这里仅 `countHistory` 内嵌保存：`delete` 会清空其 `keys` 数组，但会留下 `recorded` 和 `valueByRound` 映射；`slotHistory` 与 `indexPlusOneHistory` 本身是映射，`delete` 不会递归清理，因此每个槽位和元素对应的历史都会完整保留。执行 `delete` 后，`count()` 和 `values()` 会读到零，但 `contains()` 仍可能返回 `true`；映射历史仍在，所以 `containsByRound` 继续返回旧成员关系，先前精确记录过的轮次也会继续通过残留的 `recorded` / `valueByRound` 返回删除前的 `countByRound` / `valuesByRound` 快照，而间隔轮次则读到零。之后对已被残留反向历史标记为存在的元素再次 `add`，可能返回 `false`；移除此类元素会以 `Panic(0x11)` 下溢。

**接口：**

- `add(uint256 round, uint256 value)`：插入元素；返回该轮集合是否实际变化。若元素已存在，则返回 `false` 且不改变状态。
- `remove(uint256 round, uint256 value)`：使用 swap-and-pop 删除元素；返回该轮集合是否实际变化。若元素不存在，则返回 `false`，状态不变且不回滚。
- `contains(uint256 value)`：查询当前成员关系。
- `count()`：查询当前集合大小。
- `values(uint256 offset, uint256 limit, bool reverse)`：分页返回当前内容和真实总数。
- `containsByRound(uint256 value, uint256 round)`：查询指定轮次时的成员关系；首次写入前返回 `false`。
- `countByRound(uint256 round)`：查询指定轮次时的集合大小；首次写入前返回 `0`。
- `valuesByRound(uint256 round, uint256 offset, uint256 limit, bool reverse)`：分页返回指定轮次的内容和真实总数。

## 设计

所有 `RoundHistory*` 库都使用相同的核心模式：

1. 使用 `OrderedHistoryIndex` 管理有序轮次键。
2. 使用 `mapping(uint256 => T)` 保存类型化的值。
3. 查询时优先走精确轮次命中路径；未命中时通过 `nearest()` 二分查找。

此设计只把风险较高的部分集中维护，外围逻辑仍有重复。索引管理只在 `OrderedHistoryIndex` 中实现一次，但基于该索引的记录与查询骨架，包括写入、精确命中、`nearest()` 回退和 `latestValue`，会在五种标量与数组类型文件中重复。把元素类型统一后，其中约 70–80% 的代码行相同，差异主要是类型名和未命中时返回的默认值。这样的重复是有意保留的：Solidity 没有泛型，而且每种类型都需要自己的存储布局，因此五个文件必须手动一起修改。两组镜像行为都有测试门禁：`test/MirrorParity.t.sol` 覆盖 `AddressSet` / `Uint256Set`，`test/HistoryMirrorParity.t.sol` 会把同一组脚本操作与模糊测试轮次序列送入五种历史库，规范化各类型的值后比较每次写入后的当前、上一轮和未来轮次。只改一侧的写入、精确命中、回退或 `latestValue` 路径都会导致测试失败。

`OrderedHistoryIndex` 同时维护有序 `keys` 数组和冗余的 `recorded` 映射。该映射让类型化历史可以用 O(1) 查询精确轮次是否存在。代价是每个新键多一次冷 `SSTORE`，十个新键实测约 24.6k gas，也就是记录写入成本大约翻倍。这个取舍有意偏向读性能，因为精确历史读取更常见；但它并非免费，未来若考虑删除该映射，应先测量读取路径。

`RoundHistoryUint256Set` 将相同模式扩展到集合：索引历史分别按槽位（`slotHistory`）和元素（`indexPlusOneHistory`）索引，集合大小由 `countHistory` 保存。当前状态的所有读取都为 O(1) 或 O(page)：`latestValue()` 读取最近记录的键，`values()` 对每个槽位读取一次 `latestValue()`，因此当前状态无需额外副本。读取过去轮次则不是 O(page)：集合没有 `value(round)`，三个轮次查询 `containsByRound`、`countByRound`、`valuesByRound` 都需要回退到 `nearest()`；其中 `valuesByRound` 会**对每个元素**执行一次，因此复杂度为 O(page × log rounds)，也就是对页面里的每个条目分别在槽位历史中进行一次二分查找。页面大小应按这项成本预算，而非按 `values()` 的成本预算。

`AddressSet` 将相同形式用于非历史型的 `address` 成员关系。它是 `Uint256Set` 按元素类型区分的同类实现，使用相同的哨兵编码与 swap-and-pop 删除，且从设计上保持逐项一致。两个文件是有意维护的镜像，而不是共用的泛型，因此修改其中一个的哨兵、删除或分页语义时，必须在同一变更中镜像到另一个。`test/MirrorParity.t.sol` 会同时运行两种库的一组脚本操作与模糊测试序列，并在每一步比较所有可观察结果，因此只修改一侧会被测试拦截。

这里所有集合枚举都通过 `Pagination` 完成，不提供全量集合 getter。这符合集合读取规则，即一个集合只保留一条完整读取路径。标量 `contains` / `count` 从最新记录读取，复杂度为 O(1)；相应的 `*ByRound` 是点查，精确轮次命中时为 O(1)，否则通过 `nearest()` 二分查找，复杂度为 O(log rounds)。它们都不是第二条枚举路径。

## 构建与 lint 门禁

与 `core` 和 `action` 一样，`forge lint` 是本仓的构建门禁。构建后的 lint 阶段会在已配置严重级别（`high`、`med`、`low`）发现任何问题时失败，因此 `forge build` 干净通过，也意味着这些严重级别的 lint 检查通过。`info` / `gas` 级别不纳入门禁。未经修改的 `src` 在两个 `paginate` 重载上有两条 `note[internal-function-used-once]` 提示，故意保留。生产源码会完整执行 lint，仅 `OrderedHistoryIndex.sol` 中的四条行内 `boolean-cst` 抑制例外，因为源码的比较和三元表达式风格会触发该规则。

`[lint] ignore` 只覆盖 `test/**/*.sol`。测试驱动代码按原样公开集合接口，因此只为产生状态变化而调用 `add` / `remove` 的测试会丢弃返回的 `bool`，触发 `unused-return`。这包括许多单次调用单元测试，以及状态机和差分测试循环。在 `2dca18b` 时，此类 `unused-return` 问题有 232 条；此外，一致性测试的外部调用循环和类型转换还产生了 24 条问题（`calls-loop` 10 条、`require-revert-in-loop` 13 条、`unsafe-typecast` 1 条），配置严重级别下合计 256 条。该数量会随测试套件变化，应将其视为测量结果，而非常量；移除忽略规则会导致构建失败。

本仓与兄弟仓库的一项差异是，`core`、`action` 和 `group-chat` 也通过 `exclude_lints` 排除了 `unused-return`，因此它们的生产源码也关闭了该规则。本仓仍对 `src` 执行该规则，只跳过测试文件。

本仓**没有格式化门禁**。工作区的 `dev-standards` §5.1 不以 `forge fmt` 作为参考格式，多行参数列表、`,)` 空格等格式都不同。本仓没有 `[fmt]` 配置，`forge fmt --check` 也不是门禁，因此它返回非零属于预期，并不代表回归。只有在准备统一重排整棵目录时才运行 `forge fmt`。

精确的 `=0.8.37` pragma（源码与 `foundry.toml`）同样是规范要求：工作区要求所有合约和测试使用 Solidity 0.8.37，`core`、`action` 和 `group-chat` 也使用同一版本。因此本库只会由这一精确编译器版本使用，而不是接受一个版本范围。

CI（`.github/workflows/ci.yml`）运行与兄弟仓库相同的门禁：`forge build --force --deny warnings`、`forge lint`、`forge test`。
