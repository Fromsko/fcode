# YCode 上游 Release Notes

## v0.2.6 (2026-12-21)

Todo progress needs BaoCode desktop 2.0.13 or newer; older desktops list the todos without updating progress.

- New: when the agent keeps a todo list, the capsule above the composer shows progress and the current item; tap for the full list, which clears when the turn ends.
- New: "Export conversation" in the conversation "⋯" menu and list long-press menu saves the full Q&A as Markdown for system sharing.
- New: file selection annotations in Markdown preview and source view, supporting direct sending or staging and batch-sending to a chosen conversation.
- New: long-press selection quoting in project chats, plus linked conversation status and direct navigation in the bottom capsule.
- New: continuous file reading with previous/next navigation, sibling file list, Markdown relative links, pinch-to-zoom font sizing, and saved reading positions.
- Improved: model picker grouped by provider with auto-scroll to the active model and refined brand icons; quota panel shows per-account balances, reset times, and refresh.
- Improved: file links support directories and cross-project paths isolated by Local, SSH, and WSL sources; file keep/revert actions confirm results against the active session.
- Improved: independent cool/warm gray background surfaces, red unread badges, and unified photo selection (tap to preview, tap circle to select).
- Improved: todo steps distinguish started, completed, and removed items; background commands and subagents use distinct icons with elapsed time and stay active until done.
- Improved: unified styling for the top download capsule, bottom status capsule, and menus, with tap-outside dismissal for expanded panels.

<!-- zh -->

待办进度需要 BaoCode 电脑版 2.0.13 及以上；旧版电脑只列出待办，进度不会更新。

- 新增：智能体列出待办时，输入框上方胶囊显示进度与当前项，点开查看完整清单，回合结束后自动收起。
- 新增：对话页「⋯」和列表长按菜单支持「导出对话」，将完整问答存为 Markdown 并通过系统分享。
- 新增：文件选区批注，可在 Markdown 预览或源码中选中文字填写意见，直接发送或暂存后打包发给指定对话。
- 新增：项目对话支持长按选区引用到输入框；底部胶囊展示关联对话状态并可直达对应对话。
- 新增：文件阅读器支持同目录上下篇切换、文件列表、Markdown 相对链接跳转、双指捏合调字号及阅读进度记忆。
- 改进：模型列表按上游分组并自动定位当前项，优化品牌图标；额度面板支持多账号余量、重置时间展示与刷新。
- 改进：文件链接支持目录和跨项目路径并按本机、SSH、WSL 隔离；文件保留与撤回按实际会话确认结果。
- 改进：外观支持独立选择冷灰或暖灰底色，普通未读角标改为红色；照片统一为轻点看大图、点圆圈勾选。
- 改进：待办步骤标明开始、完成或删除，后台命令与子代理区分图标并显示时长，任务未结束时不误标已完成。
- 改进：统一顶部下载胶囊、底部状态胶囊及各类菜单的图标与行高样式，展开面板点击外部即可收起。
## v0.2.5 (2026-12-02)

These features need BaoCode desktop 2.0.11 or newer: kernel switch banners, cross-session coordination, todo lists, and pasting the clipboard to the desktop.

- New: a built-in photo picker with recent photos in the plus sheet, multi-select, preview and albums.
- New: draw, crop and rotate in the image viewer; oversized images are compressed automatically.
- New: kernel switch banners in conversations; cross-session coordination steps open the target conversation.
- New: code blocks support word wrap and full screen, colored as on the desktop; output speed shows while replying.
- New: remote control adds quick display switching, a typing mode and pasting the phone clipboard.
- Improved: remote control layout, with less obstruction in portrait and an auto-hiding top bar in landscape.
- Improved: status colors, "Worked for" stats and todo lists match the desktop; long-press to see a reply's finish time.
- Improved: code citations highlight the whole range and open in bot chats; long files load faster with word wrap.
- Improved: updates are checked and downloaded from a server in mainland China first, so no VPN is needed there, and keep downloading after the update window is closed.
- Fixed: remote control freezing after the desktop locks, the `Del` key, and Mac modifier key labels.
- Fixed: a leftover notice after withdrawing a queued message, occasional "unreadable" errors in long conversations, and file-name links wrongly reported as not found.

<!-- zh -->

以下功能需要 BaoCode 电脑版 2.0.11 及以上：内核切换横幅、跨对话协作、待办列表、剪贴板粘贴到电脑。

- 新增：内置照片选择，加号面板显示最近照片，支持多选、预览和切换相册。
- 新增：看图页支持画笔、裁剪和旋转编辑；过大的图片自动压缩。
- 新增：对话显示内核切换横幅；跨对话协作步骤可跳转到目标对话。
- 新增：代码块支持自动换行和全屏查看，配色与电脑端一致；回复时显示输出速度。
- 新增：远程控制支持快速切换显示器、打字模式和粘贴手机剪贴板。
- 改进：远程控制布局，竖屏减少遮挡，横屏顶栏自动收起。
- 改进：状态颜色、「已处理」统计和待办显示与电脑端一致；回复完成时间改为长按查看。
- 改进：代码引用整段高亮，Bot 对话中也可打开；长文件开启自动换行时加载更快。
- 改进：检查和下载更新优先使用国内服务器，不开 VPN 也能更新；关闭更新窗口后在后台继续下载。
- 修复：远程控制在电脑锁屏后画面卡住、`Del` 键行为错误、Mac 修饰键显示错误。
- 修复：撤回排队消息后残留提示、长对话偶发「无法识别」、文件名链接误报未找到。

## v0.2.4 (2026-11-30)

Remote desktop viewing and control, resolution switching, and cross-day timestamps need BaoCode desktop 2.0.11 or newer; older desktops keep working as before for everything else.

- New: view and control your desktop screen from a conversation, with top-bar preview, a draggable and resizable floating window, full-screen control, and optional background picture-in-picture. Supports trackpad and direct-touch modes, a floating virtual mouse, shortcut bar and system IME input, quality presets, multi-display and resolution switching (restores on disconnect), desktop clipboard copy, and live latency and FPS.
- New: unified filtering and sorting in both list and focus layouts by scope (Local / SSH·WSL), remote server, project, and recent activity or name; resets automatically when switching desktops.
- New: SSH and WSL projects show their host badge consistently across lists, the sidebar, Files, and conversation headers.
- New: cross-day date dividers and turn completion times in ordinary conversations.
- Improved: chains of single-child folders collapse into one row in Files, opening straight to the deepest folder.
- Fixed: follow-up queued messages or background notices no longer fold an already-delivered final reply back into steps; stray reply suggestion markers outside code blocks are filtered out.

<!-- zh -->

远程查看与控制电脑屏幕、切换分辨率及跨天时间显示需要 BaoCode 电脑版 2.0.11 及以上；旧版电脑其余功能照常使用。

- 新增：远程查看与控制电脑屏幕。对话顶栏可打开电脑画面，支持顶栏嵌入、可拖动缩放的悬浮小窗、全屏操控和可选的后台画中画；提供触控板与直点模式、悬浮虚拟鼠标、快捷键与系统输入法、画质档位、多显示器与分辨率切换（断开自动恢复）、复制电脑剪贴板，以及实时延迟与帧率显示。
- 新增：列表与沉浸模式统一支持筛选与排序，可按范围（本机 / SSH·WSL）、远程服务器、项目和最近活动或名称筛选，切换电脑自动重置。
- 新增：SSH 与 WSL 远程项目在列表、侧边栏、文件页和对话顶栏统一标出主机名。
- 新增：普通对话跨天显示日期分割线，回合末尾显示完成时间。
- 改进：浏览文件时连续的单子目录自动折叠成一行，点击直达末级目录。
- 修复：后续排队消息或后台任务通知触发新步骤时，不再把此前已完成的汇总回复误折进过程；过滤正文中孤立出现的回复建议标记。

## v0.2.3 (2026-11-30)

Quota needs BaoCode desktop 2.0.1 or newer, and large file transfers and synced message queues need 2.0.10 or newer; older desktops keep working as before, and providers without quota simply omit that section.

- New: sending and downloading files is no longer limited to 8 MiB. Downloads keep running when you go back to chat, with a top capsule showing progress; tap to expand the size, scroll to fold it back, and tap Save when ready.
- New: queued messages sync with the desktop, so you can move one up, edit it again, send it now or remove it; when offline they still wait on the phone.
- New: model settings show how much quota each account has left, a section per provider, ChatGPT and Claude each in their own. Each account is a card: its address, plan and state, each window's percentage and bar, the reset time and the reading's own time. Change the conversation's model and the earlier provider still shows its last reading.
- New: reply suggestions in ordinary conversations too, not only in Bot chats.
- New: html in chat shows as a card that opens the rendered page right in the app, with its source a tap away; .html files have Preview page. Links to other sites ask first, then open in the browser.
- New: Settings → Logs records how long each step of every connection took, so a slow step stands out; each desktop gets its own line of how it went, and new entries show up as they come; show only problems, copy the latest 10 or share them all. Only how connections went, never what was said; desktop ids and IP addresses are masked, and it stays on the phone for the last 3 days.
- New: Saved prompts under the plus button: keep what you often say on the phone, tap one to put it in the composer, long-press to edit or delete it.
- New: annotate a picture while viewing it, with undo. A picture waiting in the composer is replaced; one from the conversation is added to the composer, not sent.
- Improved: retired built-in relays are dropped, weak connections queue fewer stale updates, and background tasks that cannot be stopped no longer show a stop button.
- Improved: tapping a suggestion fills the composer, to send once you are happy with it; double-tapping sends it as is. Bot chats changed too.
- Improved: a command task's output follows its newest line and stops while you scroll back, with a button to return to the bottom; Quote in chat in its top bar puts the command and its last 40 lines in the conversation's composer, to ask the agent about.
- Improved: group chats use the same composer as Bot chats: pictures waiting to be sent can be viewed and annotated, pasting keeps pictures, Saved prompts are under the plus button, an offline desktop shows the shared notice with Retry, and a button returns to the bottom after scrolling back. Long-press a picture in a group to quote it.
- Improved: folded steps show their pictures as thumbnails under the fold line, up to 4; tap one to swipe through all of the conversation's screenshots, as on the desktop.
- Improved: a long open "Worked for", run of steps or thought ends with "Collapse", so you need not scroll back up; collapsing from the end (or folding a stack of images from its last picture) keeps what follows in place.
- Improved: in the immersive sidebar, a conversation's model follows its title, as in the list layout.
- Improved: a conversation a Bot's message points to that is archived or otherwise not listed shows grey, reading "Conversation not found", and does not open.
- Improved: the plus, mode, permission and model menus are bottom sheets now, dragged down to close.
- Improved: a chat's "More" menu keeps only New conversation, Browse files, All changes, Background tasks and Rename; pin, archive and delete are on the conversation list's long-press, and in the immersive layout New conversation is left to the top bar's button.
- Improved: top bars share one height and one icon style; titles are lighter, and the project and branch line in a conversation is smaller.
- Improved: a conversation fades at its top and bottom edges as it scrolls; other pages show a hairline under the title once scrolled.
- Improved: an image in a reply that is not loaded yet shows as a card, loading when tapped.
- Improved: a desktop shows as offline after one failed try instead of spinning for about a minute, while two more tries run quietly; after three failures in a row there are no more tries every few seconds, each waiting 15 seconds. It is tried again only when the app opens, when you pull to refresh it, tap Retry, the network changes or it shows up nearby, and quietly every 5 minutes while the app is open, a wait that switching apps does not restart. An offline desktop reads just "Offline N minutes", and the background notification "Desktop offline", no longer "Reconnecting".
- Improved: stepping away for under 3 seconds, as when pulling down the notification shade or opening the share sheet, no longer checks the connections on return.
- Improved: pull to refresh on the Skills page uses the same three grey dots as the lists; the Logs page updates by itself and has no pull to refresh.
- Improved: pull to refresh handles only the desktop on screen, not another that cannot be reached; a new channel no longer waits for the old one to close; Retry shows once connecting takes over 10 seconds; in the foreground automatic reconnects wait at most 10 seconds, and a handshake with no answer in 10 seconds is given up for the next try.
- Improved: the compaction divider says, in the app's language, whether the conversation was compacted by hand, automatically or early, and the tokens before and after, as on the desktop.
- Fixed: scrolling back while a turn ran, its time and usage didn't show once it finished, until the next turn.
- Fixed: folding or unfolding "Worked for", steps, a code block, a diagram or a stack of images made the page jump, at the bottom too; the line you tapped now stays put.
- Fixed: a turn that finished while you were scrolled back didn't fold until you switched conversations.
- Fixed: the immersive layout's side panel said "No projects open on this desktop" while the desktop was offline or connecting; it now says offline, connecting or needs pairing, as the home list does, with "Retry" when offline.
- Fixed: coming back from another app sometimes stayed on Connecting until the app was closed and reopened. On return the app now asks each desktop first; with no answer, or with the relay down, it connects again on a fresh channel, as a restart would. Pull to refresh, Retry and Reconnect under Devices work the same way.
- Fixed: a command task's newest output didn't show once the output grew long.
- Fixed: editing a message sent just before its answer came in wrongly said the message had changed.
- Fixed: scrolling back through history while a reply was still being written sometimes showed "The desktop sent something unreadable".

<!-- zh -->

额度需要 BaoCode 电脑版 2.0.1 及以上，大文件收发和排队同步需要 2.0.10 及以上；旧版电脑照常按原有方式工作，没有额度的上游就不显示那一节。

- 新增：收发大文件不再限制 8 MiB。下载时切回聊天也不中断，顶部胶囊显示进度，点一下展开看大小，滑动页面自动收起，下完点「保存」。
- 新增：排队消息与电脑同步，可前移、重新编辑、立即发送或移出；断线时仍先留在手机上。
- 新增：模型设置里显示账号额度，按上游分开，ChatGPT 和 Claude 各在自己那一节。每个账号一张卡：邮箱、套餐和状态，各个窗口的剩余百分比和进度条，重置时间和这份额度的时间。对话换了模型，先前那个上游仍显示上次的值。
- 新增：普通对话也显示推荐回复，以前只有 Bot 私聊有。
- 新增：聊天里的 html 显示成一张卡片，点开在 App 里直接看渲染效果，也能切到源代码；文件里的 .html 可以点「预览网页」。外部链接先问再用浏览器打开。
- 新增：「设置 → 日志」记录每次连接的每一步花了多久，慢在哪一步一眼能看出来；每台电脑各写一句结果，记录有新的会自动更新；可以只看异常，复制最近 10 个或分享全部。只记连接过程，不记对话内容，电脑 id 和 IP 打码，只存在本机，保留最近 3 天。
- 新增：加号里的「常用指令」：把常说的话存在手机上，点一下放进输入框，长按修改或删除。
- 新增：看图时可以批注，支持撤销。输入框里的待发图片批注后直接替换；对话中的图片批注后放进输入框，不会自动发送。
- 改进：去掉已停用的默认中继，弱网下减少消息积压；不能停止的后台任务不再显示停止按钮。
- 改进：点一下推荐只填进输入框，改完自己发；双击直接发出去。Bot 私聊一并改。
- 改进：命令任务的输出跟着最新一行走，往上翻就停下，右下角可以回到底部；顶栏「引用到对话」把命令和最后 40 行输出放进对话的输入框，接着问 Agent。
- 改进：群聊输入区与 Bot 私聊一致：待发图片可查看和批注，粘贴可带图片，加号中有常用指令，离线时显示统一提示和「重试」，上翻后可回到底部；长按群聊图片可引用。
- 改进：步骤折叠后，图片以缩略图显示在折叠行下方，最多 4 张；点开可翻看整个对话的截图，与电脑端一致。
- 改进：「已处理」、步骤和「已思考」展开得很长时，末尾多一个「收起」，不用滑回顶上；从末尾收起（多张图片从最后一张旁边折叠也一样），下面的内容不动。
- 改进：沉浸模式侧边栏里，对话标题后面跟模型名，和列表模式一致。
- 改进：Bot 消息里引用的会话如果已归档或列不出来，显示成灰色「找不到会话」，点不动。
- 改进：加号、模式、权限和模型的菜单统一改成底部弹层，可以往下拖动收起。
- 改进：对话右上角的「更多」只保留新对话、浏览文件、全部改动、后台任务和重命名；置顶、归档、删除在对话列表里长按；沉浸模式顶栏已有新对话，菜单里不再重复。
- 改进：顶栏统一高度和图标样式，标题更轻，对话页的项目和分支一行更小。
- 改进：对话正文滚动时上下边缘淡出；其他页面滚动后，标题下方出现细线。
- 改进：聊天里还没加载的图片显示成卡片，点一下再加载。
- 改进：电脑连不上一次就显示离线，不再转约一分钟的圈，后台再悄悄试两次；连续三次连不上就不再每隔几秒重试、每次等 15 秒；之后只在打开 App、下拉刷新它、点重试、切换网络或在局域网发现它时再试，在前台时另外每 5 分钟悄悄试一次，切前后台不重新计时。离线时只写「离线 N 分钟」，后台通知写「电脑离线」，不再说「正在重连」。
- 改进：拉通知栏、弹分享面板这类不到 3 秒的切出，回来不再检查连接。
- 改进：技能页的下拉刷新换成和列表一样的三个灰点；日志页会自己更新，去掉下拉刷新。
- 改进：下拉刷新只管当前这台电脑，另一台连不上也不拖着转圈；换新通道时不再等旧通道关完；连接中超过 10 秒会给出「重试」；在前台时自动重连最多隔 10 秒，握手 10 秒没回音就换下一次。
- 改进：对话压缩的分隔线按界面语言写明是手动、自动还是提前压缩，以及压缩前后的 token 数，和电脑端一样。
- 修复：运行中往回看时，这一轮跑完不显示时长和用量，要等下一轮才补上。
- 修复：展开或折叠「已处理」、步骤、代码块、图表和多张图片时页面会跳，停在底部时也一样；现在点的那一行停在原处。
- 修复：运行中往上翻看时，这一轮跑完不折叠，要切换对话才收起。
- 修复：沉浸模式侧边栏里，电脑离线或正在连接时也写「电脑上还没有打开的项目」；现在和首页列表一样写明离线、连接中或需要重新配对，离线时可以点「重试」。
- 修复：切到别的 App 再回来，有时一直显示「连接中」，要退出重开才连得上。现在回来时先问一下电脑，没有回音、或者中继已经断开，就像重开一样换一条新通道去连。下拉刷新、点「重试」和设备里的「重新连接」都走同一套。
- 修复：命令任务的输出很长时，最新的部分显示不出来。
- 修复：刚发出去、还没回答的消息，等回答出来再编辑，会误报「编辑的消息已变化」。
- 修复：回复还在写的时候往上翻历史，偶尔弹出「电脑返回的内容无法识别」。

## v0.2.2 (2026-11-17)

Subagent message cards need a recent desktop version; older desktops show messages as before.

- New: messages a subagent sends to the main agent show as that subagent's own card, with its model, instead of as your messages.
- New: long-press a conversation to copy its session ID; the menu follows the desktop's order.
- New: the project long-press menu now offers New conversation, Browse files, Pin, Copy path, Archive all and Remove from list.
- Improved: pinned conversations stay on top in both layouts, and the pinned group in the immersive sidebar can fold. "Show on home" is gone.
- Improved: in the sidebar's pinned group, long titles are cut first so the project name stays whole.
- Improved: a stopped turn folds too, reading "Stopped after X".
- Improved: screenshots in steps show as thumbnails, as on the desktop; Mermaid diagrams open full screen in the shared image viewer.
- Improved: the status line while a turn runs picks its words from the last step, as on the desktop.
- Improved: all hints show on top, visible with the sidebar open and above the keyboard.
- Improved: text can't be selected while a file preview is zoomed; it can again at normal size.
- Improved: saving an avatar or a Bot's profile no longer slows conversations open at the same time.
- Fixed: the immersive layout sometimes jumped to another conversation.
- Fixed: HTML, source and diff views scrolled up on their own after zooming out.
- Fixed: scrolling after selecting text turned the whole page grey.
- Fixed: opening "Worked for" and then a run of steps hid the first step.
- Fixed: a queued message sometimes showed the wrong state.
- Fixed: saving a file mangled its extension, e.g. `.jpg` became `.jpg.bin`.
- Fixed: a pinned conversation's unread dot was counted again on its project.

<!-- zh -->

子智能体消息卡片需要较新版本的电脑端支持；旧版电脑端上照旧显示。

- 新增：子智能体发给主 Agent 的消息显示成它自己的卡片，标出所用模型，不再显示成你发的消息。
- 新增：对话长按菜单可以「复制会话 ID」，顺序和电脑端一致。
- 新增：项目长按菜单改为「新对话、浏览文件、置顶、复制路径、全部归档、从列表移除」。
- 改进：置顶的对话在两种界面模式下都排在最上面，沉浸模式侧边栏的置顶组可以折叠；去掉「放到首页」。
- 改进：侧边栏置顶组里标题太长时先截标题，项目名完整显示。
- 改进：被停止的回合也整段折叠，写明「处理 X 后停止」。
- 改进：步骤里的截图改成缩略图，和电脑端一样；Mermaid 图全屏改用统一的看图器。
- 改进：运行中的状态词和电脑端一样，会按上一步挑选。
- 改进：所有提示统一显示在最上层，侧边栏打开时也看得见，键盘弹出时显示在键盘上方。
- 改进：文件预览缩放时不能选字，恢复原大后可以选字。
- 改进：保存头像和 Bot 资料时，不再拖慢同时打开的对话。
- 修复：沉浸模式有时自动跳到别的对话。
- 修复：查看 HTML、源码、差异时，缩小后页面会自己往上滚。
- 修复：选中文字后滚动，整页变灰。
- 修复：先展开「已处理」再展开步骤时，第一个步骤不显示。
- 修复：排队消息的状态有时不对。
- 修复：保存文件时扩展名被改坏，比如 `.jpg` 变成 `.jpg.bin`。
- 修复：置顶对话的未读红点在所属项目上重复计数。

## v0.2.1 (2026-11-15)

- New: Bot group chats. Create groups, manage members, @ mention, quote and send pictures.
- New: upload files in chat and view them right on the phone. Needs the next desktop version.
- New: suggested replies for Bots. Tap to send; long-press to edit first.
- New: choose whether a Bot may message you first.
- Improved: reconnecting or reopening a conversation syncs only what changed, so it's faster.
- Improved: Bot chats and group chats share one composer, with pinning.
- Improved: pull to refresh follows your finger and also works in files and a project's conversations; stronger haptics.
- Improved: in list layout, the back button shows a dot when a conversation is waiting for you.
- Improved: a more compact chat layout.
- Fixed: on Windows, viewing a file's changes marked the whole file as changed.
- Fixed: Bot replies and group messages sometimes showed wrongly or leaked into private chats.

<!-- zh -->

- 新增：Bot 群聊。可以建群、管理成员，能 @ 成员、引用消息、发图片。
- 新增：聊天里可以上传文件，手机上直接查看。需要电脑端下个版本支持。
- 新增：Bot 推荐回复，点一下直接发送，长按可以改了再发。
- 新增：可以单独设置是否允许 Bot 主动给你发消息。
- 改进：重连或重新打开对话时只同步有变化的部分，更快。
- 改进：Bot 私聊和群聊用同一套输入栏，支持置顶。
- 改进：下拉刷新更跟手，文件和项目对话也能下拉刷新；震动更明显。
- 改进：列表模式下，有对话在等你时，返回键会显示小红点。
- 改进：聊天界面更紧凑。
- 修复：Windows 上查看文件改动时，整份文件被标成改动。
- 修复：Bot 回复和群聊消息有时显示不对、串到私聊里。
## v0.2.0 (2026-11-13)

- New: a "Focus" option under Layout opens straight into your last conversation, with projects and conversations in a side panel, grouped by project; tap one to switch. "List" stays the default.
- New (experimental): Settings → Notifications → "Keep desktop connection in background" keeps task notifications coming with the app in the background. It shows a persistent notification, uses more battery, and some phones may still stop it.
- Improved: the home list drops the filter and keeps just search; the create menu keeps just New conversation and Add bot.
- Improved: Agent mode uses an infinity icon.
- Improved: coming back to the app no longer re-syncs the whole conversation; switching networks checks the connection right away.
- Improved: long conversations and ones with many pictures load more smoothly.
- Improved: a tool's screenshot shows once; open it to swipe through the others.
- Improved: Markdown file previews show the project's pictures inline; tap one to view it full screen.
- Fixed: no "finished" notification when a task finished quickly.
- Fixed: syncing a long conversation could mistake the connection for lost and reload over and over.
- Fixed: a message that failed to send took a long time to say so.
- Fixed: a plan card could say the file is missing; a sync timeout showed the raw error.

<!-- zh -->

- 新增：「界面模式」可选「沉浸」：打开就是上次的对话，项目和对话收在侧边栏，按项目分组，点一下切换。默认仍是「列表」。
- 新增（实验性）：「设置 → 通知 → 后台保持电脑连接」，切到后台也能收任务提醒。会常驻通知、增加耗电，部分手机仍可能被系统停掉。
- 改进：首页去掉筛选，只留搜索；新建菜单只留「新对话」和「添加 Bot」。
- 改进：Agent 模式改用无限符号图标。
- 改进：切回 App 不再重新同步整段对话；切换网络后自动检查连接。
- 改进：长对话、多图对话加载更顺畅。
- 改进：工具截图只显示一份，点开可左右翻看。
- 改进：文件预览里的 Markdown 直接显示项目内的图片，点开全屏看。
- 修复：任务很快做完时收不到完成提醒。
- 修复：长对话同步时被误判断线、反复重新加载。
- 修复：消息发送失败要等很久才提示。
- 修复：计划卡片提示文件不存在；同步超时显示英文原文。

## v0.1.1 (2026-11-11)

Context usage and undoing file changes need BaoCode desktop 1.9.3 or later; with an older desktop they don't appear and everything else works as before.

- New: a context usage ring in the composer, orange above 80%; tap it to see what each part takes and how much is left before auto-compact. With BaoCode desktop 1.9.4 or later it updates as the conversation goes; with 1.9.3, when you open the conversation.
- New: when you edit an earlier message and send it again, YCode can undo the files the agent changed after it — asking, undoing or keeping as the desktop's "Edited Messages" setting says (Claude Code and BaoCode Agent).
- New: an arrow on a project's row unfolds its conversations right on the home list, without opening the project.
- Improved: picking a project in the filter closes the panel and lists that project's conversations directly; new conversations then start in it.
- Improved: checking for updates reads a small file attached to the release first, so it no longer fails when many people share one network and GitHub's hourly limit runs out.
- Fixed: file links written as `/D:/path` by a model on a Windows desktop now open.

<!-- zh -->

需要 BaoCode 电脑版 1.9.3 及以上才能使用上下文用量和撤回文件；旧版电脑端上这两项不出现，其他功能照常。

- 新增：输入栏显示上下文用量圆环，超过 80% 变成橙色；点开查看各部分占用和距自动压缩的余量。电脑版 1.9.4 及以上随对话实时更新，1.9.3 在打开对话时更新。
- 新增：编辑历史消息重新发送时，可以撤回 Agent 在那之后改过的文件，按电脑端「修改历史消息」的设置询问、撤回或保留（支持 Claude Code 和 BaoCode Agent）。
- 新增：对话页的项目行尾有展开箭头，在首页直接展开、收起它的对话，不用进入项目。
- 改进：筛选里选了项目后面板自动收起，首页直接平铺这个项目的对话；这时新建对话也建在这个项目里。
- 改进：检查更新先读 Release 附带的版本文件，多人共用网络、GitHub 每小时的查询额度用完时也能查到新版本。
- 修复：Windows 电脑上的模型把文件链接写成 `/D:/路径` 时打不开。

## v0.1.0 (2026-11-11)

YCode 首个开源版本：BaoCode 电脑版的非官方 Android 客户端。

- 先安装 BaoCode 电脑版（https://baocode.dev/download），在电脑端「设置 → 手机」显示二维码，用 YCode 扫码配对。
- 支持 Android 7.0 及以上的 arm64 设备，暂不支持 iOS。
- 打开应用时自动检查更新，可在应用内下载安装；首次更新需允许 YCode「安装未知应用」。

安装包：`ycode-0.1.0-1.apk`（版本 0.1.0，构建号 1）
SHA-256：`387dd33101e7b5c10ba271928082f6c4594ba791716456f72469af7e76cdab54`
