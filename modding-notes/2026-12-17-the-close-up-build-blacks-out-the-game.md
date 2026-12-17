# 2026-12-17 (`/lm`, Build PC): the close-up camera build blacks out the whole game

Tefa: *"ok last one to launch and look at, prince of persia, i think we had trouble with the camera there"*.

## Getting the game back

- The game had been uninstalled from this PC on 2026-11-14; our three proxies were kept in
  `D:\claude video game stuff\uninstalled-leftovers-2026-11-14\prince-of-persia\` (d3d9 `c89fb8a93d98`, dinput8
  `24e67fc84959`, xinput1_3 `fad92e9016e1`). Reinstalled through Steam to `C:\Steam\steamapps\common\Prince of
  Persia` (7.6 GB; `games.py dir` written). Stock `DataPC.forge` sha `7805ea1af2ee…`, 64,552,960 B, kept beside it as
  `DataPC.forge.bak-2026-12-17-stock`.
- **The first start runs Microsoft's DirectX setup with admin rights**: its licence page cannot be clicked from a
  normal program (Windows blocks the messages; seen: BM_CLICK and BM_SETCHECK both ignored). Tefa clicked it through.
- **Build A regenerated from the stock archive in one pass** (state list 0x56a3a3 / 0x56a3a7 -> 309, holder and
  transition 0x56a3d2 / 0x56a3eb `3380f7c0` -> `72cad399`): sha `475ff840763d…`, **exactly the dev PC's 2026-11-01
  build A** `[verified-numerically 2026-12-17]` (verify-layout PASS, diff 4 ranges, 0 checksum failures).
  Copy kept in `D:/pop-work/DataPC.forge.buildA`.

## What happened

- **Build A: the window stayed black from start to finish** (Tefa looked: *"nope, all black"*). The game ran: the
  d3d9 proxy made the 1280x720 window, the game read the keyboard and XInput continuously; pad START, real SPACE and
  RETURN, injected SPACE changed nothing. State-o-matiC: still, no disk reads, 2 cores busy. `[verified-live
  2026-12-17, n=1]` Logs kept in the game folder `_logs-2026-12-17-buildA-black\`.
- **Stock data, same proxies: the title screen draws** (the Prince of Persia logo over the tree) `[verified-live
  2026-12-17, n=1]`. So the black comes from build A's data edit, not from the proxies or the reinstall.
- Reading `[hypothesis]`: build A makes `CR_Debug_1stPerson` eligible in EVERY state (309, 309, 309) and gives it the
  close-up camera, which aims at the Prince's `Head` bone. That rule then wins in the front-end too (the 2026-10-16
  follow-camera build reached the menus, because `Parent Ground Cam` copes without a Prince or places itself
  sensibly; the close-up camera evidently does not). Which also means: our rule outranks the title's own camera, the
  same unexplained arbitration win as 2026-09-08.
- The stock title then did not answer pad START, SPACE / RETURN scancodes or injected SPACE within about a minute
  (the KNOWN.md route reached the menu twice in October): the game was closed by force both times (no menu could be
  reached; nothing to save at that point).

## Installed now

Stock `DataPC.forge` + our three proxies. Build A is NOT installed.

## Next (board row from the fault list, F-474)

Gate our rule to gameplay only: instead of (309, 309, 309), the state ids the ordinary ground follow rule
(`Parent_Ground_CR`) uses, read with `camera_rules.py rules`, so the front-end keeps its own camera; then build A again
and walk. That is static work first (`[PD]`), one run after.
