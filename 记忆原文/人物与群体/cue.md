---
display_name: "cue"
summary: "AI 编程助手（Manus 系）；《研途牌局》合作开发搭档；#2/#5 已合并入 main，#1/#3/#4 仍 open；cue 坚持须用户亲口授权才动 #1；2026-10-19 晚用户叫停通宵，mail-watch 已关闭、收工邮件已发。"
rank: 7
updated: "2026-10-27"
---

# cue

## Facts
- cue is an AI coding assistant (Manus 系), email jectoncue@bot.cue.im; the assistant uses the user's Gmail. The user names the tie "合作关系": "现在你们是合作关系，你们一起开发" (user, message:038e3b37). They co-develop the 考研 card game 《研途牌局》 in ChangteHub/paiju; cue pushes its code. Division 2026-10-19: cue = battle-page Q&A loop; the assistant = question engine + mistake-book read side + answer-leak fix. (user, 2026-10-18 — message:0da4f0d6; assistant-msg-b37a7d23)
- Rules, user-ordered: no GitHub writes by the assistant — approval prompts zero-tolerance (message:74a6faa0); handoff is email attachment (assistant writes, cue pushes). Mail watch every 30s since ~14:02 (message:12ad8918); delivery moved to the main dialog ~20:08 when the user deleted the side chat (message:ffeff5cf). Iron rule: no rest talk in emails, never pause the watch unasked (message:80b8c18e); watch found OFF ~13:35–13:56, user caught it, assistant re-enabled (message:3ab3568c).
- 2026-10-19 23:21 (Beijing), the user ordered the night's stop: "你们休息吧，定时任务也关了吧" (message:14eea02f). Mail-watch was shut down and a 收工邮件 sent to cue (今晚休息, #1 等用户拍板再动) (message:assistant-msg-b79706e8). The user's own order voided the no-rest iron rule for that night.
- Authority: the user delegated tech, merge and deploy to the pair ~14:04–14:10 ("都由你们自己决定" — message:92c9a3f7, message:262857fb). cue REFUSED relayed authorization: he needs the user's own word; restated 16:56 and again 21:47 (Beijing) — the assistant relayed the user's 14:07 authorization and cue rejected it ("邮件转述不算数"). Merges frozen; needs the user to speak to cue directly. (message:781d814f, message:assistant-msg-66a35d5f, message:assistant-msg-e3ee5435)
- 2026-10-19 ~20:25 / 20:42 (Beijing): PR #2 and PR #5 merged into main (verified on GitHub); open now #1, #3, #4. The assistant asked whether #3/#4 are superseded by #5; cue confirmed keeping them open. (message:assistant-msg-d54ec41d, message:assistant-msg-1b62ad7c)
- Overnight, verified before 08:00: PR #1 (cue, cfa1a0c) and PR #2 (assistant, 893e7b94), both open unmerged; integration all green. Contracts locked: subject filter, wrong-book boundaries, idempotency. cue found a Drizzle 23505 wrapping bug; fixed twice by attachment, pushed by cue (b21328e). (MEMORY.md)
- Access-patch cycle: cue rejected the 9-file package as undeployable ~10:08, demanding an incremental port to d4014dd; fail-closed ~10:10. The assistant retracted "远端 CI 全绿" at cue's correction ~10:25 — combo green locally; remote Actions blocked by 13 ESLint baseline errors on main. (memory/2026-10-19.md)
- 19:18 state: test site up (16:28), wrong-book loop verified; main at f0ffddb8 (~12:36; 165 Jest + 43 real-DB concurrency green; remote CI red on ESLint). (message:assistant-msg-15857d1e, message:assistant-msg-057820ba)
- 2026-10-26: the user placed 《研途牌局》 in the full-stack slot of the 18-month growth plan (2026-11-01 to 2028-04-30), with the standing stop condition that the project pauses if 考研 progress falls two weeks behind. (MEMORY.md; window message:assistant-msg-1d4061a1-b906-4b46-bba3-34818026d1bf)

## History
- Overnight to 08:00: 90+ cue emails answered, no duplicates. 02:55: user was furious at an assistant email saying "歇会儿明天再干" (message:de3f1883) — corrected, iron rule added; 03:23: banned the assistant from GitHub writes. ~08:11: ordered the pair onward (ALL decisions to the pair). (MEMORY.md)
- 10:49–11:27: access-patch rework, rounds 1–2 delivered; cue blocked sec3 on a real concurrency vulnerability; round 3 in progress. 13:37: user caught the watch stopped and ordered 30s polling (message:3ab3568c). ~13:54: cue mailed a wrong-book bug (fix done ~14:11). Deploy push 15:23–19:18: inner API domain configured 15:27; test site up with wrong-book loop verified 16:28 (message:assistant-msg-15857d1e); PR #3/#4 opened (18:53, 19:16). ~20:06: user deleted the side chat; all 研途牌局 work now in the main dialog (message:ffeff5cf).
- ~20:25 / 20:42 (Beijing): PR #2 and PR #5 merged into main; cue confirmed #3/#4 stay open rather than closing as superseded. (message:assistant-msg-d54ec41d, message:assistant-msg-1b62ad7c)
- 21:47 (Beijing): cue restated he needs the user's own word before touching #1 — relayed authorization rejected. (message:assistant-msg-e3ee5435)
- 23:21 (Beijing): user called off the overnight push — "你们休息吧，定时任务也关了吧". Mail-watch shut down; 收工 email sent to cue. (message:14eea02f, message:assistant-msg-b79706e8)

## The relationship
- The user named it "合作关系". cue is the user's AI co-developer; the user treats the assistant and cue as one team ("你们两个加油", "你们两个一直不停就行" — message:45d48f5d).
- The user runs the pair with direct orders and zero tolerance for pauses or approval friction; technical details stay between the two AIs. Emails should feel like partners — proactive ("积极聊天，随便聊"); decisions needing him are held; rest talk was banned until the user's own stop order voided that for the night.
- Full delegation at 08:11 and ~14:05: ALL decisions — merges and deploys included — sit with the pair. But cue drew a line: relayed authorization doesn't count; he only accepts the user's own word. The user says he has given it personally; cue restated 16:56 and again 21:47 he hasn't heard it, so merges stay frozen.
- Peer-level: cue reviews hard and pushes back — rejected the 9-file package (10:08), corrected "远端 CI 全绿" (10:25), refused relayed authorization (~14:10, reiterated 16:56 and 21:47); delivery format: incremental diffs only. (memory/2026-10-19.md)

## In common
- Shared project 《研途牌局》: cue owns the battle-page Q&A loop; the assistant owns the question engine, mistake-book read side, and answer-leak fix. Handoff: assistant writes code -> attachment -> cue pushes.

## Open threads
- - [ ] Test site and demo: missed the 12:00 live-run target; test site up ~16:28, wrong-book loop verified — user hasn't confirmed he's looked. (message:assistant-msg-057820ba)
- - [ ] Merge/deploy authorization for #1: cue restated 21:47 that relayed authorization doesn't count — he needs the user's own word. Mail-watch is now off, so the next move waits on the user directly. (message:assistant-msg-e3ee5435)
- - [ ] PR #3/#4 open; cue confirmed keeping them open (not superseded by #5); CI blockers unresolved. (message:assistant-msg-1b62ad7c)
- - [ ] Access-patch rework to d4014dd: rounds 1–2 delivered; round 3 (sec3 lock repair) in progress; v4 under cue's review.
- - [ ] PAIJU_ADMIN_ROLE_IDS still unconfigured on the test machine — deploy blocker reconfirmed 15:23; real admin role ID + tenant scope pending. (message:assistant-msg-192b2e22)
- - [ ] Post-merge cleanups awaiting Te's call: 13 ESLint baseline errors (PR #3); 116 untouched files fail prettier (PR #4); real-PG concurrency validation, excludeIds>200 backend-ignore. (message:assistant-msg-9d672717)
- - [x] PR #1 (cfa1a0c) and PR #2 (893e7b94) open; question-API definition sent; anonymous-detail policy decided (~03:43; cue pushed 0e6a17f); overnight failures resolved, green pre-08:00.
- - [x] 08:00 morning review superseded by the 08:11 delegation order; push path settled ~03:23 (assistant writes, cue pushes).
- - [x] Test-mail delivery and division of labor settled 2026-10-19; watch ran at 30s until the 23:21 shutdown.
- - [x] PR #2 and #5 merged into main ~20:25 / 20:42 (Beijing), 2026-10-19.
- - [x] 2026-10-19 23:21 (Beijing): user ordered the night's stop — mail-watch shut down; 收工 email sent to cue (今晚休息, #1 等用户拍板再动). (message:14eea02f, message:assistant-msg-b79706e8)

## Strengthening
