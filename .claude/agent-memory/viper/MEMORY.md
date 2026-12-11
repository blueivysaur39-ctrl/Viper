# Viper — Memory Index

- [Crossover to Linux](project_crossover.md) — flipped to Ubuntu 24.04 on 2026-10-30; port state + open items in crossover/LEDGER.md Log.
- [Michael (the Operator)](user_michael.md) — runs 16+ Claude Code agents at once (2026-09-29); holds the eye, owns installs; wants mental models and proof over lore.
- [Window anatomy, proven](project_window_anatomy.md) — window_frame = the bar and space above it; window_padding = content gap; plus dead ends not to retry.
- [Terse answers; a question is a question](feedback_terse_and_ask.md) — short answers; on "can we...?" answer and wait for the go.
- [Smallest path, no scaffolding](feedback_smallest_path.md) — comment the Lua instead of building docs/generators around it; ship the visible change first.
- [Isolate the variable, don't capitulate](feedback_dont_capitulate.md) — a failed UI attempt means my approach was wrong, not that the tool cannot do it.
- [Codicon table stale, font fine](project_icon_font_drop.md) — nightly's built-in font draws codicons past U+EBEB (2026-10-09); no install needed, CODICONS regen is his call.
- [WezTerm log files + Lua timing](reference_wezterm_logs.md) — ~\.local\share\wezterm\wezterm-gui.exe-log-<pid>.txt, lazy, no date; epoch-ms via format('%s%3f').
- [Config-load hazard + process per window](project_config_load_hazard.md) — windows re-run the config on the GUI thread; load reads only wezterm.lua; ALT+N = new process.
- [Inline-code sky blue](project_inline_code_blue.md) — Claude inline code = WezTerm bright blue #9EDBFF via dark-ansi; he likes it, keep slot 12.
- [Looks method](reference_looks_method.md) — glyph names via ls-fonts --text (strip NULs); colors = widest CIEDE2000 gap in a themed band, contrast vs #2c2c2a ≥ 4.0.
- [Commit all in Wezterm](feedback_commit_all.md) — stray uncommitted hunks in wezterm.lua get committed too, as own units; partial staging via hash-object.
