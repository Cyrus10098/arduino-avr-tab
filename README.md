# AVR Tab

[English](#english)

在 Arduino IDE 的 `.ino` 草图里输入 `del`，按 **Tab**，就能在光标下方选择 `delay` 或 `delayMicroseconds`。用 **↑ / ↓** 移动，按 **Enter** 或 **空格** 插入代码。默认参数会自动选中，直接输入新值即可。

**[下载 Windows 安装器（EXE）](https://github.com/Cyrus10098/arduino-avr-tab/raw/refs/heads/main/AVR-Tab-Setup-1.3.0.exe)** · [手动安装包（VSIX）](https://github.com/Cyrus10098/arduino-avr-tab/raw/refs/heads/main/avr-tab-1.3.0.vsix)

已在 Windows、Arduino IDE 2.3.11、Arduino AVR Boards 1.8.6 和 Uno 配置下测试。插件离线运行，无需 API Key。

## v1.3.0 引脚提示和自动编译

在草图中声明 `const uint8_t ledPin = 13;`，在 `setup()` 中输入英文半角的 `pinMode(`。选择 `ledPin` 后输入逗号，列表会优先显示 `INPUT`、`OUTPUT`、`INPUT_PULLUP`。插件从当前文件光标上方的整数声明和宏中推测引脚，可能包含普通整数变量。IDE 自带建议也会出现在列表中。

在 .ino 编辑区按 **Ctrl + Tab** 打开菜单，可切换功能总开关、自动编译、编译板型或查看日志。插件启用时，此快捷键用于菜单。

- 默认开启自动编译，默认板型为 **Uno**。板型独立于 IDE，请按实际开发板选择。
- 打开草图或停止编辑约 1.2 秒后，插件调用本地 Arduino CLI 编译临时副本。编译完成后，当前文件中能定位的错误会标红。只编译，不烧录。
- 适用于 Windows 标准安装路径和已安装的 Arduino AVR Boards。复杂项目的额外文件、板型参数或自定义构建配置可能与 IDE 不同。请仅打开可信项目，或先关闭自动编译。

## 连续补全

输入 **con**，按 **Tab**，选择标有 AVR Tab 的 **const**，按回车或空格。类型列表会自动展开，再按回车即可得到 `const uint8_t`。也可用方向键选择其他类型。列表打开时按 **Tab** 只收起列表，保留已有代码。

## Windows 安装器

退出 Arduino IDE，运行 `AVR-Tab-Setup-1.3.0.exe`，确认目标文件夹或点击「浏览」手动选择，再点击「安装」。重启 IDE 后，在 `loop()` 内输入 `del` 并按 Tab。

建议保留默认路径 `%USERPROFILE%\.arduinoIDE\plugins`。选择其他目录时 IDE 可能无法加载插件。安装器内置 VSIX，替换旧版 1.0.0、1.1.0、1.2.0 或内容不同的同名文件时会在原目录保留 `.bak` 备份。

此 EXE 未进行数字签名。SHA-256 校验值为 `D2BB1DAD34D600D90721EC7AD723F0880B9B1CAA501111C972A6239E22371078`。

## 手动安装与更新（VSIX）

1. 完全退出 Arduino IDE，下载上方的 `.vsix` 文件，保持原样，无需解压。
2. 在 Windows 文件资源管理器地址栏输入 `%USERPROFILE%\.arduinoIDE`，打开或新建 `plugins` 文件夹。
3. 移出旧版 AVR Tab，把 `avr-tab-1.3.0.vsix` 放入 `plugins`。
4. 重新打开 IDE，在 `loop()` 内输入 `del`，按 Tab 试用。

卸载时退出 IDE，移出该文件，再启动 IDE。

## 常用示例

| 输入 | 选择插件建议后插入 |
| --- | --- |
| `del` | `delay(1000);` 或 `delayMicroseconds(10);` |
| `pm` | `pinMode(LED_BUILTIN, OUTPUT);` |
| `dw` | `digitalWrite(LED_BUILTIN, HIGH);` |
| `ar` | `analogRead(A0)` |
| `spl` | `Serial.println("Hello");` |
| `timer` | 基于 `millis()` 的非阻塞定时判断 |
| `led` | 完整闪灯草图，适合空文件 |

按 **Ctrl + Alt + J** 浏览全部 30 个模板。插入后用 Tab 和 Shift + Tab 切换参数，Esc 退出。请根据接线调整引脚和参数。

插件按缩写和函数名中的连续字符匹配，忽略大小写。列表也包含 IDE 自带建议，看到同名项时，选择标有 **AVR Tab** 的一项可插入默认参数。列表关闭时空格照常输入，空白行上的 Tab 用于缩进。

---

## English

AVR Tab adds offline code completion to Arduino IDE. In an `.ino` sketch, type `del` and press **Tab** to see suggestions below the cursor. Use **↑ / ↓** to choose `delay` or `delayMicroseconds`, then press **Enter** or **Space**. The default argument is already selected, so you can type a new value immediately.

**[Download the Windows installer (EXE)](https://github.com/Cyrus10098/arduino-avr-tab/raw/refs/heads/main/AVR-Tab-Setup-1.3.0.exe)** · [Download the extension (VSIX)](https://github.com/Cyrus10098/arduino-avr-tab/raw/refs/heads/main/avr-tab-1.3.0.vsix)

Tested on Windows with Arduino IDE 2.3.11, Arduino AVR Boards 1.8.6, and the Arduino Uno board selected. No API key is required.

### Pin suggestions and automatic compilation in v1.3.0

Declare `const uint8_t ledPin = 13;` above `setup()`. Inside `setup()`, type `pinMode(`, select `ledPin`, then type a comma. The first three suggestions are `INPUT`, `OUTPUT`, and `INPUT_PULLUP`. AVR Tab infers pin names from integer declarations and macros above the cursor in the current file. Ordinary integers and IDE suggestions may also appear.

Press **Ctrl + Tab** in the .ino editor to toggle AVR Tab or automatic compilation, choose a board, or view the compiler log. This shortcut opens the menu in place of tab switching.

- Automatic compilation is on by default. The board defaults to **Uno** and is independent of the IDE board selector.
- When you open a sketch or pause typing for about 1.2 seconds, the local Arduino CLI builds a temporary copy. Errors with a location in the active file appear in red after compilation. No firmware is uploaded.
- Requires a standard Windows IDE installation and Arduino AVR Boards. Extra files, board options, and custom build settings may differ from the IDE build. Only open trusted projects or turn automatic compilation off first.

### Chained completion

Type **con**, press **Tab**, and choose **const** marked AVR Tab. Press Enter or Space to open the type list automatically. Press Enter again for `const uint8_t`, or use the arrow keys to choose another type. Press **Tab** while the list is open to dismiss it without inserting anything.

### Windows installer

1. Close all Arduino IDE windows and run `AVR-Tab-Setup-1.3.0.exe`.
2. Keep the default folder, `%USERPROFILE%\.arduinoIDE\plugins`, or click **浏览** (Browse) to choose another folder. Arduino IDE may fail to load the extension from a custom folder.
3. Click **安装** (Install). Reopen Arduino IDE, type `del` inside `loop()`, and press **Tab**.

The installer includes the VSIX file. Before replacing version 1.0.0, version 1.1.0, version 1.2.0, or a different file with the same name, it saves a `.bak` copy in the same folder.

The installer is unsigned. Its SHA-256 checksum is `D2BB1DAD34D600D90721EC7AD723F0880B9B1CAA501111C972A6239E22371078`.

### Manual installation and updates (VSIX)

1. Close Arduino IDE and download the VSIX file above. Leave it zipped.
2. Enter `%USERPROFILE%\.arduinoIDE` in the Windows File Explorer address bar. Open the `plugins` folder or create it if it does not exist.
3. Move any older AVR Tab package out of that folder, then copy `avr-tab-1.3.0.vsix` into it.
4. Reopen Arduino IDE, type `del` inside `loop()`, and press **Tab**.

To uninstall, close Arduino IDE, move the VSIX file out of the plugins folder, and restart the IDE.

### Examples

| Type | Inserted code or snippet |
| --- | --- |
| `del` | `delay(1000);` or `delayMicroseconds(10);` |
| `pm` | `pinMode(LED_BUILTIN, OUTPUT);` |
| `dw` | `digitalWrite(LED_BUILTIN, HIGH);` |
| `ar` | `analogRead(A0)` |
| `spl` | `Serial.println("Hello");` |
| `timer` | A non-blocking timer using `millis()` |
| `led` | A complete LED blink sketch for an empty file |

Press **Ctrl + Alt + J** to browse all 30 snippets. After inserting a snippet, use **Tab** and **Shift + Tab** to move between placeholders. Press **Esc** to finish. Adjust pin numbers and arguments to match your wiring.

AVR Tab matches abbreviations and any consecutive letters in a function name, regardless of case. The list also includes suggestions from Arduino IDE. If a name appears twice, choose the entry marked **AVR Tab** to insert default arguments. When the list is closed, Space works normally and Tab indents blank lines.

[返回中文介绍](#avr-tab)


