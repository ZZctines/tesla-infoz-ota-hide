# 关闭 OTA / 屏蔽更新弹窗与图标

适用固件：Tesla INFOZ 2026.26.200.11（x86_64）

## 作用

拒绝 OTA 安装门控（canUpdate 返回 0），并屏蔽更新弹窗与状态栏更新图标。

## 改动项

| 函数 / 位置 | 作用 |
|---|---|
| SoftwareInstallPopup::canUpdate() 入口 `xor eax,eax; ret` | 唯一门控点恒返回 0（拒绝），挡住倒计时与 gostaged；`kickOffInstall` 不改。 |
| 屏蔽更新弹窗与图标 3 处 | ScheduleStatusBarItem::updateAvailableChanged / SoftwareUpdateStatusItem::updateIcon / SoftwareUpdateManager::gearChanged：状态表达式强制 0 或直接 ret。 |

## 涉及文件与服务

- 文件：`/usr/tesla/UI/lib/libQtCarGUI.so.1.0.0`（副本 `/var/car-menu/libGUI.patch`）
- 服务：`sv restart qtcar`

## 安装（实车，root）

```bash
export PATH=/bin:/usr/bin:/sbin:/usr/sbin:/usr/local/bin
# 变量（按需）
# 详见 patches.txt 里的逐条 dd 命令（需要副本存在）
# 1) 若副本不存在先复制：cp -f <原库> <副本> && chmod 644 <副本>
# 2) 按 patches.txt 逐条执行 dd（每条带 od 校验）
# 3) 挂载：umount -l <原路径>; mount --bind <副本> <原路径>;
#          mount -o remount,bind,exec,nosuid,nodev <原路径>
# 4) 重启：`sv restart qtcar`
```

## 回退

```bash
# umount -l <原路径> && 重启服务（恢复原厂）；或用原字节 dd 写回副本
```

## 说明

- 只改 `/var/car-menu/*.patch` 副本 + bind，不动 `/usr` 原件；重启/断电后挂载消失。
- 完整逐条命令见 `patches.txt`（每项带原字节 od 校验与 dd 写入）。
- 该文件由《改动大全-实车执行-2026-12-23.txt》按项目拆出，保持原偏移与字节。
