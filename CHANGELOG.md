# Changelog

## 1.1.2 (unreleased)

- **Smart no longer drops readable answers from Haiku.** Haiku 5.5 now and then ends its reply with a stray `","}`, and the
  plugin threw the whole answer away, so that message kept its old effort. In 900 test calls 61 replies (7 %) ended that
  way; all of them count now. The same goes for the handoff advice.

## 1.1.1 (2026-12-23)

For Opus 5.6 and Sonnet 5.6. Prices are those of the 5.5 models.

- **Smart runs on Opus 5.6 and Sonnet 5.6.** It paused there before. Measured first: after an effort change, 99.6 % or
  more of the chat is still read from the prompt cache.
- **Going from Opus 5.5 to 5.6 in a chat no longer switches Smart off.** Claude Code starts 5.6 at Medium, and the plugin
  took that for a pick of yours.
- **The new version counts as a cold cache.** A prompt cache belongs to one model version. After a switch from 5.5 to 5.6,
  *Summaries: Auto* now lets Haiku write the summary until the new version has answered once.
- ***Cheaper when it can*** sends simple messages to Sonnet 5.6 in a chat on Opus 5.6, and to Sonnet 5.5 in every other
  chat, because some plans keep the 5.6 models off until an admin allows them.
- The bar and the model row name the version the chat runs on, also when a newer one is out.
- **Corrected: Claude Code's own window.** 1.1.0 said it lets Haiku 5.5 and Fable 5.2 grow to 1M. Its default is 400k on
  all current 1M models, more only in some cases ([details](docs/compaction-window.md)). The plugin's default stays 400k.

## 1.1.0 (2026-12-15)

New defaults, after four weeks of measuring. The numbers are in [docs/measurements.md](docs/measurements.md).

- **Smart effort is off by default.** Smart up to High cost 24.8 % more than staying on Medium. Every message now runs at
  the effort set in the app; Medium is the recommendation. The new option `smartEffort` and the Smart / Default switch
  turn it on.
- **Once on, Smart picks Low or Medium and leans Cheaper.** Settings → Effort still goes up to High and above.
- **The default compaction window is 400k instead of 300k.** In real use 300k cost about the same and compacted twice as often.
  Claude Code sets 400k itself on Opus 5.5 and Sonnet 5.5 by now; on Haiku 5.5 and Fable 5.2 it still goes to 1M.
- **After the update.** A switch, limit, lean or window you changed is kept. What you left at the old default, also by
  confirming it in the setup, moves to the new one: Smart off, Cheaper, Max Medium, 400k. *Cheaper when it can*
  (Settings → Model) works only with Smart on, so it pauses until you switch Smart on.
- **Setup** asks who picks the effort (Default or Smart) instead of the lean, and offers 400k first.
- **The handoff bar keeps its controls in one row.** *Full* with *Keep chat & copy* pushed them to a second one. One line
  under them says what both picks do.
- **Save mode** shows in the running-low band only where it changes something: Smart on, Max above Medium.
- Picking an effort in the app no longer shows a toast when Smart is off anyway.
- For maintainers: the measurement log also holds how sure Haiku was. The render tool works with the current desktop app.

## 1.0.1 (2026-11-26)

- **Setup works in a narrow window.** In step 2 (*When should a chat be compacted?*) the Apply button sat at the end of
  the row of sizes and was cut off where the window was narrow, so only the size in use could be picked. On the
  desktop it now sits beside Back and Next. In a narrow window the setup also uses shorter words, stacks its rows and
  keeps a blank row between the text and the choices.
- **Settings in a narrow window.** The parts fit the widest window the app gives without a scroll bar in their usual
  states (a few hints are shorter for it). In a narrower one an open card's rows keep their full width and scroll sideways, the overview only
  where a third row of cards would be cut at the bottom (its titles stay on one line). The scroll bar shows only while
  something is wider than the window, at the panel's foot in every part. The line on what a part does scrolls with its
  rows instead of wrapping. The top bar never runs into itself: as the window narrows, the product name goes first,
  then the part's name, then Guide; ← Settings and ✕ stay.
- **Terminal: the bar above or below the prompt.** Settings → Customize → *Terminal*, in the app and in the terminal. *Below prompt* draws no bar at
  rest and adds a dim status line (effort, cache, context) under the prompt. Alerts, the setup, Settings and a
  Handoff advice still show above. `/smarttokensaver settings` opens Settings, `/smarttokensaver auto` switches Smart.
- **A typed /compact clears the swamp alert at once,** also where another plugin skips this plugin's compact hook.

## 1.0.0 (2026-11-23)

First release. Smart Token Saver is based on effortless by HeyCubit (MIT); this version builds on effortless 1.72.0.
[UPSTREAM.md](UPSTREAM.md) lists what is different from upstream.

- **Smart effort.** Haiku 5.5 reads each message and picks Low, Medium or High, through your own Claude login. It runs
  on Opus 5.5, Sonnet 5.5, Haiku 5.5 and Fable 5.2, where an effort change keeps the prompt cache, and pauses on older
  models. A Smart / Default switch, a floor and a ceiling, and a lean toward cheaper or smarter. An effort you name in
  a message ("use max effort") is taken as said.
- **Compaction window.** 300k by default, set without writing to `settings.json` where Claude Code lets a plugin do
  that. Another size for one chat (*This chat only*). Where an organisation keeps plugins out, the Context size card
  says so and offers `/autocompact` or a request for a new chat instead.
- **Alerts that follow the compaction point.** "Chat window is getting swamped" near compaction, "Chat went cold" on
  a big chat whose cache lapsed, and "Running low" past 80 % of the 5-hour or weekly limit, with Save mode.
- **Compact and Handoff in one click.** Haiku 5.5 writes the summary of a cold chat, the chat's own model that of a
  warm one. A Quick or Full handoff writes a note, clears the chat and starts the new one; it never overwrites a draft
  in the prompt box.
- **Setup, Settings and commands.** A short setup in a new chat, Settings above the prompt, `/smarttokensaver` with
  `settings`, `setup`, `auto`, `save`, `handoff`, `window`, `guide`, `stats` and `support`.
- **Panels.** Automatic (follows the app), always dark or always light; the bar, or buttons only.
- **Support.** An update check for this repository every 6 hours (Update, Later, Skip) and Report a bug. In a clone
  with the opt-in file, two maintainer tools: Upstream updates and Measurement.
- **Privacy.** No outside judge service, no analytics, no usage log outside the maintainer's Measurement. The only
  network call of its own is the update check.
- **Documentation.** The full reference is in [docs/](docs/README.md); the guide is the short user manual at
  https://rimford.github.io/smart-token-saver/guide/.
