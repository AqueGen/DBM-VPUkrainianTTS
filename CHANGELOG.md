# Changelog

## [1.6.1](https://github.com/AqueGen/DBM-VPUkrainianTTS/compare/v1.6.0...v1.6.1) (2026-12-28)


### Bug Fixes

* **toc:** support 12.2.0 (interface 120200) ([#29](https://github.com/AqueGen/DBM-VPUkrainianTTS/issues/29)) ([dd2df2b](https://github.com/AqueGen/DBM-VPUkrainianTTS/commit/dd2df2b92e15d8e172853296fa1c8a242bc04bf0))

## [1.6.0](https://github.com/AqueGen/DBM-VPUkrainianTTS/compare/v1.5.1...v1.6.0) (2026-12-27)


### Features

* voice lines for DBM voice pack version 21 ([#26](https://github.com/AqueGen/DBM-VPUkrainianTTS/issues/26)) ([f40c930](https://github.com/AqueGen/DBM-VPUkrainianTTS/commit/f40c930c292a85b2bde38ac76a9b7e9a8193a01a))

## [1.5.1](https://github.com/AqueGen/DBM-VPUkrainianTTS/compare/v1.5.0...v1.5.1) (2026-12-02)


### Bug Fixes

* **toc:** support 12.1.7 (interface 120107) ([#23](https://github.com/AqueGen/DBM-VPUkrainianTTS/issues/23)) ([19c3a41](https://github.com/AqueGen/DBM-VPUkrainianTTS/commit/19c3a412e4f6f6e56586e046be441c2d596386b4))

## [1.5.0](https://github.com/AqueGen/DBM-VPUkrainianTTS/compare/v1.4.2...v1.5.0) (2026-10-30)


### Features

* three new voices (Alex, Evgeniy, Solomiya) with a What's new window ([#20](https://github.com/AqueGen/DBM-VPUkrainianTTS/issues/20)) ([f5deda5](https://github.com/AqueGen/DBM-VPUkrainianTTS/commit/f5deda50f754e17c14ee71d5d8b1a658dff796cb))

## [1.4.2](https://github.com/AqueGen/DBM-VPUkrainianTTS/compare/v1.4.1...v1.4.2) (2026-10-15)


### Bug Fixes

* voice as loud as the English DBM pack ([#18](https://github.com/AqueGen/DBM-VPUkrainianTTS/issues/18)) ([eef9da6](https://github.com/AqueGen/DBM-VPUkrainianTTS/commit/eef9da679d44a45cf59aa5f412d973e33909abb2))

## [1.4.1](https://github.com/AqueGen/DBM-VPUkrainianTTS/compare/v1.4.0...v1.4.1) (2026-10-08)


### Miscellaneous Chores

* release 1.4.1 ([7a0fc55](https://github.com/AqueGen/DBM-VPUkrainianTTS/commit/7a0fc5573c28471ef55cf2ebf4f1e1decbc4be40))

## [1.4.0](https://github.com/AqueGen/DBM-VPUkrainianTTS/compare/v1.3.0...v1.4.0) (2026-09-22)


### Features

* cut the action text down to one switch ([#9](https://github.com/AqueGen/DBM-VPUkrainianTTS/issues/9)) ([fb4ca1c](https://github.com/AqueGen/DBM-VPUkrainianTTS/commit/fb4ca1cfb1fe59bd40db23707f49bf3a074370af))
* keep the format dropdown ([#12](https://github.com/AqueGen/DBM-VPUkrainianTTS/issues/12)) ([b101b15](https://github.com/AqueGen/DBM-VPUkrainianTTS/commit/b101b15868df97f801a0181caa8c90763e1c8e11))
* put the spoken line on screen as action text ([#6](https://github.com/AqueGen/DBM-VPUkrainianTTS/issues/6)) ([3b92ae8](https://github.com/AqueGen/DBM-VPUkrainianTTS/commit/3b92ae8fa3470d8947d5fc0af8420ee650182010))
* record collectghosts and movetogate ([#11](https://github.com/AqueGen/DBM-VPUkrainianTTS/issues/11)) ([43c49bd](https://github.com/AqueGen/DBM-VPUkrainianTTS/commit/43c49bdae421c590702adc4b6833378c22773ebb))

## [1.3.0](https://github.com/AqueGen/DBM-VPUkrainianTTS/compare/v1.2.0...v1.3.0) (2026-08-23)


### Features

* add the nine sounds introduced by DBM voice version 20 ([d31b301](https://github.com/AqueGen/DBM-VPUkrainianTTS/commit/d31b3019c375773fe31287df2e81d8db2a64f220))
* re-voice the whole pack with a Ukrainian voice ([#4](https://github.com/AqueGen/DBM-VPUkrainianTTS/issues/4)) ([f3bd709](https://github.com/AqueGen/DBM-VPUkrainianTTS/commit/f3bd7091ef6415657cf77986e6b1d107d56eefe3))


### Bug Fixes

* escape "&lt;" when embedding the phrase table in the review page ([2d6747b](https://github.com/AqueGen/DBM-VPUkrainianTTS/commit/2d6747b4ddae7348e0da02b5115163a8584d5088))

## [1.2.0](https://github.com/AqueGen/DBM-VPUkrainianTTS/releases/tag/v1.2.0)

- Reworked 22 alert lines after listening to them in game. `Перервай` was not a real word form and `Перерви` was read as the noun "перерва", so interrupts now say `Збий закляття`. `Соук` was a transliteration that does not exist in Ukrainian - soak lines use `Поглинь`. `helpkick`, `helpdispel` and `movesoon` now match what the English pack actually says.
- `positive`, `negative`, `harmonic` and `melodic` play when the charge or alignment lands on you (Raszageth, Lihuvim), so they name what you got: `Плюс`, `Мінус`, `Гармонія`, `Мелодія`.
- `enrage` and `crowdcontrol` are declared as dispel and interrupt warnings, so they now call the action instead of naming the effect.
- Fixed stress on `Багато стАків` and `стАкнутись`, and the clipped last word in `Поглинь порожнечу`.

## [1.1.1](https://github.com/AqueGen/DBM-VPUkrainianTTS/releases/tag/v1.1.1)

- First release built by the automated pipeline (tag -> CurseForge, Wago, GitHub Release). No changes to the sounds.

## [1.1.0](https://github.com/AqueGen/DBM-VPUkrainianTTS/releases/tag/v1.1.0)

- Ukrainian countdown for the DBM count sound dropdowns. WoW 12.x plays a single pre-assembled countdown file instead of the numbers one by one, so the pack now ships `fivecount`/`threecount` and their 10-second variants, built from the existing Ukrainian numbers.
- Four event sounds: victory and wipe (Alerts - Event Sounds), pull timer start and encounter engage (Timer Bars - Pull & Break, listed as "Ukrainian: ...").
- No changes to the 391 alert phrases.

## [1.0.4](https://github.com/AqueGen/DBM-VPUkrainianTTS/releases/tag/v1.0.4)

- First public release: 440 Ukrainian sounds generated with ElevenLabs text-to-speech - 391 alert phrases, 11 countdown numbers, 38 Grimrail Depot (Thogar) train callouts.
- Complete coverage of the current DBM sound registry (voice pack version 19), so no alert falls back to the default English voice.
- `colorchange`, `colorchangesoon` and `runtotrap` use the names DBM boss mods actually reference, unlike the VEM pack which still ships them under legacy names.
