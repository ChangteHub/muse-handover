# TOOLS.md - Local Notes

Short, durable notes that make external tools work reliably in this
particular setup: device nicknames, host aliases, preferred voices, and
environment-specific quirks. Skills describe how tools work in general; this
file holds only what is unique here. Leave it empty until there is something
worth recording.

## Blender
- Installed 2026-09-30: Blender 5.2.2 LTS, portable tarball at `~/apps/blender` (symlink to `blender-5.2.2-linux-x64`). Runs headless: `~/apps/blender/blender --background --python-expr "..."`. No root needed, survives VM restarts (lives in home dir).

## Te 的 Ubuntu 远程（2026-10-26）
- SSH：`~/workspace/tools/te-ssh.sh '命令'`（经 ts-connect.py 走 Tailscale 隧道代理，必须显式 -i /home/hatch/.ssh/id_ed25519）
- 看屏幕：远程跑 portal 截图脚本 te-shot.py（会话环境变量 DISPLAY=:0 等），用户在笔记本上点确认后图存 ~/图片/Screenshot-N.png，再 scp 取回。GNOME 的 Shell 截图接口被系统拒绝，只能走 portal+用户点击这条路。
- Blur My Shell 的 dash-to-dock 部件与 Dash2Dock Lite 冲突会卡 Dock（2026-11-04 已断根）：dconf 里 blur-my-shell/dash-to-dock/blur=false，只关这一个部件，其余模糊保留；BMS 已升至 v77。
