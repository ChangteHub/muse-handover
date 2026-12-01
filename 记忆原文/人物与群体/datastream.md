---
display_name: "Datastream"
summary: "YouTube 创作者；用户照其《I Turned my Linux into MacOS》教程把 Ubuntu 桌面美化成 macOS 风格，2026-10-26 对照该视频核对了实际装机、确认主题仓库仍在更新且本地为最新版，并解决了双 Dock 冲突。"
rank: 11
updated: "2026-10-26"
---

# Datastream

## Facts
- Datastream is a YouTube creator whose video 《I Turned my Linux into MacOS》 the user used as the guide for beautifying his Ubuntu desktop (memory/2026-10-26.md).
- Following that video, the user's Ubuntu desktop was styled in a macOS-like look: Mac Tahoe theme, GNOME extensions, and SF Pro font; the user judged the result "很像" (memory/2026-10-26.md).
- The assistant had already looked at the same Datastream video the night before 2026-10-26, and on 2026-10-26 the user sent the video again, asking the assistant to watch it second by second (message:023b8fd8-f192-4ca3-aa0e-aafe8c892c6f; message:assistant-msg-cf9d5d6c-eaf7-47fb-bed0-0876e34fb888).
- The target state the video sets out, as summarized by the assistant on 2026-10-26: six extensions (User Themes, Blur my Shell, Search Light, Dash to Dock, Coverflow Alt-Tab, and a genie-lamp animation), the Ubuntu Dock disabled, the vinceliuice MacTahoe theme with MacTahoe-dark icons and MacTahoe cursor, a day/night dynamic wallpaper, and SF Pro font (message:assistant-msg-399a3a5b-0b52-8dbc-20e6-46c1f4061557).
- The same summary notes gaps the video itself leaves unresolved: a resolution problem after restart, boxes around top-bar icons, some elements not changing colour under a light theme, and blur strength having no visible effect (message:assistant-msg-399a3a5b-0b52-8dbc-20e6-46c1f4061557).
- On 2026-10-26, after the assistant connected to the user's Ubuntu, the user asked which extensions were installed and what theme the video installs and where each part lives (message:5c109033-3f79-40be-9d43-af651bcb075e). The assistant's check found 14 extensions in total: 10 from the video and 4 Ubuntu built-ins, with 12 enabled; Quick Settings Tweaks was installed but not enabled, and the Ubuntu Dock was disabled (message:assistant-msg-6123973f-4de4-49bd-8fc2-701c9acbe17c).
- The 2026-10-26 check also identified the double-Dock problem behind the user's terminal trouble: the Ubuntu Dock and the video's Dash to Dock Lite had both been enabled, stacking two docks and confusing icon clicks, so clicking Terminal sometimes brought up another window instead. Disabling the Ubuntu Dock resolved it, and the user confirmed on 2026-10-26 that Terminal now opens normally (message:05f1e3c6-e413-4ce6-b100-17a79d9a8a49; message:assistant-msg-3fb07701-1d5e-430f-b721-aeb4268359e1; message:64d8754a-d3b0-422a-819a-595b68dc32ae).
- On 2026-10-26 the user asked whether the GNOME repository he had cloned following the video was still being updated (message:9663693c-76ac-45d7-a45e-6cd0e8caec28). The check of the three cloned repositories found: MacTahoe-gtk-theme was still updating, last updated 2026-09-28 with a light/dark-mode fix, and the user's local copy matched the latest upstream version; MacTahoe-icon-theme was also still updating, last updated 2026-09-10, and the user's copy was likewise the latest; San-Francisco-Pro-Fonts had stopped updating in 2021, but as a static font file that does not affect its use (message:assistant-msg-a6b1f91f-3ee7-405c-920a-c5b77d245fab).
- On 2026-10-26 the user also asked what the system extensions and his own extensions were, what each does, and whether the theme he installed was itself an extension (message:2e0abf6d-41e2-4216-a303-0dd37024e89e). The answer given was that a theme is not an extension: a theme is a set of static skin files, while an extension is a functional program, and the User Themes extension is what allows a Shell theme to apply to the top bar and system interface; without it, MacTahoe would only restyle application windows (message:assistant-msg-31bd405e-d6da-470e-9f52-76a6e4da1ca9).
- That same 2026-10-26 extension inventory listed 14 extensions in total: 4 Ubuntu built-ins (desktop icons, window tiling assistant, AppIndicators, and the disabled Ubuntu Dock) and 10 installed following the video (User Themes, Blur my Shell, Dash to Dock Lite, Search Light, Coverflow Alt-Tab, the Compiz genie-lamp effect, Logo Menu, AppMenu is Back, Add to Desktop, and Quick Settings Tweaks, installed but not enabled). The enabled list also contained two name-only remnants whose files were gone (a fuzzy-search entry and a Forge tiling tool), with no effect on the system (message:assistant-msg-31bd405e-d6da-470e-9f52-76a6e4da1ca9).
- No personal details about Datastream are known from the evidence; nothing here claims the user knows, follows, or subscribes to the creator beyond returning to this video.

## History
- Before 2026-10-26: the user beautified his newly installed Ubuntu by following Datastream's 《I Turned my Linux into MacOS》 video, reaching a macOS-style desktop he judged "很像" (memory/2026-10-26.md).
- Night of 2026-10-25 to 2026-10-26: the assistant first read the video in outline (message:assistant-msg-cf9d5d6c-eaf7-47fb-bed0-0876e34fb888).
- 2026-10-26: the user sent the same video again and asked for a frame-by-frame review (message:023b8fd8-f192-4ca3-aa0e-aafe8c892c6f); the assistant then produced the full checklist and the list of unresolved gaps, to be used when connecting to the user's Ubuntu later that day (message:assistant-msg-399a3a5b-0b52-8dbc-20e6-46c1f4061557).
- 2026-10-26: once connected to the user's Ubuntu, the assistant checked the actual setup against the video's checklist, explained the MacTahoe theme's five parts and where each is installed, listed the extensions, and resolved the double-Dock conflict; the user confirmed Terminal then opened normally (message:assistant-msg-6123973f-4de4-49bd-8fc2-701c9acbe17c; message:assistant-msg-3fb07701-1d5e-430f-b721-aeb4268359e1; message:64d8754a-d3b0-422a-819a-595b68dc32ae).
- 2026-10-26: the user asked whether the GNOME repository he cloned following the video was still updating (message:9663693c-76ac-45d7-a45e-6cd0e8caec28); the assistant checked the three cloned repositories upstream, confirmed the theme and icon repositories were still updating and the user's copies were the latest, and noted the font repository had stopped updating in 2021 without affecting use (message:assistant-msg-a6b1f91f-3ee7-405c-920a-c5b77d245fab).
- 2026-10-26: the user asked for the full extension inventory and whether the theme was itself an extension (message:2e0abf6d-41e2-4216-a303-0dd37024e89e); the assistant listed the 4 built-in and 10 video-installed extensions, explained the theme-versus-extension distinction and the User Themes gate, and noted the two name-only remnants in the enabled list (message:assistant-msg-31bd405e-d6da-470e-9f52-76a6e4da1ca9).

## The relationship
- The user has not named any relationship with Datastream, and no personal acquaintance is evidenced. What the interaction shows is a practical one: the user returns to this creator's tutorial as the working guide for his own machine, and asked the assistant to verify his setup against it step by step.
- The tie is to the tutorial, not to the person: nothing is known about how the user found the channel, and no subscription or contact is claimed here.

## In common
- Ubuntu desktop customization: GNOME extensions, themes, and fonts for a macOS-style Linux desktop.
- The specific checklist from the video: MacTahoe theme, dynamic wallpaper, and SF Pro font.
- The cloned theme repositories: MacTahoe-gtk-theme, MacTahoe-icon-theme, and San-Francisco-Pro-Fonts, and the distinction between a static theme and a functional GNOME extension.

## Open threads
- - [x] Tutorial checklist verification: planned for once the user completed the connection steps on 2026-10-26; completed that day, when the assistant checked the actual Ubuntu setup against the video, explained the theme and extension locations, and resolved the double-Dock conflict (message:assistant-msg-6123973f-4de4-49bd-8fc2-701c9acbe17c; message:assistant-msg-3fb07701-1d5e-430f-b721-aeb4268359e1).

## Strengthening
