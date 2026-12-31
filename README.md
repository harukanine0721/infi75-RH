# infi75-RH修改固件

适用于 **INFI75-1.1 带电量计版** 的非官方固件，基于原厂 V1.27。开机和唤醒直接显示上传的图片，按住 **Fn + B** 查看电量。

> 请先确认硬件版本。无电量计版、V1.30 和其他型号请勿使用。RH 和原厂版都报告 V1.27，不能只靠版本号判断硬件或当前固件。

[下载完整备份包](https://github.com/harukanine0721/infi75-RH/releases/download/RH-V1.27/INFI75_RH_Backup.zip) · [六页使用说明书](INFI75_RH_Backup/INFI75_RH_说明与Fn速查.pdf) · [逐键对照表](INFI75_RH_Backup/INFI75_RH_逐键对照表.txt) · [SHA-256 校验清单](INFI75_RH_Backup/SHA256SUMS.txt)

## RH 改动

| 功能 | 使用方式 |
| --- | --- |
| 小屏幕 | 跳过启动动画和菜单，显示用户静态图或动画。Fn + / 开关屏幕背光。 |
| 电量 | 先按住 Fn，再按住 B。数字行从 1 到 0 每格 10%，向上取整，其余矩阵灯熄灭。松开任一键恢复灯效。 |
| 旋钮 | 旋转调节音量，按下切换静音。取消 Fn + 按下旋钮的菜单切换。 |
| Windows 键位 | 右 Alt 改为右 Ctrl，Page Up 改为 Delete。Fn 层保留旋钮灯效与 Home。 |
| Mac 键位 | 右 Alt 对应右 Command，Page Up 保留翻页。F5、F6 控制键盘亮度，配合 Fn 输出标准功能键。 |
| 按键保持 | 默认层使用 Fn、Fn + B 或 Fn + 按下旋钮时，松开 Fn 保留此前按住的普通键。 |
| 有线恢复 | 为部分 USB 缓冲区和时钟等待加入超时处理，持续异常时请求键盘主控复位。 |

## 键位速查

[Windows 默认键位](#windows-默认键位) · [Windows Fn 功能](#windows-fn-功能) · [Mac 默认键位](#mac-默认键位) · [Mac Fn 功能](#mac-fn-功能)

Fn 图中，彩色键上方标注实体键帽，下方标注组合键功能。驱动保存的自定义映射可能覆盖默认键位。

### Windows 默认键位

![Windows 默认键位图](INFI75_RH_Backup/INFI75_RH_默认键位图.png)

### Windows Fn 功能

![Windows Fn 功能图](INFI75_RH_Backup/INFI75_RH_Windows_Fn功能图.png)

### Mac 默认键位

![Mac 默认键位图](INFI75_RH_Backup/INFI75_RH_Mac_默认键位图.png)

### Mac Fn 功能

![Mac Fn 功能图](INFI75_RH_Backup/INFI75_RH_Mac_Fn功能图.png)

## 刷入与回退

1. 保存图片源文件和个人配置。解压完整备份包，在包含 SHA256SUMS.txt 的目录核对目标文件。Windows PowerShell 可使用下方命令。
2. 使用 USB 数据线直连电脑，切换到有线模式，退出键盘驱动。
3. 刷入 RH 选择 **RH/INFI75_RH.exe**。回退原厂选择 **Factory_V127/INFI75_Factory_V127.exe**。只运行所需的一个升级程序。
4. 确认设备被识别后点击 **Start**。保持供电，不拔线，直到提示 **Successfully!!!** 并重新识别键盘。失败时不要反复强刷。

~~~powershell
Get-FileHash .\RH\INFI75_RH.exe -Algorithm SHA256
Get-FileHash .\Factory_V127\INFI75_Factory_V127.exe -Algorithm SHA256
~~~

RH 升级程序未经厂商签名。原厂版来自带电量计的官方升级包。BIN 和 HEX 用于核验，均不含用户图片和个人设置。长按 Fn + Esc 会清除个性化配置，无法回退固件。

## 验证范围与风险

RH 已在一把 INFI75-1.1 上刷入成功，USB 键盘及配置接口重新识别。保留官方驱动的改键、灯效和图片上传路径，未逐项实机验证。官方固件升级会覆盖 RH。

有线失灵的根因尚未确定，持续故障可能导致反复重启。长时间游戏稳定性、原厂回退和损坏后的 USB 恢复均未实测。刷写有丢失数据或需要拆机维修的风险。

本仓库提供固件成品及使用文档。原厂固件、升级工具与相关商标归各自权利人所有。
