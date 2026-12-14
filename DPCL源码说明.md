# DPCL 启动器源码

DPCL 是基于 **Plain Craft Launcher 2（PCL2）** 二次定制的 Minecraft 启动器，本目录为完整源码工程。

## 目录结构

解决方案 `DPCL.sln` 共包含 4 个工程：

| 目录 | 工程 | 语言 | 目标框架 | 说明 |
| --- | --- | --- | --- | --- |
| `DPCL\` | DPCL | VB.NET + WPF | .NET Framework 4.8 | 主工程，界面、页面、交互逻辑 |
| `PCLCS\` | PCLCS | C# | .NET Framework 4.8 | 启动器与原版相关辅助库 |
| `MeloongCore\Shared\` | MeloongCore | C# | .NET Standard 2.0 | 核心基础库 |
| `MeloongCore\Wpf\` | MeloongCore.Wpf | C# | .NET Framework 4.8 | WPF 扩展控件库 |

其他内容：

- `DPCL\Resources\`：第三方依赖 DLL（CacheCow、NAudio、Newtonsoft.Json、Ookii.Dialogs.Wpf、Imazen.WebP、ThrottleDebounce、System.Net.Http.Formatting 等）及字体、帮助包、安装器占位 jar。
- `tools\`：改名 / 打补丁 / 去签名等辅助脚本与小工具（`vbcwrap` 编译代理、`memtest`）。
- `fix_paths.py`、`fix_paths2.py`：历史路径适配补丁脚本。
- `icon_dpcl.ico`、`icon_src.png`：启动器图标源文件。

## 编译环境

- Windows 10 / 11 64 位
- Visual Studio 2022（或带 .NET Framework 4.8 开发工具集的 MSBuild）
- .NET Framework 4.8 目标包

## 编译步骤

1. 解压本压缩包，保持目录结构不变。
2. 用 Visual Studio 打开 `DPCL.sln`。
3. 配置选 `Release`（或 `Debug`），平台 `Any CPU`。
4. 「生成解决方案」。解决方案会先构建 `MeloongCore`、`MeloongCore.Wpf`、`PCLCS` 三个类库，再编译主工程。
5. 编译产物输出在主工程的 `bin\Release\`（或 `bin\Debug\`）目录，程序集名为 `DPCL.exe`。

命令行 MSBuild 示例：

```powershell
msbuild DPCL.sln /p:Configuration=Release /p:Platform="Any CPU"
```

## 编译后处理（patch → strip → 重签）

直接编译出的 `DPCL.exe` 在分发包中还需要经过以下后处理：

1. **去旧签名**：运行 `tools\strip_signature.py <DPCL.exe>`，清除 PE 头中的安全目录（原有数字签名）。
2. **修正原始文件名资源**：运行 `tools\fix_original_name.py <DPCL.exe>`，把版本资源里的 `OriginalFilename` 改回 `PCL.exe`；加第二参数 `check` 可只校验不写入。
3. **重新签名**：按发布要求对处理后的可执行文件重新做数字签名。

> 注意：后处理脚本依赖 Python 3；`tools\` 下的 `.txt` 为历史扫描 / 替换日志，不参与编译。

## 版权与鸣谢

- 本工程派生自 Plain Craft Launcher 2，原作者与相关 License 条款保留在 `MeloongCore\LICENSE.txt` 及源码注释中。
- 回声洞彩蛋、原作者署名等内容按上游原样保留。
- 二次定制：DPCL。
