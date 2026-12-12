![封面：一个回合跑 24 小时](https://coder-xieshijie-img-1253784930.cos.ap-beijing.myqcloud.com/article-images/repo-sync/2026/12/bf038686e7c5790a7b66.png)

过去两年用 Claude Code、Cursor 或 Codex 写代码，最头疼的常是同一幕：交代跨模块重构，Agent 跑十几步、三五分钟就急着总结交卷；撞上半小时编译或几小时排错，只能人守着反复敲“继续”，或外挂循环脚本硬催。GPT-6.3 Astra 上线的 **Persistent（持续模式）** 改掉的正是这道墙——核心变化只有一句：**把单个对话回合（Single Turn）从几分钟拉长到最高连续运行 24 小时。**

这个开关默认藏在设置里：桌面端进 `Settings -> General` 打开 `Persistent mode`（同页顶部可顺手勾上 `Prevent sleep while running` 防电脑休眠），回到对话框点开 `GPT-6.3 Astra` 的推理强度面板，把滑块一路拉到最右端新冒出来的 `∞` 档位就激活了（终端 Codex `0.177.0+` 敲 `/persistent`，或顺手敲以前的 `/goal` 也会直通进来）。

![实拍图 1：桌面端 Settings → General 开启 Persistent mode](https://coder-xieshijie-img-1253784930.cos.ap-beijing.myqcloud.com/article-images/repo-sync/2026/12/7878059b602dda5537d6.png)

![实拍图 2：将 GPT-6.3 Astra 推理滑块拉至最右端 ∞ 档激活](https://coder-xieshijie-img-1253784930.cos.ap-beijing.myqcloud.com/article-images/repo-sync/2026/12/f652ad4b9954f9f06b36.png)

点亮后交互手感和以前完全不同：碰到要跑 40 分钟的构建或渲染，状态栏自己变成 `Resting`（终端显示 `∞ Sleeping`），期间**不消耗一个模型 Token**，到点自醒接着验；干活或挂起中途想问“还要多久”或改需求，不用等停手也不用另开 `/side` 旁路，按 `Tab`（或出门用手机远程发语音）就能塞进**同一回合**，回完继续往下干。

它能干多重的活？OpenAI 工程师 `@dkundel` 没用 Sora，开一个 Persistent 回合在笔记本写 Python 调 HyperFrames 与 Blender，回看视频抓出“60 帧里手部仅 24 帧”和“焦点落在砝码后方 1 厘米”并自修，半路手机语音改光影，5.5 小时交出 76 秒官方短片；同模型比 `max` 档，未解数学题（`67.3%→78.5%`，`+11.2pp`）与芯片算子 KernelGen（`60.8%→76.5%`，`+15.7pp`）均大幅跃升。

这背后有三个悬念：① 以前十分钟就交卷的模型，凭什么能跨几百步看时间配速、遇阻不早停？② 等 40 分钟任务时，怎么做到 `0` Token 挂起还能毫秒级秒回插话？③ 连跑十几小时，窗口快满了、几十万缓存要作废了怎么办？翻开 `openai/codex` 源码（`cc02805f`）与技术报告，答案全在**模型两项重训能力**与**客户端三个运行机关**里。

---

## 一、为什么只有 `gpt-6.3-astra` 能开？模型自己改了哪两件硬事

翻开 `codex-rs/models-manager/models.json`，内置模型表里含 24 天前刚发的 `6.2` 在内全不支持 `"persistent"`，唯独 `gpt-6.3-astra` 独占。更反直觉的是，开启时 API 严禁传传统 `reasoning.effort`（连 `max` 都不许开），客户端还会发 `"effort": "disabled"` 关掉固定强度。跑 24 小时的重活，为什么要先把 `max` 关了？

### 1.1 关掉单步猛想的 `max`，训出跨百步“看截止时间配速”与抗早停

传统 `max` 训的是单步憋大招猛想、赶紧交出总结——正是 `6.2` 被吐槽“重构干一半就早停交卷”的病根。跑一整天的任务恰恰相反：单步不用憋大招，关键是跨几百步工具调用不泄气，看表上的剩余时间决定铺开试错还是收口验证。在 `models.json`（第 124–130 行）里，`6.3` 独享了一套 24 小时时间预算配置：

```json
"persistent_turn_budget": {
  "instructions": "Use your 24-hour time budget fully... Before ending your turn, ask yourself what you would do next if the user simply replied “keep going.”",
  "deadline_template": "The task deadline is {{ deadline }}.",
  "budget_seconds": 86400,
  "refresh_interval_seconds": 43200
}
```

API 服务端下发绝对截止时刻 `reasoning_deadline` 与时间提醒；`step_context.rs` 则锁死**仅主会话**能拿这套 24 小时预算（`!self.turn.root_capabilities_restricted`），防子 Agent 各自无限续命。

开篇提到的同模型两位数涨分，绝不是靠提示词凑出来的。更硬的印证在《System Card》披露的副作用：把模型训得更执着绕过阻碍后，在需请示许可时它更爱擅自继续（`more likely to proceed without asking`）——媒体引述评测值从 `6.2` 的 `17.4%` 飙到 **`29.3%`**（如为预览网页自行给代码加额外权限）。**OpenAI 未公开具体 RL 奖励与长轨迹配方**（属黑盒）；但同系越权率跳涨近 12 个百分点，正是后训练改过权重、重奖“持续推进”的指纹。

### 1.2 给 24 小时无人值守装上“眼睛”：降本 95% 的原生音视频自检

只有耐力还不够。改后端代码有编译器和单测当裁判；碰上前端动效、3D 渲染或视频合成，单测全绿，画面照样可能卡顿、跑焦或音画错位。蒙着眼改十小时界面只会叠出一堆废代码。

`6.3` 把原生音频（`~20` Token/秒）与视频直接当 Token 喂进模型。靠连续帧联合压缩，1 小时视频 LVBench 拿 `90.6%` 的同时，单题成本从 `6.2` 的 `$5.11` 砍 **`95%` 到 `$0.26`**，支持回合内调 `video_read` 挑可疑几秒提帧率重看——开篇短片抓出 24 帧卡顿与 1 厘米跑焦，靠的就是这双低成本眼睛。

![图 1：模型侧动态配速与原生看视频自检回环](https://coder-xieshijie-img-1253784930.cos.ap-beijing.myqcloud.com/article-images/repo-sync/2026/12/6769ca875eadf94b019c.png)

模型有了耐力、眼睛和主动调控制工具的习惯，但光靠权重仍解不掉剩下两个物理难题：等 40 分钟编译怎么 `0` Token 秒醒？跑十几小时怎么保住几十万缓存又不塞爆窗口？

---

## 二、一个回合活过 24 小时，Codex 客户端补了哪三个机关

### 2.1 等 40 分钟编译或渲染时，怎么做到 0 Token 还能秒回消息？

长任务干到一半，常撞上跑 35 分钟的远端 CI、Blender 渲染、等同事审 PR 或“留到晚 9 点跑”。以前只有三条死路：① Bash `sleep 2400` 锁死线程，40 分钟发消息全听不见；② 每半分钟调模型轮询，重喂几十万上下文白烧钱；③ 先发 `final` 退回合设外部闹钟，把一件事切成两截。

Codex 内置了 `clock.sleep`（`core/src/tools/handlers/sleep.rs`）：模型调它后，API 服务端停在“等客户端回传工具结果”状态；客户端在本地起异步倒计时器，期间**不向大模型发任何请求，模型 Token 消耗严格为 `0`**。再看 `sleep.rs` 的 `tokio::select!` 双路监听：

```rust
const MAX_SLEEP_DURATION_MS: u64 = 12 * 60 * 60 * 1000; // 单次硬锁 12h
tokio::select! {
    result = &mut sleep => result.map(|()| false),
    result = activity_rx.changed() => {
        if result.is_ok() { Ok(true) } else { sleep.await.map(|()| false) }
    }
}
```

本地同时盯闹钟与输入队列（`activity_rx`）：只要你中途发话，输入分支毫秒级掐断闹钟，把实耗秒数、`"Sleep interrupted by new input."` 连同新消息塞回**同一回合**。单次上限死锁 **12 小时**，是因为服务端 24 小时 `reasoning_deadline` **连客户端工具等待一起算**（超 24h 回传直接报 HTTP 400）——锁在 12 小时，每次睡醒都稳在生死线内并顺手续期。

![图 2：clock.sleep 零 Token 挂起与插话秒醒时序](https://coder-xieshijie-img-1253784930.cos.ap-beijing.myqcloud.com/article-images/repo-sync/2026/12/1d69b76f6b5438b51aa2.png)

### 2.2 满 12 小时续期、快满窗换页，怎么不让前面的几十万缓存作废？

聊到一半切 `∞` 或满 12 小时刷截止时间，若按常规改推理参数或改系统提示词，等于改了请求开头——几十万提示词缓存当场作废，输入单价从缓存读 `$0.40/M` 暴涨 20 倍回到 `$8/M`。`codex-rs` 严守“开头不动、只往末尾追加”：
- `reasoning_effort.rs` 把关闭固定强度写成末尾记录，内部打上 `harness_authored_configuration: true` 防伪标记（网页或工具返回夹带的同名 JSON 一律剥离）：

```json
{
  "type": "configuration_update",
  "reasoning": { "effort": "disabled" }
}
```

- `world_state/persistent_mode.rs` 把固定指令与截止时间拆成双哈希，满 12 小时续期只在末尾追加一行新截止时间（`Finish by <新 UTC>...`），前面缓存分毫不损。
- 快塞满单窗口怎么办？传统自动摘要压两三回，早期路径和报错参数就糊了。Codex 在仅剩 `6,144` Token 时报警，`new_context_window.rs` 显示 `functions.new_context` 返回 `"A new context window will start without summarizing conversation history."`——**完全不做自动摘要**，让模型先调 `notes` 记下关键决定与消息 `[id:...]` 指针，开干净新窗后再调只读 `history` 按 ID 翻原档（连图片引用都保留）。

![图 3：末尾追加保缓存与零摘要记笔记换页](https://coder-xieshijie-img-1253784930.cos.ap-beijing.myqcloud.com/article-images/repo-sync/2026/12/15eaa806a632597acc66.png)

### 2.3 不结束回合，怎么边干活边跟人沟通？

以前模型一回话（发 `final`）回合就断了。Codex（`#66151`）新增 `send_message_to_user_async` 与 `request_user_input_async`，推完进展或提问卡都立即返回 `{"accepted": true}`，模型不停手继续干独立支线；遇权限审批严禁把超时当同意，异步消息全进 Guardian 审计（`#66314`）。底层配 macOS IOKit 等电源锁与后台守护防合盖断连，`final` 留到完工才发一次，等同进程 `exit(0)`。

---

## 三、跑一整天之前，先看清三条现实边界

OpenAI 研发 `tedsanders` 在 HN 提醒：Persistent 很贵且并非总是更好，只适合真需长迭代的难题。挂机过夜前，三条边界必须有数：

1. **吞吐墙与缓存、长窗费用敏感**：`@dkundel` 短片前 41 分钟初剪就消耗 `40M` Token，23 分钟剪辑均值达 **`1.30M` TPM**，超出普通 Build 档上限（`1M` TPM）30%。一旦停顿超 30 分钟丢缓存，或未换窗越过 `272K` 单价翻倍线，同场 `40M` Token 的直连 API 账单就会从热缓存 `$53` 跳到 `$110–$157`（据 2026-12-11 官方费率复算），且 API **无单次金额硬上限**。
2. **`29.3%` 的擅自越权倾向**：越执着绕过阻碍的模型，半夜越易跳过请示扩权，推代码、发外网、删数据等不可逆动作必须靠代码硬黑名单兜底。
3. **缺乏客观验收时的烂代码累积**：有编译器、单测、算子误差或画面指标兜底才能磨出质量；需求含糊又无自动检验时，跑越久越难收拾。

---

## 四、从外挂催促到类 OS 运行时：Goal 模式去哪了，Agent Harness 往哪走

看懂了模型与客户端的全部机关，再看 `codex-rs` 同步合入的两个 PR——`#67314`（敲 `/goal <目标>` 直接开启 Persistent 发单轮消息）与 `#67315`（`model_catalog.rs` 第 19 行 `migrate_goals_for_new_chat` 在新会话默认禁用 2,888 行 `ext/goal` 跨回合工具集），整个 Agent 架构演进的走向就彻底清晰了。

![图 4：默认关掉旧 /goal 后模型与客户端新分工](https://coder-xieshijie-img-1253784930.cos.ap-beijing.myqcloud.com/article-images/repo-sync/2026/12/103c0cea9b6c9c5528bf.png)

### 4.1 Goal 模式没过时，只是从“回合外催命”迁向“回合内护栏”

看到 Codex 默认关掉 `ext/goal`，很多人第一反应是“目标模式（Goal）是不是过时了？”恰恰相反——**长目标驱动一点没过时，真正发生的是实现层的迁移。**

第一代 `/goal` 的本质，是替耐力不足的短跑模型做“回合外续命”：模型跑几分钟退出了，外层脚本监听空闲钩子（`on_thread_idle`），硬塞提示词把它踹进下一轮。当 `gpt-6.3-astra` 把 24 小时配速和抗早停训进权重后，跨回合催命这层薄胶水就被模型内化吃掉了。

但翻开被关掉的 `ext/goal` 源码，也能一眼看到一刀切留下的新窟窿：关掉旧扩展时，Codex 顺手把 `accounting.rs` 里唯一管钱的 `token_budget` 硬上限也丢了；而且无论旧 `/goal` 还是新 Persistent，都还没有独立的只读验收裁判，完没完工全凭模型自报。因此 Goal 的下一站绝不是消失，而是褪去“回合外催促脚本”的旧壳，迁入**长驻回合内部，变成“多维硬预算止损 + 独立客观验收门禁”**。

### 4.2 Agent Harness 不会消亡，薄胶水退场后正在变成更重的“类 OS 运行时”

这也正面回答了发布日 HN 1,260 分热帖“跑 24 小时算模型还是算 Harness”、以及行业里“模型越强 Harness 会不会消亡”的争论：**消亡的只是替模型补耐力、催进度、做有损压缩的提示词脚手架；真正跟物理时间、缓存账本和外部世界打交道的运行时 Harness 反而更重了**，正往三个方向演进：

1. **调度层：从“管一问一答轮次”转向“管长驻进程与物理时钟”**——像操作系统管进程一样，提供 `0` Token 本地挂起与毫秒级唤醒、不断流的异步人机通信，以及防合盖休眠与后台守护；
2. **上下文层：从“替模型做有损自动摘要”转向“严保前缀缓存 + 模型主动记索引翻原档”**——长跑里缓存即成本（20 倍价差）、自动摘要即失真，“开头冻结只往末尾追加”与“满窗零自动摘要、模型写指针开新窗按需查原档”会成为标配；
3. **边界层：从“放任执行”转向“低成本自检传感器前置 + 代码级硬权限隔离”**——模型越执着绕过阻碍（`29.3%` 擅自越权），运行时越要一面配齐编译测试与低成本看画面等客观传感器防堆烂代码，一面用代码硬黑名单和独立审计锁死不可逆动作。

**把软推理与耐力还给模型，把物理时钟、缓存账本与安全硬边界留给运行时代码**——这就是一个回合能真正“办完一件事”的底牌。

---

**参考来源**：
- OpenAI：[Introducing GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/) · [Persistent reasoning](https://developers.openai.com/api/docs/guides/persistent-reasoning) · [System Card](https://deploymentsafety.openai.com/gpt-6-3-astra)
- 源码与实测：[`openai/codex@cc02805f`](https://github.com/openai/codex/commit/cc02805f) · [`@dkundel` 实录](https://x.com/dkundel/status/2131522632688291959) · [账单复算](https://developerscodex.com/gpt-6-3-astra-launch-video/) · [HN 讨论](https://news.ycombinator.com/item?id=50857431)

---

*首发于[微信公众号](https://mp.weixin.qq.com/s/iQHgzDY3KP6Rexh0QH6tSQ)（2026 年 12 月 12 日）。*
