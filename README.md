# Reading-aloud pace: words per minute from 391 LibriVox audiobooks

How fast do people read a text aloud? This dataset measures it from public-domain audiobooks: for each solo
[LibriVox](https://librivox.org) recording of a [Project Gutenberg](https://www.gutenberg.org) text, the words in the text divided by the minutes
of the recording.

Full write-up, charts and what it means for a script: **[How fast do people read aloud?](https://yapcam.cc/reading-aloud-pace)**

## Will my voiceover fit the cut?

A 30-second shot leaves 26 seconds to speak if the viewer needs four seconds to see what changed. At the English median that fits 68 whole words. A speaker who reads 48 words in 22 seconds has room for 56. Try the calculation with your own rehearsal.

[Read the worked example](voiceover-timing.ipynb) or [change the timing in Google Colab](https://colab.research.google.com/github/founden-bot/reading-aloud-pace/blob/main/voiceover-timing.ipynb). The exercise keeps recordings of the same text together when testing a prediction. You can also [use the data on Kaggle](https://www.kaggle.com/datasets/yapcam/reading-pace-in-391-solo-audiobooks).

[Time a practice read in your browser](https://yapcam.cc/teleprompter?mode=record&utm_source=github&utm_medium=study&utm_campaign=jan27_retake&utm_content=stopwatch). Allow extra time for pauses and check the line against the picture.

## Results (measured 8 December 2026)

In English, the median audiobook was read at **157 words per minute** (282 audiobooks, 221 readers).
Half were read between 146 and 171, nine in ten between 132 and 185.

| Language | Audiobooks | Readers | Median wpm | Middle half |
| --- | --- | --- | --- | --- |
| English | 282 | 221 | 157 | 146 to 171 |
| German | 39 | 22 | 136 | 124 to 148 |
| Spanish | 25 | 13 | 146 | 135 to 157 |
| French | 22 | 16 | 151 | 138 to 163 |

Words differ in length between languages, so compare each language with itself.

## Free tools built on this dataset

- **[Video Script Timer & Speech Length Calculator](https://yapcam.cc/script-timer)** - convert word counts to exact minutes at your own pace
- **[Free Online Voice-Following Teleprompter](https://yapcam.cc/teleprompter)** - paste your script and read hands-free in Chrome, Edge, or Safari
- **[Free Video Script Templates](https://yapcam.cc/script-templates)** - editable scripts with live speaking clocks and printable PDF
- **[iPhone Teleprompter Apps Compared](https://yapcam.cc/compare)** - side-by-side comparison of voice-following apps, pricing, and privacy

## Files

- `reading-aloud-pace.csv`: one row per recording: LibriVox id, title, language, Project Gutenberg id, chapter files,
  recording seconds, minutes read, words, words per minute.

## Method

1. The whole LibriVox catalog (22,551 recordings) from its public API.
2. Kept: complete recordings by one reader, at least 30 minutes, of a prose text on Project Gutenberg (no poetry, plays or collections).
3. A random sample of 423, at most two per reader in English and three in other languages.
4. Words: every word between the Project Gutenberg start and end marks. Minutes: recording length less 18 seconds per
   chapter file for LibriVox's spoken introduction and closing line.
5. Set aside 32: texts the mirror lacked, and paces outside 90 to 250 words a minute (the recording and the text do not match).

Limits: a text can hold a preface, notes or an index the reader skipped, so paces lean slightly fast.

## License

The data is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please credit
"YapCam reading-aloud pace study" and link to https://yapcam.cc/reading-aloud-pace. LibriVox recordings and the Project Gutenberg texts measured are in the
public domain in the USA.

## Related creator tools & open datasets

- [Free voice-following web teleprompter](https://yapcam.cc/teleprompter)
- [Short-form 60s hook & pacing script timer](https://yapcam.cc/short-form-script-timer)
- [Sponsor ad-read & podcast intro timer](https://yapcam.cc/ad-read-timer)
- [Camera eye-line & reading-distance calculator](https://yapcam.cc/eye-line-calculator)
- [SRT & transcript to teleprompter converter](https://yapcam.cc/srt-teleprompter)
- [56 spoken video script templates (CC BY 4.0)](https://github.com/founden-bot/video-script-templates)
- [Public Remote MCP Server](https://yapcam.cc/assistants) (`https://yapcam.cc/api/mcp`)
- [Interactive Script Timer & Live Teleprompter Pacing Tool (110 to 180 WPM)](https://yapcam.cc/tools/script-timer)
- [15 Creator Script & Teleprompter Setup Hubs](https://yapcam.cc/scripts)
- Localized App Store Hubs: [Español](https://yapcam.cc/es) · [Italiano](https://yapcam.cc/it) · [Nederlands](https://yapcam.cc/nl) · [Português](https://yapcam.cc/pt) · [Français](https://yapcam.cc/fr)

## More Free YapCam Creator Tools & Switcher Guides

- [Zero-Upload Browser Script Timer & Local Cue-Card Previewer (110 to 180 WPM)](https://yapcam.cc/tools/script-timer)
- [10 Teleprompter Switcher Guides (BIGVU, Captions, PromptSmart Pro, CapCut, Descript, Elgato & more)](https://yapcam.cc/vs)
- [15 Creator Script Templates & Camera Setup Hubs](https://yapcam.cc/scripts)


## Downloadable Benchmark Deck & Creator Pack (CC BY 4.0)

- [10-Slide Reading-Aloud Pace & Eye-Contact Benchmark Deck (PDF)](https://github.com/founden-bot/reading-aloud-pace/releases/download/v2026.12/yapcam-reading-aloud-pace-and-eye-contact-benchmark-2026.pdf)
- [OBS Teleprompter Dock + 56 Video Script Templates Bundle (ZIP)](https://github.com/founden-bot/reading-aloud-pace/releases/download/v2026.12/yapcam-obs-teleprompter-and-script-pack.zip)

<!-- yapcam-2027-ai-reference -->
## 2027 Voice-Activated Teleprompter, AI Assistant MCP & New Year Creator Pack

Updated December 2026 for 2027 YouTube creators, speakers, founders, and online course makers:

- **January 2027 New Year Video Script Pack:** [yapcam.cc/new-year-video-scripts](https://yapcam.cc/new-year-video-scripts) (8 ready-to-read 2027 scripts for first YouTube videos, LinkedIn founder kickoffs, 30-day short-form challenges, Q1 course welcomes, roadmap Looms, sales pitches, and podcasts, anchored to our 391-audiobook 157 WPM reading-aloud study).
- **Perplexity, ChatGPT, Claude & Gemini to Teleprompter:** [yapcam.cc/assistants](https://yapcam.cc/assistants) | Free zero-auth Streamable HTTP MCP endpoint: `https://yapcam.cc/api/mcp` (`cc.yapcam/teleprompter`, live in the Claude Connectors Directory; custom remote MCP in Perplexity Pro/Max, ChatGPT, Gemini CLI, Cursor, VS Code, and Mistral Le Chat).
- **Free Voice-Following Browser Teleprompter & OBS Dock:** [yapcam.cc/teleprompter](https://yapcam.cc/teleprompter) (no sign-up, unlimited script length, mirror mode, Document Picture-in-Picture floating window over Zoom/Loom/Meet) and [yapcam.cc/obs-dock](https://yapcam.cc/obs-dock) (free dark-mode OBS Studio Custom Browser Dock in 10 languages).
- **iPhone & iPad 4K Camera App (iOS 26+):** [App Store (YapCam Pro: Voice Teleprompter)](https://apps.apple.com/app/id6809358324) : on-device Follow voice in 33 languages, 4K 60fps, 11 real-time looks, custom `.cube` LUTs, screen Edge light, zero account, zero watermark.

### Verified 2027 Voice-Activated Teleprompter Comparison (US Pricing, Checked Dec 2026)

| Teleprompter | Voice Tracking | Free Tier Limit | Paid Plan (US) | Full Breakdown |
|---|---|---|---|---|
| **YapCam** (iOS, iPadOS, Web, OBS) | On-device (33 langs) + browser | Unlimited script length; free web; 3 iOS recorded takes/wk | Web Pro: $5.99/mo or $19/yr (7d trial) / $49 once; iOS Pro: $7.99/mo (3d trial) or $29.99/yr (7d trial) / $79.99 once | [Best Voice-Activated Teleprompters 2027](https://yapcam.cc/vs/best-voice-activated-teleprompters-2027) |
| **VoiceScroll** | On-device (34+ langs) | Capped at 300 characters | Paid Pro subscription / lifetime | [YapCam vs VoiceScroll](https://yapcam.cc/vs/voicescroll) |
| **Avocado (Notch)** | On-device (Mac/iOS) | 3 Pro voice sessions/week | $7.99/mo or $79.99/yr | [YapCam vs Avocado](https://yapcam.cc/vs/avocado-teleprompter) |
| **VoicePrompter** | Browser/PWA voice scroll | Free open-source PWA | Free (web/PWA focus; no native 4K iOS camera/OBS dock/MCP) | [YapCam vs VoicePrompter](https://yapcam.cc/vs/voiceprompter) |
| **PromptSmart Pro** | VoiceTrack (English) | No free iOS download | $29.99 upfront / Pro subscriptions | [YapCam vs PromptSmart](https://yapcam.cc/vs/promptsmart-pro) |
| **Teleprompter.com** | VoiceGlide | Account required | $4.99/wk or $59.99 to $89.99/yr | [YapCam vs Teleprompter.com](https://yapcam.cc/vs/teleprompter-com) |
| **BIGVU** | Fixed speed (studio suite) | Account + watermarks | From $24.99/mo ($89.99 to $139.99/yr) | [Best for YouTube & Courses 2027](https://yapcam.cc/vs/best-teleprompter-for-youtube-and-courses-2027) |
## 2027 Applied Creator Guides Using This Dataset

- [January 2027 7 Days, 7 Videos Challenge & Creator Hub](https://yapcam.cc/new-year-video-scripts) (calibrated to the 157 WPM English median)
- [Best Teleprompter for YouTube & Online Courses (2027)](https://yapcam.cc/vs/best-teleprompter-for-youtube-and-courses-2027) · [DEV Community Guide](https://dev.to/yapcam/how-to-record-online-course-videos-with-natural-eye-contact-in-2027-slides-obs-ipad-glass-rigs-3f10)
- [Best Free Teleprompter for YouTube Shorts, Reels & TikTok (2027)](https://yapcam.cc/vs/best-free-teleprompter-for-shorts-reels-tiktok-2027)
- [Offline Single-File MIT OBS Studio Teleprompter Dock](https://github.com/founden-bot/obs-teleprompter-dock)
## Creator Integrations & Localized App Store Hubs

- [YapCam for Canva Presentations](https://yapcam.cc/canva) (extract slide text, time speaking duration, and float a voice teleprompter)
- [YapCam for Raycast (macOS)](https://yapcam.cc/raycast) (time scripts, format notes, and control teleprompters from keyboard shortcuts)
- [YapCam for Elgato Stream Deck](https://yapcam.cc/stream-deck) (hardware button controls for play, pause, pace, and mirror mode)
- [Free Floating Teleprompter for Zoom, Meet & OBS](https://yapcam.cc/floating-teleprompter)
- App Store localized hubs (iPhone, iPad & Apple Silicon Mac): [English](https://yapcam.cc/) · [Español](https://yapcam.cc/es) · [Português](https://yapcam.cc/pt) · [Français](https://yapcam.cc/fr) · [Italiano](https://yapcam.cc/it) · [Nederlands](https://yapcam.cc/nl) · [Deutsch](https://yapcam.cc/de) · [日本語](https://yapcam.cc/ja) · [Tiếng Việt](https://yapcam.cc/vi) · [Bahasa Indonesia](https://yapcam.cc/id) · [한국어](https://yapcam.cc/ko) · [Türkçe](https://yapcam.cc/tr)

## 2027 Multilingual Talking-Head Video Script Packs (6 Languages)

Ready-to-read spoken scripts for YouTube, LinkedIn, online courses, real estate, and B2B sales video in six languages (free CC BY 4.0, printable PDF + editable Word + 1-click browser voice teleprompter):

- **English (56 scripts):** [yapcam.cc/script-templates](https://yapcam.cc/script-templates) · [PDF](https://yapcam.cc/downloads/video-script-templates.pdf)
- **Español (11 scripts):** [yapcam.cc/teleprompter/es/guiones](https://yapcam.cc/teleprompter/es/guiones) · [PDF](https://yapcam.cc/downloads/guiones-yapcam.pdf) · [Word](https://yapcam.cc/downloads/guiones-yapcam.docx)
- **Deutsch (11 scripts):** [yapcam.cc/teleprompter/de/skripte](https://yapcam.cc/teleprompter/de/skripte) · [PDF](https://yapcam.cc/downloads/skripte-yapcam.pdf) · [Word](https://yapcam.cc/downloads/skripte-yapcam.docx)
- **Français (11 scripts):** [yapcam.cc/teleprompter/fr/scripts-video](https://yapcam.cc/teleprompter/fr/scripts-video) · [PDF](https://yapcam.cc/downloads/scripts-video-yapcam.pdf) · [Word](https://yapcam.cc/downloads/scripts-video-yapcam.docx)
- **Português (11 scripts):** [yapcam.cc/teleprompter/pt/roteiros](https://yapcam.cc/teleprompter/pt/roteiros) · [PDF](https://yapcam.cc/downloads/roteiros-yapcam.pdf) · [Word](https://yapcam.cc/downloads/roteiros-yapcam.docx)
- **日本語 (11 scripts):** [yapcam.cc/teleprompter/ja/daihon](https://yapcam.cc/teleprompter/ja/daihon) · [PDF](https://yapcam.cc/downloads/daihon-yapcam.pdf) · [Word](https://yapcam.cc/downloads/daihon-yapcam.docx)
- **Open Dataset (v2027.5):** [founden-bot/video-script-templates](https://github.com/founden-bot/video-script-templates/releases/tag/v2027.5)

**January 2027 Creator Offers (through Jan 31, 2027):** iPhone/iPad/Apple Silicon Mac App Store codes [JAN2027](https://apps.apple.com/redeem?ctx=offercodes&id=6809358324&code=JAN2027) (2 weeks free Monthly) and [START2027](https://apps.apple.com/redeem?ctx=offercodes&id=6809358324&code=START2027) (1 month free Yearly); Web Pro Desktop 25% off auto-applied (**START2027**) + 7-day free trial at [yapcam.cc/pricing](https://yapcam.cc/pricing).

## 2027 Multilingual Course & B2B Sales Speaking-Pace Reference (EN / DE / JA / ES)

See [`data/multilingual-course-sales-pace-2027.csv`](data/multilingual-course-sales-pace-2027.csv) for worked-example speaking rates and 5-minute / 90-second script lengths (in words for English, German, and Spanish, and in characters for Japanese), paired with zero-install browser workflows:

- **Online Course Instructors & Faculty:** [yapcam.cc/education](https://yapcam.cc/education?utm_source=github&utm_medium=readme&utm_campaign=reading_aloud_pace_2027) and [Slide Notes to Teleprompter](https://yapcam.cc/slide-notes-teleprompter?utm_source=github&utm_medium=readme&utm_campaign=reading_aloud_pace_2027)
- **B2B Sales & Executive Video Teams:** [yapcam.cc/teams](https://yapcam.cc/teams?utm_source=github&utm_medium=readme&utm_campaign=reading_aloud_pace_2027) and [Send-a-Script](https://yapcam.cc/send-script?utm_source=github&utm_medium=readme&utm_campaign=reading_aloud_pace_2027)
- **Localized Teleprompter Hubs:** [Deutsch (yapcam.cc/de)](https://yapcam.cc/de?utm_source=github&utm_medium=readme&utm_campaign=reading_aloud_pace_2027) | [日本語 (yapcam.cc/ja)](https://yapcam.cc/ja?utm_source=github&utm_medium=readme&utm_campaign=reading_aloud_pace_2027) | [Español (yapcam.cc/es)](https://yapcam.cc/es?utm_source=github&utm_medium=readme&utm_campaign=reading_aloud_pace_2027)


## January 2027 Talking-Head & Client Video Studios (Free in Browser)

Put this pacing data and voice-following engine straight to work without installing anything:

- **Weekly Talking-Head Batch Studio (4 tracks x 4 episodes):** Record four weeks of LinkedIn founder updates, coaching Q&As, course modules, or remote pitches in one sitting at [yapcam.cc/weekly-video](https://yapcam.cc/weekly-video?utm_source=github&utm_medium=readme).
- **Solo-Professional Client Update & Proposal Studio (5 roles):** Paste 3 to 5 bullet points for founders, consultants, recruiters, realtors, or coaches and record a clean 1-to-3 minute client update with local lower-third branding at [yapcam.cc/client-video](https://yapcam.cc/client-video?utm_source=github&utm_medium=readme).
- **Mid-take Say again + Script-Matched Captions:** Press `R` (Say again) when you stumble mid-sentence; YapCam rewinds the script while recording continues, cuts the stumbled attempt locally in your browser with zero upload, and exports `.SRT` and `.VTT` captions spelled straight from your script at [yapcam.cc/teleprompter](https://yapcam.cc/teleprompter?utm_source=github&utm_medium=readme).

## Live Interactive Script Pacing Tool & Free Voice Teleprompter (2027)

- **Interactive YouTube, Podcast, Loom & Course Script Pacing Tool:** https://founden-bot.github.io/video-script-templates/
- **Free Voice-Following Browser Teleprompter (instant start, zero install):** https://yapcam.cc/teleprompter?autostart=1&utm_source=github&utm_medium=readme&utm_campaign=jan2027_creator
- **Zero-Auth Remote MCP (Claude, Perplexity, Gemini, Cursor, ChatGPT: 11 tools, v1.2.0):** `https://yapcam.cc/api/mcp` ([setup guide](https://yapcam.cc/assistants?utm_source=github&utm_medium=readme&utm_campaign=jan2027_creator))
- **Web Pro & Educator/Team Passes (7-day free trial, no credit card required; `START2027` / `TEAM2027` 25% off):** https://yapcam.cc/pricing?utm_source=github&utm_medium=readme&utm_campaign=jan2027_creator

## Apply These Benchmarks in Claude, Gemini CLI, Perplexity & 37 Live iOS Apps (January 2027)

- **Zero-auth Remote MCP Server (11 tools including WPM script timing & breath-line formatting):** `https://yapcam.cc/api/mcp`
- **Claude Code / Desktop:** `claude mcp add --transport http yapcam https://yapcam.cc/api/mcp`
- **Gemini CLI:** `{"mcpServers":{"yapcam":{"httpUrl":"https://yapcam.cc/api/mcp"}}}`
- **Perplexity Pro / Max:** Settings -> Connectors -> Custom connector (Remote) -> `https://yapcam.cc/api/mcp`
- **Interactive MCP & 37-App Hub:** https://founden-bot.github.io/yapcam-mcp-plugin/ · [`/llms.txt`](https://yapcam.cc/llms.txt)

### 37 Live On-Device iOS Creator Apps (32 Shared Under One Pro)
Record in [YapCam](https://apps.apple.com/app/id6809358324?pt=128679637&ct=gh_pace_jan27&mt=8) (code `START2027` = 1 month free Yearly) and finish clips 100% locally on iPhone/iPad with zero cloud uploads ([yapcam.cc/apps](https://yapcam.cc/apps?utm_source=github&utm_medium=readme&utm_campaign=gh_pace_jan27)). 13 newly live January 2027 apps:
- **Yapscene** (Line learner & scene partner): [App Store](https://apps.apple.com/app/id6853919642?pt=128679637&ct=gh_pace_jan27&mt=8) · [Guide](https://yapcam.cc/self-tape?utm_source=github&utm_medium=readme&utm_campaign=gh_pace_jan27)
- **Yapconv** (Convert video & fix HDR): [App Store](https://apps.apple.com/app/id6854022592?pt=128679637&ct=gh_pace_jan27&mt=8) · [Guide](https://yapcam.cc/mov-to-mp4?utm_source=github&utm_medium=readme&utm_campaign=gh_pace_jan27)
- **Yapvoice** (Record voiceover & narration): [App Store](https://apps.apple.com/app/id6854039894?pt=128679637&ct=gh_pace_jan27&mt=8) · [Guide](https://yapcam.cc/voiceover-video?utm_source=github&utm_medium=readme&utm_campaign=gh_pace_jan27)
- **Yaptext** (Timed titles, hooks & callouts): [App Store](https://apps.apple.com/app/id6854052754?pt=128679637&ct=gh_pace_jan27&mt=8) · [Guide](https://yapcam.cc/add-text-to-video?utm_source=github&utm_medium=readme&utm_campaign=gh_pace_jan27)
- **Yaploop** (Repeat, Bounce & Crossfade): [App Store](https://apps.apple.com/app/id6854082633?pt=128679637&ct=gh_pace_jan27&mt=8) · [Guide](https://yapcam.cc/loop-video?utm_source=github&utm_medium=readme&utm_campaign=gh_pace_jan27)
- **Yapflip** (Mirror, Turn 90° & Straighten): [App Store](https://apps.apple.com/app/id6854103086?pt=128679637&ct=gh_pace_jan27&mt=8) · [Guide](https://yapcam.cc/rotate-video?utm_source=github&utm_medium=readme&utm_campaign=gh_pace_jan27)
- **Yaplive** (Live Wallpaper & MP4 Converter): [App Store](https://apps.apple.com/app/id6854112553?pt=128679637&ct=gh_pace_jan27&mt=8) · [Guide](https://yapcam.cc/live-photo-to-video?utm_source=github&utm_medium=readme&utm_campaign=gh_pace_jan27)
- **Yapmute** (Remove Audio & Silence Clips): [App Store](https://apps.apple.com/app/id6854167015?pt=128679637&ct=gh_pace_jan27&mt=8) · [Guide](https://yapcam.cc/mute-video?utm_source=github&utm_medium=readme&utm_campaign=gh_pace_jan27)
- **Yapfit** (No Crop 9:16, 1:1 & 16:9 Fit): [App Store](https://apps.apple.com/app/id6854178567?pt=128679637&ct=gh_pace_jan27&mt=8) · [Guide](https://yapcam.cc/resize-video?utm_source=github&utm_medium=readme&utm_campaign=gh_pace_jan27)
- **Yapsplit** (Cut Clips Into Equal Parts): [App Store](https://apps.apple.com/app/id6854219049?pt=128679637&ct=gh_pace_jan27&mt=8) · [Guide](https://yapcam.cc/split-video?utm_source=github&utm_medium=readme&utm_campaign=gh_pace_jan27)
- **Yappip** (Video Over Video & Reactions): [App Store](https://apps.apple.com/app/id6854221609?pt=128679637&ct=gh_pace_jan27&mt=8) · [Guide](https://yapcam.cc/picture-in-picture-video?utm_source=github&utm_medium=readme&utm_campaign=gh_pace_jan27)
- **Yapsharp** (Sharpen, Denoise & 4K Upscale): [App Store](https://apps.apple.com/app/id6854305177?pt=128679637&ct=gh_pace_jan27&mt=8) · [Guide](https://yapcam.cc/enhance-video?utm_source=github&utm_medium=readme&utm_campaign=gh_pace_jan27)
- **Yapsub** (Burn SRT & VTT Into Video): [App Store](https://apps.apple.com/app/id6854319950?pt=128679637&ct=gh_pace_jan27&mt=8) · [Guide](https://yapcam.cc/add-subtitles-to-video?utm_source=github&utm_medium=readme&utm_campaign=gh_pace_jan27)

### Unscripted Calls, Webinars & Online Courses (Bullet-Point Mode)

Prefer short talking points instead of reading word-for-word? Launch YapCam's free browser [Bullet-Point Teleprompter](https://yapcam.cc/bullet-point-teleprompter?utm_source=github&utm_medium=readme&utm_campaign=jan2027_bullet_prompter) (6 timed 2027 presets for client calls, Zoom/Meet webinars, courses, YouTube, LinkedIn, and podcasts; zero sign-up; [CC-BY-4.0 outlines pack](https://founden-bot.github.io/video-script-templates/bullet-point-teleprompter-2027.html)).
