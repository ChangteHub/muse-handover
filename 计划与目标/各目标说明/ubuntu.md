# Ubuntu 连接与全面优化

Goal ID: goal_c5d61f7541b5
Goal slug: ubuntu

## Description
明天连接用户的 Ubuntu 系统，做一次彻底的全面优化。目标是把系统整得明明白白，不留问题。

## 2026-10-26 17:02 三项保护层优化完成（用户批准）

- Timeshift 自动计划：schedule_weekly=true、count_weekly=2（/etc/timeshift/timeshift.json，备份 .bak-20261026）；包未自带触发器，补 /etc/cron.d/timeshift 每小时 timeshift --check；cron active。
- SSH 只留密钥：/etc/ssh/sshd_config.d/01-key-only.conf（PasswordAuthentication no、KbdInteractive no），sshd -T 校验通过、服务 reload 后新连接实测密钥登录正常。
- swappiness 60→15：/etc/sysctl.d/99-swappiness.conf + sysctl 即时生效。（注意：sudo -S + 管道写文件又被坑一次，swappiness 文件首写为空、已用临时文件+cp 重写并验内容——sudo -S 场景下写文件一律先落 /tmp 再 sudo cp。）
- keyd（输入法）：源码编译 v2.6.0 装好，/etc/keyd/default.conf 单 Shift 点按发 C-space；用户 16:55 实测可用；服务 enabled 持久。
- 显卡模式查实 on-demand（最优），未动。

## 2026-10-26 17:23 开发环境全量测试（用户要求）

- 桌面建 ~/桌面/开发环境测试-2026-10-26/，13 项实测全过：gcc/g++ 编译运行、make、cmake（3.28）、gdb 断点求值、Python+venv+pip 直连装包、git 提交、VS Code 本体、CLion 自带 cmake/gdb、OpenCode 本体在位。报告 = 该文件夹内 测试报告.md 与 结果汇总.txt。
- 测试前补装三件标准件：python3-pip、python3-venv、cmake（原缺失：pip/venv 不存在、cmake 仅 CLion 自带）。
- 现状注意：VS Code 扩展 0 个（用它写 C 需装 C/C++ 扩展包；或用 CLion 全套）；未装 Node/Java/Go/Rust/ARM 工具链（计划外或 STM32 阶段才需要）。
