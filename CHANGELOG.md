# Changelog

All notable changes to Claude Buddy. Downloads are on the [Releases](https://github.com/Junseung0526/claude-buddy/releases) page.

## [1.9.0] - 2026-12-06
### Added
- A styled `.dmg` download: open it and drag Claude Buddy onto the Applications folder. The `.zip` is still available.
### Changed
- The 50-minute break reminder is now off by default. Turn it on under Settings → Break reminder every 50 min.
### Fixed
- The character no longer pops in abruptly when windows open or close: full-screen detection must agree twice in a row before hiding or showing, and the character fades back in.

## [1.8.1] - 2026-11-05
### Fixed
- Antigravity (Gemini) CLI: the first turn of a new conversation was not shown as working, because the current CLI logs it as "Streaming conversation" instead of "user message to conversation".

## [1.8.0] - 2026-11-05
### Changed
- The character has a 3D block look: the side facing away is shaded darker, and it flips when the character turns.
- Smoother motion: the character moves in half-point steps, idle animations run at 30 fps instead of 20, and dance arms swing instead of snapping.
### Performance
- Colors are cached and rectangles are filled with fewer calls, so CPU use stays the same as 1.7.1 or slightly lower despite the smoother motion.

## [1.7.1] - 2026-10-30
### Fixed
- Labels on other sessions' characters stayed in Korean in other languages.

## [1.7.0] - 2026-10-30
### Added
- Settings window (menu → Settings… or ⌘,) with General, Appearance, Behavior, Ask and System sections. Replaces the old Settings submenu.
- Character customization: 7 colors, 5 hats (cap, crown, party hat, beanie, bow) and glasses.
- Other Claude Code sessions running at the same time appear as small characters labelled with their project name. Double-click one to open its project folder.

## [1.6.0] - 2026-10-30
### Added
- Reactions to command and test results: "Passed!" with a jump, "Tests failed.." with a sad face, and "Oops, error!" for failed commands (at most every 20 seconds). Declined commands are ignored.
- Usage milestones: a celebration when today's output tokens first pass 100K, 300K, 1M or 3M.
- Settings → Open at login.
- Daily update check against GitHub releases, with a menu item to get the new version. Can be turned off in Settings.
### Changed
- Short numbers drop a trailing ".0" (157K instead of 157.0K).

## [1.5.1] - 2026-10-30
### Fixed
- Speech text above the character (such as "Following you!") was cut off at the edge in English and other languages. Long text now shrinks to fit at every size.

## [1.5.0] - 2026-10-30
### Added
- Usage window: today's output and input tokens, sessions and replies, a 7-day output chart with hover values, and today's output per project.
- Interface languages: 한국어, English, 日本語, 简体中文, Español (or follow the system language). Existing users stay on Korean.
- Eight new idle moves: dance, stretch, sit, zoomies, backflip, trip, yawn and sneeze, with fewer energetic moves at night.
- Ask answers note that they are AI-generated and may be wrong.
- Third-party license notices bundled in the app; README in five languages.
### Fixed
- Speech bubbles raising an error when shown.

## [1.4.0] - 2026-10-30
### Added
- "Needs you" alert with sound and notification when Claude Code waits for an answer or permission.
- Notification when a task longer than one minute finishes.
- Today's Claude Code usage in the menu.
### Changed
- Became a general-purpose desktop pet: AWS exam tips, automatic tip bubbles and the tip interval setting were removed. Ask answers any question.

## [1.2.2] - 2026-10-30
### Security
- Gemini (`agy`) runs with `--sandbox` when answering Ask questions.
- Downloaded tips are treated as reference material only, never as instructions.

## [1.2.1] - 2026-10-30
### Changed
- Ask uses the signed-in CLI (`claude -p`, `codex exec`, `agy -p`) so no API key is needed. Falls back to a stored API key.
- Asking no longer leaves a session log, so it doesn't show up as agent work.

## [1.2.0] - 2026-10-30
### Added
- Prop animations for each kind of task (book, pencil, terminal, magnifier, globe, checklist, speech bubble, thought cloud).
- More detailed task labels with file names, search terms, domains and elapsed time.
### Changed
- Adaptive frame rate (60 / 20 / 2 fps) roughly halves average CPU use.

## [1.1.0] - 2026-10-29
### Added
- Characters for Codex (GPT) and Antigravity (Gemini) activity.
- Choice of answer model for Ask (Claude, Gemini, GPT) and API keys stored in the macOS Keychain.
### Changed
- Status switches to "Done" as soon as Claude Code finishes replying.
- Cheaper Ask answers (low-cost models, 400-token limit).
- Code split into the `claude_buddy` package.
### Fixed
- Repeated errors when tips could not be downloaded.

## [1.0.0] - 2026-10-29
- First release for macOS (Apple Silicon).

[1.9.0]: https://github.com/Junseung0526/claude-buddy/releases/tag/v1.9.0
[1.8.1]: https://github.com/Junseung0526/claude-buddy/releases/tag/v1.8.1
[1.8.0]: https://github.com/Junseung0526/claude-buddy/releases/tag/v1.8.0
[1.7.1]: https://github.com/Junseung0526/claude-buddy/releases/tag/v1.7.1
[1.7.0]: https://github.com/Junseung0526/claude-buddy/releases/tag/v1.7.0
[1.6.0]: https://github.com/Junseung0526/claude-buddy/releases/tag/v1.6.0
[1.5.1]: https://github.com/Junseung0526/claude-buddy/releases/tag/v1.5.1
[1.5.0]: https://github.com/Junseung0526/claude-buddy/releases/tag/v1.5.0
[1.4.0]: https://github.com/Junseung0526/claude-buddy/releases/tag/v1.4.0
[1.2.2]: https://github.com/Junseung0526/claude-buddy/releases/tag/v1.2.2
[1.2.1]: https://github.com/Junseung0526/claude-buddy/releases/tag/v1.2.1
[1.2.0]: https://github.com/Junseung0526/claude-buddy/releases/tag/v1.2.0
[1.1.0]: https://github.com/Junseung0526/claude-buddy/releases/tag/v1.1.0
[1.0.0]: https://github.com/Junseung0526/claude-buddy/releases/tag/v1.0.0
