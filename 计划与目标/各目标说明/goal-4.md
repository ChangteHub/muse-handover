# 微信接入桥

Goal ID: goal_d740e0787082
Goal slug: goal-4

## Description
2026-10-23 用户要求把个人微信经腾讯官方 iLink（ClawBot）网关桥接到 Muse。桥程序以 systemd 常驻服务跑在本机，经扫码授权的机器人账号收发微信私聊消息，另有收件箱检查机制自动唤醒回复。登录会话过期后需重新扫码，属持续运维事项。
