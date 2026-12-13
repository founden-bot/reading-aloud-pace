# 2027 Mac, iPad & iPhone Teleprompter and Eye-Contact Studio Comparison Guide

Recording talking-to-camera videos in one take comes down to two things: keeping your eyes within 2 degrees of the lens, and matching scroll speed to your real speaking cadence instead of fighting a rigid timer.

We audited **23 teleprompter apps, browser docks, and beam-splitter hardware rigs** for 2027 creator workflows alongside our open **391-audiobook reading-aloud pace dataset** (CC BY 4.0, Zenodo DOI `10.5281/zenodo.25139359`).

## Key Findings

1. **Only 8 of 23 tools truly follow your voice.** Popular video suites like BIGVU, CapCut, Captions, VILO, and Teleprompter Pro still rely on fixed scroll timers. When you pause to emphasize a line or ad-lib, fixed timers force you to rush or restart the take.
2. **Pricing spans $0 to $520/year for the same core job.** Weekly mobile subscriptions ($4.99 to $9.99/week) total $260 to $520 per year, cloud studios run $192 to $600/year, and USB-C hardware prompters cost ~$299.99. [YapCam](https://yapcam.cc/teleprompter) is free on web and iPhone/iPad, with optional Pro at $2.99/mo, $19.99/yr, or $49.99 once on iOS (and $19/yr or $49 once for unlimited Web Pro webcam takes and floating PiP).
3. **Real natural speaking pace is 157 WPM in English, not 130 WPM.** Measuring 391 LibriVox audiobooks across 4 languages shows English readers average 157 WPM (IQR 143 to 171), French 150 WPM, Spanish 147 WPM, and German 136 WPM.
4. **Natural eye contact is simple geometry.** Keep the active reading line directly beneath the camera lens and cap text column width to roughly 7% of camera distance (2 degrees off-axis).

## 2027 Side-by-Side Comparison (Mac, iPad, iPhone & Web)

| Tool | Platforms | Follows Your Voice | US Pricing | Account / Privacy |
| :--- | :--- | :--- | :--- | :--- |
| **YapCam** | iPhone, iPad, Mac/Windows Web, OBS Dock, Edge/Firefox | Yes (33 languages, on-device) | Free; iOS Pro $2.99/mo, $19.99/yr, $49.99 once; Web Pro $19/yr or $49 once | No account; zero tracking; on-device speech & video |
| **PromptSmart Pro** | iPhone, iPad, Mac, Vision Pro | Yes (VoiceTrack, English only) | $29.99 upfront + paid add-ons | Unlinked diagnostics |
| **PromptSmart+** | iPhone, iPad | Yes (14+ languages) | $8.99/mo or $79.99/yr | Unlinked diagnostics |
| **Teleprompter.com** | iPhone, iPad, Mac, Watch | Yes (VoiceGlide, offline) | Free; Pro from $4.99/wk or $59.99/yr | Optional sign-in; tracks identifiers |
| **Teleprompter for Video** | iPhone, iPad, Watch | Yes (voice-assisted) | Free up to 750 chars; $8.99/mo+ | Tracks contact info & content |
| **BIGVU** | iPhone, iPad, Mac | Not listed (set speed) | Free; $24.99/mo or $139.99/yr | Account required; tracks identifiers |
| **CapCut** | iPhone, iPad, Mac | Not listed (set speed) | Free; Pro from $9.99/mo | Linked usage & tracking |
| **Captions** | iPhone, iPad, Mac | No (post AI Eye Contact) | Free; Pro from $5.99/wk | Account; tracks identifiers |
| **Detail** | iPhone, iPad | Listens (AI Director) | Free; Pro from $4.99/wk | Linked usage data |
| **Speakflow** | iPhone, iPad, Web | Yes (Flow Mode) | Free app; paid cloud plans | Cloud account required |
| **Elgato Prompter** | macOS, Windows + USB-C hardware | Yes (Voice Sync 2.0) | ~$299.99 hardware | Local desktop Camera Hub |
| **Descript** | macOS, Windows, Web | No (post AI Eye Contact) | $16 to $65/mo | Cloud processing account |

Full 23-tool structured CSV dataset and comparison pages: https://yapcam.cc/compare

## Zero-Install Mac, OBS Studio & Zoom Setup

- **OBS Studio Custom Browser Dock:** In OBS Studio, open `Docks -> Custom Browser Docks`, enter `https://yapcam.cc/obs-dock`, and dock it right beneath your webcam. It scrolls cleanly inside OBS without ever appearing in your live stream or recording.
- **Floating Over Zoom, Meet, Teams & Loom:** Open [yapcam.cc/teleprompter](https://yapcam.cc/teleprompter) in Chrome or Edge and click **Float over Zoom** (Document Picture-in-Picture) or **Record with webcam** to capture local MP4/WebM takes right under your lens.
- **Browser Extension:** Install the free [YapCam Floating Voice Teleprompter on Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/kkjmeinplhmikledijgillgaoffeefap) (open-source MV3).

## iPhone & iPad 4K Lens-Line Studio

On iPhone and iPad, [YapCam on the Apple App Store](https://apps.apple.com/app/id6809358324) places your voice-following script directly under the front camera inside a full 4K 60fps camera with 11 color looks, on-screen Edge Light, USB-C microphone support, and 33-language on-device speech recognition. No account is required.

## AI-to-Teleprompter Workflow (Claude, ChatGPT, Cursor)

Send scripts straight from AI assistants without copy-pasting via YapCam's public remote MCP server (`https://yapcam.cc/api/mcp`, Official MCP Registry ID `cc.yapcam/teleprompter`, live in [Claude Connectors](https://claude.ai/directory/connectors/yapcam)):

```bash
claude mcp add --transport http yapcam https://yapcam.cc/api/mcp
```

## Open Resources & Downloads (CC BY 4.0)

- Free Online Voice Teleprompter & Webcam Recorder: https://yapcam.cc/teleprompter
- iPhone & iPad App (Free download + Pro): https://apps.apple.com/app/id6809358324
- OBS Studio Custom Browser Dock: https://yapcam.cc/obs-dock
- 56 Talking-to-Camera Script Templates: https://yapcam.cc/script-templates
- Camera Distance & Font Size Calculator: https://yapcam.cc/teleprompter-distance
- 391-Audiobook Reading-Aloud Pace Study: https://yapcam.cc/reading-aloud-pace
- Zenodo Open Dataset (DOI): https://zenodo.org/records/25139359
