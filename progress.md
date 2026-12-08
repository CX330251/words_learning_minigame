Original prompt: 根据确定的方案修改代码：主局答错的错词在 10 题结束后换个形式重考，答对给双倍金币；复习轮次答错不扣生命。

## Implementation Notes
- 以 index.html 为当前运行版本，并同步 word-gate-game-v2.html；保留历史版 v1。
- 错词主局答错时记录一次；主局结束后按原错题反向切换出题方向复习，每个错词只考一次。
- 复习答对获得 20 金币，答错不扣生命；结果页/状态输出包含复习统计。

## Verification
- Pending automated and browser-flow checks.

## TODO
- None if verification passes.
- Automated browser scenario verified: exactly 10 main questions; wrong answer records a missed word and costs one life; review question reverses direction; wrong review answer preserves health and advances once to completion; correct review awards 20 coins; no browser page errors observed.
- Visual capture inspected: review counter, direction switch, and end result text are visible; result summary is legible.
- JavaScript syntax parsed successfully for index.html and word-gate-game-v2.html; v2 is byte-identical to index.html.

## Iteration 2 — Review Retry Rule
- User clarified that a review item should advance only after a correct answer; wrong answers still do not reduce health.
- Updated index.html and word-gate-game-v2.html: review incorrect answers now stay on the same word; correct answers add 20 coins and advance.
- UI explicitly tells players review requires a correct answer to continue; start instructions simplified to match.
- Browser-flow verified: wrong review answer retains prompt, health, and coins; correct answer grants 20 and ends only after the final reviewed item. No browser errors observed.
- Syntax and diff checks pass; v2 remains synchronized. TODO: none.

## Iteration 3 — Starword Visual Reskin
- User requested an appearance-only reskin in word-gate-game-v2.html; index.html deliberately left untouched.
- Added deep-space UI palette, starfield/nebula/planets, glowing color-coded warp gates, canvas astronaut, sci-fi HUD and Starword copy. Gameplay functions and scoring/answering behavior left unchanged.
- Verified live browser: gameplay remained functional through 10 questions including one wrong answer; stage/health/coins reflected expected values (stage 10, health 2, 100 coins). Screenshot inspected: astronaut, options, text contrast, gate colors and layout are clear. Browser reports no page errors.
- JS syntax and git diff checks pass. TODO: none.
