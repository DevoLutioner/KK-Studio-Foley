# 工作室拟音 · KK Studio Foley

适用于 **Koikatu / Koikatsu 的 CharaStudio**。插件根据角色的落脚、转身、抬手和身体接触生成拟音。可以在普通动画、Timeline 和原版 MMD Director（MMDD）中使用。

**[下载 v2.5.6 安装包](https://github.com/DevoLutioner/KK-Studio-Foley/releases/download/v2.5.6/KK-Studio-Foley-2.5.6-KK.zip)**　·　[版本记录与 SHA-256 校验文件](https://github.com/DevoLutioner/KK-Studio-Foley/releases)

请下载文件名以 `-KK.zip` 结尾的附件。本仓库提供安装包和使用文档，GitHub 自动生成的 Source code 压缩包只含文档。

## 安装

1. 确认使用 KK 的 CharaStudio。需要 BepInEx 5、KKAPI 及其依赖，包括 KK_BepisPlugins 中的 ExtensibleSaveFormat。本包不适用于 KKS。
2. 要使用 MMD 动作，请先确认原版 MMD Director 能独立播放。实测组合为 **MMD Director 3.0、VNGE 45.1、Unity.Console 和配套 CharaAnime**。无需安装 MMDD Plus 或额外的工作室界面插件。
3. 退出工作室，将压缩包内的 `BepInEx` 文件夹合并到游戏根目录。安装后应只有一份 `BepInEx/plugins/KK_StudioFoley.dll`。如装过旧的 `KK_MMD_Foley.dll`，请先将它移出插件目录，避免双重出声。
4. 启动工作室，点击拟音图标或按 **左 Ctrl + 左 Alt + F** 打开面板。可先在「鞋跟与鞋底」试听，再让角色走几步。

升级时保留 `BepInEx/config/local.kk.studiofoley.cfg`。安装包不含配置文件。卸载时移除插件 DLL 即可。

## 使用

- **全场景和 MMDD 分开调音。** 默认自动切换。加载 MMDD 动作后使用 MMDD 档，暂停时保留该档，清空动作后回到全场景。两套音量和识别选项独立保存，也可以手动锁定。
- **脚步与鞋底。** 可分别调节鞋跟、前掌、滑擦和止滑声。无鞋时会识别光脚、普通袜和丝袜。特殊服装识别不准时，可手动选择材质。
- **身体与衣料。** 按需要调整挥臂、手掌接触和衣料摩擦。环境底噪和混响可单独调节。想检查暂停时的干声，可先关闭环境底噪并把混响调低。
- **原版 MMDD。** 插件通过 VNGE 只读获取播放状态、帧号和帧率，并读取角色姿势。保留 MMDD 原有脚本、播放控制和音乐轨。原版 MMDD 下由插件自行估算脚底支撑高度。
- **录制。** 支持对接 VideoExport。首次使用建议先导出一小段，检查拟音和音乐的音量平衡。

### 可选的双人互动音库

双人互动默认关闭。普通舞蹈和脚步拟音可直接使用。需要互动音效时，请将自己有权使用的 40 条录音放在 `BepInEx/config/KK_StudioFoley/Interaction/`，重启工作室并在互动页启用。默认「仅 TL」限制为 Timeline 连续播放或逐帧录制，关闭后才会响应普通动作。

| 文件名范围 | 数量 |
| --- | ---: |
| `strike_09.wav` 至 `strike_32.wav` | 24 |
| `splash_01.wav` 至 `splash_08.wav` | 8 |
| `balm_01.wav` 至 `balm_08.wav` | 8 |

使用 48 kHz、16 位、单声道 PCM WAV，标准 44 字节文件头，每条 2,400 至 48,000 个采样点。安装包不附带个人录音、游戏文件、音乐、动作或第三方插件。

## v2.5.6 带声音的场景卡

载入 SD 场景卡时，工作室可能还在清理资源，背景音乐就已经开始播放，听起来像卡住或重复了开头的一小段。

启用拟音后，读卡期间会暂停角色采样，丢弃旧场景中尚未播放的动作声，让已发出的拟音平滑收尾。新场景的工作室 BGM、环境声、外部 WAV 和受支持的角色语音会等加载稳定后再起播。音频预加载和场景清理同时进行。读卡完成后，已就绪的 BGM 和环境声可在角色语音请求前起播。若连续卡帧，会等到帧耗时回到 55 毫秒以内。持续低帧率时最多额外等约 2.5 秒。这个调整不会加快读卡本身。

此机制只在加载或清空场景时启用。普通暂停、追加导入和 MMDD 原音乐轨不受这段等待影响。使用独立播放引擎的第三方音轨不在保护范围内。

## v2.5.5 停顿修复

暂停、切帧或角色停住时，持续摩擦声会短暂淡出。混响仍会自然消散。频繁暂停时保持音源运行，静音期间输出零值，避免反复启停。恢复时重新建立动作基准，减少首帧误触发。

在 720p 独立工作室中使用原版 MMDD 播放 5,240 帧的动作文件，验证了播放、暂停、跳帧、恢复和清空动作后的混音切换。离线测试中，收到明确停顿信号后，持续拟音干声约 31 毫秒归零。实际听到声音的时间还受音频设备和缓冲设置影响。

## 排查

- **面板打不开**　检查 `BepInEx/LogOutput.log` 中是否出现 `Studio Foley ready`，并确认 KKAPI 和依赖已正常加载。
- **MMDD 没切换混音**　确认混音选择为「自动」，MMDD 已加载动作，启动日志中出现 `director=True`。检查 VNGE、Unity.Console 与 CharaAnime 是否配套。
- **能试听但没有脚步声**　检查当前混音档的总开关、鞋袜识别结果和角色是否实际落地。先在平地上用明显的走路动作测试。

感谢 Countd360 的 MMD Director 与 CharaAnime，以及 VNGE、BepInEx、KKAPI 等项目的作者。
