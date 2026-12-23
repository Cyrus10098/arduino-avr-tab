# AVR Tab

[English](#english)

在 Arduino IDE 的 `.ino` 草图里输入 `del`，按 **Tab**，就能在光标下方选择 `delay` 或 `delayMicroseconds`。用 **↑ / ↓** 移动，按 **Enter** 或 **空格** 插入代码。默认参数会自动选中，直接输入新值即可。

**[下载 Windows 安装器（EXE）](https://github.com/Cyrus10098/arduino-avr-tab/raw/refs/heads/main/AVR-Tab-Setup-1.2.0.exe)** · [手动安装包（VSIX）](https://github.com/Cyrus10098/arduino-avr-tab/raw/refs/heads/main/avr-tab-1.2.0.vsix)

已在 Windows、Arduino IDE 2.3.11、Arduino AVR Boards 1.8.6 和 Uno 配置下测试。插件离线运行，无需 API Key。

## v1.2.0 连续补全

输入 **con**，按 **Tab**，选择标有 AVR Tab 的 **const**，按回车或空格。类型列表会自动展开，再按回车即可得到 `const uint8_t`。也可用方向键选择其他类型。列表打开时按 **Tab** 只收起列表，保留已有代码。

## Windows 安装器

退出 Arduino IDE，运行 `AVR-Tab-Setup-1.2.0.exe`，确认目标文件夹或点击「浏览」手动选择，再点击「安装」。重启 IDE 后，在 `loop()` 内输入 `del` 并按 Tab。

建议保留默认路径 `%USERPROFILE%\.arduinoIDE\plugins`。选择其他目录时 IDE 可能无法加载插件。安装器内置 VSIX，替换旧版 1.0.0 或 1.1.0 或内容不同的同名文件时会在原目录保留 `.bak` 备份。

此 EXE 未进行数字签名。SHA-256 校验值为 `D019C08D0A6EA812704F86C74EF4B807AF254A7FCCA13F25334D67F10DC8C163`。

## 手动安装与更新（VSIX）

1. 完全退出 Arduino IDE，下载上方的 `.vsix` 文件，保持原样，无需解压。
2. 在 Windows 文件资源管理器地址栏输入 `%USERPROFILE%\.arduinoIDE`，打开或新建 `plugins` 文件夹。
3. 移出旧版 AVR Tab，把 `avr-tab-1.2.0.vsix` 放入 `plugins`。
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

**[Download the Windows installer (EXE)](https://github.com/Cyrus10098/arduino-avr-tab/raw/refs/heads/main/AVR-Tab-Setup-1.2.0.exe)** · [Download the extension (VSIX)](https://github.com/Cyrus10098/arduino-avr-tab/raw/refs/heads/main/avr-tab-1.2.0.vsix)

Tested on Windows with Arduino IDE 2.3.11, Arduino AVR Boards 1.8.6, and the Arduino Uno board selected. No API key is required.

### Chained completion in v1.2.0

Type **con**, press **Tab**, and choose **const** marked AVR Tab. Press Enter or Space to open the type list automatically. Press Enter again for `const uint8_t`, or use the arrow keys to choose another type. Press **Tab** while the list is open to dismiss it without inserting anything.

### Windows installer

1. Close all Arduino IDE windows and run `AVR-Tab-Setup-1.2.0.exe`.
2. Keep the default folder, `%USERPROFILE%\.arduinoIDE\plugins`, or click **浏览** (Browse) to choose another folder. Arduino IDE may fail to load the extension from a custom folder.
3. Click **安装** (Install). Reopen Arduino IDE, type `del` inside `loop()`, and press **Tab**.

The installer includes the VSIX file. Before replacing version 1.0.0, version 1.1.0, or a different file with the same name, it saves a `.bak` copy in the same folder.

The installer is unsigned. Its SHA-256 checksum is `D019C08D0A6EA812704F86C74EF4B807AF254A7FCCA13F25334D67F10DC8C163`.

### Manual installation and updates (VSIX)

1. Close Arduino IDE and download the VSIX file above. Leave it zipped.
2. Enter `%USERPROFILE%\.arduinoIDE` in the Windows File Explorer address bar. Open the `plugins` folder or create it if it does not exist.
3. Move any older AVR Tab package out of that folder, then copy `avr-tab-1.2.0.vsix` into it.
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

