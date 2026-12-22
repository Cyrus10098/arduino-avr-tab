# AVR Tab

在 Arduino IDE 的 `.ino` 草图里输入 `del`，按 **Tab**，就能在光标下方选择 `delay` 或 `delayMicroseconds`。用 **↑ / ↓** 移动，按 **Enter** 或 **空格** 插入代码。默认参数会自动选中，直接输入新值即可。

**[下载 Windows 安装器（EXE）](https://github.com/Cyrus10098/arduino-avr-tab/raw/refs/heads/main/AVR-Tab-Setup-1.1.0.exe)** · [手动安装包（VSIX）](https://github.com/Cyrus10098/arduino-avr-tab/raw/refs/heads/main/avr-tab-1.1.0.vsix)

已在 Windows、Arduino IDE 2.3.11、Arduino AVR Boards 1.8.6 和 Uno 配置下测试。插件离线运行，无需 API Key。

## Windows 安装器

退出 Arduino IDE，运行 `AVR-Tab-Setup-1.1.0.exe`，确认目标文件夹或点击「浏览」手动选择，再点击「安装」。重启 IDE 后，在 `loop()` 内输入 `del` 并按 Tab。

建议保留默认路径 `%USERPROFILE%\.arduinoIDE\plugins`。选择其他目录时 IDE 可能无法加载插件。安装器内置 VSIX，替换旧版 1.0.0 或内容不同的同名文件时会在原目录保留 `.bak` 备份。

此 EXE 未进行数字签名。SHA-256 校验值为 `3168067C999FF575D72E06743A47E6CA48F68C295F176C1972091C7C8FEF6D5B`。

## 手动安装与更新（VSIX）

1. 完全退出 Arduino IDE，下载上方的 `.vsix` 文件，保持原样，无需解压。
2. 在 Windows 文件资源管理器地址栏输入 `%USERPROFILE%\.arduinoIDE`，打开或新建 `plugins` 文件夹。
3. 移出旧版 AVR Tab，把 `avr-tab-1.1.0.vsix` 放入 `plugins`。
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

