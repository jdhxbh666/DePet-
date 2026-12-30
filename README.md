# DePet 桌面宠物

一只住在桌面上的小家伙。形象来自你提供的图片，默认主色取自参考色图的中间色 **#F2C751**（色阶：深金橙 #E6A434 → 主色 #F2C751 → 亮黄 #F8E583）。它可以在桌面上陪你，也可以被调成你喜欢的任何颜色。

![DePet 角色预览](assets/pet_preview.png)

## 功能

- **桌宠本体**：透明背景、呼吸起伏、随机眨眼、点击轻跳、拖动摇摆，始终置顶。
- **外观**：120–480 px 自由调大小；8 个预设色加任意取色器；阴影、高光和眨眼肤色会随颜色自然变化。
- **闲置缩进**：一段时间没有键鼠操作后，自动滑入屏幕右侧边框，只留下一个跟当前颜色一致的透明渐变半圆；点一下半圆就能唤回。
- **时间**：实时时钟（时、分、秒）、日期、星期、年周与季节。
- **天气**：当前温度、天气状况、今日高低温、湿度、体感与风速；每 20 分钟自动更新，支持手动刷新和更换城市。
- **日历**：月历翻页、回到今天、每日备忘；有备忘的日期会显示小圆点。
- **截图**：全屏截屏、区域框选截屏；截图前会自动隐藏桌宠、面板和边缘半圆，不截进画面；保存后自动复制到剪贴板（图片 + 文件），可直接粘贴。
- **录屏**：全屏录屏、区域录屏；3 秒倒计时后开始，录制中隐藏桌宠和面板，按 `Ctrl+Alt+R` 或托盘菜单停止，保存为 H.264 MP4（30 fps，无音频）；保存后自动复制到剪贴板（文件），可直接粘贴。
- **气泡**：按文字量自动调整宽高，长文本、多行文本完整显示；文字越多，停留时间越长。
- **其他**：系统托盘图标、右键菜单、始终置顶开关、单击桌宠收起/展开面板、应用内一键升级（需配置更新地址）。

## 启动

```bash
cd /home/jxl/DePet
./run.sh
```

也可以直接运行：

```bash
python3 /home/jxl/DePet/main.py
```

当前依赖已经安装好：PyQt6 6.4.2、Pillow、imageio-ffmpeg、Python 3.12。若换到新环境，先执行：

```bash
pip install -r requirements.txt
```

> 同一时间只允许运行一个 DePet 实例。已经运行时再次启动会弹出提示。

Windows 下推荐直接解压发布包并双击 **DePet安装.exe**；详见下面的「Windows 使用」。

## Windows 使用

推荐直接用 **一键安装器**。

发布包 `DePet-Setup-Windows.zip` 解压后只需要双击 **DePet安装.exe**，它会自动：

1. 自动停止正在运行的 DePet（如已安装旧版本）。
2. 删除旧版本的程序文件（保留 `config.json` 和 `data` 里的设置、备忘、天气缓存）。
3. 把 DePet 安装到当前用户的 `%LOCALAPPDATA%\DePet`（不需要管理员权限）。
4. 解压内置的 **Python 3.12 精简运行环境** 到 `%LOCALAPPDATA%\DePet\python`（不改系统 PATH，不需要自己装 Python）。
5. 自动运行 get-pip，并检查安装 `PyQt6`、`Pillow`、`imageio-ffmpeg`（首次需要联网下载约 150MB，升级时已存在会跳过）。
6. 解压 DePet 应用文件到 `app` 子目录。
7. 重建桌面、开始菜单和开机启动快捷方式 `DePet.lnk`，并立即启动 DePet。

升级方法：把新的 `DePet-Setup-Windows.zip` 放在任意磁盘，解压后双击 `DePet安装.exe` 即可 —— 不用先卸载，也不用退出 DePet，安装器会自动停止旧版本、清理旧程序文件、保留设置与数据并启动新版本。

首次安装提示：

- 需要 **Windows 10/11 64 位**；Python 3.12 已内置，不需要单独安装，但首次安装依赖包需要联网。
- 安装日志在 `%LOCALAPPDATA%\DePet\install.log`；出错时控制台也会显示日志路径。
- EXE 没有代码签名，Windows SmartScreen 可能提示“已保护你的电脑”：点 **更多信息 → 仍要运行**。
- 控制台会显示进度；安装成功后自动关闭，DePet 会出现在桌面右下角附近（之后可在「外观」里调大小/颜色/位置）。
- 重复运行安装器可用于升级/修复；Python 环境与依赖已存在时会自动跳过重复步骤。

### 开发者手动方式（可选）

如果不想用安装器，也可以自己准备 Python：

1. 安装 Python 3.12（python.org，勾选 **Add python.exe to PATH**）。
2. 在 DePet 文件夹执行 `pip install -r requirements.txt`。
3. 双击 `run.bat`；或在该目录打开 PowerShell 运行 `powershell -ExecutionPolicy Bypass -File .\install_autostart.ps1` 创建开机自启（`uninstall_autostart.ps1` 删除）。

无论哪种方式，Windows 下都会自动使用 `gdigrab` 录屏、Win32 `RegisterHotKey`（Ctrl+Alt+R）、`GetLastInputInfo` 空闲检测、全屏选区遮罩和微软雅黑字体；截图/录屏保存到系统「图片」「视频」目录下的 `DePet截图` / `DePet录屏`。

注意：

- Windows 分支已做代码适配与静态检查，但当前没有 Windows 真机测试环境；如果首次运行遇到问题，请把控制台 / `install.log` 的内容发回来。
- Windows 截图抓屏改为直接按主显示器的物理像素区域调用 GDI BitBlt（不再依赖 Qt 的 grabWindow(0) 在不同显示器/DPI 组合下的返回值），选区映射按遮罩实际尺寸与抓屏图像像素比例换算，并在记录选区时把抓屏原点换算进物理坐标，适配不同分辨率、DPI 缩放和多显示器布局；区域录屏把该物理坐标交给 ffmpeg `gdigrab`。如某台机器仍偏移，请提供屏幕分辨率、缩放比例、显示器数量和 `install.log`。录屏仍为无音频 H.264 MP4。

## 应用内一键升级

配置更新地址后，DePet 会自动检查新版本（启动 9 秒后检查一次，之后每 6 小时一次，托盘/右键菜单也有「检查更新」）：

1. 发现新版本后冒泡提示，托盘菜单和右键菜单出现「升级到 vX.Y.Z…」。
2. 点击后弹出确认框（版本号、包大小、更新说明），确认后开始下载，进度条可取消。
3. 下载完成并校验 sha256 后，自动启动 `DePet安装.exe`，旧版退出、安装器完成替换并重启新版。
4. 新版启动后冒泡提示「已升级到 vX.Y.Z 🎉」。

配置（二选一）：
- 在 `config.json` 中设置 `"update_manifest_url": "https://.../latest.json"`；
- 或修改 `depet/updater.py` 里的 `DEFAULT_MANIFEST_URL` 后再打包。

发布流程（无需自己的服务器，用 GitHub Releases 或 Gitee Releases 即可）：

1. 改 `depet/__init__.py` 的 `__version__`。
2. 运行：
   `~bash
   python3 tools/publish_release.py --repo jdxhbh666/DePet- --host github --notes "本次更新内容"
   `~
   脚本会调用 `build.sh` 打包，生成 `windows_installer/dist/DePet-Setup.exe`、`dist/latest.json`，并刷新 `DePet-Setup-Windows.zip`。
3. 在 GitHub/Gitee 创建 tag `vX.Y.Z` 的 Release，上传 `DePet-Setup.exe` 和 `latest.json` 两个附件（文件名保持 ASCII）。
4. 把 `update_manifest_url` 设为 `https://github.com/jdxhbh666/DePet-/releases/latest/download/latest.json`（Gitee 同理：`https://gitee.com/OWNER/DePet/releases/latest/download/latest.json`）。`latest.json` 里的 `url` 指向对应 tag 的 `DePet-Setup.exe`。

说明：
- `latest.json` 字段：`version`、`url`、`sha256`、`size`、`notes`、`min_version`。客户端只按 `sha256` 校验通过才执行安装。
- 如果国内访问 GitHub 慢，可把两个附件同时传到其他静态托管（如 OSS/R2），只需让 `latest.json` 的 `url` 和 `update_manifest_url` 指向可访问的地址。
- 安装器没有代码签名，首次运行可能被 SmartScreen 提示「仍要运行」；自下载的更新包通常不带浏览器标记，触发概率较低。

## 怎么用

- **单击桌宠**：展开或收起功能面板；面板展开时点击面板以外的任意位置（其他程序、桌面等）会自动收起面板，面板的开合状态不会被改写，下次启动仍按原有设置。
- **按住桌宠拖动**：把它拖到桌面任意位置；面板会跟着桌宠重新排列。
- **外观设置**：点面板右上角的 **外观**，或右键桌宠 → **外观设置…**。
- **闲置缩进**：默认 60 秒没有鼠标/键盘操作后触发；点屏幕右边缘的半圆唤回，原位置和原来开着的面板会一起恢复。托盘菜单的「打开 / 收起面板」也能唤回。
- **右键桌宠**：完整菜单（截屏、录屏、刷新天气、更换城市、外观设置、始终置顶、回到右下角、关于、退出）。
- **右键半圆**：唤回 DePet、外观设置、退出。
- **关闭面板**：点面板右上角的 `×`，桌宠仍会留在桌面。
- **退出**：右键桌宠 → 退出 DePet，或使用系统托盘菜单。

### 外观与大小

- **大小**：滑块范围 120–480 px。调整时以角色底部中心为锚点，不会突然跳走；面板会跟着重新排列。
- **预设色**：参考金、琥珀、柠檬、橘、珊瑚粉、薰衣草、天空蓝、薄荷绿，点一下立即换色。
- **自定义颜色**：点 **自定义颜色…** 会打开取色器（Fusion 风格，带色盘、RGB/HSV 数值和 `HTML` 色值输入），任意选色。
- **保留层次**：调色只替换身体的色相，并保留原图的阴影、高光、黑色瞳孔和眼神光；眨眼时的眼皮颜色也会按当前肤色计算。
- **闲置缩进**：可以取消勾选；闲置时间可在 10–600 秒之间调整。
- **恢复默认**：大小 238 px、颜色 #F2C751、开启自动缩进、闲置 60 秒。
- 改动即时生效，并写入 `config.json`。

### 自动缩进

- 默认在 60 秒无键鼠操作后，桌宠滑向所在屏幕的右边缘并淡出；如果面板开着，会先收起面板。
- 右边缘留下一个半径约 34 px 的半圆：平边贴住屏幕边框，向弧形边缘渐变为透明，颜色始终跟随当前自定义颜色；悬停会变亮，鼠标提示「点我唤回 DePet」。
- 单击半圆：桌宠从右边缘滑回之前的位置并淡入；之前开着的面板也会重新出现。如果桌宠原来在别的屏幕，也会回到原来的屏幕。
- 在拖动、截图/框选、录屏、设置对话框打开时不会触发缩进。
- 闲置时间基于 X11 的 XScreenSaver 空闲时间（`libXss`）；如果系统不支持，会退化为鼠标位置静止检测。

### 气泡

- 气泡使用 `QTextLayout` 在最终显示宽度下逐行测量，窗口宽高严格等于「实际文字占用 + 内边距 + 小尾巴」，不会再出现最后一行或右侧被截断的情况。
- 短文本自动收窄，长文本在 320 px 最大行宽内自动换行；显式换行会保留。文字越多，气泡停留时间越长（最长约 7.5 秒）。
- 桌宠在屏幕上方时，气泡会自动改放到下方，尾巴朝上。

### 天气

- 默认自动定位（根据公网 IP）。点天气卡片上的城市名或 **换城市**，输入城市名即可；输入 **苏州**、**Shanghai** 都可以，留空则恢复自动定位。
- 数据来自 `wttr.in`，不需要 API Key，但需要网络。
- 结果会缓存到 `data/weather_cache.json`，离线时先显示上次的数据；更新失败时保留旧数据并提示重试。

### 日历与备忘

- 用 `‹` / `›` 翻月，点 **今天** 回到当前月份。
- 点任意日期后，点底部 **添加** / **编辑** 写当天备忘；清空内容并保存即可删除备忘。
- 备忘保存在 `data/notes.json`，按 `YYYY-MM-DD` 分组。

### 截图

- 面板底部第一排三个按钮：**全屏截屏**、**区域截屏**、**截图文件夹**。
- 全屏截屏：截取主屏幕，保存后桌宠会在气泡里显示文件名。
- 区域截屏：整屏变暗，拖动鼠标框选；按 `Esc`、点右键或拖动太小都会取消。选中后会高亮选区并显示尺寸。
- 截图默认保存到 `~/Pictures/DePet截图/`，文件名形如 `DePet_20261228_155530.png` / `DePet_20261228_155531_area.png`。
- 保存完成后截图（图片 + 文件）会立即进入剪贴板，直接 `Ctrl+V` 粘贴到聊天窗口、文档或文件夹（`Win+V` 剪贴板历史里也是最新一条）。

### 录屏

- 面板第二排三个按钮：**全屏录屏**、**区域录屏**、**录像文件夹**；右键菜单和托盘菜单也有入口。
- **全屏录屏**：录制主屏幕；**区域录屏**：先拖动框选区域（`Esc`、右键或过小选区取消；最小 32×32，宽高自动向下取偶）。
- 点击后桌宠、面板和边缘半圆会先隐藏。倒计时 **3-2-1** 显示在屏幕顶部，倒计时结束后才真正开始录制，因此提示横幅不会出现在成片里。
- 录制中按 `Ctrl+Alt+R` 停止；也可以点系统托盘菜单里的 **停止录屏**（录制期间托盘图标会带红点）。倒计时期间按 `Ctrl+Alt+R` 或托盘 **取消录屏** 可取消。
- 停止后会自动恢复桌宠/面板并显示成片文件名。录制期间无法开始截图或另一个录屏。
- 成片保存到 `~/Videos/DePet录屏/`：`DePet_YYYYMMDD_HHMMSS.mp4` 或 `DePet_YYYYMMDD_HHMMSS_area.mp4`，30 fps、H.264、yuv420p、**无音频**。
- 成片保存后自动以文件形式复制到剪贴板，可直接粘贴发送或粘贴到资源管理器。
- 录屏使用 `ffmpeg`：Linux 用 `x11grab`，Windows 用 `gdigrab`；优先用 PATH 里的 `ffmpeg`，否则用 `imageio-ffmpeg` 自带的可执行文件（已安装）。
- 如果 `Ctrl+Alt+R` 被其它程序占用，抓键失败时会自动退化为只用托盘菜单停止，不影响录制本身。

## 文件结构

```text
/home/jxl/DePet
├── main.py                 启动入口、控制器、闲置缩进、录屏接线
├── run.sh                  Linux 启动脚本
├── run.bat                 Windows 启动脚本
├── install_autostart.ps1   Windows 开机自启（启动文件夹快捷方式）
├── uninstall_autostart.ps1
├── requirements.txt
├── DePet.desktop           桌面入口 / 自启动模板
├── config.json             运行后生成：城市、位置、外观与闲置设置
├── depet/
│   ├── pet.py              桌宠窗口、动画、自适应气泡、边缘半圆
│   ├── colorize.py         按参考色盘调整角色颜色
│   ├── idle.py             X11 / Windows 空闲时间检测
│   ├── settings.py         外观设置对话框
│   ├── recorder.py         全屏 / 区域录屏、倒计时、ffmpeg 控制
│   ├── hotkey.py           Ctrl+Alt+R 全局快捷键抓取
│   ├── widgets.py          时间、天气卡片、日历、面板
│   ├── weather.py          wttr.in 异步请求与中文映射
│   ├── capture.py          全屏截图与区域选择遮罩
│   ├── storage.py          配置 / 备忘 / 缓存读写
│   └── theme.py            配色与样式
├── assets/
│   ├── source.jpg          原始形象图
│   ├── pet.png             未调色的透明角色素材（760×760）
│   ├── pet_meta.json       眼睛位置与肤色（眨眼动画用）
│   ├── icon.png            托盘 / 应用图标（默认金色）
│   ├── icon.ico            Windows 快捷方式图标
│   └── pet_preview.png     透明效果预览（默认金色）
├── data/                   天气缓存、备忘、录屏日志
├── tools/
│   └── build_asset.py      从原图重建透明素材
└── windows_installer/      Windows 一键安装器源码（Go）
    ├── main.go
    ├── console_*.go
    ├── build.sh
    └── embed/               python312.zip、get-pip.py、应用负载
```

## 可选：登录后自动启动

默认不会修改你的开机启动项。需要的话，在终端执行：

```bash
mkdir -p ~/.config/autostart
cp /home/jxl/DePet/DePet.desktop ~/.config/autostart/depet.desktop
```

取消自启动：

```bash
gio trash ~/.config/autostart/depet.desktop
```

## 配置与重建素材

- `config.json` 字段：`city`（空字符串表示自动定位）、`always_on_top`、`pet_pos`（`[x, y]`）、`panel_open`、`color`（`#RRGGBB`）、`pet_size`（120–480）、`idle_dock`（true/false）、`idle_seconds`（秒）。
- 需要重置外观或数据时，退出 DePet 后删除 `config.json` 和 `data/` 里的对应文件即可。
- 修改 `assets/source.jpg` 后可重新生成透明素材、图标和预览（预览使用默认金色）：

```bash
cd /home/jxl/DePet
python3 tools/build_asset.py assets/source.jpg
```

## 环境说明

- 目前在 Ubuntu 的 **X11** 会话下测试（Qt 6.4.2 / Python 3.12，1920×1080）。
- Linux/X11 下透明窗口、遮罩、区域选择、空闲检测和屏幕抓取按 X11 处理；Windows 下分别使用全屏遮罩、`RegisterHotKey`、`GetLastInputInfo`、`gdigrab`。如果在 Wayland 下运行，截图、窗口层级或系统空闲时间可能受限制，闲置检测会自动退化为鼠标位置检测。
- 截图只覆盖主屏幕（Windows 下为系统主显示器）。录屏在 Linux 下覆盖主屏幕，Windows 全屏录屏由 `gdigrab` 捕获 `desktop`（多显示器时可能包含全部屏幕）；均为 30 fps、无音频。`Ctrl+Alt+R` 停止在 Linux 依赖 X11 抓键、在 Windows 依赖 Win32 热键，被占用时请用托盘菜单。
- Windows 分支已做代码适配与静态检查，尚未在 Windows 真机验证；首次使用请按「Windows 使用」逐项测试。
