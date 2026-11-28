# DarkSwitch

给 Windows 桌面加一枚深色开关。点一下进入临时深色，再点一下取回切换前的配色。比如原来是**任务栏深色、应用浅色**，恢复时仍会回到这个组合。

[**下载 DarkSwitch.exe（Windows x64）**](https://github.com/Zezerian/DarkSwitch/releases/latest/download/DarkSwitch.exe) · [查看版本说明](https://github.com/Zezerian/DarkSwitch/releases)

<img src="assets/switch-states.png" alt="DarkSwitch 的太阳键面、月亮键面和侧边把手" width="374">

## 下载后怎么用

1. 下载 `DarkSwitch.exe`，双击运行。单文件运行，无需安装。
2. 回到桌面，点击屏幕右侧的圆键，进入临时深色。再次点击，恢复原来的系统和应用配色。
3. 按住圆键拖动可以调整位置。打开其他窗口后，按钮会隐藏。按 `Win+D` 回到桌面即可找回。

## 按钮与托盘

| 日月键面切换 | 收进屏幕侧边 |
| :---: | :---: |
| <img src="assets/switch-preview.gif" alt="太阳键面渐变为月亮，再恢复为太阳" width="200"> | <img src="assets/edge-grip.png" alt="按钮收起后留在屏幕边缘的窄把手" height="58"> |
| 日月图案随切换状态变化。 | 鼠标离开后，按钮收起。悬停或点击把手即可展开。 |

右键点击任务栏通知区域的 DarkSwitch 图标，可以**切换或恢复配色、显示按钮、打开 Windows 颜色设置、开启登录自启**。登录自启默认关闭。使用键盘时，按 `Win+B` 选中托盘图标，再按 `Shift+F10` 打开菜单。

## 更新提醒

DarkSwitch 运行时会在后台检查新版。同一版本只自动提醒一次。点击通知或托盘菜单里的「下载新版」即可打开发布页，也可以在托盘手动检查或关闭自动检查。

升级时从托盘退出旧版，将下载的新版 EXE 覆盖到原位置，再重新打开。沿用原路径即可保留登录自启入口。

## 系统和浏览器

公开下载提供 Windows x64 单文件版，已在 Windows 11 x64 验证。浏览器要同步切换时，请在 Chrome、Edge 或 Firefox 的外观设置中选择跟随系统。独立设置了配色的网站，可以在站点内开启「跟随系统」。

如果要移除 DarkSwitch，可先用托盘菜单恢复原配色并关闭登录自启，再退出程序并删除 EXE。
