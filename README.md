# KiraAI_Default-Chat-Z- 默认消息处理插件优化版 v1.12.4

[![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/znq19/KiraAI_Default-Chat-Z-)

修改原版默认所有语音、图片、合并转发都识别的逻辑，减轻小水管模型负担。KiraAI 2.29.6+ 可用（原生多模态兼容需 2.31.0+）；**同时兼容 3.0（含 v3.0.0-rc.1 / rc.2）**。

默认仅唤醒消息（at/关键词/引用回复）中的语音、图片、转发才会识别。关闭对应开关后，非唤醒消息的图片按概率和数量选取，语音/转发全部阅读。


## 亮点

- **动态消息合并**：按近期同用户发言节奏调整合并窗口，减少连续发言被拆成多轮；默认不低于用户基准
- **队列合并**：积压批次自动合并为一次推送，省 token、不刷屏，超时兜底防死锁
- **并行媒体识别**：图片 VLM 与语音 STT 并行预处理，推送时零等待，三级并发控制可配（v1.8.9 修复调度竞态后**真正生效**，见更新日志）
- **存在感节流**：统计 bot 发言占比，回少提高概率、回多降低；累计评分门槛过滤（deny）+ 补偿触发（boost）独立控制；**私聊有独立参数**（窗口 10 条、阈值 30、加分 2 扣分 3、目标占比 0.7），默认开，可关掉与群聊共享
- **骚扰感知化**：戳/连续 at/关键词/引用达到阈值 → System 通知 → bot 用 XML tag 决策屏蔽
- **休眠时段**：可配休眠时间窗 + 起夜概率 + 维持期（续窗/一次性/次数上限）
- **热重载不丢消息**：终止时积压批次安全重发，消息不丢失
- **原生多模态兼容**：native 图片模式下图片保留在链中由框架原生直传（官方压缩 + 持久化引用），本插件不预置 caption、不截断数量限制；转发/语音策略照旧（转发仅唤醒才保留、语音 STT 由本插件处理）
- **JEV 触发决策（可选 · 默认关）**：主动概率掷骰之外加一层语义裁判——[JEV（TypeSafe System-One）](https://typesafe.ai/) 不生成文本、只输出「reply/wait + 置信度」（输入 $0.042/MTok、输出免费、70~500ms）；命中后可复核否决（confirm）、未命中可补判拉起（boost）；否决时评分门 boost 已清的分自动回补（单调不减）；熔断/弃权一律回退机械逻辑，后台执行零阻塞。模型在 `section_jev` 下拉多选（借道 webui 已注册提供商，有序回退链），也可用 `aux_llm` 后端拿任意小模型当判官（延迟/成本更高，配置页有明示）

想要更多能力？推荐安装 **sustained-chat**（[KiraAI_sustained_chat_plugin](https://github.com/znq19/KiraAI_sustained_chat_plugin)），支持群聊持续对话、私聊主动、定时任务等完整主动社交能力。⚠ **两者互斥**：同时安装时 S 版优先，Z 会自动停用；如需运行 Z，请先禁用 S。

## 安装

方式一：复制文件夹替换 `KiraAI-main\core\plugin\builtin_plugins\chat`

方式二：复制到 `KiraAI-main\data\plugins`——原版 Default Chat 或旧版 Message Debounce 插件会被**自动检测并停用**（唤醒词自动迁移，已填写则不覆盖），无需手动关闭

## 🙏 致谢

本插件的存在感节流（回少提高/回多降低）、休眠时段（起夜概率 + 维持期）等机制，在设计上参考并致敬了 **NoriEngine Chat**（[skyzhishui/kira-ai-plugin-noriengine-chat](https://github.com/skyzhishui/kira-ai-plugin-noriengine-chat)）的评分引擎思路——它率先用"存在感抑制 + 时段调度"让 KiraAI 在群聊中也有了心跳包的感受，监听全局消息成为可能，融合版在此基础上把语义判断交还给 LLM，规则只做节流与状态管理。感谢 skyzhishui 的先行探索。

<details>
<summary>更新日志</summary>

### v1.12.4

- **通知触发日志**：防骚扰 / 额外信号 / 休眠起夜等通知生成并挂起时打一条 INFO（`[Enhance] 通知已触发并挂起 session=... kind=... trigger=N（不唤醒，随下次真实批次注入）`），让用户知道触发了但不会唤醒 LLM；轮次合并/丢弃等详细日志仍在调试日志里。

### v1.12.3

- **防骚扰 / 休眠通知不再成为额外唤醒**：移除通知合并的短窗口 `publish_notice(is_mentioned=True)` 兜底；所有通知只随已存在的真实 LLM 请求注入 `req.user_prompt`（`persist=False, render_template=False`），不产生 IM 事件、不占批次消息条数、不落库、不出现在 QQ。
- **通知按批次“搭车”**：每条通知绑定触发消息 key（`message_id`，无 id 时用对象身份），仅当当前 flush 批次仍包含触发消息时才注入，否则丢弃；`user_msgs` / `session_msgs` 在阈值触发时收集窗口内消息 key，不再跨很久之后的请求带旧通知。
- **`wake_notice` 批次绑定**：起夜命中只登记 pending wake 与 `wake_notice(trigger=唤醒消息)`，真实批次到达 `on_llm_request` 时才提交 awake 维持期；未搭车则丢弃 pending，不留假 awake。`wake_extend` / `note_reply` 保持静默续窗，无额外续窗通知。
- **会话状态通知**：`bot_speech` 等无触发消息的通知使用 5 分钟短 TTL，仍不唤醒；pending 上限 32/会话、过期清理；注入失败按原对象回队保留触发 key；`ensure_notice` 低位复核保留。
- 版本 1.12.2 → 1.12.3

### v1.12.3

- **适配 KiraAI v3.5.5 `on.im_batch_received`（批次进入会话锁前）**：新增特性探测的早期钩子（旧框架无该钩子时零注册）。空闲批次先预约轮次闸门，避免同会话并发批次绕过合并；轮次进行中若有其它插件在锁外直接 flush/trigger 的批次，在 received 阶段 `stop()` 并把原始消息按序还原回 `SessionBuffer`，等本轮结束统一合并（原型：外部 flush 场景 3 次 LLM 请求 → 2 次）。
- **修复 Windows 持久化 `PermissionError` 与任务异常刷屏**：`media_access` 原子写增加进程内锁、唯一临时名与 `os.replace` 重试（WinError 5/32/33 指数退避），`_persist_message` 同时登记 forward id 防并发写同一文件；后台任务 done 回调取走异常并 warning。
- **修复 3.5.5 native 占位符懒加载**：`[Image attached, file_path: ...]` / `[Sticker attached, file_path: ...]` 可正确替换为可读取 ID；同时修复同消息多张惰性图互相覆盖的问题。
- 版本 1.12.1 → 1.12.2

### v1.12.1

- **修复：开启「顺延调试日志」后，轮次闸门等待日志每秒刷屏**
  - 现象：KiraAI 3.5.1+ 一轮 LLM 较慢时，日志连续出现 `[Debounce] 轮次进行中，等待闸门 session=...`（每秒一条，持续数十秒），只是调试日志刷屏，不影响消息合并本身。
  - 根因：轮次闸门等待循环为了尽快感知批次被其它插件 stop，每 ≤1s 醒来复查一次；旧实现把这条调试日志写在轮询里，每醒一次打一条，新消息唤醒也会再打。
  - 修法：仅在进入等待时打一条（`轮次进行中，消息暂留缓冲等待轮次结束`），轮次结束/闸门释放后只再打一条「合并结束」；不再随 1s 轮询或新消息重复刷屏。轮次闸门逻辑、1s 外部 stop 感知、合并/拆批/超时兜底行为均不变。
- 版本 1.12.0 → 1.12.1

### v1.12.0

- **适配 KiraAI v3.5.1+（PR #540 同会话轮次串行）：队列合并改走消息缓冲层轮次闸门**
  - 背景：3.5.1 起 `DefaultIMWorkflow.handle_batch_event` 用 per-session 锁包住整个批次管线，后续批次要等上一轮结束才进入 `ON_IM_BATCH_MESSAGE`，旧版并发 pending 队列合并永不触发（实测 3 个积压批次从 2 次 LLM 请求退化为 4 次）。
  - 修法：新增 `TurnGate`（自动探测 3.5.1+；旧框架保持原 queue_merge 路径），轮次未结束时不 flush 新批次、消息留在 `SessionBuffer`，轮次结束一次性 flush 合并；支持 `max_merge_messages` / `max_merge_est_tokens` / `media_preprocess_max_batches` 拆批与余量续推。与 Midflight 工具边界注入协同，消息留在缓冲可被 Midflight 直接 drain，不产生额外 LLM 请求。
  - 同时修复：`BufferedMsgShim` 缺 `supported_elements`（3.5.2 flush AttributeError/丢消息）、批次被其它插件 stop 后闸门快速释放、tick 异常退出等健壮性问题。
- **媒体 3.5.2 兼容与健壮性**
  - 3.5.2 Sticker 带 `file_path` 空占位回填、Image 多图不串图、图+语音同消息不短路漏语音、stage3 Sticker 锚点；stage2 预取等待上限/预取信号量限时/下载并发上限；`_native_mode(sid)` 消除会话级能力分叉；path 型媒体读盘移出事件循环；缓存命中刷新 count/last_seen；会话删除清理识别器侧索引；`media_timeout` 下限。
- **其它修复与优化**
  - 空占位按路径兜底只允许 data 目录内、常规文件、<=16MB（防路径穿越/特殊设备 DoS）；`_round_media` 按本批精确清理；`_stage1_pending` 不再静默漏登记；`_media_path` 下载限时。
  - 补齐 `@on.message_sent`（`detect_bot_speech` 配置此前不生效）；失败发送不计 bot_speech；ON_LOADED 互斥复查（default-chat / anti-harass / NoriEngine Chat / 多样决策自动停用，加载顺序无关）；自适应合并窗口剪枝节流 + LRU；骚扰查询 O(1)；通知合并异步关闭；forward_raw 内联 JSON 上限；`max_tool_loop` 动态读取。
- 互操作修正：`ignore` / `wake_extend` / `poke_ignore` 标签改注册为 root（仍兼容 `<msg>` 内使用），模型按 README/提示词输出根级控制标签时也能正常执行；`on_llm_response` 排在 `xml_tag_fixer` 之后，空消息/停止词判定基于修复后的 XML；与 Midflight 1.5.0 的工具边界注入、停止词、幽灵清扫全路径实机联调通过。
- 回归：新增 `tests/test_core_352_compat.py`（26 项，含 file_path 安全白名单）与 `tests/test_turn_gate.py`（5 项）；真实 3.5.2 验证队列合并/拆批/Midflight 协同/市场插件 62/63 完整退出（kira_daily_report 场景 LLM=1，仅沙箱 Playwright Node 停止超时）。
- 版本 1.11.8 → 1.12.0

### v1.11.8

- **共享模块对齐 S 版：`queue_merge` 的 supported_elements 取值改为双入口**
  - 背景：S 版 2.8.9 修掉了一个 3.x 缺陷 —— `adapter_supported_elements()` 是同步函数，却直接调用 3.x 全线为 `async def` 的 `IMCapability.get_message_metadata()`，拿到永不 await 的协程（`RuntimeWarning: coroutine ... was never awaited` + 对象泄漏），`supported_elements` 也必然取不到值。
  - 本版影响面：Z 版**没有主动私聊/定时任务**，此函数在本仓库无任何调用点，因此此前既不告警也不影响功能（纯潜在隐患）。
  - 本次处理：把 S 版修好的 `queue_merge.py` **原样同步**过来，保持两个插件共享模块逐字节一致，降低后续维护与对照成本。
    - `adapter_supported_elements()`（同步）：绝不调用协程方法；同步形态的元数据接口照旧调用，协程形态改读能力对象上的 `_supported_elements`，再退 `message_types`、`fallback`。
    - `adapter_supported_elements_async()`（新增）：先走同步路径，两者都缺时才 `await` 元数据协程（`inspect.isawaitable` 兼容同步返回）。
  - 不改行为：无调用点 ⇒ 运行路径零变化；不触碰通知注入、chat_env 渲染、工具 schema、消息顺序、落库内容。
  - 回归：新增 `tests/test_supported_elements.py`（11 项，含 E6 外来能力形态）；`KIRA_CORE` 指向真实核心时覆盖 E1–E3/E6，否则自动 SKIP；2.29.6 / 3.4.2 均通过；全量套件、真实加载器、缓存/边界/链路/昵称/媒体交互/端到端钩子 全部与上一版一致。
- 版本 1.11.7 → 1.11.8

### v1.11.7

- **修复：媒体工具开启时 chat_env 被提前扁平化，模型收到未渲染的 Jinja 模板**（历史遗留，自媒体提示注入起就存在）。
  - 现象：`filter_access_tools` 往 `name="chat_env"` 的 Prompt 追加 `read_media`/`read_forward` 提示后直接把 `render_template=False`，跳过了渲染。3.x 下模型实际收到「- 当前平台：{{ chat_env['platform'] }}」这类模板源码，当前平台 / 适配器 / 会话标题 / 会话描述全部丢失；`read_forward` 默认开启，因此**默认配置即命中**。2.x 的 Prompt 无此开关（始终 `str.format`），不受影响。
  - 修法：**先渲染再追加**（仅当 `render_template=True` 时才 `p.to_string()` → 剥掉 `end` → 追加提示 → 置 `render_template=False`）。只有真正走过 `to_string()` 的分支才追加过 `end`，才需要剥；2.x 没有该属性（始终 `str.format`），原样保留 `content`，实测与修复前逐字节一致。模板自身渲染失败（缺变量）时退回**修复前行为**（追加提示 + 关渲染），本轮照常发出，不让修复把「能发消息」变成「请求抛错」。与群聊提示词的既有修法同构。
  - 影响面：只改提示文本内容（恢复真实会话信息），不动消息顺序 / 落库 / 工具 schema / 通知注入位置。
  - 回归：新增 `tests/test_chat_env_render_contract.py`（9 项：基线渲染、钩子链后无 `{{` 残留、真实平台 / 会话标题、提示不重复、群规共存、**模板渲染失败时退回旧行为不抛错**），2.29.6 / 3.4.2 均通过。
- 版本 1.11.6 → 1.11.7

### v1.11.6

- **通知注入改道**：合并通知（poke/at/keyword/reply/额外信号/休眠唤醒）不再拼进 `chat_env` 的 Jinja 模板源码，改为 `req.user_prompt.insert(0, Prompt(..., name="enhance_notice", render_template=False, persist=False))`，随最新用户消息送达；落点＝`<system_reminder>` 之后、用户正文之前。
- **为什么**：① `chat_env` 是 `render_template=True`，拼字符串等于把通知当模板源码——3.x 的 StrictUndefined 下，通知里出现 `{{ }}`/`{%`/`{#` 会直接抛错让整次请求失败（实测复现；2.x 用 str.format + try/except，只会去转义不会崩）；② `dynamic_prompt_position=system` 时改 `chat_env` 就是改系统提示词，改到哪断到哪；③ 不再依赖第三方插件对 `chat_env` 的处理顺序（例如媒体提示是否已把它扁平化）。
- **不变**：通知文案、触发阈值、合并、`persist=False` 不落库，全部保持原样（短窗口 publish 兜底已移除）；实测 10 个核心（2.29.6 / 2.34.8 / 3.0.0 / 3.0.1 / 3.1.2 / 3.2.0 / 3.3.0 / 3.4.0 / 3.4.1 / 3.4.2）装配后 system 提示词逐字节不变。
- **新增**：`tests/test_notice_injection_contract.py`（10 项契约断言：Prompt 签名、通知进入最后一条 user 消息、system 不变、不落库、含 `{{ }}` 不抛错），无核心路径时自动 SKIP；宿主新增 `@on.llm_request(priority=-90)` 低位复核，防 KSM/CC 重建 `user_prompt` 后通知丢失。
- 版本 1.11.5 → 1.11.6

### v1.11.5

- **SnowLuma 嵌套卡片兜底**：XML/lightApp 卡片同时尝试 `m_resid`、`m_fileName`、`meta.detail.resid`；兼容 `&quot;`/JSON 转义；`get_forward_msg` 失败时按 `id`/`res_id` 参数回退，仍失败再用父消息 `get_msg` 找 forward 段。普通 XML/JSON 卡片仍原样保留，不误伤。
- **回归**：新增 SnowLuma XML `m_resid` 失败回退 `m_fileName`、LightApp JSON `meta.detail.resid` 两个用例；S/Z 全量套件通过；真实 KiraAI 3.3/3.4 加载 10/10。
- 版本 1.11.4 → 1.11.5

### v1.11.4

- **深层合并转发补全（KiraAI 3.3.0 / 3.4.0 通用）**：现场日志 `read_forward(depth=2)` 返回「还可下钻0层」且嵌套内容消失。根因不在 3.3/3.4 的插件接口，而在框架 QQ 适配器：嵌套 `forward` 段用「内层消息的 message_id」再调 `get_forward_msg`（协议端要求记录 resId，NapCat 明确报「内层消息无法获取」），且完全不看 `forward.data.content` 与 NapCat 的 `{type:"node", data:{...}}` 包裹。1.11.0 起改为「保留原树 + read_forward 下钻」后，框架没建出的嵌套层就不会再被 `_flatten_forwards` 拍平，于是表现为升级后丢嵌套。
- **修法（不修改框架）**：新增 `forward_raw.py`，按协议端原始报文补全插件自己的轻量树。支持 `data.content` 内联节点、`data.id`/`res_id`/`forward_id`、NapCat node 包裹、node 段嵌套、`xml viewMultiMsg` 卡片（`m_resid`/`m_fileName`）；原框架解析结果、媒体 ID、首轮预览全部保留，只补缺失层。
- **安全边界**：单棵树总预算 12s、单次请求 8s、最多 32 次拉取、2000 个节点、深度上限 64；循环引用/超深/拉取失败只返回明确占位，不阻塞消息链路。补全失败保留原树，60 秒后可重试；媒体仍按需 `read_media`，不改变 prompt/工具 schema/缓存前缀。
- **NapCat 兜底**：框架整体丢弃顶层 forward（node 包裹导致 `TypeError`）时，插件会补一条 `[Forward #…｜可用 read_forward(…) 查看]` 预览并生成可读取记录，不再整段消失。
- **完整拉黑（all）独立配置 + 热更新**：`<ignore>all` / `manage_ignore(block_type=all)` 的默认时长、是否允许 bot 自设、最大时长改由独立 `section_ignore` 控制，不再回落到戳一戳配置；`HarassDetector.reload()` + 消息入口/标签/工具调用前读取当前插件配置，WebUI 改完无需重启，已有计数与屏蔽状态保留。
- **按需媒体设置联动修复**：语音按需工具开启时，`voice_recognition_only_on_mention` / `voice_private_need_mention` 跳过的普通语音保留 Record 供 `read_media`；但 `voice_max_duration` 超限的长语音**始终占位 `[长语音 X秒]`**，不自动/按需 STT、不提供 read_media，后台落盘成功时占位附带 `file_path`。native 模式补上 `image_recognition_probability`，超限图片在图片工具开启时保留元素而不是直接换成占位；工具关闭时维持原占位行为。
- **回归**：新增 `tests/test_forward_raw.py`（33 项断言：内联 content、id 嵌套、部分解析续钻、LLOneBot content、NapCat 包裹、顶层 XML 卡片、SnowLuma XML/JSON 卡片回退、node 层、循环、深度、失败保留、嵌套媒体、重启恢复、XML 卡片、引用补全）；`test_media_access` 等全量套件通过；真实 KiraAI 3.3.0 / 3.4.0 加载 10/10，真实适配器端到端 SnowLuma/NapCat/LLOneBot 三种形态均可读到嵌套正文。 新增 `tests/test_ignore_all_config.py`（6 项：all 独立默认/钳制/热更新/单项隔离）；`test_media_tool_pipeline` 增加按需语音/超长语音/native 仅唤醒/概率/超限、长语音占位/路径/不可读共 16 项。
- 版本 1.11.3 → 1.11.4

### v1.11.3

- **3.3.0 群昵称对齐**：JEV 决策上下文（本批消息 / 缓冲回落 / 消息档案）不再只写一个昵称，改为与官方群消息一致的身份字段 `user_nickname: N, group_nickname: C`；群名片与昵称相同时自动去重，私聊不输出群名片。
- **边界**：消息档案表（`message_history`）没有群名片列，档案路径只能给 `user_nickname`，其余路径正常；不修改任何 system prompt 或工具 schema，主对话的缓存前缀保持不变。名字会压单行，含 `[` / `]` 时方括号与 `|` 转全角，防止伪造 state 行。
- **回归**：`test_jev_decisions` 增加名片 / 同名 / 私聊 / 无名片 / 换行注入五种断言；真实框架 3.3.0 加载 10/10。
- 版本 1.11.2 → 1.11.3

### v1.11.2

- **戳一戳归属修正（bot 自己的戳不再算用户互动）**：SnowLuma 私聊 poke notice 的 `user_id` 是**会话对端**（不是发起者），真正发起者在 `sender_id`（NapCat/LLOneBot 私聊与群聊仍是 `user_id`）。旧逻辑把所有 poke 当"真实用户互动"，且发起者取 `message.sender.user_id` ⇒ **bot 主动戳人会被记成"该用户戳了一下"**：存在感 +1、骚扰 poke 计数 +1，攒够阈值还会误发"少戳点"提醒。
- **修法**：新增 `_poke_actor()` 统一解析发起者（非群聊优先 `sender_id`）；发起者 == `self_id` 时整条按系统事件跳过（不记存在感、不参与骚扰/额外信号统计）；`_sender_id()` 对 poke 也返回真实发起者。用户戳 bot / 用户戳用户 / 禁言等 notice / 普通消息行为**完全不变**。
- **回归**：新增 `tests/test_poke_actor.py`（12 项，SnowLuma·NapCat·群聊三种字段形态 + 非 poke notice + 普通消息），并加入 `tests/run_tests.py` 套件；真实框架加载 10/10 通过。
- 版本 1.11.1 → 1.11.2

### v1.11.1

- **媒体 ID 缩短并消除前缀歧义**：新媒体/Forward 默认使用类型前缀 + 8 位 hex；完整哈希与身份索引持久化，前 8 位碰撞时逐两位扩展，绝不覆盖已有条目。旧 12 位 ID 继续可读，重启和重复投递后扩展 ID 不漂移。工具说明要求逐字复制 `#` 后的完整 ID，避免把开头的 `id` 误当标签删除。
- **错误分类与自纠**：`invalid_id`、`not_found`、`source_unavailable`、`batch_limit`、`invalid_cursor` 等状态明确分离，不再把一切查不到都报成“媒体过期”。格式错误和未知 ID 可附当前批次最多 8 个合法候选，仅供模型核对，不自动选择或读取。
- **会话与批量安全**：媒体和 Forward 强制校验会话归属，跨会话统一 `not_found`；媒体去重后每次最多 16 个、Forward 最多 8 个，超限在执行识别前整体拒绝。非法 cursor 不再静默回到第一页。
- **重启恢复修正**：顶层已知路径也写入目录；新增独立 `history_occurrence`，修复 Forward 后顶层媒体的历史序号错位；嵌套 URL/base64/data_url/path 均可真实写入内容哈希缓存。轻量 Forward 树先落盘，再异步补媒体路径。临时目录已有字节仅本地复制到稳定内容缓存，纯按需不触发额外网络下载；目录回写任务去重。
- **生命周期治理**：运行时媒体/Forward 热条目有界，消息改弱引用并校验对象身份，避免 Python `id(message)` 复用串入旧索引；轻量目录按每会话 2048、全局 16384 条及核心历史年龄清理，并使用原子快照与目录 mtime 做启动增量校验，近期与并发读取条目受保护。删除会话只清理其目录，不直接删除可能被其他会话共享的媒体字节；shutdown 最多等待 3 秒完成目录落盘。
- **兼容与缓存**：不改变原生 `media_refs`、预取/自动呈现、并行读取和 `file_path` 语义；不向 system prompt 动态注入 ID，工具 schema 保持稳定。新增截图精确回归、强制碰撞、跨会话、真实三类型恢复、LRU/会话删除/关闭等 43 项专项测试。
- 版本 1.11.0 → 1.11.1

### v1.11.0

- **动态消息合并默认开启**：以 WebUI `max_message_interval`（或插件自定义值）为基准，学习近期同发送者消息间隔；响应优先/均衡/合并优先分别使用 P60/P75/P90。常规目标逐批平滑，上一批 timeout 后同用户迅速补充会触发有过期时间的 near-miss 补偿。
- **默认不越过用户基准**：窗口上限自动为基准 3 倍、单批最长等待自动为基准 4 倍，均可手动覆盖；“允许低于基准值”默认关，开启后可用最低动态窗口（默认基准 50%）限制下调范围。样本、状态均有界，无模型调用、无 I/O、无轮询。
- **统一合并计时**：主 buffer、NoticeMerger 和 QueueMerge 的 `max_merge_seconds=0` 自动档跟随当前窗口；持续/状态有效期、发送节流及卡死兜底不跟随。动态队列到点只标记 merge-ready，不打断仍在运行的批次。
- **两项记忆参数开放**：学习样本半衰期和 near-miss 补偿有效期均为 480 秒，可在基础设置调整；有效期设 0 可单独关闭补偿，样本权重和临时修正不会永久主导当前窗口。
- **配置热更新**：`-1` 自动基准、fixed 0 模式、通知合并及 `max_buffer_messages` 均按需读取当前 WebUI 值；主 buffer 和 QueueMerge 的两个 `-1` 自动条数上限同步更新。调小条数不会裁剪已有消息；在飞计时调大可在原截止点继续等待，调小在下一条消息立即重算（无核心 configChanged 时最迟旧截止点）。
- **缓存与兼容**：不修改 Prompt、消息顺序、模型组或媒体管线；同一输入批次的请求内容保持不变。保留纯前文保险丝、条数满即推和 QueueMerge 既有语义。
- **媒体按需读取**：可选图片/表情与语音工具化；统一 `read_media` 批量接续缓存、预取和当前/历史媒体。VLM 返回真实描述，native 返回 media_refs 真图。私聊/群聊独立自动呈现开关，默认每类 1 个；图片与语音分别计数，@/引用/关键词唤醒直接呈现。
- **Forward 分层读取**：默认开启并保留原树，首轮逐节点显示发送者和 Image/Sticker/Record/Forward 占位；`read_forward` 支持逐层、默认最多4层（可调至64）、depth=-1 整子树和 cursor 分页。目录持久化但不重复保存媒体字节。
- **read_file 正常化**：删除 known-media 空占位拦截与 `guard_read_file_wait`；缓存命中返回真实描述，未命中正常读取/识别。
- **批量并行与路径完整**：`read_forward` 支持多 ID 和记录内媒体并行，多记录独立 cursor；`media_tool_prefetch_enabled` 默认开，关闭后受控 VLM/STT 纯工具触发。占位、预览和工具结果继续携带可用 `file_path`。
- 版本 1.10.6 → 1.11.0

### v1.10.6

- **JEV 判定输入对齐 S 版**：删除 3.x「最近 20 条档案整体覆盖 state」，改为
  「本批判断对象 + 截至本批之前的有限上下文（`jev_context_messages`，默认 10 条，
  含 bot 自己的真实发言；不含本批/更新消息/notice/未送达/bot 回声）」；
- **aux LLM 判官修复**：`LLMResponse.status=error` 按失败处理；解析改为
  「最后一个 JSON 块 + 严格整行 reply/wait」；判定标准与 JEV 共用 `TRIGGER_CRITERIA`；
- **日志可读**：模型组/回退链/判定结果输出「模型名 (提供商名)」+ `via 模型@主机`，
  不再打印裸 uuid；
- **资源/竞态**：JEV 惰性 `httpx.AsyncClient` 在 terminate 关闭；`_jev_spawn`
  去重时关闭未 await 的协程；延迟判定在消息已被真唤醒 flush 走时放弃触发；
- **群聊提示词安全**：先渲染 `chat_env` 再按纯文本追加，避免用户文本 `{}` 被 Jinja
  解析，同时保留原块/顺序/缓存；
- **与 S 版互斥**：检测到 `sustained-chat` 已启用时，Z 版自动停用自己
  （S 为完整版，优先级更高），避免双重防抖/重复处理；
- 测试：新增上下文窗口/严格解析/httpx/aclose 等用例；全量回归通过。
- 版本 1.10.5 → 1.10.6

### v1.10.5

- **适配 KiraAI 3.1.1 新增的 TypeSafe 决策模型提供商**：框架把决策模型放在 provider 的
  `model_config.decision` 分组，而配置页一个模型字段只能绑定一个 `model_type`（框架限制）⇒
  新增独立的多选「JEV 决策模型组（TypeSafe · 3.1.1+）」，与原有「JEV 模型组（OpenAI 兼容）」
  按「llm 组 → 决策组」合并成同一条有序回退链。两组都留空 = 旧行为逐字节不变。
- **移除旧版手动 JEV 连接配置**：`jev_base_url` / `jev_api_key` / `jev_model_name` 不再出现在设置页；
  旧值一律**忽略**（启动日志会提示），请改用「提供商 + JEV 模型组」。
- **修复图片识别日志显示内部 uuid**：`[MediaRecognize:*] Describing image using …` 在 3.x 打印的是
  `model_id`（uuid），改为优先人类可读的 `model_name`；2.x 无 `model_name` 时回落 `model_id`，旧行为不变。
- 测试：新增决策模型组链路/空值等价/日志模型名用例；既有全套件全绿
- 版本 1.10.4 → 1.10.5

### v1.10.4

- **JEV 判定层对齐官方 jev 插件的优点（借鉴自 xxynet/kira-ai-plugin-jev，设计目的整体不变）**：
  - **人格注入判定**（新开关 `jev_persona_inject`，默认开）：每次判定把当前人格放进判定上下文；关闭=旧行为
  - **3.0 起会话窗口改读消息档案**（`ctx.message_history`），**范围与缓冲完全一致**（只判外来消息：
    bot 自己的发言与 notice 排除），窗口更深；读不到/2.x 回落缓冲渲染（旧行为），
    渲染直接复用 `_render_msgs_for_jev`（输出形态与缓冲逐字一致）
  - 判定指令末尾固定追加注入防护句（会话内容是不可信数据）
  - **httpx 原生异步投递**（零线程零堵塞；无 httpx 回退 urllib+线程池；实例级替换 `_post_sync` 的定制契约不变）
  - HTTP 失败日志带可操作提示（401/429/529…）
- 测试：新增 `tests/test_jev_ga_upgrade.py`（19 项）；既有全套件全绿
- 版本 1.10.3 → 1.10.4

### v1.10.3

  - 兼容 KiraAI 3.0 GA 弃用面：`ctx.message_processor.flush_session_messages` → `ctx.flush_session_messages`（两代等价）；合并批次事件构造改双世代字段探测（3.0=supported_elements）。
  - 测试桩补齐 ctx 级委托；2.x/3.0 GA 全套件通过。

### v1.10.2

- **修复「禁言感知丢失」：被禁言 / 解除禁言通知被入口的「忽略机器人自己的消息」过滤器整条丢弃**（用户日志实证）。
  适配器构造 notice 事件时 `sender.user_id` 取的就是 notice 里的 `user_id`，而「bot 自己被禁言」
  这条通知（`group_ban`，`self_id == user_id`）的 `user_id` **正是 bot 自己** ⇒
  `message.self_id == sender.user_id` 成立 ⇒ 入口第一道过滤器 `event.discard()` 把它丢掉，
  QQ增强 注入的 `[System …禁言了你120秒]` 永远进不了 LLM。线上表现：bot 被禁言 120 秒后
  仍回答用户「我刚才一直正常说话，没收到任何 notification」。
- 修法（**最小改动，只加一个例外**）：`not getattr(event, "is_notice", False)` ——
  **notice 事件不参与「自己的消息」判定**。安全依据：
  ① notice 本就不进存在感/评分/骚扰统计（`chat_enhance._is_system_event()` 对 notice 直接 return），
  放行不会污染统计；② 无内容的通知仍由紧随其后的「空通知事件过滤」丢弃（该设计保持不变）；
  ③ bot 自己**发的**群消息（`is_notice=False`）照旧丢弃，对象区分不变。
- 新增套件 `tests/test_mute_notice_perception.py`（已登记进 `tests/run_tests.py`）：
  真框架 + 真加载器 + 真插件代码，2.x 与 3.0-rc.2 双世代各 11 项断言 ——
  修复前，被禁言 / 解除禁言通知的策略是 `discard`（复现线上）；修复后落点为 `buffer`
  （进会话缓冲 ⇒ LLM 下一批就能看到）；自己消息回声 / 空通知 / 普通用户消息三项行为不变。
- 版本 v1.10.1 → v1.10.2

### v1.10.1

- **修复线上报错：`logger.DEBUG` 不存在 ⇒ `on_im_message` 整条中断**（KiraAI v2.16.1 实测）：
  `chat_enhance.py` 里 `if _delta and logger.DEBUG:` —— `DEBUG` 是标准库 **`logging` 模块**上的常量，
  **logger 实例没有**这个属性 ⇒ `AttributeError`。异常从 `on_im_message` 冒出去 ⇒
  该函数**从这一行整条中断**：它后面的**骚扰检测 / 休眠判定全被跳过**（用户侧静默失效，
  只在日志里留一条 ERROR）。触发条件：用户消息命中**加分词/减分词**（`_delta != 0`）——
  只要配了关键词就会反复出现。
- 改为 `_debug_enabled(logger)`：标准库语义 `isEnabledFor(logging.DEBUG)`；
  这个 logger 没有该 API、或调用抛错 ⇒ **保守返回 False**（判错的最坏后果只是少打一行
  debug 明细，**绝不影响功能**）。
- 新增套件 `tests/test_logger_level_guard.py`（已登记进 `tests/run_tests.py`）：
  AST 静态扫描、`_debug_enabled` 的四种边界、以及**真 `on_im_message` 端到端**；
  反向验证：跑在修前代码上会复现线上报错（`\'_Logger\' object has no attribute \'DEBUG\'`）。
- 版本 v1.10.0 → v1.10.1

### v1.10.0

- **修复「评分降级整链丢弃」（潜伏崩溃）**：评分不足降级提及消息时对两代框架的
  只读 property `event.is_mentioned` 赋值必抛 AttributeError → 整条消息被静默丢弃
  （该分支此前从未真正生效）。改写 `event.message.is_mentioned` 后修复。
- **存在感统计修正**：静默轮（bot 只输出空 msg）不再计"bot 发言"、不推进休眠维持期
  （引入 `visible_output/is_silent_output`，与 sustained-chat 同口径）；修复
  `on_message_sent` 双计存在感发言（按轮 + 按条重复计数，导致占比虚高、节流偏严）。
- **新增 JEV 触发决策（可选，默认关 = 旧行为）**：主动概率触发的 confirm（复核否决）/
  boost（补触发）/confirm_boost；评分互洽（否决回补 boost 清分）；弃权/失败/熔断一律
  回退机械逻辑；全部后台执行零阻塞消息管线；模型走 webui 提供商下拉多选（有序回退链）
  + 手动兜底；`aux_llm` 后端可用 webui 已注册小模型当判官（hint 明示延迟/成本更高）。
- **VLM 守卫修复**（media_recognize，与 sustained-chat 逐字节一致）：`desc_img` 接管
  完全绕行表情包库文件（`data/sticker/`）——此前内置「默认表情包」插件入库描述会被
  聊天口径拦截（缓存错配 / 空串永久写入 / 超时缩水）；聊天时媒体识别守卫语义零变化。
  包装清单补齐 3.0 渲染模块（`core.workflow.src.im.message_formatter`）。
- **3.0 rc1 兼容**：`get_effective_capabilities` 异步化 ⇒ 同步读点探测协程即关、
  切缓存通道（每条消息的守卫钩子异步预热，30s TTL；旧世代定型后零成本短路）。
  全部按特征识别实现，无版本号判定，未来 3.x 形态变化自动适配。

### v1.9.0

- **修复「引用 bot 图片 → 回复卡住、要等下一批一起触发」（根因级，与 sustained-chat v2.6.0 同源同修）**
  - **现象**（用户日志）：用户引用回复 bot 自己发的图片后 bot 长时间不回，该消息
    被压到下一次 @ 才连同后续消息一起进 LLM（实测压了 5 分 16 秒）。
  - **根因**：框架要等**全部 ON_IM_MESSAGE 钩子跑完**才把消息真正放进会话缓冲
    （`core/message_manager.py`），而旧版在 `handle_msg`（钩子链中途）就确立批次并
    启动顺延；stage1 对**引用图**（URL 型）的预处理（下载×2+DB）一旦慢于顺延窗口，
    顺延到点时缓冲还是空的 → 批次被误判为「已被外部消费」清掉 → 唤醒消息沦为
    孤儿前文，永远没人 flush。
  - **修法（Fix 1）**：批次确立与顺延启动/重置统一移到 `@on.message_buffered`
    （框架 buffer.add 后立即派发）——以「消息真正进缓冲」为唯一武装点，竞态根除。
  - **修法（Fix 2/3）**：stage1 重活（下载/落盘/md5/缓存查询）**全部移出钩子链**，
    改为后台登记任务（stage2/stage3/预取开跑前等它收尾）；URL 型媒体全程只下载一次
    （先落盘再从字节算 md5）。ON_IM_MESSAGE 对任何媒体消息不再产生网络/DB/磁盘等待。
- **规范对齐**：schema 已废弃的 `type:"enum"`（5 处）全部改为 `string`+`options`
  （配置值不受影响）。注：QueueMerge 的 ON_FINAL_RESULT 兜底推送在 KiraAI **v2.34.4+**
  才真正触发，旧版本自动退回 stall 超时兜底（功能可用、延迟略高），core_version 维持
  `>=2.29.6` 不变。

### v1.8.12

- **guard 已知媒体收口（read_file 双重付费堵漏）**
  - **现象**（用户日志）：LLM 循占位文本里的 file_path 用 read_file 补读图片 → 框架
    `_describe_image_file` 直接调 desc_img（不看 caption），旧 guard 在插件索引未命中时
    放行原函数 → **框架 VLM 付费识别一次、插件 stage3 又识别一次**（日志里
    `[llm] Describing image using …` 与 `[MediaRecognize:stage3]` 同时出现）。
  - **修复**：插件管线见过的媒体指纹全部登记在案（`_known_md5` cap 4096 /
    `_known_phash` cap 2048，有界 FIFO）——stage1 预填充/语音替换、到达即落盘
    （顺手 dHash）、识别成功后四处登记。guard 拦截 read_file 对**已知媒体**的补读：
    该媒体正在识别时最多短等 `guard_read_file_wait`（默认 8s，0=不等）拿真描述返回，
    等不到返回空占位（识别由插件流水线负责）——**绝不再触发第二次付费 VLM**。
  - **刻意不拦截**：用户配置「不识别」的媒体（_media_skip 分支不登记，保持省 VLM
    意图，read_file 放行原函数）；从未见过的工作区文件照常放行——**read_file 对任意
    文件的可用性不变**。
- **预取占槽饥饿修复**
  - **现象**（用户日志）：60s 超时的在途项长时间占满预取信号量（vlm_prefetch_max_parallel=4），
    新预取「预取启动」到「Describing」排队 69s+ 才开始识别。
  - **修复**：预取独立超时 `vlm_prefetch_timeout`（默认 30s，clamp 到 [5s, media_timeout]，
    新增配置项）——预取是锦上添花的后台优化，给它更短的预算；stage2/stage3 关键路径
    仍吃完整 media_timeout。在途预取任务上限 `vlm_prefetch_max_queue`（默认 16，新增
    配置项）——超限跳过新预取且**不置 _done**，媒体仍由 stage2 正常接力识别，不漏图。
- **回归测试** `tests/test_guard_known_media.py`（T1~T6，与 s 版同源）：已知 md5/phash
  拦截且原函数零调用、未知图片放行、在途短等拿真描述、队列上限跳过不置 _done、
  预取独立超时实际生效。
- 版本 v1.8.11 → v1.8.12（与 s 版 v2.5.21 同步；`media_recognize.py` 两版逐字节一致）

### v1.8.11

- **VLM 泄露收口（多层堵漏）**
  - **PIR/native guard 竞态占位**：官方 VLM 保护网（`guard_captions`）即使检测到 PIR 接管 /
    原生多模态直传，也照占 `caption=""` 再返回 —— PIR「已加载但 handler 未摘除」的竞态窗口里
    若放行留 `None`，框架渲染就会付费识图；`_pir_active()` 同步化（纯内存查注册表），消除旧版
    异步判定的误判窗口。
  - **缓存 last_seen upsert 修复**：`_cache_set` 改为先 `update_image_desc_cache(md5, description=…,
    last_seen=now)`、未命中/失败才 `add` —— 旧实现固定 `add(last_seen=0)`：① `last_seen=0` 次日必被
    框架清理规则删掉；② 主键冲突静默失败，同图重复写永远写不进。
  - **占位污染免疫**：`_PLACEHOLDER_DESCS` 统一收口 "(未识别)/（已过期）/（识别超时）/（下载失败）"，
    `_is_valid_desc` 拒绝进持久缓存，`_cache_get` 读取侧再过滤一遍（框架渲染失败分支写进库的
    占位一律视为未命中）。
  - **框架 desc_img 安全接管**：initialize 时对 `core.message_manager` /
    `core.plugin.builtin_plugins.agent.main` / `core.utils.common_utils` 三处 `desc_img` 引用做
    **幂等包装** —— 先查插件 md5/dHash 描述索引（命中零 VLM），未命中调原函数并套
    `wait_for(media_timeout)`，异常/超时按原契约返回 `""`；terminate 时还原。**纯插件侧改动，
    无需升级框架；包装是幂等的，插件卸载即还原，不改变 read_file 语义。**
- **图片过期免疫**
  - **到达即落盘**：url 型图片/语音在 stage1 即持久化到插件自有目录 `data/plugins_media_cache/`
    并设置本地路径（不改 `file`/`file_type`，native 模式与框架渲染完全不受影响）——URL 过期后
    识别/渲染/read_file 全链仍可用；自有目录不受框架 temp_monitor 60s 保护期误删影响。
  - **URL 失效重取**：下载失败时凭 stage1 登记的 message_id 经适配器 `get_msg` 重取新 URL
    （napcat 会刷新 rkey）重试一次，能力不存在时静默跳过。
- **超时分拆与失败分类**：URL 下载吃独立的 `download_timeout`（默认 15s，新增配置项），
  不再吃光整个 `media_timeout`；VLM 推理仍由外层 `wait_for(media_timeout)` 兜底。
  失败分类返回 "（下载失败）/（识别超时）" 占位，日志来源统一 `[MediaRecognize:prefetch|stage2|stage3]`
  前缀，下载慢与识别慢在日志里可区分。
- **预取并发隔离**：预取走独立信号量 `vlm_prefetch_max_parallel`（默认 4，新增配置项），
  不再占用 stage2/stage3 关键路径的会话级/全局级信号量（防预取风暴挤占兜底识别）。
- **媒体缓存治理**：`media_cache_enabled`（默认开）/ `media_cache_ttl_hours`（默认 24h）/
  `media_cache_max_mb`（默认 512MB，LRU 淘汰最旧）三个新增配置项；后台清理任务懒启动、
  terminate 时取消；在飞/待识别条目引用的文件受保护不删（另有 10 分钟宽限期）。
- **系统/通知消息不计入存在感与骚扰检测**：`system_*` sender（主动回复/定时任务/系统消息）
  与无内容的通知事件不再压低存在感占比、不再误触骚扰通知、休眠期不再被其叫醒；
  poke 戳一戳除外（真实用户互动，骚扰检测需要）。
- **跨会话 ignore 竞态修复**：`<ignore>/<wake_extend>` tag 的会话上下文改为按 sid 精确匹配
  （`_ignore_ctx` dict + `_RESP_SID` contextvar 透传当前响应所属会话 + 60s 过期清理）——
  旧实现单一 `_last_ignore_sid` 标量，多会话并发回复时 A 会话的 `<ignore>` 可能错作用到 B
  （跨会话错拉黑）。
- **性能**：stage1 媒体预填充 gather 并行（原串行 await 下载+查库，k 张图推迟 flush k 倍）；
  stage3 抢救并行化；path 型 md5 / PIL 重编码 / 语音读盘等 IO/CPU 操作全部移出事件循环
  （`asyncio.to_thread`）。
- **队列清场**：in-flight 已被 stop 且无 pending 的悬挂会话由兜底节拍立即清理推送，
  不再白压会话状态多等一跳。
- 裸 `create_task` 全部挂 `_bg_tasks` 强引用（防 GC 提前回收导致预取/清理任务静默中断）。
- **回归测试** `tests/test_media_fixes.py`（19 断言，与 s 版同源）：T1 占位污染免疫、
  T2 缓存 upsert 带活 last_seen（先 update 后 add 调用序）、T3 PIR 竞态窗口 guard 仍占位
  `caption=""`。
- 版本 v1.8.10 → v1.8.11（与 s 版 v2.5.20 同步；`media_recognize.py` / `queue_merge.py` /
  `chat_enhance.py` 两版逐字节一致）

### v1.8.10

- **修复：预取作用域写宽 —— "没进批次"的围观图也被预取（白烧 VLM）**
  - **现象**（用户日志）：群里没人 @ 它的图片/表情，到达瞬间就 `预取启动 1 项` +
    `Describing image using …`；那段窗口 bot 一条都没回 —— 这些图**既没进批次、也不会被送进 LLM**，
    识别成本全白付。
  - **根因**：v1.8.4 起的调用点把"**已进缓冲**"当成了"**会被送进 LLM**"——对**前文阶段**
    （唤醒之前、只作上下文、窗口满会被弹掉）的消息也打了预取标记；该调用点此前被钩子顺序
    竞态打死（预取从未真正跑过），竞态修复后它"活"了 → 作用域问题第一次显形。
    （z 版默认"接收非唤醒消息"=关、且默认"仅唤醒识别"=开，所以**默认配置下不会遇到**；
    显式打开「接收非唤醒消息」+关闭「仅唤醒识别」的组合会命中，S 版默认配置则直接命中。）
  - **修复（两步）**：
    1. **收紧标记**：只有"确定会被送进 LLM"的消息才预取 —— 批次已开启（本条属本批）／唤醒消息／
       本条自己触发主动回复被 `flush()` 推出；**前文阶段不再预取**（真被带上时由 stage2 现场识别）。
    2. **起批预热**：唤醒**起批**那一刻，把缓冲里已有的「前文」交给预取 worker 一起识别 ——
       它们会随本批送进 LLM（唤醒后前文锁定、不再裁剪），而"起批 → 顺延到点"正是等待窗口
       → **既不浪费、也不丢"进批次即识别"的提速**。
  - **判定语义不变**：`_media_skip`（仅唤醒识别／概率未中／超上限）依旧不预取、不识别；
    结果池与在飞任务照旧去重（不会重复烧 VLM）；stage2/stage3 全不动。
  - **日志文案改准确**：`预取启动 N 项（sid，进批次即识别 / 起批预热前文，…）`。
  - **回归测试** `tests/test_prefetch_scope.py`（5 场景，与 s 版同源）：
    P1 前文图不预取（**在修复前的代码上 FAIL = 反向验证**）、P2 起批预热、P3 批次内非唤醒图仍预取、
    P4 主动命中补标记、P5 对照（仅唤醒识别语义不变）。
- 版本 v1.8.9 → v1.8.10（与 s 版 v2.5.19 同步；`media_recognize.py` 两版逐字节一致）

### v1.8.9

- **提速：去掉兜底节拍的固定 0.5s 等待（改为按截止点睡 + 事件唤醒）**
  - **背景**：QueueMerge 的兜底节拍原来是每 0.5s 盲目醒来做同一件事。它唯一"能被感知"的场景是：
    当前 in-flight 已被别的插件 stop（停止词 / 交棒 / 批次阶段被掐停）后，新到的批次被拦进
    pending，却要等下一拍（≤0.5s）才被推送。（v2.5.16 的停轮检测、v2.5.18 新增的
    `ON_FINAL_RESULT` 兜底已覆盖多数此类情况，这里补的是最后一条边。）
  - **修复**：
    1. 拦截批次进 pending 时，若 in-flight **已被 stop** → **锁外立即走推送决策**
       （0 延迟，实测 <5ms；真正的校验仍在 `_push_pending` 锁内，不会误推）；
    2. `_tick_loop` 不再固定 `sleep(0.5)`：改为 `wait_for(唤醒事件, timeout=_next_watch_delay())` ——
       空闲懒睡 5s；in-flight 已停时 0.05s 复查；其余贴「卡死兜底剩余 / 攒批窗口剩余」的较小值；
       拦截时 `_ensure_task_locked()` 会 set 唤醒事件 → 立刻重算，不会因此晚处理。
       `_tick` 的判断逻辑**一字未动**（只改"什么时候醒来"）。
  - **安全性**：正常收尾路径（step_result / final_result 推送）行为不变；空闲时只是把
    "每 0.5s 一次空转"换成"最多 5s 一次空转"。
  - **回归测试** `tests/test_queue_timing.py`（5 场景）：Q1 立即推送（旧代码上失败=反向验证）、
    Q2 正常轮仍等收尾、Q3 节拍按截止点计算、Q4 有 pending 立即唤醒、Q5 收尾推送不变。
- **修复「真·媒体预处理（预取）」实际未生效 —— 识别一直要等批次被推送**（用户反馈："批次内收到图没有秒启动识别，而是在等开始推批次"）
  - **根因（钩子顺序竞态）**：预取在 `handle_msg`（**先注册**的 im_message 钩子）里 `schedule_prefetch()`，而 `_pir_media` 要等 stage1 `on_media_rec_im`（**后注册**）跑完才写入 —— `create_task` 的预取 worker 会在 stage1 的第一次真正 await（`_cache_get` → 数据库查询；URL 图还要下载）时抢跑，读到**空媒体表**后 `return`（一次性任务，不重试）→ 预取形同虚设，识别只能等批次被推送时的 stage2。被其它插件拦截、stage2 根本不跑的批次（如"随时插话"Midflight 的流入），新图甚至会**永远停在空占位**（只有缓存命中救得回来）。
  - **修复**：`handle_msg` 里只打 `_batch_entered` 标记（消息确定进批次），真正的调度挪到 **stage1 末尾**（媒体登记进 `_pir_media` 之后）。**判定完全不变**：仍只预取 stage1 认定为"待识别"的媒体（`_media_skip` = 仅唤醒识别/概率未中/超限 一律不预取），缓存命中依旧零 VLM——按用户确认，**只改启动时机，不改识别判定**。
  - **效果**：消息一进批次（顺延/防抖窗口、队列排队窗口、上一轮还在跑的空窗）就开始识别，放行时 stage2 直接命中结果池；被拦截流入的消息也能带上描述而不是空占位。
  - **新增 `[MediaRecognize] 预取启动 N 项` 日志**：线上可直接确认"进批次即识别"生效。
  - **回归测试** `tests/test_prefetch_timing.py`（7 场景，含"旧顺序 0 次 VLM"的反向验证）。**在 v1.8.8 上 A/E 失败**（预取 0 次 VLM），本版全过。
- **修复「子代理（SubAgent）跑任务时主聊天的统计被带偏」**：子代理插件用**携带真实会话 sid 的桩事件**派发 `ON_LLM_RESPONSE`（为了让 file 插件等按会话作用域的管控对子代理与主 AI 一致），本插件会把它当成主 bot 的最终回复——**存在感时间线 +1、扣分**。
  - **修复**：`ON_LLM_REQUEST` 登记"框架真实批次"（这个钩子只有框架自己会派发，任何自造桩事件都不会经过），`on_llm_response_enhance` 只处理登记过的事件；若桩事件带显式标记（`extra["_subagent_stub"]` / `is_subagent_stub`，子代理插件 v1.1.3 起提供）也直接跳过。真实批次 100% 经过 `ON_LLM_REQUEST` ⇒ **主流程零影响**（判定异常时按"真实批次"放行，宁可照旧工作也不误伤）。
  - **回归测试** `tests/test_foreign_event.py`（G1-G3）：**在 v1.8.8 上 G1/G3 失败**（存在感被污染），本版通过。
- **接入框架 v2.34.4 的 `ON_FINAL_RESULT` 兜底**（KiraAI #308，该钩子此前只定义、从未派发）：QueueMerge 的最后一步发送若在 `AFTER_XML_PARSE` 阶段被 stop，`send_llm_text` 提前 return ⇒ **`ON_STEP_RESULT` 不会派发** ⇒ pending 只能干等 stall（默认约 180s）。现在该钩子一到就补一次推送决策（幂等：in-flight 不匹配 / 无 pending 时无副作用）。`tests/test_foreign_event.py` G4/G5 覆盖。
- 版本 v1.8.8 → v1.8.9（与 s 版 v2.5.18 同步；`queue_merge.py` / `media_recognize.py` 两版逐字节一致）

### v1.8.8
- **紧急修复：官方 VLM 保护网实际未生效（`guard_captions` 漏 `await`）**
  - **问题**：v1.8.7 新增的保护网钩子 `guard_official_vlm` 调用 `guard_captions()` 时**漏了 `await`**——`guard_captions` 是协程，不同步 `await` 就**一行都不会执行**。运行时只留下一条 `RuntimeWarning: coroutine 'ParallelMediaRecognizer.guard_captions' was never awaited`（不抛异常），表现为：**保护网完全失效，官方付费识图照旧发生**
  - **修复**：补上 `await`
  - **为什么 v1.8.7 的测试没发现**：原测试**直接 `await p.guard_captions(...)`**，绕过了真正出问题的钩子 `guard_official_vlm`。本次新增 `tests/test_guard_await.py`：**通过真实钩子**调用并断言占位生效、无 `never awaited` 警告；并用 AST 静态扫描兜住任何"async 方法当同步调用"的写法
  - 附带逐行核对了 Z 版全部同名方法调用点，确认**仅此一处**漏 `await`
- 版本 v1.8.7 → v1.8.8

### v1.8.7
- **新增「官方 VLM 保护网」**（`guard_framework_vlm`，默认开）：框架自己那条付费识图链路被彻底堵住
  - **问题**：官方 VLM 全项目只有一个触发条件 —— `ele.caption is None`，而它的**渲染发生在所有批次钩子之前**（`message_manager.handle_im_batch_message` 先渲染批次、后派发 `ON_IM_BATCH_MESSAGE`）。也就是说 QueueMerge 的拦截、Midflight 的拦截、本模块 stage2/stage3 的抢救**全都发生在"钱已经花掉"之后**。只要有一条消息的图片没被预置 caption（第三方插件抢先 `stop()`、钩子顺序异常、stage1 异常……），官方就会付费识图，**事后无法挽回**（日志表现为突然冒出 `[llm] Describing image using …`）
  - **修复**：新增最早执行的钩子（`on.im_message` **SYS_HIGH**，早于所有 HIGH 钩子）`guard_captions()` —— 只做一件事：把链上 `caption is None` 的图片/表情**占成空串**（官方空占位 `[Image ]` / `[Sticker ]`）
  - **只占位，不做别的**：不暂存 `_pir_media`、不预取、不发起任何识别、不改任何消息策略（不 buffer/discard/stop）、不删不换元素；识别仍由 `handle_msg` + stage1 在 HIGH 按「仅唤醒识别/概率/超限」决定，**省 VLM 语义完全不变**；只在 caption **是 None** 时写 `""`，**绝不覆盖已有描述**；PIR 接管图片 / 原生多模态模式下一律不碰（与 stage1 跳过条件一致）；「启用并行媒体识别」关闭时不生效（那种配置下本来就该由框架识图）
  - **兼容性**：框架里 `caption is None` 只用在官方识图那一个判断上；本插件全程用 `(caption or "")`，**空串与 None 完全等价** ⇒ 自己的行为零变化。唯一影响：依赖「`caption is None` = 框架还没识图」这一信号的第三方插件，会看到该字段被提前占位（关掉本开关即可恢复原状）
- **修复「bot 自己发的图/表情被当成识别对象」**：框架的钩子循环**只在 `stop()` 时中断，`discard()` 不中断**（`core/message_manager.py`），所以宿主按"机器人自身消息"`discard()` 之后，stage1 **照样会执行**——把 bot 自己那条消息里的图片/表情设成待识别并登记进本回合暂存索引。而 stage3 判断"这条媒体在不在请求里"用的是**文本锚点**，官方空占位的锚点是**通配**的（`Sticker` 是 `[Sticker ]`，无路径无 id；`Image` 落盘失败是 `[Image ]`）⇒ 只要请求里存在任意一个未识别表情包的空占位，暂存索引里**所有** caption 为空的表情包都会被命中，**包括 bot 自己那张**：白跑一次 VLM，还会把它的描述与 `file_path` 填进**用户那张**的空占位（张冠李戴）
  - **修复**：stage3 抢救新增**准入条件** `_batch_media_ids(event)` —— 只有**元素确实出现在本批次消息链里**（键与 stage1 同源，取 `elem._pir_short_id`）的媒体才允许被抢救；通配文本锚点不再能单独作为"这条在请求里"的证据
- 版本 v1.8.6 → v1.8.7

### v1.8.6
- **修复「第三方插件重建的媒体副本」触发官方 VLM（付费）**：会话合并 / 上下文压缩类插件在 `on_llm_request` 用历史重建请求时，会把被回复消息的媒体**重新下载成另一个临时文件**（`download_10.jpg` → `download_11.jpg`）——此刻链上已无对应元素，空占位只以**文本**形式嵌在 `Reply.content` 里，元素级兜底拿不到元素 → 框架 `if ele.caption is None` 成立 → 官方 VLM 付费调用
- **修复**：新增**文本级兜底** `_fill_empty_official_by_path()`（置于 `if not need: return` 之前）——按空占位里的 `file_path` 取**文件内容 md5** 查描述缓存（与框架 `hash_image()` 的 path 分支同口径），命中**就地替换**文本；md5 不同（重压缩 / 改尺寸）用 **dHash 感知哈希（汉明距离 ≤2）** 兜底；**只做缓存命中补齐、不发起任何新识别**（拿不到元素就拿不到"跳过标记"）
- **效果**：同图换文件名 / 重压缩副本 / 嵌在回复 `content` 内三种形态全部补齐，**0 次新增 VLM**
- 版本 v1.8.5 → v1.8.6

### v1.8.5
- **关键修复**：媒体识别回填被后续插件覆盖
- **根因**：本插件的媒体兜底（stage3）注册在 `Priority.HIGH`（最先执行），而 **KSM 会话合并(-50)** / **CC 上下文压缩(-51)** 等插件会在 `on_llm_request` 里**重建 `req.messages`** —— 我们在它们之前回填，结果被整体覆盖，请求里仍是空占位 `[Image , file_path: p]` / `[Sticker ]`（表现为"看不见图"）。
- **修复**：媒体 stage3 优先级改为 **-60（最后一个执行）**，确保回填落在最终请求文本上；同时保留写回 `elem.caption`，任何后续重渲染也带着描述。
- 版本 v1.8.4 → v1.8.5

### v1.8.4
- **修复空占位「看不见图」+ 真·媒体预处理（预取）**
- **官方怎么做的**：框架 render 里 `if ele.caption is None: desc_img(...)` —— 只要媒体要渲染进 LLM 请求就识别（内置聊天插件从不碰 media）。「跳过识别」是本插件独有的省钱机制。
- **真·预处理（本次新增）**：消息**确定进入批次**（`event.buffer()`）时立刻在后台预取它的媒体 —— 而这段时间正是「上一个批次的 LLM 还在跑 / 本批次在队列里排队」的空窗。放行时 stage2 直接从结果池命中，**本批次关键路径零识别开销**（实测放行后 VLM=0）。被 `discard()` 的消息走不到 buffer ⇒ 不预取、不浪费。私聊同样生效。
  > ⚠ 更正（v1.8.9）：该调度点在 `handle_msg`（先注册的钩子）里，会被 stage1 的钩子顺序竞态打死（worker 抢跑时媒体表还是空的，读到空即退出且不重试）——**本条直到 v1.8.9 才真正生效**，详见 v1.8.9 更新日志。
- **尊重「仅唤醒识别」**：非唤醒消息的媒体（`_media_skip_reason=mention`）、概率未中、超出每消息上限的，**既不预取也不兜底**——空占位是这些开关的既定代价，不是 bug。
- **兜底只救「本该识别却没补上」的**：`on_llm_request` 时仍无描述、且**没有跳过标记**的媒体（stage2 没跑 / md5 键变化 / 批次被第三方插件截断）→ 现场补识别并回填 prompt 与 `caption`。
- **引用链**：唤醒消息里 `Reply.chain` 上的媒体按唤醒处理 → 会识别（「引用那条带图消息 + 叫我」能看图）。
- **顺带修复**：兜底把 `Sticker` 误判为音频走了 STT 分支（应与 stage2 的 `type in ("Image","Sticker")` 一致走 VLM）。
- **不需要任何新配置。**
- 版本 v1.8.3 → v1.8.4

### v1.8.3
- **追加修复（媒体空占位兜底 + 合并批次模型组）**
- **新增「官方空占位」兜底抢救**：此前只能在 LLM 请求前抢救 `[Image #id: ]` 形式的标识符，而图片/表情包实际渲染成官方空占位 `[Image , file_path: p]` / `[Sticker ]`——一旦 stage2 因异常或第三方插件（如批次级拦截插件）**stop 掉批次**而未回填，这类空占位会被原样送进 LLM（表现为"看不见图"），且**没有任何兜底**。现在 stage1 就把待识别索引登记到会话回合表，stage3 在 LLM 请求前反查「caption 仍为空」的媒体并现场补齐。
- **合并批次继承 `model_group`**：此前合并批次未继承原批次的自定义模型组，配置了会话级模型组的批次经队列合并后会**静默改用默认模型**。
- 版本 v1.8.2 → v1.8.3

### v1.8.2
- **新增「评分加减关键词」+ 自己消息过滤修正**
- **评分加减关键词**（存在感节流区新增 4 项配置）：自定义「加分关键词 / 减分关键词」，命中的用户消息直接给累计分加减分，从而影响评分补正的触发。**只统计用户消息，bot 自己的发言一律不计分。**
  - 词与分值都是**标签输入**（输入一个按回车 = 一个标签），按**标签顺序一一对应**：第 1 个分值对第 1 个关键词。
  - 配对规则：只填 1 个分值 → 所有词都用它；分值标签少于词数 → **最后一个分值沿用给后面的词**；多于词数 → **多余的忽略**；留空 → 默认 5。
  - 容错：分值标签里写成 `10,5`／`10 5`／`10、5` 会自动拆成两个分值，不必纠结写法。
  - 大小写不敏感子串匹配；同一个词在一条消息里出现多次**只计一次**；加分词与减分词可同时命中。群聊/私聊**共用同一份**配置。
- **修正机器人自己发言的过滤**：此前本插件**完全没有**该过滤，bot 自己的消息（适配器可能作为普通消息送达，如 NapCat 的 `reportSelfMessage`）会被当成用户消息——存在感占比、累计评分、额外信号、骚扰检测被自身发言污染，且与发送事件重复计数。现在**群聊/私聊一致丢弃**。bot 自身发言的正确统计口径是发送事件（`on.message_sent` 的 `bot_speech`），不受影响。
- 版本 v1.8.1 → v1.8.2

### v1.8.1
- **媒体识别修复（“VLM 跑了却看不见图”）**
- **修复识别结果被静默丢弃**（关键）：框架在批次处理时会先**压缩图片**（`compress_image_element` 置 `media.md5 = None`），渲染时又**重新 `hash_image()`**，导致元素 md5 与 stage1 记录的键不再一致。此前 stage2 从 `elem.md5` 反推查找键 → 查不到 → 识别结果被静默丢弃，LLM 只收到空的 `[Image , file_path: ...]`。现在 stage1 会把键钉在元素上（`_pir_short_id`），stage2 优先使用它；md5 / `noid_` 兜底保留兼容。
- **修复会话级能力判定分叉**：框架按「会话级生效能力」（`session_mgr.get_effective_capabilities`，会话覆盖优先于全局）解析 `image_recognition.mode` / `desc_prompt`，而此前本插件只读全局 `bot_config`。一旦某会话单独覆盖过配置就会出现：全局 native + 会话 vlm → 我们跳过、框架自己识图；全局 vlm + 会话 native → 我们照常识图而框架走原生直传、**本次 VLM 完全白跑**。现已严格对齐框架口径。
- **识图日志可观测**：VLM 调用此前完全静默，无法与框架自身的识图日志区分。现使用专用日志器 `MediaRecognize`（**紫色**，与框架 `llm` / 并行识图插件 `parallel_vlm` 同款配色），输出与官方同款文案 `Describing image using <model> (<provider>)`。
- 版本 v1.8.0 → v1.8.1

### v1.8.0
- **稳定性与接管完善**
- **自动接管默认聊天插件**：检测到框架内置 `default-chat` 已加载时自动停用，并**迁移其唤醒词**（仅迁移 `waking_words`；本插件已填写唤醒词则不迁移、不覆盖）。避免两者同时启用造成双重防抖/buffer（顺延延迟翻倍、批次计数错乱）。独立防骚扰插件（`anti-harass`）同样自动停用。
- **修复 VLM 泄露**（评分门控降级）：消息被评分门控判定为“不触发”而从唤醒降级为围观时，此前按唤醒口径保留的待识别图片会被继续送 VLM/STT——消息最终不进入 LLM，识别成本全部白付。现在降级时同步回补非唤醒口径的媒体标记，识别成本为 0。
- **通知合并任务自清理**：`_flush_later` 结束后主动释放自身引用，避免已完成 Task 对象按会话累积。
- 版本 v1.7.8 → v1.8.0

### v1.7.8
- **媒体管线重构（与 **Plus-One 复读插件**兼容 + 官方格式对齐）**
- **Image/Sticker 元素保留**：表情包可被 Plus-One 正确复读；图片元素保留则纯图片消息天然不参与复读。识别结果预置官方 `caption`，渲染官方 `[Image 描述, file_path: ...]` / `[Sticker 描述]`。
- **仅唤醒识别完整保留**：非唤醒媒体预置空 caption（官方空占位），零 VLM、LLM 知道有媒体。
- **自动互斥接管**（默认开）：自动关闭并行识图插件（PIR），识别完全由本插件接管；同样自动停用框架内置 `default-chat` 与独立 `anti-harass`（详见 v1.8.0 说明）。
- **原生多模态不截断**：数量限制在 native 模式自动跳过（全直传，框架压缩控 token）。
- **native 超限占位**：native 模式超限图片替换为 `[Image attached]` 占位拦直传（省 token，LLM 仍知道有图）；Sticker 永不占位（复读优先）。
- **唤醒消息图片上限**（`max_images_per_message_mentioned`，默认 0 = 不限制）：唤醒消息超限图片同样占位省 token。
- **native 仅唤醒识别生效**：仅唤醒开时非唤醒图片占位拦直传、唤醒图片保留直传（LLM 直接看图）。
- **native 表情包跟随仅唤醒**（`native_sticker_follow_mention`，默认开，受上级仅唤醒开关门控）：非唤醒表情包占位 `[Sticker attached]` 省 token；注意开启后 Plus-One 复读表情包会不正确（复读占位文本），酌情关闭以保复读。
- 版本 v1.7.7 → v1.7.8

### v1.7.7
- **-1 永久不再绕过钳制**：设置最大时长限制（max_duration/extra_max_duration>0）后，bot 输入 -1 按最大允许值执行（不再永久）；仅未启用上限时 -1 才真正永久；allow_bot_duration=False 时 -1 也强制默认时长。hint 已同步更新
- **白名单豁免**：`harass_whitelist_users` / `harass_whitelist_sessions` 中的用户/会话不受任何屏蔽影响（消息照常进入 LLM）——原先白名单仅挡检测不挡屏蔽
- **额外信号独立钳制配置**：user_msgs / bot_speech / session_msgs 不再兜落 poke 配置，新增 `extra_max_duration`（默认 300，0=不钳制）/ `extra_allow_bot_duration`（默认开）——bot 自设时长钳到上限，关闭则强制默认时长
- **通知动态教"允许最大值"**：额外信号通知里建议的 duration 动态取 `extra_max_duration`（未启钳制回落 `extra_default_duration`）；不再教 `-1`（永久仅在 hint 中说明，避免绕过钳制）
- **bot_speech 开关**：新增 `bot_speech_block_session`（默认开）——检测到 bot 发言过多时，通知教会话级拉黑标签 `<ignore>all|duration:N</ignore>`（输入 = 拉黑当前会话，所有消息停止进入 LLM，N 秒后自动恢复）；关闭则仅提醒（bot 自觉）
- **hint 补全**：`<ignore>` / `<poke_ignore>` 标签描述补"-1 表示永久"
- 版本 v1.7.6 → v1.7.7

### v1.7.6
- **过滤空通知事件（QQ 戳一戳别人等系统通知）**：框架把所有 notice（poke 别人/运气王/头衔/荣誉/进退群/管理员等）以"message_id=None、零内容"的消息事件广播给插件，此前会进入评分（+3）、前文缓冲、主动概率判定（刷"评分补正"日志）与顺延重置（刷"顺延开始"日志）
- 修复后：`is_notice` 且消息链完全为空 → 丢弃（群聊/私聊一致），不参与评分/前文/判定/顺延；有内容的全部保留（poke bot 的 `[Poke …]` 文本、`[System: …]` 系统提示、图片/语音/贴纸/文本消息）
- 兼容 qq-enhance（Priority.HIGH+1 先增强 bot 相关通知 → chain 非空 → 保留）；只依赖框架核心字段 `event.is_notice` + `message.chain`
- 版本 v1.7.2 → v1.7.6

### v1.7.2
- **消息缓冲模型重构（前文+批次）**：与原版语义对齐并修复丢消息——
  - `max_unmentioned_messages`：唤醒消息**之前**的非唤醒前文上限（超限弹最老前文，唤醒出现后前文锁定不裁剪）
  - `max_buffer_messages`：**从首个唤醒消息起**（含它）进入 buffer 的消息数，达到即满即推；批次内唤醒/普通消息一视同仁（不重置）
  - 推送内容 = 前文 + 批次全部；未满即推则顺延到点推送
- **修复配置迁移写回崩溃**：首次更新自动迁移时缺少 `import json`（NameError），且旧实现 `open("w")` 先截断再 dump 导致失败时配置文件被清空（下次启动报 Expecting value）——现改为先序列化再原子写回，失败也保证原配置文件完好
- **修复非唤醒消息裁剪丢失唤醒消息**：buffer 满（max_unmentioned_messages）时旧逻辑直接弹最老消息，会把唤醒消息一并弹掉（用户实测"导员1111"被丢弃）。现裁剪只弹非唤醒消息，唤醒消息永不被裁剪
- **顺延容量安全阀**：buffer 达到 max_buffer_messages 时立即 flush（框架 SessionBuffer 不自动 flush），避免顺延期间消息无限积压/被裁剪丢弃
- 版本 v1.7.1 → v1.7.2

### v1.7.1
- **修复非唤醒消息不重置顺延**：之前 merge_window_seconds 顺延只被唤醒消息重置，非唤醒消息（receive_unmentioned）到达后计时器不重置——导致顺延形同"首条唤醒消息后固定 N 秒"。现在非唤醒消息也会重置计时器，真正实现"最后一条消息到达后 N 秒无新消息才 flush"
- 版本 v1.7.0 → v1.7.1

### v1.7.0
- **配置分组升级**：配置项改为与 sustained-chat 一致的分组模式（section_basic / section_media / section_presence / section_dm_presence / section_poke / section_at / section_keyword / section_reply / section_dormant / section_harass_scope），WebUI 更清晰
- **首次更新自动迁移**：旧版扁平配置升级后自动迁移为分组结构（仅迁移一次，config_version 标记），老用户无需手动改配置
- **消息合并顺延默认启用**：`merge_window_seconds` 默认 -1（自动取 WebUI 设置值），新装/升级后立刻体现合并顺延特性
- **顺延调试日志**：`section_basic.debug_log_enabled`（默认关），开启后打印顺延开始/重置/结束日志
- **清理死代码**：`queue_merge.py` 中未使用的 `merge_window_seconds` 字段移除（积压队列合并仍由 `max_merge_seconds` 超时控制）
- 版本 v1.6.6 → v1.7.0

### v1.6.6
- **私聊独立存在感节流**：私聊有独立评分/k_prob 参数（窗口 10、占比 0.7、阈值 30、加分 2 扣分 3），默认开
- **评分补正细化**：`proactive_score_gate_deny/boost`（默认开）+ `mentioned_*`（群聊/私聊，默认关）
- **概率调节独立开关**：`proactive_k_prob_enabled`（默认开）
- 版本 v1.6.2 → v1.6.6

### v1.6.2
- 评分补正拆为 `score_gate_deny`（门槛过滤）+ `score_gate_boost`（补偿触发），三条通路独立控制
### v1.6.0 ~ v1.6.1
- 存在感节流 + 骚扰感知化 + 休眠时段完整能力
- 拉黑语义：屏蔽=该用户/会话所有消息不再进入；poke 单独屏蔽只挡戳一戳
- 累计评分：用户消息 +1、bot 回复 -5，攒到阈值补触发
- tick 防抖：修复积压批次被单独发布不合并的问题
- XML 合并：`at_ignore`/`kw_ignore`/`reply_ignore` 合并为 `<ignore>`（拉黑）
### v1.5.x
- 队列合并、并行媒体识别、热重载不丢消息、原生多模态兼容
- 最后一步带工具即时收尾、媒体识别填充修复

</details>
