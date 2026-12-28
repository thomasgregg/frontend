# Native More Info Card findings for Home Assistant

Each proposal has its own branch on the corresponding fork. The review files and screenshots are separate from all five changes. Use each document’s heading as the PR title. Review the diff, description and checklist together before submitting.

| Change | Source and tests | Proposed PR |
| --- | --- | --- |
| Keep media player controls within narrow More Info views | [Diff](https://github.com/thomasgregg/frontend/commit/b401936c7a750c0bad8a6c5345f0d0b7b19cadde) | [Text and screenshots](media-player.md) |
| Allow Assist chat to shrink in narrow More Info views | [Diff](https://github.com/thomasgregg/frontend/commit/646408ad5da7e3454597a89f9b31417ce9d69f8e) | [Text and screenshots](assist.md) |
| Allow unsubscribing from fully filtered Logbook streams | [Diff](https://github.com/thomasgregg/core/commit/13cec480898abfd2a18e7c4a5f024c9b39ab4f12) | [Text](logbook.md) |
| Allow unsubscribing from empty History streams | [Diff](https://github.com/thomasgregg/core/commit/017fa1f2ce451296ed90fa1f469a440eb119698a) | [Text](history.md) |
| Handle media player image cache eviction during a download | [Diff](https://github.com/thomasgregg/core/commit/0819b759c8415a657108982d2c4e96cec4d39157) | [Text](artwork.md) |

## What changes for the card

The media player and conversation views currently request 12 columns in Sections. Once a supported Home Assistant release includes a fix, verify the corresponding view at six columns before removing its exception. Media Browser has its own layout. The three Core changes require no card configuration.

## Verification

- [Core regression run](https://github.com/thomasgregg/core/actions/runs/52380621679/job/162019903397). All five cases failed on unmodified code. With the three fixes applied, all 247 tests across the History and Logbook WebSocket suites and the media player test_init module passed. Core pre-commit checks passed locally. The Logbook branch predates the other two. The affected source and test files matched the newer base before patching.
- [Browser width checks](https://github.com/thomasgregg/native-more-info-card/actions/runs/52380895936). Four simulated players and one conversation entity at 420, 320, 280, 246, 220 and 183px, then back to 420px. The test applied the CSS declarations to the stable Home Assistant bundle before rendering. The frontend source passed formatting and syntax checks. A full frontend build and Vitest suite were not run.
- [Chromium](https://github.com/thomasgregg/native-more-info-card/actions/runs/52382302828) and [Firefox](https://github.com/thomasgregg/native-more-info-card/actions/runs/52381745544/job/162023782231) passed checks for English, German and Arabic, light and dark themes, keyboard focus on the media button, and text entry in Assist. Chromium used touch and Firefox used a mouse. The media button check stopped before activating playback. In the first WebKit run, Playwright reported that the dashboard intercepted a tap on the Arabic Assist input. In the [WebKit follow-up](https://github.com/thomasgregg/native-more-info-card/actions/runs/52382380506), the test brought the field to the center of a taller viewport, tapped the screen at the field’s coordinates, checked focus and typed text in all three languages. The original 740px-high WebKit viewport remains unverified for that interaction.

The browser checks used a simulated Home Assistant instance. The published card, dashboards and live devices were unchanged.
