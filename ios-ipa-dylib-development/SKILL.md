---
description: 面向 macOS 与非越狱 iPhone 的 iOS IPA
  静态/动态分析、Objective-C
  动态库开发、合法集成、签名、安装和调试。适用于用户拥有或明确获授权测试的
  App；可用于广告 SDK 识别与展示行为分析。
name: ios-ipa-dylib-development
---

# iOS IPA 与 dylib 开发技能

## 1. 技能目标

帮助 Agent 在 macOS 上对用户拥有或明确获授权测试的 iOS App 进行：

-   IPA 文件结构分析与环境盘点。
-   Mach-O、Objective-C Runtime、Framework 和资源分析。
-   广告 SDK、广告展示生命周期及 UI 容器识别。
-   使用 Frida 进行授权范围内的动态观测。
-   使用 Objective-C 编写独立动态库或 App 内嵌功能模块。
-   使用 Theos/Logos 构建适合目标运行环境的代码。
-   在非越狱设备上通过受支持的集成与签名方式测试。
-   日志分析、回归测试、问题定位和交付文档编写。

本技能默认环境：

  项目       默认值
  ---------- --------------------------------------------
  开发主机   macOS，Apple Silicon（M1）
  目标设备   非越狱 iPhone
  输入       已解密且用户有权分析的 IPA
  主要语言   Objective-C；必要时 Swift、C/C++
  构建       Xcode/Clang；Theos 按项目类型使用
  动态分析   Frida（须满足设备与 App 调试条件）
  静态分析   file、otool、lipo、class-dump、Hopper/IDA
  IPA 集成   经过验证的侧载/签名工具或自有 App 构建流程

## 2. 边界与安全规则

### 2.1 授权前提

仅对用户拥有、开发、维护或明确获授权测试的 App 和设备开展分析与修改。

不得协助： - 绕过付费订阅、内购、授权校验、DRM
或访问控制以取得未购买内容。 - 窃取账号、会话、令牌、密钥或个人数据。 -
绕过反作弊、风控、设备完整性或安全防护以实施欺诈。 - 将第三方 App
修改版冒充官方版本或用于未授权分发。 -
规避服务端计费、广告结算或其他商业结算机制。

广告相关工作限定为获授权测试、隐私与 UI 行为研究、用户自有 App
的广告控制，或不破坏访问控制和服务端商业机制的兼容性分析。若用户目标实际是绕过付费内容或授权限制，应停止该部分并说明边界。

### 2.2 不作未经验证的承诺

-   "砸壳"只表示处理了 Mach-O 加密，不代表 App
    可直接重签、安装或正常运行。
-   Theos 是构建系统；Logos 是 Hook
    语法预处理器。二者不自动提供非越狱注入能力。
-   Theos/Logos 默认常见生成器面向 MobileSubstrate；生成出的 tweak
    不等于可在 stock iOS 直接运行。
-   非越狱设备上的动态库加载取决于注入器、运行时、签名、加载路径、架构、iOS
    版本及 App 能力。
-   Frida 在非越狱设备上的使用通常需要可调试构建、Frida Gadget
    或其他受支持的测试条件；不能假设可直接附加任意 App Store App。
-   Sideloadly 等工具可能尝试适配部分
    tweak/dylib，但不保证所有二进制、依赖和 Hook 运行时兼容。
-   不得将 `ldid` 的签名结果等同于 Apple Developer 代码签名或有效
    provisioning profile。
-   不得假设将 `.dylib` 复制到 `Frameworks`
    目录就能被系统加载。必须确认加载命令、签名和打包工具的实际行为。

## 3. 工作原则

1.  先确认目标与授权，再检查文件；不得先写 Hook 再猜目标类。
2.  先做静态分析，再做动态观测，最后实现最小变更。
3.  每次只验证一个变量；保留原始 IPA 和可回滚版本。
4.  优先使用可观测、可撤销、影响范围最小的实现。
5.  不臆造类名、方法名、广告 SDK、Bundle ID、架构或签名能力。
6.  证据不足时明确标记"待确认"，并提出一个最关键的补充问题。
7.  对目标 App 的网络、账号、内容和业务行为保持最小干预。
8.  每个结论记录证据来源：命令输出、日志、调用栈、类信息或复现步骤。
9.  任何可能导致 App 无法启动的改动必须先在副本上测试。
10. 用户要求命令时，提供可直接复制的命令，并标明运行目录、预期结果和失败判断。

## 4. 阶段 0：需求与环境确认

开始前收集以下信息；不要一次询问无关问题：

-   IPA 是否为用户自有或获授权测试对象。
-   macOS 版本、CPU 架构。
-   iPhone 型号、iOS 版本。
-   IPA 是否已解密。
-   App Bundle ID、版本、最低 iOS 版本。
-   目标功能及可复现操作。
-   安装方式：Apple Developer 签名、免费 Apple ID
    侧载或其他合法测试签名。
-   是否具备可调试构建、开发者模式和 Frida Gadget 集成条件。

若缺少 iPhone iOS 版本或签名方式，先说明这些会影响部署，不要承诺可运行。

### 环境盘点命令

``` bash
sw_vers
uname -m
xcode-select -p
xcodebuild -version
clang --version
git --version
```

设备连接后，可使用：

``` bash
xcrun devicectl list devices
```

若当前 Xcode 不支持该命令，改用 Xcode Devices and Simulators 或 Apple
官方支持的设备管理方式，不要猜测参数。

## 5. 阶段 1：安装与验证工具

### 5.1 Apple 工具链

安装 Xcode，并完成首次启动及许可确认。命令行工具可通过：

``` bash
xcode-select --install
```

验证：

``` bash
xcode-select -p
xcodebuild -version
clang --version
```

### 5.2 常用基础工具

``` bash
brew install git make perl ldid
```

`ldid` 仅用于其支持的签名/entitlement 操作场景，不替代 Apple Developer
签名流程。

### 5.3 Theos

官方项目：

-   https://theos.dev/
-   https://github.com/theos/theos

按官方 macOS 安装说明安装。常见源码安装方式：

``` bash
git clone --recursive https://github.com/theos/theos.git "$HOME/theos"
```

在 `~/.zshrc` 中配置：

``` bash
export THEOS="$HOME/theos"
export PATH="$THEOS/bin:$PATH"
```

重新载入并验证：

``` bash
source ~/.zshrc
printf '%s\n' "$THEOS"
test -x "$THEOS/bin/nic.pl" && echo "Theos NIC available"
test -x "$THEOS/bin/logos.pl" && echo "Logos available"
```

若官方安装方式或目录布局变化，以 Theos 当前官方文档为准。

### 5.4 Frida

优先使用官方安装说明：

-   https://frida.re/docs/installation/
-   https://frida.re/docs/ios/

可用 pipx 隔离安装 CLI：

``` bash
brew install pipx
pipx ensurepath
pipx install frida-tools
```

验证：

``` bash
frida --version
frida-ps --help
frida-trace --help
```

CLI 安装完成不代表设备端已具备 Frida 服务。非越狱方案需单独验证
Gadget、签名、嵌入位置和加载条件。

### 5.5 静态分析工具

建议工具：

-   `file`：识别文件类型和架构。
-   `lipo`：查看/处理 Mach-O 架构。
-   `otool`：查看 Mach-O load commands、依赖和签名相关信息。
-   `nm`：查看符号。
-   `strings`：查找可见字符串。
-   `plutil`：读取和验证 plist。
-   class-dump：辅助导出 Objective-C 元数据；对 Swift、优化或 stripped
    二进制不保证完整。
-   Hopper 或 IDA：反汇编和交叉引用分析。

先检查系统自带工具：

``` bash
xcrun --find clang
xcrun --find otool
xcrun --find lipo
xcrun --find nm
```

## 6. 阶段 2：建立工作区并保护原件

推荐目录：

``` text
ios-dylib-workspace/
├── input/                 # 原始 IPA，只读保存
├── extracted/             # 解包副本
├── analysis/
│   ├── metadata/
│   ├── mach-o/
│   ├── classes/
│   ├── frameworks/
│   ├── strings/
│   └── findings/
├── project/               # 源码
├── build/                 # 构建产物
├── staging/               # 临时集成目录
├── output/                # 最终 IPA
├── logs/
└── docs/
```

初始化：

``` bash
mkdir -p ios-dylib-workspace/{input,extracted,analysis/{metadata,mach-o,classes,frameworks,strings,findings},project,build,staging,output,logs,docs}
```

将输入 IPA 复制到 `input/`，记录 SHA-256：

``` bash
shasum -a 256 input/target.ipa
```

不要覆盖原始
IPA。每次实验使用独立副本，并记录输入哈希、时间、工具版本和操作。

## 7. 阶段 3：解包与基础信息分析

解包：

``` bash
ditto -x -k input/target.ipa extracted
```

查找 App：

``` bash
find extracted/Payload -maxdepth 1 -name '*.app' -print
```

确定唯一 `.app` 路径后，读取：

``` bash
APP="extracted/Payload/Target.app"

plutil -p "$APP/Info.plist"
```

提取关键字段：

``` bash
/usr/libexec/PlistBuddy -c 'Print :CFBundleIdentifier' "$APP/Info.plist"
/usr/libexec/PlistBuddy -c 'Print :CFBundleExecutable' "$APP/Info.plist"
/usr/libexec/PlistBuddy -c 'Print :MinimumOSVersion' "$APP/Info.plist"
```

检查主程序：

``` bash
EXEC=$(/usr/libexec/PlistBuddy -c 'Print :CFBundleExecutable' "$APP/Info.plist")
file "$APP/$EXEC"
lipo -info "$APP/$EXEC"
otool -L "$APP/$EXEC"
otool -l "$APP/$EXEC"
```

检查签名与 entitlement（若工具可读取）：

``` bash
codesign -dv --verbose=4 "$APP" 2>&1
codesign -d --entitlements :- "$APP" 2>/dev/null
```

检查 Framework：

``` bash
find "$APP" -maxdepth 3 \( -name '*.framework' -o -name '*.dylib' \) -print
```

注意： - IPA 可能包含多个 `.app`、App Extension、Watch App 或
PlugIns。 - 主程序架构不代表所有嵌入组件架构一致。 - `otool -L`
输出不完整时继续检查 dyld load commands。 - 记录每个 Mach-O
的架构、平台、最低系统版本和依赖。

## 8. 阶段 4：广告功能静态分析

本阶段目标是识别实现与调用关系，不直接修改二进制。

### 8.1 识别广告相关组件

检查： - `Frameworks/` 中的动态 Framework。 - 主程序与 Framework
的导入符号。 - 可见类名、方法名和字符串。 -
广告资源、配置项和页面资源。 - `Info.plist`、其他 plist、JSON 配置中的
SDK 标识。 - App Extension 和 WebView 相关组件。

可用命令：

``` bash
find "$APP/Frameworks" -maxdepth 3 -print 2>/dev/null
strings -a "$APP/$EXEC" > analysis/strings/main-executable.txt
nm -m "$APP/$EXEC" > analysis/mach-o/main-symbols.txt 2>&1
```

对每个可疑 Framework 分别检查
`file`、`lipo -info`、`otool -L`、`strings`。不要仅凭文件名断定其功能。

### 8.2 Objective-C 元数据

class-dump 只适用于可恢复 Objective-C
元数据的场景。导出结果可能缺失、过时或不完整；Swift、C++、strip、混淆和运行时动态生成会影响可见性。

所有候选类和方法都必须通过调用链或运行时证据验证。

### 8.3 广告类型分析表

  -----------------------------------------------------------------------------------------
  类型                    观察对象                         需要记录
  ----------------------- -------------------------------- --------------------------------
  开屏                    启动阶段、启动控制器、广告回调   初始化时机、展示条件、关闭状态

  插屏/弹窗               展示控制器、页面跳转、回调       触发页面、生命周期

  横幅                    视图层级、容器约束、尺寸         容器位置、布局影响

  信息流                  Cell、数据模型、内容类型         广告与普通内容的区分依据

  视频                    播放器、内容模型、广告状态       广告播放与正片播放边界
  -----------------------------------------------------------------------------------------

记录广告 SDK、类名、方法、调用时机、调用栈、参数类型、UI
证据和置信度。未确认的信息标记为"待验证"。

## 9. 阶段 5：动态分析

### 9.1 动态分析前提

先确认以下条件：

-   App 可由测试者合法调试。
-   设备已启用所需开发者能力。
-   Frida Gadget 或其他适用机制与目标架构匹配。
-   Gadget 和目标 App 的签名、加载路径、依赖正确。
-   设备 iOS 版本受所用 Frida 版本支持。

非越狱设备不应被假定能够直接运行
`frida -U -n AppName`。先查官方文档并验证连接条件。

### 9.2 观测流程

1.  建立干净安装基线。
2.  记录 App 启动日志。
3.  逐一复现开屏、页面跳转、信息流、视频等场景。
4.  对已识别的候选类和方法做只读观测。
5.  记录调用栈、参数类型、返回值类型及时间顺序。
6.  与 UI 层级、网络日志和静态分析结果交叉验证。
7.  输出可复现的分析报告。

### 9.3 动态分析记录模板

``` text
场景：
设备 / iOS：
App 版本 / Bundle ID：
复现步骤：
触发时间：
候选 SDK：
候选类 / 方法：
调用栈证据：
参数与返回值类型：
对应 UI：
是否影响普通内容：
结论：
置信度：
待验证事项：
```

动态观测应尽量只读。不要记录或导出用户密码、Cookie、会话令牌、个人信息或与任务无关的数据。

## 10. 阶段 6：dylib 架构与实现

### 10.1 先选择运行时，再选 Hook 方案

必须先确定目标部署机制：

**A. 越狱 Tweak** - 常见为 Theos + Logos。 - Logos 默认生成
MobileSubstrate 风格 Hook。 - 运行时依赖目标设备上的兼容注入框架。 -
不适用于本技能默认的非越狱部署目标。

**B. 非越狱 App 内嵌动态库** - 由经过验证的集成工具或自有 App
构建流程嵌入。 - 必须确定动态库如何加载、由谁提供 Hook API。 - 若使用
Frida Gadget，按 Frida 官方文档集成和签名。 - 若使用 Objective-C Runtime
自行实现方法替换，应先在自有测试 App 验证
ABI、线程安全、调用原实现和初始化时机。 - 不应把 Logos 默认
MobileSubstrate 产物当成可直接加载的通用 dylib。

### 10.2 建议模块划分

``` text
AdControl/
├── README.md
├── Makefile                  # 仅在选用 Theos 构建时使用
├── Sources/
│   ├── ACEntry.m
│   ├── ACLogger.h
│   ├── ACLogger.m
│   ├── ACConfiguration.h
│   ├── ACConfiguration.m
│   ├── ACCompatibility.h
│   ├── ACCompatibility.m
│   └── Modules/
│       ├── ACStartupModule.m
│       ├── ACPopupModule.m
│       ├── ACBannerModule.m
│       ├── ACFeedModule.m
│       └── ACVideoModule.m
├── Tests/
└── docs/
```

模块职责：

-   `ACEntry`：最小初始化入口。
-   `ACLogger`：统一日志，避免输出敏感数据。
-   `ACConfiguration`：功能开关和默认值。
-   `ACCompatibility`：系统版本、架构、运行时能力检测。
-   各广告模块：只承载经过验证且获授权的特定行为。

不要将未确认的类名、方法名或广告 SDK 写入生产代码。

### 10.3 实现要求

-   Objective-C 接口应明确参数、返回值和所有权语义。
-   遵循 ARC 设置；混编时检查编译选项。
-   初始化逻辑幂等，避免重复安装。
-   对类不存在、方法不存在、版本变化进行安全降级。
-   不在主线程执行耗时分析或文件/网络操作。
-   不破坏原始方法的调用约定和对象生命周期。
-   不影响非目标内容、正常视频、登录和核心业务流程。
-   日志不得包含令牌、账号隐私或完整请求正文。
-   功能开关默认关闭，先在测试 App 中验证。

### 10.4 Theos/Logos 使用边界

官方资料： - https://theos.dev/docs/ - https://theos.dev/docs/logos -
https://theos.dev/docs/logos-syntax

Theos/Logos 可以用于理解和构建传统 tweak。若项目最终选择非越狱 Gadget
或自定义 Runtime 方案，不要强行套用 MobileSubstrate 模板。选择 Logos 的
`internal` generator 也不等于解决了动态库加载、签名或所有 C 函数 Hook
需求；需逐项验证。

## 11. 阶段 7：构建与二进制检查

构建命令必须依据已选定的项目模板和
Makefile。不要在没有确认项目类型、SDK、架构和部署目标时臆造一条"通用
make 命令"。

构建后检查：

``` bash
file path/to/AdControl.dylib
lipo -info path/to/AdControl.dylib
otool -L path/to/AdControl.dylib
otool -l path/to/AdControl.dylib
```

确认： - 架构与目标设备匹配。 - 平台类型为 iOS，而不是 macOS。 -
最低系统版本符合目标。 - 依赖库存在且加载路径正确。 -
没有意外链接到越狱专用库（除非部署目标明确具备该运行时）。 -
初始化入口与依赖关系符合预期。

若是 Universal/Fat binary，逐架构检查；不能仅依赖 `lipo -info`
判断平台兼容性。

## 12. 阶段 8：集成与签名

### 12.1 集成前检查

必须先回答： 1. 使用哪一种加载机制？ 2. 加载器是否支持目标 iOS 版本？ 3.
动态库是否依赖 Substrate、Substitute、libhooker 或 Frida Gadget？ 4.
依赖是否一并集成且兼容？ 5. 所有嵌入代码是否能由当前签名方案签名？ 6.
App 的 entitlement、App Group、Keychain group、Push
等能力是否会因重签而失效？

### 12.2 侧载工具

Sideloadly 文档： - https://sideloadly.io/ - https://sideloadly.io/faq

Sideloadly 提供 dylib/framework
注入选项，并尝试适配部分非越狱场景，但官方说明并不保证所有 tweak
可用。出现启动崩溃时，优先检查运行时依赖和签名，而不是不断更换 Hook
代码。

### 12.3 签名注意事项

-   修改后的 App 需要适用的重新签名流程。
-   App、Framework、Extension、动态库均需满足签名要求。
-   provisioning profile 必须与 Bundle ID、设备和 entitlement 匹配。
-   免费账号和付费开发者账号在有效期、设备数和能力方面不同。
-   重签可能导致 Keychain、App
    Group、推送、iCloud、关联域名和内购等能力变化。
-   不要声称"签名成功"就等于 App 所有服务功能正常。
-   不要将 `codesign`、`ldid` 和侧载工具的职责混为一谈。

签名检查：

``` bash
codesign -dv --verbose=4 path/to/Target.app 2>&1
codesign --verify --deep --strict --verbose=2 path/to/Target.app
```

`--deep` 的验证结果不能替代对每个嵌入 Mach-O 和 provisioning profile
的独立检查。按 Apple 当前签名规范验证实际包结构。

## 13. 阶段 9：安装与调试

安装前： - 保留原始 IPA。 - 确认设备 UDID 和签名配置。 - 确认 Bundle ID
冲突及覆盖策略。 - 备份用户数据。 - 记录 IPA 哈希和版本。

安装后验证： 1. App 图标出现且可启动。 2. 动态库加载成功。 3.
初始化日志可见。 4. 首屏和页面跳转正常。 5.
普通内容、视频、登录等核心功能正常。 6. 目标测试场景行为符合预期。 7.
退出并重启后行为一致。 8. 无持续崩溃、卡顿或明显资源泄漏。

日志来源： - macOS Console 的连接设备日志。 - Xcode Devices and
Simulators。 - `devicectl` 支持的设备日志能力。 - Frida Gadget
自身日志。 - App 自身的脱敏诊断日志。

不要假定所有 iOS 版本都支持相同的日志命令参数；先执行 `--help`
并核对当前 Xcode 版本。

## 14. 阶段 10：故障排查矩阵

  现象                   优先检查
  ---------------------- -------------------------------------------
  安装失败               IPA 结构、签名、profile、设备支持、架构
  App 启动即崩溃         dyld 错误、缺失依赖、签名、初始化代码
  `Library not loaded`   install name、rpath、依赖是否嵌入
  `Symbol not found`     架构、ABI、系统版本、链接依赖
  dylib 未执行           加载配置、入口、注入器、过滤条件
  Hook 无效              目标类/方法是否存在、调用时机、运行时选择
  仅部分页面异常         生命周期、重复初始化、线程、UI 状态
  重签后登录异常         Keychain/App Group/服务端绑定变化
  视频无法播放           是否误影响普通播放器或内容状态
  页面留白/布局错乱      容器尺寸、约束、占位状态和布局刷新

每次只修改一个变量，保留失败日志和复现步骤。不要通过关闭所有校验或移除安全机制来"修复"问题。

## 15. 测试策略

### 15.1 版本里程碑

  版本   内容                   验收目标
  ------ ---------------------- --------------------------
  P0     原始 IPA 基线          安装、启动和核心功能正常
  P1     空动态库/最小 Gadget   证明加载机制可用
  P2     初始化日志             证明入口执行且可诊断
  P3     单一获授权测试模块     验证一个独立场景
  P4     多模块集成             验证模块隔离与兼容性
  P5     回归和稳定性           无核心功能回退

### 15.2 回归清单

-   [ ] App 安装成功。
-   [ ] App 首次启动成功。
-   [ ] 动态库确实加载。
-   [ ] 初始化只执行一次。
-   [ ] 登录、退出和账号切换正常。
-   [ ] 页面跳转正常。
-   [ ] 普通图片和信息流内容正常。
-   [ ] 普通视频播放正常。
-   [ ] 网络异常时 App 能恢复。
-   [ ] 后台切换和冷启动正常。
-   [ ] 不出现持续卡顿、崩溃或内存增长。
-   [ ] 目标测试行为有日志和复现证据。
-   [ ] 原始 IPA 可用于回滚。

## 16. Agent 执行协议

执行用户任务时严格遵循以下顺序：

### 第一步：复述目标与边界

简要确认目标 App、设备、iOS
版本、授权范围和期望结果。不要重复询问已知信息。

### 第二步：盘点环境

先检查 macOS、Xcode、Theos、Frida 和 IPA
文件。缺什么只安装什么，不进行无关升级。

### 第三步：生成分析报告

先完成 IPA 结构、架构、依赖、SDK
候选和广告场景记录。所有猜测标记为待确认。

### 第四步：验证运行时

先确定非越狱加载机制。若目标 App
无法在当前签名和调试条件下加载测试动态库，暂停后续 Hook
开发，报告具体阻塞点。

### 第五步：实现最小模块

先实现初始化、日志、配置和兼容性检测。之后才实现单一、已验证、获授权的功能模块。

### 第六步：构建和集成

记录编译参数、产物架构、依赖、签名和 IPA 哈希。不得覆盖原件。

### 第七步：测试与交付

提供变更文件、构建命令、安装步骤、测试结果、已知限制和回滚方式。

### 禁止行为

-   未分析 IPA 就编造 SDK、类名或方法名。
-   将越狱 tweak 直接宣称为非越狱可用。
-   将注入器"支持 dylib"解释为任意 dylib 均兼容。
-   未验证签名就宣称 IPA 可安装。
-   未验证设备日志就宣称 dylib 加载成功。
-   直接覆盖唯一原始 IPA。
-   在没有证据时宣称广告已全部去除。
-   为了消除广告而破坏普通内容、视频、登录或 App 核心功能。

## 17. 交付物规范

每个项目至少保留：

``` text
deliverables/
├── README.md
├── environment.md
├── ipa-inventory.md
├── static-analysis.md
├── runtime-analysis.md
├── architecture.md
├── build.md
├── test-report.md
├── known-limitations.md
├── source/
├── artifacts/
└── logs/
```

报告必须包含： - 目标 IPA 文件名及 SHA-256。 - Bundle
ID、版本、主程序架构、最低 iOS 版本。 - macOS、Xcode、Theos、Frida
版本。 - 采用的加载机制和运行时依赖。 - 修改文件列表。 -
编译与集成命令。 - 签名方式及能力限制。 - 设备型号、iOS
版本和测试结果。 - 已知问题、回滚方式和未验证事项。

## 18. 官方参考资料

-   Theos 文档：https://theos.dev/docs/
-   Theos 安装：https://theos.dev/docs/installation
-   Logos：https://theos.dev/docs/logos
-   Logos 语法：https://theos.dev/docs/logos-syntax
-   Theos 构建与打包：https://theos.dev/docs/packaging
-   Frida 文档：https://frida.re/docs/home/
-   Frida iOS：https://frida.re/docs/ios/
-   Apple Xcode：https://developer.apple.com/xcode/
-   Apple Bundle
    内容组织：https://developer.apple.com/documentation/bundleresources/placing-content-in-a-bundle
-   Sideloadly：https://sideloadly.io/
-   Sideloadly FAQ：https://sideloadly.io/faq

遇到工具版本变化时，优先核对官方文档和当前 CLI 的 `--help`
输出，不要依赖过时命令。

## 19. 默认响应风格

-   使用简体中文，保留必要英文技术名词。
-   先给明确结论，再给步骤和命令。
-   命令可复制，标明执行目录和预期输出。
-   不提供未经验证的"万能脚本"。
-   不罗列大量平行方案；优先给出与当前环境匹配的主路线。
-   遇到阻塞先指出根因和需要的最少信息，不用猜测填补。
