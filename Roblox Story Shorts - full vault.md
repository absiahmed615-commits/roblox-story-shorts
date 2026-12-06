# Roblox Story Shorts: full vault in one file

Every note from the Obsidian vault, joined. Generated 2026-12-05. The .lua code is inside the "code" notes.


---

# FILE: 1 Video 1 - Kreelux workflow/The 10 steps.md

---
tags: [workflow, checklist]
updated: 2026-11-29
---
# The 10 steps

Everything Kreelux tells you to do in [[Video 1 - Overview]], in order, with the prompt for each step and what is already done.

| # | Step | What he says to do | Prompt / file | Status |
|---|---|---|---|---|
| 0 | Open his page | Open kreelux.com → Resources → this video's page, keep it next to you | [[README (files)]] | ✅ All 17 files copied into `4 Prompts and templates` |
| 1 | Crack the story formula | SensBlox → Shorts → Popular → top 10 → "...more → Show transcript" → copy all into one doc → paste under the prompt | [[01 Find the formula]] | ✅ [[SensBlox top 10]] (10 transcripts) → [[Formula table (step 1)]] |
| 2 | Write the script | Pick a **visual** world rule with a **built-in weakness** → paste the table and the rule → get the script (~410 words), shot breakdown, ElevenLabs-tagged version and 5 titles | [[02 Write the script]] | ✅ [[Script v1 - The Lantern Town]], waiting for your OK |
| 3 | Voice + word timings | ElevenLabs → Text to Speech → **Eleven v3**, a young storyteller voice, Stability 0.5 · Similarity 0.8 · Style 0.3 · Speed 1.05 → paste the tagged script → regenerate only the bad lines → save `narration.mp3` → have Claude write `align_words.py` (faster-whisper) → run it → `narration_words.json` | [[ElevenLabs settings]], [[03 Word timings]], [[Commands]] | ⏳ Next, after you approve the script |
| 4 | Set up project + connect Claude | Folder `RobloxShort/` with `01_research 02_script 03_audio 04_blender 05_output` → install the **Blender MCP add-on**, start its server → Claude desktop app → connect the folder → paste the house rules first | [[04 Project rules]] | 🔒 Needs Blender on your PC, see [[Setup checklist]] |
| 5 | Roblox characters | Install Roblox Starter Rigs (Edit › Preferences › Add-ons › Install from Disk; N › Starter Rigs › **Blocky** rig, scale 0.22) → paste rig facts → faces keyed on words → dress with real catalog items, **check the contact sheet** | [[05 Rig facts]], [[05 Dress the characters]] | 🔒 Needs Blender |
| 6 | Build the world | Free models only: Poly Haven (CC0) trees, rocks, sky · Sketchfab (CC-BY) houses, boats → Sketchfab token in `.sketchfab_token`, never in chat → 3 test stills | [[06 Build the world]] | 🔒 Needs Blender + a free Sketchfab account |
| 7 | Light it | Warm golden hour; key light warm 3200 K from the side the character faces; one small light per character on the face | [[Render settings]] | 🔒 Needs Blender |
| 8 | Animate every shot | First 40 seconds only, then the rest. Each shot cut on a word, its own camera. 3 rules: no key on the cut frame · camera on the side the character faces · riders use the same key type as what they ride | [[08 Animate shots]] | 🔒 Needs Blender |
| 9 | Preview + QA | 25% preview to MP4 → 3 stills per shot (start/middle/end) → list problems shot by shot → Claude fixes the cause and re-renders only those shots | [[10 QA round]], [[QA checklist]] | 🔒 Needs Blender |
| 10 | Final render + export | EEVEE 16 samples · 1080×1920 · 100% · 24 fps · PNG · Overwrite off · Placeholders on · Lock Interface on → `winget install Gyan.FFmpeg` → export command | [[Final render checklist]], [[Commands]] | 🔒 Needs Blender |
| ★ | Make it look like his | **One-word captions** (white, black outline) on the voice · light music · title **3–6 words + one emoji** · paste the credits · post · next episode in the **same world** | — | ⏳ After the render |

## Why steps 4–10 are locked
They run inside **Blender** through the Blender MCP add-on. In this session the only thing connected on your PC is **Roblox Studio** (the Studio MCP). Blender, the Blender MCP add-on and the Starter Rigs aren't installed or connected. Video 1 says you need them, so I have not faked these steps.

There are two ways forward, both written up in [[Setup checklist]]:
- **A. His way (Blender):** you install Blender 5.1+, the Blender MCP add-on and the Starter Rigs. Then I run steps 4–10 exactly as written.
- **B. Video 2's way (Roblox Studio):** Claude builds and animates in Roblox Studio, which is already connected, and we record it. We used this for Claw Town, so the lessons in [[Mistakes to avoid]] apply.


---

# FILE: 1 Video 1 - Kreelux workflow/Video 1 - Frame by frame.md

---
url: https://www.youtube.com/watch?v=Aghs7MBdv6M
method: Each frame was paused and drawn to a canvas in the browser, then looked at. One frame about every 7 seconds across all 8:01, plus extra frames where text needed reading.
tags: [video-breakdown, frames]
---
# Video 1 - Frame by frame

What is on screen, not what he says. For the words see [[Video 1 - Transcript]]. Main findings are collected in [[Video 1 - Overview]] and [[The 10 steps]].

| Time | What the frame shows |
|---|---|
| 0:02 | YouTube channel page for **SensBlox**, the Shorts grid. |
| 0:09 | Three Short cards with **25M / 20M / 25M** view counts. Each Short has one white word as a caption in the middle of the screen. |
| 0:16 | A "CLAUDE ✳ MADE THIS" card with **EST REV $14K–$17K**, next to SensBlox (208K subscribers at the time). |
| 0:23 | Roblox Studio with a red cross over it: you don't need it. |
| 0:30 | kreelux.com resources page, a "copy prompt" button, and "on this page" navigation on the left. |
| 0:37 | A pixelated low-res Blender preview of a Roblox kid, i.e. what Claude renders. |
| 0:44 | His page showing an **11-step grid** (the pipeline). |
| 0:51–0:58 | Tool cards one by one: Blender MCP add-on · Roblox Starter Rigs "Blocky rig + 300 HD faces" · ElevenLabs "Narrator voice (Eleven v3)" · Poly Haven + Sketchfab. |
| 1:05 | Tilted 3D shot of the SensBlox Shorts tab: The Ocean Pulls Back, Water And Fire Don't Mix, Don't Cross The Blue Line, The Stone Gives You Animal Powers, I BECAME A ROMAN SOLDIER, Your Pets Turn Into Ghosts. |
| 1:12 | A Short open with a screaming Roblox kid in a blue shirt. The "Show transcript" button sits in the description. |
| 1:19 | Step card **"1. Crack the story formula"**. The `01-find-the-formula.txt` box with a lime **Copied** pill and the prompt text. A macOS dock (Chrome, Claude, Kreelux, Figma, Blender, YouTube). |
| 1:26–1:47 | A white Claude chat. The beat table fills in row by row: # · BEAT · TIME · OPENING LINE. 1 World rule about powers 0:00 "In this world…" · 2 Three quick examples 0:04 · 3 The one rule 0:09 "And there's only one rule." · 4 The twist 0:13 "But here's the weird part." · 5 Main kid, worst power 0:18 "My name is…" · 6 Bully with the best power 0:26 · 7 The disaster hits 0:31 · 8 Every strong kid fails 0:38 · 9 Worst power saves everyone 0:45 · 10 The ending 0:52. Then the whole BEAT column is highlighted lime. |
| 1:54 | Card **"2. Write the script"**: "Pick a world rule that's **visual** and has a **built-in weakness**." `02-write-the-script.txt` box. |
| 2:01–2:08 | "Now write ✳ the script." Mock prompt box. [PASTE TABLE] turns green "pasted"; [YOUR RULE] becomes "At 12, every kid's sha(dow)…". `beat-table.md` attached. |
| 2:15 | Claude's answer card **"Script — 410 words · 2:00"**: "In this world, at twelve, your shadow becomes an animal. Wolves. Eagles. Bears. And there's only one rule: your shadow animal never leaves you. But here's the weird part. My name is Leo. My shadow is a snail." Next to it a "Shot breakdown · 28 shots" table. |
| 2:22 | Shot breakdown rows (SH01 wide · kid looks at shadow · nervous; SH02 close · wolf shadow howls; SH03 low · eagle shadow takes off · amazed; SH04 medium · Leo's snail appears · embarrassed; SH05 over-shoulder · bully laughs; SH06 wide · the sky goes dark · scared) and the **"ElevenLabs version · tags added"** card: "[excited] In this world, at twelve, your shadow becomes an animal… [whispers] My name is Leo." |
| 2:29 | Black transition frame. |
| 2:36–2:50 | ElevenLabs **Settings** panel. Model **Eleven v3** highlighted. Sliders start at 0.50; he drags them to Stability 0.50, Similarity 0.80, Style 0.30, Speed **1.05**. |
| 2:57 | Finder window `03_audio` with `narration.mp3`. |
| 3:04 | Claude chat: "Write a Python script, align_words.py, that uses Whisper (free)…". Code card: `from faster_whisper import WhisperModel` / `model = WhisperModel("small.en", device="cpu", compute_type="int8")`. |
| 3:11 | Terminal: `$ python3 03_audio/align_words.py 03_audio/narration.mp3`, a lime progress bar, "faster-whisper small.en · transcribing narration.mp3", "✓ wrote 03_audio/narration_words.json". |
| 3:18 | Lime waveform card `03_AUDIO / NARRATION_WORDS.JSON`: "In" 0.00→0.16 s, "this" 0.16→0.30, "world," 0.30→0.68, "on" 0.72→1.34, "the" 1.34→1.44, "night" 1.44→1.62. |
| 3:25 | Finder: Documents → a lime **RobloxShort** folder. |
| 3:32 | Card **"4. Set up the project and connect Claude"**, `folder-layout.txt`: RobloxShort/ 01_research/ 02_script/ 03_audio/ 04_blender/ 05_output/. |
| 3:39 | Empty Claude desktop chat, "How can I help you today?". |
| 3:46 | `04-project-rules.txt` (short version on screen): Save every step as a script in 04_blender/scripts. Keep a log in log.md. Credit every model you download. If something is blocked, stop and ask me. |
| 3:53 | "Paste the rules ✳ first." The four rules with lime highlights, next to a `CREDITS.md` card listing Sketchfab models with CC Attribution (Old Rowboat, Fishing Village House, The Lighthouse). |
| 4:00 | Zoomed-out wall of every card in the video so far (a "progress so far" beat before the like/sub ask). |
| 4:07 | Card **"5. Make the Roblox characters"**, `starter-rigs.txt`: Edit › Preferences › Add-ons › Install from Disk › pick the zip. Hover the 3D view › press N › Starter Rigs tab › Blocky rig. |
| 4:14 | Blender Preferences sidebar with the cursor on **Add-ons**. |
| 4:21 | Blender N-panel **Starter Rigs** tab: Starter 2.0, **Blocky**, Man, Boy, Superhero, Girl, Woman rigs. |
| 4:28 | A Blocky rig in a plaid shirt, with a lime arrow and the label **"faces −Y"** in the viewport. (His rig-facts file says +Y: the arrow shows which way the default view looks at it.) |
| 4:35 | "**300+ faces**" card: three classic Roblox faces, the middle one enlarged. |
| 4:42 | `05-dress-the-characters.txt` (short on-screen version): "Dress my characters. [DESCRIBE EACH LOOK] Search the Roblox catalog, download the real items, and show me a contact sheet before you apply anything." |
| 4:49–4:56 | `contact_sheet.png`: Kid 1 Shirt, Kid 1 Pants, Kid 1 Hair (yellow), Kid 2 Shirt (actually a **blue cat-ear hood**, highlighted as the mistake), Kid 2 Pants, Kid 2 Shirt (actually **hair**), Bully Shirt, Bully Pants. |
| 5:03 | Card **"6. Build the world"**, `07-build-world.txt` (short): "Build the world: [YOUR LOCATION]. Only free models: Poly Haven for trees, rocks and skies, Sketchfab for houses and boats. Render 3 test stills." |
| 5:10 | Two cards: **Poly Haven · Free · CC0** and **Sketchfab · Free · CC-BY**. |
| 5:17 | Sketchfab Settings: Profile / Account / Notifications / **Password & API** / Billing. |
| 5:24 | Finder `RobloxShort`: the five folders plus a `.sketchfab_token` file. |
| 5:31 | Three test stills: a lake with a pirate ship and a dock, blue sky, trees. The middle one is selected. |
| 5:38 | Back to card 5 with the kreelux.com address highlighted ("download all" plug). |
| 5:45 | Card **"7. Light it"**, `lighting.txt`: "Key light: warm, 3200 K, from the side the character faces. One small light per character, aimed at the face. All values: checklists/final-render-checklist.txt". |
| 5:52 | File tree KREELUX / FILES: checklists, commands, settings (lighting.txt, render-settings.txt), prompts. |
| 5:59 | Card **"8. Animate every shot"**, `08-animate-shots.txt` (short): "Animate shots [FIRST]–[LAST]. Start with the first 40 seconds only. Cut every shot on a word from 03_audio/narration_words.json. Give each shot its own camera." |
| 6:06 | "Animate the shots. ✳" filled in as **SH01–SH09 (the first 40 seconds only)**. |
| 6:13 | "**The 3 rules.** ✳": Never put a key on the cut frame. Put the camera on the side the character faces. Anything that rotates, like a boat, uses the same keyframe type. |
| 6:20 | Rule 03 example: a kid in a rowboat on a lake. Red-dot caption: "Kid keys constant, boat Bezier: he stands on the water". |
| 6:27 | Shot grid SH01–SH28. SH01–SH10 are black and lime as "first 40 s"; the rest are grey "then the rest". |
| 6:34 | **Fast preview** panel: Resolution % **25%**, Render samples 64 (his page says 2), Output **PNG**. |
| 6:41 | **SH04** start / middle / end stills: a Tudor-style village square with a lamppost and two kids. |
| 6:48 | Claude `edit_file 04_blender/scripts/animate_shots.py` (spinner), next to greyed stills SH03, SH05, SH07 being re-rendered. |
| 6:55 | Card **"10. Final render and export"**, `10-final-render.txt`: Render tab EEVEE, 16 samples. Output tab 1080 × 1920, 100%, 24 fps, PNG. Output folder 05_output/frames/. |
| 7:02 | Blender **Render** panel shown wrong first: engine Workbench, 64 samples, motion blur off. |
| 7:09 | **Output** panel shown wrong first: 1080 × 1920 highlighted, 50%, 30 fps, FFmpeg Video, /tmp/. |
| 7:16 | Blender Render menu, the cursor on Render Animation. |
| 7:23 | Terminal "RobloxShort": `$ brew install ffmpeg ✓ Successfully installed` / `> winget install ffmpeg` Found FFmpeg [Gyan.FFmpeg] Downloading… |
| 7:30 | A finished Short in a phone mockup: a long town street of Roblox people at sunset, one white word caption "**years**". |
| 7:37 | Phone mockup: kids on a dock at dusk with reflections in the water, a big white caption "**KID**". Lime label "**one word at a time**". |
| 7:44 | YouTube title field: "**The Ocean Pulls Back 🌊**" with numbered pins 1–4 over the words (4 words) and the emoji. |
| 7:51 | SensBlox channel page again: Latest/Popular/Oldest, the six top Shorts. |
| 7:58 | kreelux.com **Resources**: "Free step-by-step guides, prompts and files from every video", and this video's card (25M, "CLAUDE MADE THIS $14K–$17K"). |

## What the frames add that the words don't
- The formula table he gets from Claude has concrete **timestamps per beat** (0:00, 0:04, 0:09, 0:13, 0:18, 0:26, 0:31, 0:38, 0:45, 0:52). That only covers the first minute of beats: the real Shorts run about 2 minutes (see [[Formula table (step 1)]]).
- His example rule is **"At 12, your shadow becomes an animal; mine is a snail"**, and the shot breakdown has **28 shots** for 2:00 (about one cut every 4.3 s). His page says 43 shots.
- The **contact-sheet check really matters**: two "shirts" were a cat hood and hair.
- The ElevenLabs panel shows the **slider order and values** exactly.
- The finished-Short frames show the caption style: **one word, white, heavy font, centred low-middle**, on warm golden-hour 3D scenes.
- The render frames show the usual traps: Workbench instead of EEVEE, 50% instead of 100%, 30 fps instead of 24, FFmpeg Video instead of PNG frames, output path /tmp/.
- Small mismatches between the video and his files: the preview samples (64 on screen, 2 in the files) and the prompt file names (`07-build-world.txt` on screen, `06-build-the-world.txt` in the download). The files are the newer version.


---

# FILE: 1 Video 1 - Kreelux workflow/Video 1 - Overview.md

---
url: https://www.youtube.com/watch?v=Aghs7MBdv6M
creator: Kreelux (641 subscribers)
length: "8:01"
resources: https://kreelux.com/resources/roblox-animated-shorts-claude-blender
tags: [video-breakdown]
---
# Video 1 - Overview

**"How to Make Viral 3D Roblox Shorts Using Claude (Free Workflow)"** by Kreelux. He rebuilds the format of the channel **SensBlox** one to one: 2-minute Roblox-style 3D story Shorts with an AI narrator, built by Claude inside **Blender** (not Roblox Studio).

- What he tells you to do, step by step: [[The 10 steps]]
- What is on screen every ~7 seconds: [[Video 1 - Frame by frame]]
- Full words: [[Video 1 - Transcript]]
- His 17 files, word for word: [[README (files)]] and the rest of the `4 Prompts and templates` folder

## The claim
- SensBlox: about 30 Shorts, top ones 25M / 20M / 25M views, **$14K–$17K a month** (his estimate, shown on a "CLAUDE MADE THIS · EST REV" card at 0:16).
- Promise: "one to one in under 10 minutes", no Roblox Studio, just Blender (free) and Claude.

## Chapters (from the timeline)
| Time | Chapter |
|---|---|
| 0:00 | SensBlox makes $14–17K/mo |
| 0:31 | What you need |
| 1:03 | Step 1 — study the channel (find the formula) |
| 1:53 | Step 2 — script |
| 2:29 | Step 3 — voice + word timings |
| 3:20 | Step 4 — connect Claude to Blender |
| 4:06 | Step 5 — Roblox characters |
| 5:01 | Step 6 — location |
| 5:44 | Step 7 — light |
| 5:56 | Step 8 — animate (3 rules) |
| 6:27 | Step 9 — preview / QA |
| 6:54 | Step 10 — render / export |
| 7:29 | Captions and music ("the part that makes or breaks it") |
| 7:44 | Next videos: make a series |

## Toolkit and cost (about $26/month)
| Tool | Cost |
|---|---|
| Blender 5.1+ | Free |
| Blender MCP add-on (blender.org/lab/mcp-server) | Free |
| Roblox Starter Rigs (Blocky rig, 300+ HD faces) | Free |
| Claude desktop app | Pro, $20/month |
| ElevenLabs | Starter $6/month (cheapest with a commercial licence); free credits to start |
| Poly Haven, Sketchfab, faster-whisper, ffmpeg | Free |

His page says: about 2 days for your first one, Windows or Mac.

## The "make or breaks it" part (7:29)
1. Big captions, **one word at a time**, white with a black outline, right on the voice.
2. Light music under it.
3. Title like his: **3–6 words + one emoji** ("The Ocean Pulls Back 🌊").
4. Post, then make the next one **in the same world**. "He didn't blow up from one video. He made a series."

## Money (from his page)
- YouTube Partner Program: 1,000 subscribers + 10M Shorts views in the last 90 days. Accept the Shorts Monetization Module; only later views count. Link AdSense.
- Shorts ad money goes into a monthly Creator Pool; you get your share of views and **keep 45%**. YouTube's own example: 1M views = 1% of the pool = $900, you keep $405 (an example, not a rate).
- His page says that from **February 1, 2027** you need 10M Shorts views in the last 90 days *every month* to keep earning. I have not checked this against YouTube.

## How the video itself looks
- A dark macOS desktop with a lime-green wallpaper. A browser window shows his page; each step is a dark card with a lime **Copy** button and a monospace prompt.
- He cuts between that and clean white "explainer" cards: a big black headline with Claude's ✳ logo ("Now write ✳ the script.", "Paste the rules ✳ first.", "The 3 rules. ✳"), plus lime highlight pills.
- Results are shown as mock Claude chats, terminal windows, waveforms with word times, contact sheets and settings panels, not as real screen recordings.
- The pace is fast: a new visual every 3–7 seconds, smooth zooms, and short music stings.


---

# FILE: 1 Video 1 - Kreelux workflow/Video 1 - Transcript.md

---
url: https://www.youtube.com/watch?v=Aghs7MBdv6M
tags: [transcript]
---
# Video 1 - Transcript

Kreelux, "How to Make Viral 3D Roblox Shorts Using Claude (Free Workflow)", 8:01. Auto captions. "creux.com" = kreelux.com, "11 Labs" = ElevenLabs, "Claw" = Claude.

Read with [[Video 1 - Frame by frame]] for what is on screen at each moment.

```text
0:00 This guy posts Roblox animations on YouTube shorts. [music] This one got 25 million views. This one 20 million. This
0:08 [music] one 25 million. He's only posted about 30 videos and he's making between 14 and $17,000 a month. I'm going to
0:17 show you exactly how he makes them one to one in [music] under 10 minutes. You don't need Roblox Studio, just Blender, which is free, [music] and Claude. And
0:26 every prompt I use is on my site, so you can copy along. But stay until the last step. It's the one most people skip and it's what makes or breaks the whole
0:34 thing. I'll show you exactly what to click. First, open creux.com. Go to resources and open this video's page.
0:42 Keep it open next to you. We'll copy from it the whole way. Here's what you need. Blender, the Blender MCP add-on,
0:49 and Roblox starter rigs. All free. The links are in the sidebar right here.
0:54 Claude [music] Pro, $20 a month. 11 Labs for the voice with free credits to start. Polyhaven and Sketch Fab for free
1:01 3D models. Step one, crack the story formula. Go to his channel, sort his shorts by popular, and open the top 10.
1:10 On each one, click more, then show transcript, and copy the text into one document. Now, on my site, copy the
1:17 prompt called find the formula. Paste it into Claude, paste the 10 transcripts under it, and send. Claw gives you a
1:25 table of the beats they all share. It's the same 10 every time. In this world, a rule about powers. Three quick examples.
1:33 And there's only one rule. But here's the weird part. My name is the kid with the worst power and a bully with the
1:40 best one. A disaster. Every strong kid fails and the worst power saves everyone. Copy the structure, never the
1:48 story. Your world, [music] your characters. Step two, write the script.
1:53 Pick a world rule that's visual and has a built-in weakness. The useless power should be the only thing that works when the disaster hits. Copy the write the
2:02 script prompt. Where it says paste table, paste the beats Claude just gave you. Where it says your rule, type your
2:09 world. Send it. You get three things back. The script, about 410 words, that's 2 minutes. A shot breakdown, one
2:17 row per line with the camera, the action, and the face. and the same script with 11 Labs tags like whispers and excited plus five title ideas. Save
2:26 the script and the tag version in your script folder. Step three, the voice. Go to 11 Labs text to speech and pick the
2:34 11v3 model. It's the one that understands the tags. Pick a young storyteller voice. Use the settings on
2:41 my site. Stability 0.5, similarity 0.8, style 0.3, speed 1.05. 05. Paste the
2:50 tagged script and generate. If one line sounds wrong, regenerate just that line. Download it as narration.mpp3.
2:58 [music] Now, the timings. Copy the word timings prompt and send it to Claude. It writes a small script called align_words.
3:07 py using whisper, [music] which is free.
3:09 Run it on your MP3. The command is in the files, and you get every word with its start and end time. Do this before you animate. Every cut in the video
3:18 lands on one of these words. Step four, set up the project and connect Claude.
3:24 Make one folder with five subfolders: research, script, audio, Blender, and output. The layout is on my site. Then
3:32 install the Blender MCP add-on from the link on my site and start its server in Blender. Open the Claude desktop app, link it to your computer, and connect
3:41 your project folder. Now Claude can run things in Blender. Copy the project rules prompt and paste it in first. It
3:48 tells Claude to save every step as a script, keep a log, credit every model, and stop and ask you if something's blocked. That way, you can rebuild
3:57 anything. [music] Quick thing, videos like this, straight sauce, no fluff, take a long time to make. All I ask is a like and a sub if you want more content
4:06 like this. Step five, [music] the characters. Download Roblox starter rigs from the link in Blender. Edit, preferences, add-ons, install from disk.
4:16 Pick the zip. Hover the 3D view, press N, click the starter rigs tab, and use the blocky rig. Copy rig facts and paste
4:24 it into Claude. It tells Claude which way the rig faces and how each bone moves. Most staging problems come from skipping this. The rig comes with over
4:33 300 faces. Claude switches the face right on a word, so a kid goes from happy to shocked on the beat. For
4:40 clothes and hair, copy dress the characters. Describe each character's look where it says so, and send. Claude searches the Roblox catalog, downloads
4:49 real items, and shows you a contact sheet. Check it before you say yes. Two of my shirts were actually a hood and a hair. Then it maps the clothes onto the
4:58 Roblox template so they sit right on the body. Step six, build the world. Copy build the world. Type your location
5:06 where it says so and send. It only uses free models. Polyhaven for trees, rocks, and skies, and SketchFab for houses and
5:14 boats. For SketchFab, make a free account. Go to settings, password, and API, and copy your token. Save it in a
5:21 file calledsketchFab token. Never paste it in the chat.
5:26 Claude reads it from the file. Then it renders three test stills so you can check. And by the way, every step and every prompt in this video is on
5:34 creux.com, 100% free. If you're too lazy to copy them one by one, just hit download all.
5:41 You can even give the page to your agent and let it set everything up for you.
5:44 Step seven, light it. Ask for warm light and give every character its own light so faces never go dark. All the values are in render settings in the files.
5:54 Warm light reads best on a phone. Step eight, animate every shot. Copy animate shots. Put in the shot numbers you want.
6:03 Start with the first 40 seconds only and send. Claude cuts every shot on a word from your timings file [music] and gives each shot its own camera. The prompt
6:11 already includes the three rules that save the most time. Never put a key on the cut frame. Put the camera on the side the character faces. And anything
6:20 riding something, like a boat, uses the same key frame type as what it rides.
6:24 Once the first 40 seconds look right, do the rest. Step nine, preview and Q&A.
6:30 Render a fast preview. 25% resolution, two samples saved straight to an MP4.
6:36 Then have Claude render three stills per shot. [music] Start, middle, end.
6:41 [snorts] Look at everyone. Copy Q&A round. List what's wrong shot by shot and [music] send. Claude fixes the cause
6:48 in the script and rerenders only those shots. The common bugs and their fixes are in the Q&A checklist. [music] Step 10, the final render. This is the one I
6:58 told you about. First the render, then the part that decides if anyone watches it. In the render tab, Eevee with 16
7:04 samples. In the output tab, 1x 1,920 100% 24 frames persp.
7:13 [music]
7:15 Hit render animation and let it run.
7:17 Then install ffmpeg once. On Windows, it's wingget install gan.fmpg.
7:23 Copy the export command from my site and it joins your frames and your voice into one MP4. [music] Now the part that makes or breaks it,
7:31 making it look like his. Big captions, one word at a time, white with a black outline right on the voice. Light music
7:39 under it. And a title like his. Three to six words and one emoji. Same video without this and it won't get the views.
7:47 Then post it and make the next one in the same world. He didn't blow up from one video. He made a series. That's the
7:54 whole thing. Every prompt is on creux.com. Free. Make your first one this week.
```


---

# FILE: 10 RevanRants style/Model library.md

---
tags: [models, roblox]
created: 2026-12-05
---
# Model library

Free Toolbox models saved in Studio at **ServerStorage › ModelLibrary**. All scripts inside were deleted on insert, so nothing runs. A preview copy sits at Workspace › ModelPreview near (3000, 70, 3000); delete it when done.

| Name in Studio | Toolbox ID | What it is | Use for |
|---|---|---|---|
| Town_Brookhaven | 87344927263400 | Brookhaven-style block: houses, roads, school, about 255 x 334 studs | Street, front steps, neighbors |
| Town_Brookhaven_Big | 119527690415546 | Whole Brookhaven-style town, about 2944 x 2937 studs | Town square, crowd scenes, bike ride |
| Creature_TallMan | 15098307824 | Thin pale tall man mesh (not rigged) | The creature (RevanRants Pebble style) |
| Emoji_Shocked | 8056823600 | 3D :o emoji ball | Punchline props |

## Where to search yourself
- **Roblox Creator Store:** https://create.roblox.com/store/models (filter Free). Same as Studio's Toolbox › Creator Store.
- In Studio: Window › Toolbox › Creator Store, search e.g. "brookhaven", "school map", "cafeteria", "crowd", "emoji".
- Free models can hide bad scripts. Delete scripts after inserting, or ask me to insert them (I strip them).

## Still to find
- School hallway and cafeteria interior (search found jails and backrooms, not schools).
- Crowds: build from real avatar outfits with `Players:CreateHumanoidModelFromDescription` instead of free "army" models.


---

# FILE: 10 RevanRants style/RevanRants - viral formula.md

---
tags: [research, revanrants, style]
created: 2026-12-05
---
# RevanRants: how his Shorts go viral

Two biggest Shorts studied frame by frame: a sheet at 1 frame per second (2 per second in the hook), plus a cut scan at 4 frames per second. Face rules for our dino: [[Face scenarios]]. Models found: [[Model library]].

## Takeaways for our videos
- **Rule in the first 2 seconds**, then 8-12 quick example shots in the next 15 s (one clause = one shot, about 1-1.5 s each).
- **Camera never still:** slow push-ins and pans on every shot, hard cut every 1-2 s, whip-blur between hook shots.
- **Show the rule as an object:** signs ("DO NOT FEED", "LEVEL 5+"), numbers floating over heads, padlocks.
- **Real Roblox avatars** in full outfits, big crowds (100+) for "the whole town" moments, a mayor or authority in a suit.
- **Faces:** classic 2D Roblox faces, changed at each emotional beat. The hero is mostly neutral or worried, gritted teeth when bullied, big grin only at the win. Side characters get the loud faces (screaming neighbor, laughing bully).
- **Creature:** one simple mesh. It starts small, grows a bit each night, and the huge version is shown in parts (head close-up, legs, shadow on a wall).
- **Climax at night:** dark blue light, low angles, over-the-shoulder hero vs giant.
- **Props as punchlines:** 3D emoji balls, pizza box close-ups, sparkle effect on a clean bowl.
- **End:** the town changes, then a subscribe-button card and a joke CTA that calls back to the story ("or I will tell Pebble").
- **Title:** "In This Town, X Is DEADLY..🤯" + 1 emoji. Length 2:20-2:50.

## Raw notes
Channel: @RevanRants, 326K subs, 21 videos, all Shorts "#roblox #rblx #stories". Top: Food DEADLY 13M, Everyone Has A Level 11M, Sleeping Inside DEADLY 8.3M, Never Missed School 5.2M, Headless Flex 5.1M, Pet 4.4M. Low: Caseoh Taxes 24K, Lies 162K, Smiling 148K.
Titles: "In This Town/World/School, X Is DEADLY..🤯" + emoji. 1080x1920.

## Everyone Has A Level (Qn8FvNHfy4s, 2:24, 11.9M)
Pacing: frame-diff at 4 fps. Camera never still: slow push-ins and pans; hard cuts every ~1-2.5 s (peaks 0.25-3 s in hook = cut every 0.5-1 s for first 6 s).
Captions: ONE word, center, yellow fill black outline, small. Number labels float over heads (level counter = visual rule).
Shots: wide establishing street w/ giant gold figure (hook), babies in strollers, gym bleachers, "LEVEL 5+" door signs (rule shown as a sign), stone kid w/ rose next to him (gag). Hero lying in bed overhead shot (backstory). Bully intro: low close-up, big grin. Crowd laugh: medium of many avatars. Monster: tall thin mesh of glowing numbers, red sky, low angles + over-the-shoulder (hero back of head foreground, monster behind). Ending: crowd shots, color returns, bully close-up with new face, subscribe button card at end.
Characters: full real Roblox avatars (anime hair, outfits, Zoro-like friend, cowboy farmer bully) with CLASSIC 2D Roblox faces, not AltiWyre.
Faces seen: bully grin toothy (laugh at hero), bully mischievous evil grin, bully goofy buck-tooth grin (shocked/defeated end), sad girl frown (crowd), hero: calm smirk/neutral most of time, wide smile at victory. Hero face mostly CONSTANT; side characters swap.

## In This Town, Eating Food Is DEADLY (xddz7TmqTnw, 2:52, 13.1M)
Hook 0-15 s: one shot per clause, ~1-1.5 s each, 12 shots in 15 s: town table of gold statues, kids eating in cages (McDonald's outfits), cafeteria bars, ice cream shop slot, padlocked trash cans, upside-down picnic tables, "DO NOT FEED" sign. White whip-blur transitions between some shots. 3D emoji props (yellow shocked emoji ball, red "?") pop into shots as visual punchlines.
Story shots: hero on front steps eating burger (front + over-shoulder), neighbors reacting (woman scream close-up, man yelling close-up), curtains snap. Creature = skinny gray long-legged humanoid mesh, starts small behind fence, later huge; shown in parts (head close-up, legs, shadow on wall) when big. Sparkle VFX on licked-clean bowl. Pizza box close-ups (object inserts). Bike ride + stop sign. Huge crowd scene (100+ avatars holding padlocks). Mayor = top hat suit, stern face. Night town square, dark blue, blue flames/particles, single table lit. Ending: crowd comes out, subscribe button card + "Like and subscribe or I'll tell Pebble" (callback CTA).
Faces (classic Roblox faces, swapped per beat): hero neutral -> gritted grimace (bullied/cage) -> small worried "o" mouth (danger, night) -> big toothy grin (ending/CTA). Screaming woman: anime scream. Yeller: wide open mouth. Mayor: stern flat.

## Formula (both hits)
1. Title "In This Town, X Is DEADLY..🤯" + 1 emoji. Rule said in first 2 s, shown as a sign or floating label.
2. Hook = 8-12 rapid example shots in 15 s, one clause each, objects and signs, few faces.
3. Hero breaks rule unknowingly; neighbors over-react (scream/yell close-ups).
4. Secret creature/power grows night by night (bigger each shot).
5. Crowd turns on hero (huge crowd shot), authority figure (mayor) with stern face.
6. Climax at night, low angles, over-the-shoulder hero vs giant.
7. Twist: hero's kindness/weakness is the answer; town changes; CTA joke callback.
Pacing: 2:20-2:50 long, a cut every ~1-2 s, camera always pushing/panning, one-word captions. Realistic-ish Roblox maps (Bloxburg/Brookhaven-like houses, roads, school).

## Pacing measured (2026-12-05, cut scan of the 13M Short)
- Median shot **1.6 s**. Hook (first 16 s): a cut every **1.0–1.6 s**. Story: mostly 1–2.5 s. No shot longer than about 3 s.
- Dark night scenes look calmer but still cut every 1–2 s (confirmed on the 1 frame per second sheets).
- Every shot has camera movement (slow push-in or pan). One clause or one key noun of narration = one shot.
- Our first try used 2.5–6 s shots: too slow. Rule for us: plan shots at about 1.5 s, cut on every clause.


---

# FILE: 2 Video 2 - In This Town format/Video 2 - Format (first 2-30).md

---
url: https://www.youtube.com/watch?v=YhjjHh6Y2xc
creator: That Guy Animation (2.16K subscribers)
length: "4:33 (watched 0:00–2:30 only)"
date: 2026-11-14
tags: [video-breakdown, format]
---
# Video 2 - Format (first 2:30)

**"Making Viral Roblox Stories is STUPID EASY With Claude…"** by That Guy Animation. Watched **only the first 2:30**, as asked: the part about the *format*. At 2:30 he starts the build in Roblox Studio (MCP server settings), which I did not watch.

Frames: [[Video 2 - Frame by frame]] · Words: [[Video 2 - Transcript (to 2-30)]]

## The format he teaches
**Pipeline (0:10 card):** 1 RULE → 2 SHAPE → 3 BUILD → 4 VOICE.

**Tools (0:21):** Roblox Studio (free), Claude Code, any screen recorder. "You don't build anything. You don't animate anything. You tell Claude the story and then you press record." Description: Claude + ElevenLabs, with a free prompt in a Google Doc (not opened).

This is the **opposite route to Video 1**: Claude drives **Roblox Studio** directly (Studio as an MCP server) and you screen-record. Video 1 uses Blender. Video 2's route is the one we already have connected.

### Tip 1: one rule ("It all starts with one rule")
- Every story opens **"In this town…"** + something that shouldn't be true.
- Examples on screen: your front door changes colour when you're hiding something · the bridge only appears for people telling the truth · you stop growing the day you stop dreaming · **every time you lie, you shrink**.
- Why it works: **you can see it, nobody has to explain it**. The viewer instantly asks "wait, what happens when he lies again?" That question is the whole video.
- **The test:** can you see the rule *on a person or in the street*? If you have to explain it, it's the wrong rule.
- No ideas? Ask Claude: *"Pitch me ten 'In this town' rules for a Roblox story Short. Each rule must be something you can SEE on people or in the street. One line each, nothing else."* Pick the one that makes you say "wait, what happens then?"

### Tip 2: give it a shape
**The story shape** (drawn as a rising constellation):
THE RULE → LIFE UNDER IT → THE ONE KID (who notices something's wrong) → BUT ONE DAY… (the rule turns cruel) → THE CRISIS → A TWIST → **CLIFFHANGER**.

- Start on an image that makes you wait. His example: a window, a clock at **8:59**. Before anyone explains anything, you're waiting for 9:00.
- **Plant 3 small details early:** (1) something the kid has to repeat, (2) something odd the kid has noticed, (3) something a grandparent once said. **Then make every one pay off at the end.**
- **End on the next danger. No moral.** Never finish with "and that's when I learned…" (shown crossed out). "Nobody shares a lesson. They share a cliffhanger."

### Tip 3: go longer
- A 0:56 story vs a **2:29** story: the longer one gets **more watch time per view**, because it has room to *build the town, plant the details, land the twist*.
- **Put the rule on screen in the first second, written big.** No sound needed to get the idea, and no waiting to find out what it's about.

## Look and style of the video itself
- Dark navy, starry background throughout. Big glowing **serif capitals** in white and pale blue ("NO ANIMATOR.", "ONE RULE", "IN THIS TOWN…"). Red for warnings ("GET IT WRONG…"), yellow for key phrases.
- Burned-in subtitles in a white rounded sans with a dark shadow, bottom centre, one sentence at a time.
- Example Shorts appear as **rounded vertical cards with a soft blue glow**. Inside them the Shorts use **one-word yellow or white captions** in the middle ("shrink", "smoke", "teach", "pajamas", "window").
- Lists build line by line in rounded dark boxes with blue borders. Claude output is shown as a dark terminal (Claude Code), with the prompt highlighted in yellow.
- Pill labels in blue/yellow ("BUILD THE TOWN", "PLANT THE DETAILS", "LAND THE TWIST").

## The example Shorts seen in frames (his own, made in Roblox Studio)
- Girl in red hair/apron + yellow noob in a Tudor village: "every time you lie, you shrink". The on-screen rule card reads **"IN THIS TOWN, EVERY TIME YOU LIE, YOU SH(RINK)"**, white text on a dark rounded box at the top.
- Night house with a giant crescent moon with a face, smoking chimney.
- School hallway, girl with a cardboard box ("teach").
- Classroom with "Ms. Rovena" desk and homework board.
- A window and a red **9:00** clock.

## How this changes our Shorts
- Put the rule as **big text in the first second**. Added to [[Script v1 - The Lantern Town]].
- Use **3 planted details that pay off**. Also in the script.
- Choose a **cliffhanger** or the SensBlox warm "Now…" ending. Both are in the script.
- Aim for **2:00–2:30**.
- His route (Claude in Roblox Studio + screen record) is our route. See [[Setup checklist]].


---

# FILE: 2 Video 2 - In This Town format/Video 2 - Frame by frame.md

---
url: https://www.youtube.com/watch?v=YhjjHh6Y2xc
method: Paused and drawn to a canvas in the browser every 5 seconds from 0:00 to 2:30, plus a zoom on the Claude output at 1:17 and an extra frame at 1:38.
tags: [video-breakdown, frames]
---
# Video 2 - Frame by frame (0:00–2:30)

Summary in [[Video 2 - Format (first 2-30)]].

| Time | What the frame shows |
|---|---|
| 0:01 | Navy starry background. "**NO ANIMATOR.**" glowing white serif on the left. Two glowing vertical Short cards: a red-haired girl and a yellow noob in a village ("time"), and a crescent moon with a face over a house at night ("down"). Subtitle: "Every one of these stories was made without an animator." |
| 0:05 | "**ONE IDEA**" in gold, over a dark terminal box holding a long prompt (the story prompt, too small to read). Subtitle "Without an editor." |
| 0:10 | "**THE WHOLE PROCESS**": four circles joined by a line: **1 RULE** (lit yellow) · 2 SHAPE · 3 BUILD · 4 VOICE. |
| 0:15 | "BUT FIRST," alone. |
| 0:20 | "BUT FIRST, / **ONE RULE** / GET IT WRONG… (red) / …AND NOTHING ELSE SAVES THE VIDEO." |
| 0:25 | "**EVERYTHING YOU NEED**": a "ROBLOX STUDIO" card (empty baseplate) with a green **FREE** pill. |
| 0:30 | "NO BUILDING. / **NO ANIMATING.**" (second line blue). |
| 0:35 | "TIP 1 / IT ALL STARTS WIT(H)…" typing on, with two small yellow signposts at the bottom corners. |
| 0:40 | "**IN THIS TOWN…**" glowing. Subtitle "Look at how every one of these stories opens." |
| 0:45 | "…AND THEN SOMETHING THAT SHOULDN'T BE TRUE". First rule card types on: "IN THIS TOWN, your front door changes colour when you're h(iding something)", with a small orange door icon on the right. |
| 0:50 | Second card: "IN THIS TOWN, the bridge only appears for people telling the truth", with a little plank-bridge icon. |
| 0:55 | "**EVERY TIME YOU LIE,**" beside a Short card: the red-haired girl in an apron and the yellow noob, caption "**shrink**". The background is a blurred enlarged copy of the Short. |
| 1:00 | "**YOU CAN SEE IT.** / NOBODY HAS TO EXPLAIN IT." Short card: school hallway, a girl with a flower crown carrying a box, caption "teach". |
| 1:05 | Same, plus a quote box: "WAIT, WHAT HAPPENS WHEN HE LIES AGAIN?". Short card: a Tudor house at night, caption "smoke". |
| 1:10 | "**THE TEST**": a green-bordered card "CAN YOU SEE THE RULE / ON A PERSON, OR IN THE STREET?" with a small Short thumbnail. |
| 1:15–1:20 | "**NO IDEAS?**" then a yellow "**ASK CLAUDE**" pill over a Claude Code terminal. Prompt (yellow box): "Pitch me ten 'In this town' rules for a Roblox story Short. Each rule must be something you can SEE on people or in the street. One line each, nothing else." Answer: 1 everyone wears their shoes on the wrong feet · 2 nobody is allowed to walk on the grass, so the parks are full of people tiptoeing along the edges · 3 everyone wears the same red hat, except one kid · 4 you walk backwards past the mayor's statue · 5 umbrellas stay open all day, even when the sun is out · 6 every front door is painted the colour of the family's car · 7 kids carry their parents' backpacks to school · 8 you can only cross the street by hopping on one leg · 9 everyone's name is written in big letters on their shirt · 10 the streetlights stay on at noon and go off at midnight. "Cooked for 7s". |
| 1:25 | "TIP 2" alone. |
| 1:30 | "**THE STORY SHAPE**": stars joined by lines: THE RULE → LIFE UNDER IT. |
| 1:35 | … → THE ONE KID → BUT ONE DAY… → THE CRISIS. |
| 1:38 | Complete: … → A TWIST → **CLIFFHANGER** (the last star is big and gold). |
| 1:40 | Short card: night, a giant white hand/claw reaching toward a lit house window, caption "you". |
| 1:45 | "**A WINDOW.**" and a big red digital "**9:00**", "BEFORE ANYONE EXPLAINS A THING / YOU'RE WAITING FOR NINE O'CLOCK." Short card: a kid leaning out of a window at night, caption "my". |
| 1:50 | Empty starfield. Subtitle "Two tricks inside the shape." |
| 1:55 | "**PLANT 3 SMALL DETAILS EARLY**": cards 1/3 (a yellow quote mark) "SOMETHING THE KID HAS TO REPEAT", 2/3 (a gold coin/circle) "SOMETHING ODD THE KID HAS NOTICED". |
| 2:00 | Card 3/3 (a quote mark) "SOMETHING A GRANDPARENT ONCE SAID", and a green bar "**THEN MAKE EVERY ONE PAY OFF AT THE END ✓**". |
| 2:05 | "END ON THE NEXT DANGER." (gold) "**NO MORAL.**", and "AND THAT'S WHEN I LEARNED" crossed out in red. Short card: a street at dusk with trees and streetlights, people at the edge, caption "pajamas". |
| 2:10 | "TIP 3 / GO LONGER" fading in. |
| 2:15 | "**MORE WATCH TIME PER VIEW**": two Short cards. "UNDER A MINUTE **0:56**" (the lie-shrink one, caption "hard") vs a gold-bordered "TWO AND A HALF **2:29**" (the moon one, caption "window"). |
| 2:20 | Pills in between: **BUILD THE TOWN · PLANT THE DETAILS · LAND THE TWIST** (the last one yellow). |
| 2:25 | "PUT THE RULE / **ON SCREEN.** / IN THE FIRST SECOND." + "🔇 NO SOUND NEEDED". Short card with the rule box at the top: "IN THIS TOWN, / EVERY TIME YOU LIE, / **YOU SH(RINK)**" (last words yellow). |
| 2:29 | Same, plus "⏱ NO WAITING TO GET IT". The Short shows a classroom (Ms. Rovena's desk, homework board), caption "pencil". |

## What the frames add
- The rule box on his Shorts: **top of the frame, dark rounded box, white capitals, the punchline words in yellow**, there from frame one.
- His Shorts use **one-word captions centred low**, in white or yellow, the same as SensBlox.
- Claude's 10 rule pitches are listed above. They are a useful example of "visible" rules.
- The story-shape picture is easy to copy: rule → life → kid → but one day → crisis → twist → cliffhanger.


---

# FILE: 2 Video 2 - In This Town format/Video 2 - Transcript (to 2-30).md

---
url: https://www.youtube.com/watch?v=YhjjHh6Y2xc
tags: [transcript]
---
# Video 2 - Transcript (to 2:30)

That Guy Animation, "Making Viral Roblox Stories is STUPID EASY With Claude…", 4:33. Only the first 2:30 as asked. Auto captions.

Read with [[Video 2 - Frame by frame]].

```text
0:00 Every one of these stories was made without an animator, without a builder, without an [music] editor, just one idea, one prompt, and Claude running
0:07 Roblox Studio for me. In the next 6 minutes, I'm going to show you the whole process start to finish, and I'll give you the exact prompt, [music] free. But
0:14 first, there's one rule that decides whether any of these work, get it wrong, and nothing else you do will save the video. So, let's [music] start there.
0:21 Here's everything you need. Roblox Studio, which is free, Claude Code, [music] and any screen recorder. That's it. You don't build anything. You don't
0:29 animate anything. You tell Claude the story and then you press record. Tip [music] one. It all starts with one rule. Not a big idea, one rule. Look at
0:38 how every one of these stories [music] opens. In this town and then something that shouldn't be true. In this town, your front door changes color when you're hiding something. [music] In this
0:46 town, the bridge only appears for people telling the truth. In this town, you stop growing the day you stop dreaming.
0:52 [music]
0:53 Or the one you just saw. Every time you lie, you shrink. Here's why that works.
0:57 [music] You can see it. Nobody has to explain it. The second someone watches a kid get smaller, they're already asking, "Wait, what happens when he lies again?"
1:05 That question is your entire video. So, here's [music] the test. Can you see the rule on a person or in the street? If you have to explain it, it's the wrong
1:13 rule. No ideas? Ask Claude. Tell it to pitch [music] you 10 in this town rules and that everyone has to be something you can see. Then pick the one that
1:21 makes you say, "Wait, what [music] happens then?" Tip two, give it a shape.
1:26 Every story that works follows the same path. The rule. Life under the rule. The one kid who notices something's wrong.
1:33 Then one day something happens that makes the rule cruel. A twist and a [music] cliffhanger. Watch how this one starts. A window. A clock that says
1:41 8:59. Before anyone explains a thing, you're waiting for 9:00. [music] That's a rule doing its job and it's already ticking. Two tricks inside the shape.
1:50 First, [music] plant three small details early. Something the kid has to repeat. Something odd the kid has noticed. something a grandparent once said.
1:57 [music] Then make every single one pay off at the end. Second, end on the next danger. No moral. Never finish [music]
2:04 with. And that's when I learned. Nobody shares a lesson. They share a cliffhanger. Tip three, go longer than you think you should. This one is under a minute. This one runs two and a half.
2:14 The longer story gets more watch time per view [music] because it has room to build the town, plant the details, and land the twist and put the rule on
2:21 screen in the first second. Written out [music] big. then nobody needs the sound to understand the idea and nobody has to wait to find out what the story is [music] about. Okay, let's build one.
(stopped at 2:30 as asked)
```


---

# FILE: 3 SensBlox research/Formula table (step 1).md

---
tags: [step-1, formula]
made_with: "[[01 Find the formula]]"
---
# Formula table (step 1)

Step 1 done as he says: the 10 most-viewed SensBlox Shorts ([[SensBlox top 10]]), transcripts in `Transcripts/`, then "the story beats they all share, as a table: beat, timestamp, what happens, opening line. Only what repeats."

**Two of the 10 are a different format.** "I Became A Roman Soldier" and "I Woke Up On A Gigantic Ship" are 50-second "I traveled back in time / I woke up in…" comedy chains. The table below is built from the other **8**.

## The beats they share
| # | Beat | Timestamp (range across the 8) | What happens | Opening line |
|---|---|---|---|---|
| 1 | World hook | 0:00 | One magical rule of the world, said in the first sentence | **"In this world, …"** (8/8) |
| 2 | Wonder montage | 0:02–0:20 | 3 quick, concrete, often funny examples of the rule (Mr. Finch's chest full of sand; fire kids toast marshmallows on their fingertips; owl kids do homework at 3 a.m.) | **"You see, …"** (8/8) |
| 3 | The one rule | 0:09–0:22 | A law nobody breaks (be back before sunset; never mix; never sail in a thunderstorm) | **"And there's only one rule."** (4/8; the others state the limit without the line) |
| 4 | Omen | 0:17–0:45 | A strange detail that the twist explains later (seagulls fly inland; the volcano grows; the kraken never eats anyone; never needed a nightlight) | **"But here's the weird part."** (2/8), "But I noticed something weird" (1/8), otherwise slipped into the intro |
| 5 | Underdog intro | 0:13–0:30 | The hero has the weakest, "useless" power and a mean nickname everyone copies (mud boy, slime, fish boy, scaredy-cat, blackout) | **"My name is Sens."** (3/8), or "The stone gave me snail" / "My ghost is a goldfish"; the hero is **Sens** in the 3 that name him |
| 6 | Bully with the best power | 0:20–0:36 | A strong kid (Rex = bull, Duke = ghost Great Dane, Kai = fire) starts the nickname: "Now everyone calls me ___" | "Then there's [Name]." |
| 7 | Wisdom line | 0:28–0:45 | An elder's saying, or a gift from a parent, that unlocks the ending (Grandpa's conch; "Water puts out fire…"; "When you're scared, you hide under the biggest thing") | **"[Grandma/Mom/Dad] always says…"** (3/8), a saying given once (1/8), or an object from a parent (necklace, box) (2/8) |
| 8 | Disaster | 0:37–1:05 | The set-piece, triggered by "Then came the [trip/battle/parade]" or "Until…". Every strong kid tries and fails, one by one. Short lines, sound effects: Crack! Boom! Whoosh! Splat! | **"Then came …"** / "Until …" |
| 9 | Realisation | 0:58–1:19 | The twist explains the omen (the sea took a breath; the war made the volcano; it wasn't attacking, it was hiding) | **"That's when I understood."** (1/8) or the twist said straight ("It wasn't attacking us. It was hiding.") |
| 10 | Underdog wins | 1:05–1:50 | The "useless" power is the only one that works; the hero saves the bully or the whole town. The wisdom line is repeated at the key moment | Wisdom line repeated |
| 11 | Warm button | last 5–10 s | Status flipped, a callback joke tied to the nickname or the power | **"Now, …"** (7/8) |

## Numbers
- Length: 1:45–2:13 (median about 1:55). His ~410 words at 3.3 words/second fits.
- First sentence = world rule, every time. No intro, no "hey guys".
- About 1–2 lines of dialogue per story, always short ("Slime, hurry." / "Kiddo.").
- Twist type: the danger is **misunderstood**, not evil, in 5/8 (the kraken is scared, the zombies want the cure, the sea queen is mom, the sea is breathing, the war made the volcano).
- Family is the emotional key in 6/8 (Grandpa, Mom, Dad).

## What Kreelux's Claude table showed (frame 1:26–1:47)
The same 10 beats with times 0:00, 0:04, 0:09, 0:13, 0:18, 0:26, 0:31, 0:38, 0:45, 0:52. Those times are squeezed into the first minute; the real Shorts spread the disaster and win across 0:40–1:50. Use the ranges above.

## How the two videos fit together
- SensBlox / Video 1 says **"In this world"** and ends **warm** ("Now…").
- [[Video 2 - Format (first 2-30)]] says **"In this town"**, puts the rule **written big on screen in the first second**, plants **3 details**, and ends on the **next danger, no moral**.
- They agree on: one visual rule first, the kid who notices, a disaster, a twist that pays off planted details, about 2 to 2.5 minutes.
- Our [[Script v1 - The Lantern Town]] uses SensBlox's beats and Video 2's three planted details plus the on-screen rule. It also has a cliffhanger ending as an option.


---

# FILE: 3 SensBlox research/SensBlox top 10.md

---
channel: https://www.youtube.com/@SensBloxx/shorts
subscribers: "235K (Nov 2026; 208K in Video 1)"
videos: 34
tags: [sensblox, competitor]
---
# SensBlox top 10

The channel Video 1 copies ([[Video 1 - Overview]]). Sorted by Popular, Nov 2026. Every transcript is in `Transcripts/`.

| # | Short | Views | Format |
|---|---|---|---|
| 1 | [[01 The Ocean Pulls Back]] 🌊 | 30M | 10-beat |
| 2 | [[02 Water And Fire Don't Mix]] ❌ | 30M | 10-beat |
| 3 | [[03 Don't Cross The Blue Line]] 🌊 | 25M | 10-beat (loose) |
| 4 | [[04 The Stone Gives You Animal Powers]] ✨ | 22M | 10-beat |
| 5 | [[05 I Became A Roman Soldier]] | 15M | time-travel comedy |
| 6 | [[06 Your Pets Turn Into Ghosts]] 👻 | 13M | 10-beat |
| 7 | [[07 Midnight Radio Tower]] 📻 | 10M | 10-beat |
| 8 | [[08 I Woke Up On A Gigantic Ship]] | 7.5M | time-travel comedy |
| 9 | [[09 The Thunder Scares Me]] ⛈️ | 5.2M | 10-beat |
| 10 | [[10 Powers Come From Stars]] 🌟 | 3.8M | 10-beat |

## Patterns across the 10
- **Titles:** 3–5 words, Title Case, one emoji at the end for the story ones. The two comedy ones are ALL CAPS with "..." and no emoji.
- **Hero:** named "Sens" (the channel name) in 3 of the story Shorts; always a first-person kid narrator.
- **Rules that are visible:** the ocean leaves, kids bend fire/water, a glowing blue line in the sea, a power from a stone, ghost pets, zombies walking to a tower, a kraken in storms, a star per baby.
- **"Useless" power wins:** shells that sing, mud, gills, snail stickiness, a goldfish ghost, climbing, being scared, being a star.
- **Look (from the frames in Video 1):** warm golden-hour Blender lighting, classic blocky Roblox avatars with HD faces, real-scale towns, docks and lakes, one-word white captions.

Formula: [[Formula table (step 1)]].


---

# FILE: 3 SensBlox research/Transcripts/01 The Ocean Pulls Back.md

---
channel: SensBlox (@SensBloxx)
views: 30M
url: https://www.youtube.com/watch?v=YC7kiScw35Q
format: 10-beat
tags: [sensblox, transcript]
---
# 01 The Ocean Pulls Back

The Ocean Pulls Back 🌊 (30M) — YC7kiScw35Q

Format: **10-beat**. Part of [[SensBlox top 10]]; beats pulled out in [[Formula table (step 1)]].

Auto captions from YouTube, timestamps kept. Spelling errors are YouTube's (e.g. "conchk" = conch).

```text
0:00 In this world, [music] once every 100 years, the ocean pulls back for one whole day, and you can walk on the bottom of the sea. You see, the night
0:08 before, the whole town builds ladders down the cliffs. At sunrise, the water just leaves, miles of it. People walk between shipwrecks. [music] Kids climb coral cliffs taller than houses. Mr.
0:18 Finch found a treasure chest. It was full of sand. He's still happy about it.
0:22 And there's only one rule. Be back on shore before sunset. That's when the sea comes home. But here's the weird part.
0:28 This morning, every seagull in town flew inland. Not one stayed on the beach. My name is Sens. I collect shells, hundreds of them. Hold one to your ear, and it
0:37 hums its own little song. I know [music] everyone. Kids say it's the most boring hobby on earth. Grandpa gave me his old conchk passed down since the last low
0:45 tide. When the sea's coming home, he said, "The shells start to sing." At sunrise, the sea pulled back. The whole
0:52 town climbed down. Glowing coral, giant whale bones, a sunken pirate ship lying on its side. I walked three miles out,
0:59 farther than anyone. Noon, I picked up a shell. It was singing, then another and another. Every shell on the seafloor singing at once, hours early. I looked
1:08 at the horizon. It was rising. The sea didn't leave for the day. It pulled back to take a breath for the biggest wave in 100 years, and the whole town was miles
1:17 out on the seabed. I screamed. Nobody heard me. Then I remembered Grandpa's conchk. I climbed the mast of the pirate ship, [music] took the deepest breath of my life, and blew. Wow. [screaming] Ah!
1:28 It [snorts] rolled across the seafloor like thunder. Everyone turned. They saw the wave and they ran. Families sprinting between shipwrecks. Dads carrying kids on their shoulders.
1:37 Grandmas climbing ladders faster than I've ever seen. The wave was a wall now, taller than the cliffs, dark green with sunlight shining through it. I slid down
1:46 the mast and ran. 3 m. I hit the bottom of the ladder and climbed. Behind me, the roar got louder. A hand grabbed my wrist and pulled me over the top. Mom.
1:55 The waves slammed into the cliffs below us. Boom! Spray [music] shot a 100 ft into the air and fell like rain over the whole town. I looked around. Every
2:04 family, every kid, every grandma, everyone made it. Now Grandpa's conchk hangs in the town hall. And 100 years
2:11 from now, at noon, someone will blow it just in case.
```


---

# FILE: 3 SensBlox research/Transcripts/02 Water And Fire Don't Mix.md

---
channel: SensBlox (@SensBloxx)
views: 30M
url: https://www.youtube.com/watch?v=XgHrK-zRj2k
format: 10-beat
tags: [sensblox, transcript]
---
# 02 Water And Fire Don't Mix

Water And Fire Don't Mix ❌ (30M) — XgHrK-zRj2k

Format: **10-beat**. Part of [[SensBlox top 10]]; beats pulled out in [[Formula table (step 1)]].

Auto captions from YouTube, timestamps kept. Spelling errors are YouTube's (e.g. "conchk" = conch).

```text
0:00 In this world, there are two kingdoms.
0:02 One bends fire, one bends water. And they've been at war for 300 years. You see, fire kids toast [music] marshmallows on their fingertips. Water
0:10 kids never need umbrellas. The rain just goes around them. The river between the kingdoms boils half the year. And there's only one rule. Never mix. Fire
0:19 marries fire. Water marries water. But here's [music] the weird part. Right on the border sits a giant volcano. Every year it grows a little taller, and both
0:27 kingdoms blame each other. My name is Sens. My mom is fire. [music] My dad is water. They broke the rule. And I got the worst power in the world. Mud. I wave my hand and a puddle goes splat.
0:38 Kids on both sides call me mud boy. Dad always tells me water puts out fire.
0:42 Fire boils water. Together they make something new. I thought something new just meant something gross. Then came
0:49 the great battle. Both armies lined up on either side of [music] the volcano. Whoosh! Fireballs the size of houses.
0:56 Crash! tidal waves smashing them out of the sky. Then the volcano woke up. Boom!
1:01 The top blew off and a river of lava came pouring down straight toward both kingdoms. The fire army threw fire at it. The lava just grew. The water army
1:09 threw waves at it. Steam! Nothing could stop it. That's when I understood. For 300 years, every fireball and every wave
1:18 had sunk into the ground. The war made the volcano. I ran straight into the path of the lava. Mom screamed my name.
1:25 Water puts out fire. Fire boils water.
1:27 Together they make something new. I slammed my hands into the ground and I pulled. Splat. A puddle. The lava kept coming. I pulled harder. The earth rose
1:36 up in front of me. Mud. Miles of it. A wall taller than the castles. The lava hit it and the mud did what fire [music]
1:44 couldn't and water couldn't. It cooled the lava into stone. The lava stopped.
1:49 Both armies stood there silent. [music] Then a fire kid walked up and touched the wall. Then a water kid. We carved a road across the top of it. Now it's a
1:57 bridge. Fire kids and water kids cross it every day. And on both sides, kids are covered in mud. Because now everybody wants to be Mud Boy.
```


---

# FILE: 3 SensBlox research/Transcripts/03 Don't Cross The Blue Line.md

---
channel: SensBlox (@SensBloxx)
views: 25M
url: https://www.youtube.com/watch?v=kVLq4xxQKUE
format: 10-beat (loose)
tags: [sensblox, transcript]
---
# 03 Don't Cross The Blue Line

Don't Cross The Blue Line 🌊 (25M) — kVLq4xxQKUE

Format: **10-beat (loose)**. Part of [[SensBlox top 10]]; beats pulled out in [[Formula table (step 1)]].

Auto captions from YouTube, timestamps kept. Spelling errors are YouTube's (e.g. "conchk" = conch).

```text
0:00 In this world, there's a kingdom under the sea. And there's one rule. Humans and sea people must never meet. You see, out past the reef, there's a glowing
0:08 blue line in the water. Go below it and you can't breathe. And the sea guards take you. Nobody who goes below the line ever comes back up. So, every boat here
0:17 has a bell. Kids only swim in the shallow part. I always wear my hood, even at the beach. Even in the water. My best friend Leo says I look like a wet
0:25 turtle. I never get cold in the water. I can stay in the bath for an hour without coming up. And behind my ears, it always itches when I'm near the sea. My mom
0:33 left when I was a baby. All she left me was a shell necklace. Then one stormy afternoon, Leo dared me to jump off the
0:40 cliff. I said no, so he jumped. A wave smashed him against the rocks and he didn't come up. I saw him sinking past the reef toward the glowing blue line.
0:49 Every bell started ringing, but nobody goes below the line. I jumped. I swam down, down, down. I passed the blue
0:57 line. My lungs were burning. I opened my mouth to scream and I breathed. Water rushed in and it felt like air. Behind
1:04 my ears, something was moving. Gills. I could breathe underwater. And then I saw it. A whole kingdom. Coral towers,
1:11 glowing fish, and a palace made of shells. Two sea guards were carrying Leo toward it. I followed them into the palace, and there on a throne was the
1:20 sea queen. "A human crossed the line," she said. "He stays. He's my best friend, I said. Let him go, she looked
1:27 at me at my gills, then at my shell necklace. Her face changed. She reached up and touched an empty spot on her own neck where a necklace used to be. Where
1:35 did you get that? She whispered. My mom gave it to me. The sea queen stood up and she hugged me. I had to come home, she said. The sea doesn't let us stay up
1:43 there, but I never stopped watching you swim. She let Leo go. I swam him all the way up to the beach. He coughed. He stared at my gills. Dude, the next day
1:52 at school, I took my hood off and every Sunday I swim down for dinner with my mom.
```


---

# FILE: 3 SensBlox research/Transcripts/04 The Stone Gives You Animal Powers.md

---
channel: SensBlox (@SensBloxx)
views: 22M
url: https://www.youtube.com/watch?v=WKVdYOh0Xls
format: 10-beat
tags: [sensblox, transcript]
---
# 04 The Stone Gives You Animal Powers

The Stone Gives You Animal Powers ✨ (22M) — WKVdYOh0Xls

Format: **10-beat**. Part of [[SensBlox top 10]]; beats pulled out in [[Formula table (step 1)]].

Auto captions from YouTube, timestamps kept. Spelling errors are YouTube's (e.g. "conchk" = conch).

```text
0:00 In this world, on your first day of school, you get one animal power. You see, you put your hand on the old stone by the school gate, and it chooses for
0:07 you. Whatever it gives you, you keep forever. So, cheetah kids win every race. Owl kids do their homework at 3:00 a.m. And eagle kids never lose a ball on
0:15 the roof. The stone gave me snail. I'm slow. I leave a sticky trail on the hallway floor. And when I'm scared, I curl up inside my hoodie. But snail can do one thing. I stick to anything.
0:26 Walls, ceilings, the bottom of the slide. And when it's wet, I stick even harder. Then there's Rex. Rex got bull.
0:32 He's the strongest kid in school. He carries me around like a backpack. He sticks me to the lunchroom window so everyone can see. And he calls me slime.
0:39 Now everyone calls me slime. Until our class trip to Cliffside Park. Halfway up the trail, the sky went black and it started to pour. Everyone ran for the
0:47 bus except Rex. "Bulls don't run from rain," he yelled and he stomped out onto the lookout rock. "Crack!" the rock broke. Rex slid straight down the cliff
0:55 and grabbed a tiny ledge 50 ft down right over the river. An eagle girl jumped to fly down to him. The wind threw her back. A cheetah kid tried
1:03 climbing down. He slipped on the wet rock. The teacher's rope was too short.
1:06 The cliff was soaking wet, too slippery for anyone. Anyone except me. I looked at the rain. I looked at Rex and I went over the edge. Hands stuck, knees stuck
1:15 one inch at a time. The wind pulled at my hoodie, but I didn't move. Slime, hurry. I can't hurry. I'm a snail. His fingers slipped. I grabbed his wrist.
1:23 Then I did the thing snails do best. I held on. "Climb me," I said, and Rex did the thing bulls do best. He pulled himself up over my back all the way to
1:32 the top. Then he reached down with one arm and lifted me up like I weighed nothing. The whole class was standing in the rain, staring. Nobody called me
1:40 slime again. And now, every time it rains, Rex walks me to school slowly.
```


---

# FILE: 3 SensBlox research/Transcripts/05 I Became A Roman Soldier.md

---
channel: SensBlox (@SensBloxx)
views: 15M
url: https://www.youtube.com/watch?v=NziMyM6TtcE
format: other: time-travel comedy
tags: [sensblox, transcript]
---
# 05 I Became A Roman Soldier

I BECAME A ROMAN SOLDIER... (15M) — NziMyM6TtcE   [different format: "I traveled back in time" comedy chain]

Format: **other: time-travel comedy**. Part of [[SensBlox top 10]]; beats pulled out in [[Formula table (step 1)]].

Auto captions from YouTube, timestamps kept. Spelling errors are YouTube's (e.g. "conchk" = conch).

```text
0:00 I traveled back in time and accidentally became a Roman soldier. Everything was going fine until our commander screamed, "Charge." So, naturally, I turned around and started running in the opposite
0:07 direction. Then, I remembered [music] I was surrounded by 10,000 Roman soldiers.
0:10 So, I turned around again and charged toward the enemy while screaming like I actually knew what I was doing. I immediately got hit in the face with a shield. I fell over, dropped my sword,
0:18 accidentally picked up someone else's sword, and kept running. Then, an enemy soldier chased me, so I threw the sword at him. I missed. The sword hit our commander. He fell off his horse. His
0:25 horse got scared and charged straight into the enemy army. The enemy army panicked and started running away. So, I started chasing them because I thought that was what we were supposed to do.
0:32 Suddenly, everyone was running. Nobody knew why. I jumped onto a horse, screamed for Rome, and accidentally rode straight into the enemy camp. I knocked over a tent, crashed [music] into their food supply, and somehow started a fire.
0:41 The enemy commander looked at me, dropped his weapon, and surrendered.
0:44 Then, our commander walked up to me, put his hand on my shoulder, and said, "This man knows no fear." Everyone started cheer and that's how I became
```


---

# FILE: 3 SensBlox research/Transcripts/06 Your Pets Turn Into Ghosts.md

---
channel: SensBlox (@SensBloxx)
views: 13M
url: https://www.youtube.com/watch?v=50yE_fuZ5yo
format: 10-beat
tags: [sensblox, transcript]
---
# 06 Your Pets Turn Into Ghosts

Your Pets Turn Into Ghosts 👻 (13M) — 50yE_fuZ5yo

Format: **10-beat**. Part of [[SensBlox top 10]]; beats pulled out in [[Formula table (step 1)]].

Auto captions from YouTube, timestamps kept. Spelling errors are YouTube's (e.g. "conchk" = conch).

```text
0:00 In this world, when your pet dies, it comes back as a ghost and guards you forever. You see, ghost dogs walk you to school. Ghost cats chase away bad
0:08 dreams, and ghost horses carry [music] kids home in the snow. But a ghost can only go where it could go alive. My ghost is a goldfish. His name is
0:15 Bubbles. He floats next to my head in a bowl of nothing. He can't bark. He can't bite. He just glows a little orange.
0:21 When the other kids play fetch with their ghosts, I throw a stick for Bubbles. He just watches it fly. And then there's Duke. Duke has a ghost dne
0:28 named Tank the size of a car. Duke uses bubbles as a nightlight. On the bus before sunrise, he reads his comics by my fish. He calls me fish boy. Now
0:36 everyone calls me fish boy. Everyone except Mia. Her ghost owl can see in the dark until winter when the whole school went skating on frozen lake. Duke skated
0:45 way out past the flag. Duke, the ice is thin. Crack. He went straight through.
0:49 Gone under the ice. Tank dove after him and bounced off, howling. Ghost dogs can't swim. Mia's owl flew in circles, but even an owl can't see through ice.
0:58 Our teacher ran out with a rope, but you can't throw a rope to someone you can't see. Under there was black water and no way to find the hole. No way for anyone except a fish. I looked at Bubbles. Go.
1:08 Bubbles dove into the water like it was air. And under the ice, a little orange light started to glow. It swam in circles. 10 seconds, 20. Then [music] it
1:16 stopped right under Duke's hand. And it swam back toward the hole slowly so Duke could follow. Glow, glow, glow. I lay
1:23 flat on the ice, stuck my arm into the freezing water, and waited. My fingers went numb. A hand grabbed mine. I pulled. Tank grabbed Duke's collar and
1:31 pulled harder. Duke came out coughing, blue, and shaking. And floating right behind him was a tiny orange fish. The whole school was standing on the shore,
1:39 staring. Then Mia started clapping. And then everyone did. Nobody called me fish boy again. Now every morning, Tank walks me to school with bubbles riding on his
1:47 head. And Duke, he sleeps with an orange nightlight.
```


---

# FILE: 3 SensBlox research/Transcripts/07 Midnight Radio Tower.md

---
channel: SensBlox (@SensBloxx)
views: 10M
url: https://www.youtube.com/watch?v=BYXLtwaE-kw
format: 10-beat
tags: [sensblox, transcript]
---
# 07 Midnight Radio Tower

Midnight Radio Tower 📻 (10M) — BYXLtwaE-kw

Format: **10-beat**. Part of [[SensBlox top 10]]; beats pulled out in [[Formula table (step 1)]].

Auto captions from YouTube, timestamps kept. Spelling errors are YouTube's (e.g. "conchk" = conch).

```text
0:00 In this world, every night at midnight, every zombie in the city starts walking toward the old radio tower. You see, they come out of the streets, the
0:07 subways, the empty malls, thousands of them, all going the same way. And at sunrise, they turn around and walk back.
0:14 Nobody knows why. That's why our bunker is the farthest one from the tower. We sleep in shifts and nobody ever goes outside at night. The ones who did are
0:22 walking with them now. And me, I'm the best climber in the bunker. Ladders, pipes, the water tank. Dad taught me before he left on a supply run 2 years
0:31 ago. He never came back. Every night I watched the zombies through the periscope. And one night I saw a zombie wearing dad's orange jacket walking to
0:39 the tower with the rest. Grandma always says one thing. Even lost things remember where they're going. So the next night I followed them through the
0:46 dark streets, past cars covered in vines, zombies everywhere, groaning shoulderto-shoulder. I walked right in the middle, slow like them. A zombie turned and sniffed me. I held my breath.
0:57 It turned away. At the tower, they stopped. Thousands of them staring up.
1:02 And from the top of the tower, a voice crackled out of a speaker. The cure is at the top of the tower. Climb. Over and over. I knew that voice. It was dad's.
1:11 The zombies weren't attacking the tower.
1:12 They were trying to reach the cure. They just couldn't climb. But I can. I grabbed the ladder. Up, up, up. A hand grabbed my slipper. It came off. I kept
1:21 climbing. Past the rooftops, past the clouds. At the top, the wind almost pulled me off. And there it was, a huge
1:28 tank glowing green with one big lever and a note in dad's handwriting. If you're reading this, you made it farther than me. I pulled the lever.
1:37 Green mist sprayed out of the tower like a fountain. All over the crowd, and one by one, the groaning stopped. Thousands of people blinked and looked at their
1:45 hands. And at the bottom of the ladder, a man in an orange jacket looked up.
1:49 Kiddo. Now the tower is a lighthouse. At midnight, nobody walks to it anymore except me and dad. We climb it together.
```


---

# FILE: 3 SensBlox research/Transcripts/08 I Woke Up On A Gigantic Ship.md

---
channel: SensBlox (@SensBloxx)
views: 7.5M
url: https://www.youtube.com/watch?v=89CM4hYgQGE
format: other: time-travel comedy
tags: [sensblox, transcript]
---
# 08 I Woke Up On A Gigantic Ship

I WOKE UP ON A GIGANTIC SHIP... (7.5M) — 89CM4hYgQGE   [different format: "I woke up in history" comedy]

Format: **other: time-travel comedy**. Part of [[SensBlox top 10]]; beats pulled out in [[Formula table (step 1)]].

Auto captions from YouTube, timestamps kept. Spelling errors are YouTube's (e.g. "conchk" = conch).

```text
0:00 I woke up and found myself on a huge ship in the year 1912. I looked around and realized we were in the middle of the North Atlantic Ocean. Then I looked at the ship I was standing on and it suddenly hit me. I was on the Titanic.
0:09 This is probably the worst ship I could have woken up on. So I immediately ran to the captain. Captain, turn the ship around. He looked at me like I was insane. Why? An iceberg is coming. Sir,
0:17 there is no iceberg. It's coming. Trust me. He told the crew to get me out. I sprinted across the ship, jumped over a table, crashed into a waiter, and somehow ended up on the bridge. Then
0:24 suddenly, oh my goodness, there's an iceberg. Everyone looked outside. There it was. A massive iceberg. The captain yelled, "Turn this freaking ship around." The crew started turning the ship, but it wasn't turning fast enough.
0:33 Everyone on the ship was panicking. Some people jumped into the water to try and swim. Others tried using the emergency lifeboats, but they weren't enough for everyone. I just stood there watching
0:41 everything unfold on that chaotic, fateful night. The ship was just a couple meters away until it crashes into the iceberg. Then the captain said to me, "Thanks for trying to warn us, but
0:49 history can never be changed." And at that final moment, the Titanic sank into history. And then I finally
```


---

# FILE: 3 SensBlox research/Transcripts/09 The Thunder Scares Me.md

---
channel: SensBlox (@SensBloxx)
views: 5.2M
url: https://www.youtube.com/watch?v=UnG4zUR9p9s
format: 10-beat
tags: [sensblox, transcript]
---
# 09 The Thunder Scares Me

The Thunder Scares Me ⛈️ (5.2M) — UnG4zUR9p9s

Format: **10-beat**. Part of [[SensBlox top 10]]; beats pulled out in [[Formula table (step 1)]].

Auto captions from YouTube, timestamps kept. Spelling errors are YouTube's (e.g. "conchk" = conch).

```text
0:00 In this world, [music] a giant kraken lives off our coast. And every thunderstorm, it attacks ships. You see, it's bigger than our whole island.
0:07 Fishermen tie bells to their boats to scare it away. The harbor has a net so big it took 20 years to knit. And there's only one rule. Never sail in a
0:16 thunderstorm. The Kraken has never eaten anyone. It drags ships under, and a minute later, the sailors float back up, soaked, scared, but fine. And it only
0:24 ever comes when there's thunder. My name is Sens. I'm scared of thunder, too.
0:28 Every storm I hide under my blanket until it's over. Kids call me scaredy-cat. Mom always says, "When you're scared, you hide under the biggest thing you can find." Then came
0:37 the class field trip. A fairy ride to the lighthouse island. Blue skies.
0:41 Halfway [music] there, the sky turned black. Crack. Tentacles thicker than trees rose out of the waves all around us. One wrapped around the ferry and
0:49 lifted it out of the water. And then I saw its eye as big as our school. And it was shaking. Crack. The kraken flinched.
0:56 It pulled the ferry over its head like a blanket. I knew that look. I make that face every storm. It wasn't attacking us. It was hiding. When you're scared,
1:05 you hide under the biggest thing you can find. And to a kraken, the biggest thing is a ship. The ferry was cracking. 30 kids 100 ft in the air. So, I untied the
1:14 fair's big canvas sail, climbed over the railing, [music] onto the tentacle, slimy, cold, shaking. I climbed all the way up to its head in the pouring rain.
1:23 Crack! The kraken squeezed its [music] eye shut. I threw the sail over it like a blanket and pulled it tight.
1:29 Everything went still. Slowly, gently, [music] the kraken lowered the ferry back onto the water. Then it waited out the storm with the sail over its eye. I
1:37 sat on its head the whole time, [music] patting it. "It's okay," I whispered.
1:41 "I'm scared, too." When the sun came out, it peakedked out from under the sail. Then, it sank back into the sea, slow and happy. Now, every thunderstorm,
1:50 the whole town lowers a giant blanket into the sea. Nobody's been dragged under since. We even gave it a name, blanket. And me, I still hide under my
1:58 blanket when it [music] thunders. But now I know somebody out there is doing the same thing.
```


---

# FILE: 3 SensBlox research/Transcripts/10 Powers Come From Stars.md

---
channel: SensBlox (@SensBloxx)
views: 3.8M
url: https://www.youtube.com/watch?v=UooQLiHInV8
format: 10-beat
tags: [sensblox, transcript]
---
# 10 Powers Come From Stars

Powers Come From Stars 🌟 (3.8M) — UooQLiHInV8

Format: **10-beat**. Part of [[SensBlox top 10]]; beats pulled out in [[Formula table (step 1)]].

Auto captions from YouTube, timestamps kept. Spelling errors are YouTube's (e.g. "conchk" = conch).

```text
0:00 In this world, every baby gets a star.
0:02 You see, the night you're born, a new star lights up in the sky, and [music] that star gives you your power. Big stars give big powers. Little stars give
0:11 little ones. So, every kid knows exactly where their star is. They point at it from their bedroom windows. They wave at it before bed. Kai's star is bright red.
0:20 He can throw fire. Zara's star is gold.
0:22 She can fly. And on the night I was born, nothing lit up. Just an empty, dark spot in the sky. No star, the doctor said. No power. Kids called me
0:31 blackout. At sleepovers, everyone pointed to their stars. I just pointed at the dark spot. That's mine, I'd say.
0:38 Everyone laughed. But I noticed something weird. I never needed a nightlight. Not once. When the power went out, I could still see everything.
0:45 And mom kept a little box in her closet that she never let me open. Then one night, the stars started going out. One by one, all over the sky. Something called the dark was swallowing them.
0:55 Every time a star went out, a kid lost their power. Kai's fire fizzled. Zara fell out of the sky. By midnight, there was only one star left and the dark was
1:04 coming for it. The whole town stood in the street crying. Looking up, Mom grabbed my hand. She took me to her closet and she opened the box. Inside
1:12 was a rock, glowing, warm. The night you were born, she said, a star fell into [music] our backyard. I picked it up and when I came inside, you were glowing.
1:21 You don't have a star. You are one. I looked down at my hands. They were glowing brighter and brighter. I ran into the street. The whole town backed away. Mom didn't. And I let it out.
1:32 Light exploded out of me. Straight up into the sky. It hit the dark. And the dark broke into a million pieces. And behind it, every star in the sky lit
1:41 back up. Kai's red, Zara's gold, every single one. And right in the middle of them, in the empty spot, a new star brighter than [music] all the others.
1:50 Now at sleepovers, everyone points to their stars. And then they point to me.
```


---

# FILE: 4 Prompts and templates/01 Find the formula.md

---
source: https://kreelux.com/downloads/roblox-animated-shorts-claude-blender/prompts/01-find-the-formula.txt
tags: [kreelux, prompt]
---
# 01 Find the formula

Copied word for word from `prompts/01-find-the-formula.txt` on Kreelux's free resources page. Back to [[The 10 steps]].

```text
Here are the transcripts of the 10 most-viewed Shorts from one channel.
Give me the story beats they all share, as a table: beat, timestamp, what happens, opening line.
Only what repeats. No summaries.

[PASTE TRANSCRIPTS]
```

**Note:** Step 1. Result: [[Formula table (step 1)]]


---

# FILE: 4 Prompts and templates/02 Write the script.md

---
source: https://kreelux.com/downloads/roblox-animated-shorts-claude-blender/prompts/02-write-the-script.txt
tags: [kreelux, prompt]
---
# 02 Write the script

Copied word for word from `prompts/02-write-the-script.txt` on Kreelux's free resources page. Back to [[The 10 steps]].

```text
Write an original ~410-word script for a 2-minute vertical Short.
Kid narrator, first person, short sentences, kid-safe, hopeful.
Follow this 10-beat structure: [PASTE TABLE]
World rule: [YOUR RULE]

Then give me:
1. A shot breakdown: one row per line (camera, action, effects, face).
2. The same script with ElevenLabs v3 tags like [whispers] and [excited].
3. 5 titles: 3–6 words + one emoji.
```

**Note:** Step 2. Result: [[Script v1 - The Lantern Town]]


---

# FILE: 4 Prompts and templates/03 Word timings.md

---
source: https://kreelux.com/downloads/roblox-animated-shorts-claude-blender/prompts/03-word-timings.txt
tags: [kreelux, prompt]
---
# 03 Word timings

Copied word for word from `prompts/03-word-timings.txt` on Kreelux's free resources page. Back to [[The 10 steps]].

```text
Write 03_audio/align_words.py. It should:
1. Decode the MP3 with ffmpeg to 16 kHz float PCM (faster-whisper's own decoder can crash).
2. Transcribe with faster-whisper with word timestamps.
3. Match the transcribed words to the words in 02_script/script_v1.md with difflib, so the output uses the script's exact spelling.
4. Save 03_audio/narration_words.json as a list of {word, start, end}.
5. Print how many script words were matched.
```

**Note:** Step 3. Run it with the command in [[Commands]].


---

# FILE: 4 Prompts and templates/04 Project rules.md

---
source: https://kreelux.com/downloads/roblox-animated-shorts-claude-blender/prompts/04-project-rules.txt
tags: [kreelux, prompt]
---
# 04 Project rules

Copied word for word from `prompts/04-project-rules.txt` on Kreelux's free resources page. Back to [[The 10 steps]].

```text
You are building an animated Short in Blender through the Blender MCP connection.

House rules:
- Every build step is a Python script saved in 04_blender/scripts/, so the whole scene can be rebuilt from scratch with one function.
- Log every step, decision and piece of my feedback in PROCESS.md.
- Credit every CC-BY model in CREDITS.md (name, author, licence, link).
- If a download, site or tool is blocked or failing, STOP and ask me. Don't work around it.
- Before any big look change (lighting, time of day), render 5–10 stills and show me before rebuilding everything. Save the .blend first so we can roll back.
- Render with bpy.ops.render.render('INVOKE_DEFAULT', ...) so long renders never block the connection. Never sleep inside Blender.
```

**Note:** Step 4. Paste this first, before any build prompt.


---

# FILE: 4 Prompts and templates/05 Dress the characters.md

---
source: https://kreelux.com/downloads/roblox-animated-shorts-claude-blender/prompts/05-dress-the-characters.txt
tags: [kreelux, prompt]
---
# 05 Dress the characters

Copied word for word from `prompts/05-dress-the-characters.txt` on Kreelux's free resources page. Back to [[The 10 steps]].

```text
Dress the characters with official Roblox catalog items (creator "Roblox").
1. Search shirts, pants and hair for: [DESCRIBE EACH CHARACTER'S LOOK].
2. Build a contact sheet of the thumbnails so I can pick by eye. Flag anything that isn't really the item type it claims to be.
3. Cache every download in 04_blender/assets/roblox/.
4. Make a new UV map "RbxTemplate" on the rigs (in rest pose) that projects each polygon, by its dominant normal, into the matching rectangle of the 585×559 classic template, with a 0.6 px inset.
5. Layer materials like Roblox does: torso = skin → pants → shirt, arms = skin → shirt, legs = skin → pants.
6. Place hair with Handle = Head · HairAttachment(0, 0.6, 0) · HandleAttachment⁻¹, convert axes (x, y, z) → (x, −z, y), and parent to the head bone.
```

**Note:** Step 5. In the video (4:49) two of his "shirts" were really a hood and a hair, so check the contact sheet.


---

# FILE: 4 Prompts and templates/05 Rig facts.md

---
source: https://kreelux.com/downloads/roblox-animated-shorts-claude-blender/prompts/05-rig-facts.txt
tags: [kreelux, prompt]
---
# 05 Rig facts

Copied word for word from `prompts/05-rig-facts.txt` on Kreelux's free resources page. Back to [[The 10 steps]].

```text
Facts about the Roblox Starter Rigs "Blocky" rig:
- It faces +Y. Cameras, hair and staging must assume that.
- Bones: Master → FlipBone → Lowertorso / Hips / Uppertorso / Head; limbs Upperarm → Lowerarm → Hand and Upperleg → Lowerleg → Foot (.L and .R).
- Animate the 13 bones in FK (IK/FK Switch = 0).
- FK axes: Upperarm +X = swing forward. Raise sideways = Upperarm.R −Z, Upperarm.L +Z. Head +X = look up, Y = turn, Z = tilt.
- Limb meshes are modelled along local Y, so any "up" gradient in a material uses Generated Y, not Z.
- Head visibility is driven by Settings["Head Type"]: 1 = Head, 2 = Man Head, 3 = Woman Head.
```

**Note:** Step 5. Paste before animating. Most staging bugs come from forgetting the rig faces +Y.


---

# FILE: 4 Prompts and templates/06 Build the world.md

---
source: https://kreelux.com/downloads/roblox-animated-shorts-claude-blender/prompts/06-build-the-world.txt
tags: [kreelux, prompt]
---
# 06 Build the world

Copied word for word from `prompts/06-build-the-world.txt` on Kreelux's free resources page. Back to [[The 10 steps]].

```text
Build [YOUR LOCATION] from free models only.
Use Poly Haven (CC0) and Sketchfab (CC-BY, no NonCommercial).
Read my Sketchfab token from .sketchfab_token and never print it.
Scatter trees with Geometry Nodes instances. Credit every CC-BY model in CREDITS.md.
Render 3 test stills and show me.
```

**Note:** Step 6. The Sketchfab token goes in a file, never in chat.


---

# FILE: 4 Prompts and templates/08 Animate shots.md

---
source: https://kreelux.com/downloads/roblox-animated-shorts-claude-blender/prompts/08-animate-shots.txt
tags: [kreelux, prompt]
---
# 08 Animate shots

Copied word for word from `prompts/08-animate-shots.txt` on Kreelux's free resources page. Back to [[The 10 steps]].

```text
Animate shots [SHxx]–[SHyy] from the shot breakdown in 02_script/script_v1.md.
Cut every shot on the matching word in 03_audio/narration_words.json (24 fps).

Rules:
- One camera per shot (CAM_SHxx), bound to a timeline marker.
- pose() keys all 13 FK bones every time. Bezier auto-clamped.
- idle() adds breathing, head drift and arm sway so nobody freezes.
- At each cut, move everyone not in the shot off-screen with constant keys.
- NEVER put a key on the cut frame: every in-shot key ends at the shot's last frame − 1.
- ground(x, y) returns the real floor height (deck, bridge or terrain) so feet never sink.
- Place the camera on the side the character faces (the rig faces +Y). No backs of heads.
- Convert camera rotations with compatible Euler so cameras never spin 360°.
- Anything riding something (boat, cart) uses the same key interpolation as what it rides.
- Motion blur shutter starts on the frame so cuts never smear.

When done, render 3 stills per shot (start, middle, end) at 25% and show me a contact sheet.
```

**Note:** Step 8. Start with the first 40 seconds only (SH01–SH09/10 in his video).


---

# FILE: 4 Prompts and templates/10 QA round.md

---
source: https://kreelux.com/downloads/roblox-animated-shorts-claude-blender/prompts/10-qa-round.txt
tags: [kreelux, prompt]
---
# 10 QA round

Copied word for word from `prompts/10-qa-round.txt` on Kreelux's free resources page. Back to [[The 10 steps]].

```text
Here are the problems I see on the contact sheets:
- [SHxx]: [what's wrong on screen]
- [SHyy]: [what's wrong on screen]

For each one: find the root cause in the scripts (not just this shot), fix it at the source, rebuild with build_full(), and re-render 3 stills for every affected shot. Log each fix in PROCESS.md.
```

**Note:** Step 9. Use with [[QA checklist]].


---

# FILE: 4 Prompts and templates/Commands.md

---
source: https://kreelux.com/downloads/roblox-animated-shorts-claude-blender/commands/commands.txt
tags: [kreelux, prompt]
---
# Commands

Copied word for word from `commands/commands.txt` on Kreelux's free resources page. Back to [[The 10 steps]].

```text
COMMANDS (work on Windows, Mac and Linux)
Run them in a terminal opened in your project folder.
Windows: in the folder, click the address bar, type cmd, press Enter.

# 0) Install ffmpeg once
Windows:  winget install Gyan.FFmpeg
Mac:      brew install ffmpeg

# 1) Word timings: install faster-whisper once (needs Python from python.org)
pip install faster-whisper
python 03_audio/align_words.py 03_audio/narration.mp3

# 2) Preview: in Blender, set Output to FFmpeg Video (MPEG-4), render, then add the voice
ffmpeg -i preview.mp4 -i 03_audio/narration.mp3 -c:v copy -c:a aac -shortest preview_with_voice.mp4

# 3) Final export: PNG frames + voice -> MP4
ffmpeg -framerate 24 -i 05_output/final_frames/f_%04d.png -i 03_audio/narration.mp3 -c:v libx264 -crf 16 -pix_fmt yuv420p -c:a aac -shortest 05_output/MyShort.mp4

# 4) Quick partial export while it renders (first 45 s = 1080 frames)
ffmpeg -framerate 24 -i 05_output/final_frames/f_%04d.png -i 03_audio/narration.mp3 -frames:v 1080 -c:v libx264 -crf 16 -pix_fmt yuv420p -c:a aac -shortest 05_output/MyShort_first45s.mp4
```

**Note:** Steps 3 and 10.


---

# FILE: 4 Prompts and templates/ElevenLabs settings.md

---
source: https://kreelux.com/downloads/roblox-animated-shorts-claude-blender/templates/elevenlabs-settings.txt
tags: [kreelux, prompt]
---
# ElevenLabs settings

Copied word for word from `templates/elevenlabs-settings.txt` on Kreelux's free resources page. Back to [[The 10 steps]].

```text
ELEVENLABS VOICE SETTINGS

Model:       Eleven v3 (understands audio tags like [whispers], [excited])
Voice:       a young storyteller voice from the Voice Library
Stability:   ~0.5 ("Natural")
Similarity:  0.8
Style:       0.3–0.4
Speed:       1.05

Workflow
1. Paste the tagged script (elevenlabs_v3_tagged.txt).
2. Generate.
3. If a paragraph reads wrong, regenerate ONLY that paragraph.
4. Download and save as 03_audio/narration.mp3.
5. Get word timings next (commands/word-timings.txt).
```

**Note:** Step 3. Seen on screen at 2:36–2:50: the sliders start at 0.50 and he sets Similarity 0.80, Style 0.30, Speed 1.05.


---

# FILE: 4 Prompts and templates/Final render checklist.md

---
source: https://kreelux.com/downloads/roblox-animated-shorts-claude-blender/checklists/final-render-checklist.txt
tags: [kreelux, prompt]
---
# Final render checklist

Copied word for word from `checklists/final-render-checklist.txt` on Kreelux's free resources page. Back to [[The 10 steps]].

```text
FINAL RENDER CHECKLIST

BEFORE
[ ] Every shot passed QA
[ ] Final settings applied (templates/render-settings.txt)
[ ] Overwrite OFF, Placeholders ON
[ ] Render ▸ Lock Interface ON
[ ] .blend saved
[ ] Computer plugged in, sleep set to Never
[ ] Enough disk space for ~3,500 PNG frames

IF IT CRASHES OR THE COMPUTER SLEEPS
[ ] Move the 0-byte frame file out of final_frames/
[ ] Reopen the .blend, re-apply final settings, Lock Interface ON, save
[ ] Start the render again (it continues from the first missing frame)

AFTER
[ ] Export with ffmpeg (commands/commands.txt)
[ ] Watch the full MP4 once, start to finish
[ ] Add music and one-word captions in your editor
[ ] Paste the CC-BY credits from CREDITS.md into the description
[ ] Title: 3–6 words + one emoji
[ ] Post to YouTube Shorts, TikTok and Reels
```

**Note:** Step 10.


---

# FILE: 4 Prompts and templates/QA checklist.md

---
source: https://kreelux.com/downloads/roblox-animated-shorts-claude-blender/checklists/qa-checklist.txt
tags: [kreelux, prompt]
---
# QA checklist

Copied word for word from `checklists/qa-checklist.txt` on Kreelux's free resources page. Back to [[The 10 steps]].

```text
SHOT-BY-SHOT QA CHECKLIST

THE LOOP
[ ] Render 3 stills per shot (start, middle, end) at 25–30%
[ ] Put them on contact sheets (6–8 shots × 3 frames per image)
[ ] Look at EVERY frame yourself
[ ] For each problem: root cause in the script → fix at the source → rebuild → re-render only those shots
[ ] New low-res preview to check motion between stills
[ ] Repeat until every shot passes

CHECK EVERY SHOT FOR
[ ] Everyone who should be in the shot is visible for the whole shot
[ ] We see faces, not the backs of heads
[ ] Feet are on the ground / deck, not inside it or floating
[ ] The camera is not inside a character, a prop or under the floor
[ ] Characters riding something move WITH it
[ ] Every close-up shows the character, not an object floating alone
[ ] The face expression matches the line
[ ] The cut lands on the right word
[ ] Fog/smoke is visible, with no checkerboard pattern
[ ] Nothing slides or pops at the cut

COMMON BUGS → FIXES
Characters vanish mid-shot        → a key on the cut frame: end every key at shot end − 1
Character invisible               → check Head Type (3 = Woman Head) and props in the way
Backs of heads                    → place the camera on the side the character faces (+Y rig)
Feet inside the floor             → ground() helper: use the real floor height
Rider slides off what it rides    → use the same keyframe type as the vehicle
Object floating alone in frame    → make it a two-shot with the character
Camera inside geometry            → re-stage, re-path, remove props in the way
Fog/smoke invisible or dark       → more density + a soft self-glow
Checkerboard fog                  → volume tile 4 for previews, 8 for 1080p
Camera spins 360° between keys    → compatible Euler conversion
Motion smears into the next shot  → motion-blur shutter starts on the frame

BEFORE A BIG LOOK CHANGE
[ ] Save the .blend
[ ] Render 5–10 stills of the new look and approve them first
```

**Note:** Step 9. Several of these match our own Claw Town mistakes, see [[Mistakes to avoid]].


---

# FILE: 4 Prompts and templates/README (files).md

---
source: https://kreelux.com/downloads/roblox-animated-shorts-claude-blender/README.txt
tags: [kreelux, prompt]
---
# README (files)

Copied word for word from `README.txt` on Kreelux's free resources page. Back to [[The 10 steps]].

```text
ROBLOX-STYLE 3D ANIMATED SHORT WITH CLAUDE + BLENDER — FILES
kreelux.com/resources/roblox-animated-shorts-claude-blender

prompts/      Copy-paste prompts for Claude, one per step (01 → 10)
templates/    The 10-beat story formula, a shot-list template, voice + render settings
checklists/   QA checklist (bugs + fixes) and the final-render checklist
commands/     The terminal commands (word timings, previews, export)

Not included (on purpose):
- The Roblox Starter Rigs and face PNGs: download them from the original authors. Don't redistribute them.
- Roblox catalog clothes and hair: they belong to Roblox.
- Sketchfab models: download them yourself and credit the authors (CC-BY).

Fill in everything in [BRACKETS] before you paste a prompt.
```

**Note:** The 17 files from his resources page, each as its own note in this folder.


---

# FILE: 4 Prompts and templates/Render settings.md

---
source: https://kreelux.com/downloads/roblox-animated-shorts-claude-blender/templates/render-settings.txt
tags: [kreelux, prompt]
---
# Render settings

Copied word for word from `templates/render-settings.txt` on Kreelux's free resources page. Back to [[The 10 steps]].

```text
WARM LOOK
Sky:        Poly Haven "puresky" HDRI (sky only)
Sun lamp:   on the HDRI sun's direction
            colour (1.0, 0.64, 0.36), strength 4.5–6, angle 0.35°
Practicals: small lamps low (20–30 W) so they read as warm accents
Colour:     AgX, look Medium High Contrast, exposure +0.35
Compositor: Bloom (threshold 1, strength 0.45) + warm Lift/Gamma/Gain
            Blender 5: the compositor node group MUST end in a Group Output
Characters: key + fill + rim per shot, light-linked to characters only,
            45° off the camera axis, re-keyed at each cut

VOLUMES (fog, smoke, mist)
Add a soft self-glow so they don't go dark in shadow
Volume tile: 4 for previews, 8 for 1080p
Hide volumes from render in shots that don't need them

LOW-RES PREVIEW
EEVEE · 25% (270×480) · 2 samples · no motion blur · ray tracing off
output: FFmpeg Video (MPEG-4), every frame

FINAL RENDER
1080×1920 at 100% · 24 fps · every frame
EEVEE 16 samples · motion blur on (shutter starts on frame) · ray tracing on
Volumes: tile 8, 64 samples
PNG frames → 05_output/final_frames/f_####.png
Overwrite OFF · Placeholders ON · Render ▸ Lock Interface ON
```

**Note:** Steps 7, 9 and 10. The on-screen lighting card (5:45) says: key light warm 3200 K from the side the character faces, one small light per character aimed at the face.


---

# FILE: 4 Prompts and templates/Shot list template.md

---
source: https://kreelux.com/downloads/roblox-animated-shorts-claude-blender/templates/shot-list-template.csv
tags: [kreelux, prompt]
---
# Shot list template

Copied word for word from `templates/shot-list-template.csv` on Kreelux's free resources page. Back to [[The 10 steps]].

```csv
shot,start_s,end_s,cut_on_word,line,camera,action,fx,faces
SH01,0.0,3.2,In,"In this world, ...",aerial crane-down,establishing shot,-,-
SH02,3.2,5.9,every,"...",medium wide,characters show the world rule,-,Happy
SH03,,,,,,,,
SH04,,,,,,,,
```

**Note:** Steps 2 and 8. Our filled version is in [[Script v1 - The Lantern Town]].


---

# FILE: 4 Prompts and templates/Story formula - 10 beats.md

---
source: https://kreelux.com/downloads/roblox-animated-shorts-claude-blender/templates/story-formula-10-beats.txt
tags: [kreelux, prompt]
---
# Story formula - 10 beats

Copied word for word from `templates/story-formula-10-beats.txt` on Kreelux's free resources page. Back to [[The 10 steps]].

```text
THE 10-BEAT STORY FORMULA (~2-minute vertical Short, ~410 words, ~3.3 words/second)

1. WORLD HOOK (0–5 s)
   One magical rule of the world.
   Opens with: "In this world, ..."

2. WONDER MONTAGE (5–15 s)
   3 quick, funny, visual examples of the rule.
   Opens with: "You see, ..."

3. THE RULE (15–20 s)
   One law nobody breaks.
   Opens with: "And there's only one rule."

4. OMEN (20–25 s)
   A strange detail that becomes the twist later.
   Opens with: "But here's the weird part."

5. UNDERDOG INTRO (25–45 s)
   The hero has the weakest power and a mean nickname. A bully has the best power.
   Opens with: "My name is [NAME]."

6. WISDOM LINE (~45 s)
   An elder's saying that unlocks the ending.
   Opens with: "[Grandma] always says one thing."

7. DISASTER (50–75 s)
   Big set-piece. Every strong kid fails, one by one.
   Short punchy lines, onomatopoeia.

8. REALISATION (~75 s)
   The twist explains the omen.
   Opens with: "That's when I understood."

9. UNDERDOG WINS (75–105 s)
   The "useless" power is the only one that works. The hero saves the bully.
   Repeat the wisdom line.

10. WARM BUTTON (last 10 s)
   Status flipped, callback joke.
   Opens with: "Now ..."

STYLE RULES
- Present-tense energy, short sentences.
- Concrete numbers ("a hundred years", "a thousand lanterns").
- At most 1–2 lines of dialogue.
- Kid-safe, emotional but hopeful.
- Pick a world rule that is VISUAL and has a BUILT-IN WEAKNESS.

TITLE
3–6 words + one emoji. Example: "Follow The Little Light 🏮"

YOUR STORY
World rule:      [ ]
Built-in weakness: [ ]
Hero + nickname: [ ]
Bully + power:   [ ]
Elder + wisdom line: [ ]
Callback ending: [ ]
```

**Note:** Checked against the real top 10 in [[Formula table (step 1)]].


---

# FILE: 5 Our first Short/Laughing Is DEADLY - script.md

---
tags: [script, short, bludino]
created: 2026-12-05
---
# In This Town, Laughing Is DEADLY..🤯😂

First BluDino Short. RevanRants formula ([[RevanRants - viral formula]]). About 430 words, about 2:30 at speed 1.05.
Voice: Fish Audio "Roblox" voice (https://fish.audio/m/eb4bcc6dbb634e9eaee239c94266935e). Paste each numbered line separately, download each as MP3, name them `01.mp3`, `02.mp3`… so a bad line can be redone alone.

## Voice lines
01. In this town, laughing is deadly.
02. The comedy club is boarded up. Clowns only work as mimes. Every joke book in the library is locked in a cage. The kids' TV channel is just a man reading tax forms.
03. And every street sign says the same thing. Do not laugh.
04. Because if you laugh, the clock tower hears you.
05. Last year, a guy chuckled at a cat video. The bell rang once, and he was gone. Just his phone, still playing the cat.
06. My name is BluDino, and I have the worst laugh in town. It sounds like a goose falling down the stairs.
07. My mom tapes my mouth before school. My dad pays me five dollars for every day I don't smile.
08. At school, Max is the toughest kid. Max has never laughed. Not once. He has a trophy for it.
09. He calls me Giggles, and he follows me everywhere. Waiting.
10. Then one day at lunch, Max slipped on a banana. Right in front of me. Flat on his back. Pudding all over his face.
11. I held it in. I held it in so hard my ears turned purple. And then… a tiny snort came out.
12. The whole cafeteria froze. Across town, the clock tower bell rang.
13. Everyone ran. Doors slammed. Max pointed at me. "Him! He did it!"
14. That night, the bell rang again. Something climbed down from the clock tower. Yellow. Thin. Taller than the houses. With a smile stretched across its whole face.
15. It walked down Main Street, sniffing every window.
16. The next morning, the whole town dragged me to the square. Hundreds of people, every one of them holding tape.
17. The mayor said, "Give it the laugher, and it leaves the rest of us alone."
18. At midnight, the thing leaned down over me. Its smile got wider. It opened its mouth to take my laugh.
19. And I was so scared… that I laughed. My goose laugh. The worst one I have ever done.
20. The thing froze. It tilted its head. Its smile started to crack. Its shoulders started to shake.
21. And then… it laughed too.
22. It laughed so hard it fell over. It laughed so hard the clock tower crumbled. And then it popped, like a balloon full of confetti.
23. It was never eating laughs. It was starving for them. Nobody had laughed with it in a hundred years.
24. Now the comedy club is open again. Max laughs at everything. He snorts too.
25. And every night at midnight, the bell still rings. Because something up there is still giggling.
26. Like and subscribe, or I'll show you my goose laugh.

## Shot list (one shot per clause, cut every 1–2 s, camera always moving)
| Line | Shots | Faces |
|---|---|---|
| 01 | Wide push-in: town square, giant "DO NOT LAUGH" sign, clock tower behind | — |
| 02 | Boarded comedy club · clown doing mime · joke books in a cage · TV with man and papers | clown Deadpan |
| 03 | Street sign close-up "DO NOT LAUGH", whip-blur | — |
| 04 | Low angle up the clock tower, bell swings | — |
| 05 | Guy on bench with phone, grin · bell · empty bench, phone still playing | guy Laugh, then gone |
| 06 | BluDino intro close-up, slow push · goose emoji prop | Happy F45 |
| 07 | Mom taping his mouth · dad handing a $5 bill | Uneasy |
| 08 | Max low-angle intro, trophy "NEVER LAUGHED" | Max Unimpressed |
| 09 | Max behind BluDino in hallway, over the shoulder | BluDino Nervous |
| 10 | Banana close-up · Max slips · Max on back, pudding face | Max Shocked |
| 11 | BluDino face extreme close-up, cheeks shake · ears purple · snort | Embarrassed, then Grin |
| 12 | Cafeteria crowd frozen · wide town, bell rings | crowd Shocked |
| 13 | Kids running · doors slam · Max points | Max Yell, BluDino Scared |
| 14 | Night clock tower · creature climbs down · creature full height · smile close-up | — |
| 15 | Creature walking street, over-the-shoulder from a window | BluDino Terrified (peeking) |
| 16 | Huge crowd in square holding tape | crowd Angry |
| 17 | Mayor (top hat) close-up | Mayor Determined |
| 18 | Low angle creature over BluDino · its mouth opens | BluDino Cower/Terrified |
| 19 | BluDino laughs, push-in | Laugh |
| 20 | Creature head tilt · smile cracks · shoulders shake | — |
| 21 | Creature laughing (shake animation) | — |
| 22 | Creature falls · tower crumbles · confetti burst | crowd Shocked |
| 23 | Night sky, confetti falling on the square | BluDino Content |
| 24 | Comedy club open, crowd laughing · Max snort | Max Laugh |
| 25 | Clock tower at night, bell swings, tiny giggle | BluDino Smirk |
| 26 | BluDino close-up + subscribe button card | Beaming |

## Sets and models needed
- Town: Town_Brookhaven_Big (ModelLibrary) for streets, square, houses.
- Clock tower (build from parts or Toolbox), comedy club front with boards, library cage, school cafeteria.
- Creature: Creature_TallMan, scaled to about 40 studs, gray, smile decal.
- Max: avatar outfit (no dino hood), mayor in top hat, crowd of 100+ real avatar outfits.
- Props: banana, pudding, tape, $5 bill, phone, trophy, goose emoji, confetti particles.

## Build progress (2026-12-05)
- Set: Workspace › Set_LaughTown. Full Brookhaven-style town (Town_Brookhaven_Big) centered near (10000, 176, 0). Ground height about 176.
- Clock tower built in the park at (10013, 176, 4), replacing the fountain (fountain kept in ServerStorage › ModelLibrary). Brick shaft, 4 lit clock faces, gold bell, slate roof, red "DO NOT LAUGH" sign in front.
- Creature: Workspace › Set_LaughTown › Creature (TallMan mesh, 42 studs tall, pale gray) at (10060, 176, 60). Still needs its giant smile.
- Place saved to Roblox (version 21).
- Next: smile on the creature, Max, the mayor, the crowd, comedy club, cafeteria, props, then shots timed to the voice lines.

## First cut (2026-12-05)
- `Laughing Is DEADLY - no voice.mp4` in this folder: 2:48, 1080x1920, one-word yellow captions, SUBSCRIBE card at the end. No voice yet; shots are timed to an estimated 2.75 words per second.
- Rule from the owner: **don't build models from parts in code**. Every set is a Toolbox model: Brookhaven town, Toolbox clock tower (89 studs), Toolbox sign with "DO NOT LAUGH" text, the town's club stage (comedy club), a Toolbox high school whose gym is the cafeteria (Toolbox tables, counter, trophy, banana peel, pudding, bookshelves and jail bars).
- Creature: Toolbox "smiley [Tall]" (yellow, rigged, giant smile). Script line 14 now says "Yellow" instead of "Gray".
- Cast: 22 real-avatar characters made from catalog shirts, pants and hair (Max, Mom, Dad, Mayor, BenchGuy, Clown, Crowd1–16) in ServerStorage › Cast.
- Shots live in Studio at ReplicatedStorage › ShotRunner_Laugh (one function per voice line). Record: Play, start capture, `require(ShotRunner_Laugh).run({lines}, 1.5)`, stop capture. Capture timestamps run fast, so each clip is retimed from its pts.json.
- Known fixes for the next cut: brighten night shots (lines 22–23 nearly black), hallway shots for Max (lines 8–9) show a dark corner of the gym, library shot is all bars.

## Rebuild notes (2026-12-05, after feedback)
- Code-built tower and lot sets moved to ServerStorage › Old_CodeBuilt. New rule: Toolbox models only.
- Clock tower: Toolbox 80574370239085 (148 studs, clock face toward the square) at the park, (10013, 176, 4).
- Creature: Toolbox "smiley [Tall]" 9565535172 (yellow, R15 rig, giant smile), 40 studs. Rig is at Workspace › Set_LaughTown › Creature › smiley.
- Creature animations (made with Roblox's AI animation tool, uploaded to the account):
  - Walk: rbxassetid://78360054400397
  - Lean over someone: rbxassetid://86768075506394
  - Laughing: rbxassetid://70750968586291
  - Sniffing the air: rbxassetid://84636024963095
  - Fall back laughing: rbxassetid://106099117290297
- Cast: 22 real-avatar characters built from catalog clothes and Roblox hair (ServerStorage › Cast; client copy in ReplicatedStorage › Cast). Max, Mom, Dad, Mayor, BenchGuy, Clown, Crowd1–16.
- No pop-in: place every actor before recording, preload with ContentProvider, wait for clothes to load, never spawn during a shot.
- Interiors: use the Brookhaven town's own buildings (school, club, houses) instead of built rooms.


---

# FILE: 5 Our first Short/Script v1 - The Lantern Town.md

---
status: draft v1, waiting for your OK before the voice
words: 421
estimated_length: "about 2:08 at 3.3 words/second"
tags: [script, step-2]
---
# Script v1 - The Lantern Town

Made with [[02 Write the script]], following the 10 beats in [[Formula table (step 1)]] and checked against [[Video 2 - Format (first 2-30)]]. Original story: SensBlox's structure, but our own world, characters and twist.

## Story sheet (from the template's "YOUR STORY" box)
| Field | Ours |
|---|---|
| World rule (visual) | In this town, your lantern shows how brave you are: brave kids carry bonfires. |
| Built-in weakness | Big fires are hungry: they eat the air and blow out in wind. A small flame lasts. |
| Hero + nickname | Pip, tiny blue flame, called **"Candle"** |
| Bully + power | Bruno, beach-ball red fire |
| Elder + wisdom line | Grandma: "Big fires are hungry. Small flames last all night." |
| Omen | Every moth left the lanterns and flew to the old mine (they knew the way through) |
| Callback ending | Every lantern is now small and blue; "Bruno says it's cooler"; the moths follow Pip home |

**On screen in the first second** (Video 2, tip 3), big text over the opening shot:
> IN THIS TOWN, YOUR LANTERN SHOWS HOW BRAVE YOU ARE

**Three planted details that pay off** (Video 2, tip 2):
1. Something repeated: Grandma's line, said at 0:44 and again in the mine.
2. Something odd the kid noticed: the moths flying to the mine.
3. Something a grandparent said: the same line, which explains why the big fires die.

## Script (narration)
```text
In this town, your lantern shows how brave you are.
You see, on your tenth birthday, the old lamp-maker hands you a lantern, and it lights itself. Brave kids glow like bonfires. Mrs. Vance's lantern is so bright the moths wear sunglasses. Mr. Ortiz's lantern once set his own mustache on fire.
And there's only one rule. Never let your lantern go out after dark. That's when the Night Wind comes.
But here's the weird part. This week, every moth in town flew away from the lanterns. Straight toward the old mine on the hill.
My name is Pip. My lantern lit up with a tiny blue flame. Smaller than a birthday candle. It doesn't roar. It just sits there.
Bruno's lantern is a roaring red fire the size of a beach ball. He holds it next to mine and laughs. He calls me Candle. Now everyone calls me Candle.
Grandma always says one thing. Big fires are hungry. Small flames last all night.
Then came the Lantern Parade. The whole town marched up the hill, a thousand lanterns in a line. Halfway up, the sky went black.
Whoosh!
The Night Wind hit like a train. Everyone ran into the old mine to hide. Deeper. Deeper. The wind howled at the door.
Then the big lanterns started gasping. Bruno's fire roared, then shrank, then went out. Pop. Pop. Pop. One by one, every bonfire in the tunnel died.
Total darkness. Kids crying. Parents shouting names.
Except one little blue light. Mine.
That's when I understood. Big fires are hungry. They ate all the air. And the moths weren't running away. They had found the way out.
I held up my lantern. On the tunnel wall sat a tiny gray moth. A trail of them, leading deeper into the dark.
"Follow the moths," I said. "Follow Candle."
Nobody moved. Then a hand grabbed my sleeve. Bruno.
"I can't see," he whispered.
"Hold on," I said. "Small flames last all night."
We walked. Two hundred people in a line behind one tiny blue flame. Under a fallen beam. Over a cold underground stream.
Then fresh air. Stars. The moths burst out into the sky like confetti.
We came out on the other side of the hill. Every single one of us.
Bruno looked at his dead lantern. Then at mine. Then he lit his wick from my flame.
It came out tiny. And blue.
Now, every lantern here is small and blue. Bruno says it's cooler. And the moths? They follow me home.
```

## Shot breakdown (25 shots, estimated times)
Times are estimates from word count. Re-time every cut on the real voice with [[03 Word timings]].

| Shot | Time (s) | Cut on word | Line | Camera | Action | Effects | Face |
|---|---|---|---|---|---|---|---|
| SH01 | 0.0–3.0 | In | In this town, your lantern shows how brave you are. | aerial crane-down over a night town of lanterns | town square, kids holding glowing lanterns | warm lantern glow, fireflies | - |
| SH02 | 3.0–15.8 | You | You see, on your tenth birthday, the old lamp-maker hands you a lantern, and it lights itself. Brave kids glow like bonfires. Mrs. Vance's lantern is so bright the moths wear sunglasses. Mr. Ortiz's lantern once set his own mustache on fire. | medium, lamp-maker's shop door | old lamp-maker hands a lantern to a kid; it lights itself; cut to Mrs. Vance with a blinding lantern, moths in sunglasses; Mr. Ortiz's mustache catches fire | flame pops on; bloom; tiny smoke puff | Happy → Shocked (Ortiz) |
| SH03 | 15.8–21.5 | And | And there's only one rule. Never let your lantern go out after dark. That's when the Night Wind comes. | low angle, town gate at dusk | kids hurry home, cupping their lanterns | wind streaks, a sign creaks | Serious |
| SH04 | 21.5–28.8 | But | But here's the weird part. This week, every moth in town flew away from the lanterns. Straight toward the old mine on the hill. | tracking, close on moths | a cloud of moths leaves the lanterns and flies up the hill to the dark mine entrance | moth particles | Curious |
| SH05 | 28.8–36.4 | My | My name is Pip. My lantern lit up with a tiny blue flame. Smaller than a birthday candle. It doesn't roar. It just sits there. | medium close, Pip in his doorway | Pip lifts his lantern: a tiny blue flame | soft blue light on his face | Embarrassed |
| SH06 | 36.4–45.5 | Bruno's | Bruno's lantern is a roaring red fire the size of a beach ball. He holds it next to mine and laughs. He calls me Candle. Now everyone calls me Candle. | over-shoulder from Pip | Bruno holds a beach-ball-sized red fire next to Pip's, laughs; kids point | big red glow, heat shimmer | Bully grin / Pip sad |
| SH07 | 45.5–49.7 | Grandma | Grandma always says one thing. Big fires are hungry. Small flames last all night. | close, Grandma in a rocking chair | Grandma taps Pip's tiny lantern | warm fireplace | Wise smile |
| SH08 | 49.7–57.0 | Then | Then came the Lantern Parade. The whole town marched up the hill, a thousand lanterns in a line. Halfway up, the sky went black. | wide, the parade up the hill | a thousand lanterns snake up the hill; the sky goes black | stars vanish, clouds roll in | Excited → Worried |
| SH09 | 57.0–57.3 | Whoosh! | Whoosh! | extreme wide | a gust slams the line | WHOOSH, leaves and dust blast across frame | Scared |
| SH10 | 57.3–64.2 | The | The Night Wind hit like a train. Everyone ran into the old mine to hide. Deeper. Deeper. The wind howled at the door. | tracking behind the crowd | everyone runs into the mine; wind howls at the entrance | dust, door rattle | Panic |
| SH11 | 64.2–72.1 | Then | Then the big lanterns started gasping. Bruno's fire roared, then shrank, then went out. Pop. Pop. Pop. One by one, every bonfire in the tunnel died. | medium on Bruno | big lanterns shrink and pop out one by one; Bruno's dies last | POP POP POP, smoke wisps | Shocked |
| SH12 | 72.1–74.2 | Total | Total darkness. Kids crying. Parents shouting names. | black frame with faint voices | darkness, only sounds | none | - |
| SH13 | 74.2–76.1 | Except | Except one little blue light. Mine. | slow push-in | one tiny blue light in the black: Pip's | blue rim light | Determined |
| SH14 | 76.1–83.6 | That's | That's when I understood. Big fires are hungry. They ate all the air. And the moths weren't running away. They had found the way out. | close on Pip, then insert on the tunnel wall | Pip realises; moths sitting on the rock | blue light catches moth wings | Realisation |
| SH15 | 83.6–90.6 | I | I held up my lantern. On the tunnel wall sat a tiny gray moth. A trail of them, leading deeper into the dark. | insert, tunnel wall | a trail of gray moths leads into the dark | moths flutter | Hopeful |
| SH16 | 90.6–92.7 | Follow | "Follow the moths," I said. "Follow Candle." | medium, Pip turning to the crowd | Pip raises the lantern and calls out | - | Brave |
| SH17 | 92.7–95.5 | Nobody | Nobody moved. Then a hand grabbed my sleeve. Bruno. | two-shot | Bruno grabs Pip's sleeve | - | Bruno scared |
| SH18 | 95.5–97.0 | I | "I can't see," he whispered. | close on Bruno | he whispers | - | Scared |
| SH19 | 97.0–99.7 | Hold | "Hold on," I said. "Small flames last all night." | close on Pip | Pip answers, holding the flame steady | flame steady | Calm |
| SH20 | 99.7–106.4 | We | We walked. Two hundred people in a line behind one tiny blue flame. Under a fallen beam. Over a cold underground stream. | wide, side view of the tunnel | 200 people in a line behind one blue flame; under a fallen beam, over a stream | water drips, blue reflections | Focused |
| SH21 | 106.4–110.3 | Then | Then fresh air. Stars. The moths burst out into the sky like confetti. | low angle at the exit | fresh air; moths burst into the starry sky | moth confetti, stars | Joy |
| SH22 | 110.3–114.8 | We | We came out on the other side of the hill. Every single one of us. | wide, hillside | the whole town spills out on the far side of the hill | warm dawn edge | Relief |
| SH23 | 114.8–120.0 | Bruno | Bruno looked at his dead lantern. Then at mine. Then he lit his wick from my flame. | two-shot | Bruno lights his wick from Pip's flame | flame transfer spark | Bruno humble |
| SH24 | 120.0–121.8 | It | It came out tiny. And blue. | insert on Bruno's lantern | it lights small and blue | blue glow | Surprised smile |
| SH25 | 121.8–127.6 | Now | Now, every lantern here is small and blue. Bruno says it's cooler. And the moths? They follow me home. | wide, next evening, the town square | every lantern is small and blue; Bruno shows his off; moths follow Pip home | blue lanterns, moths | Happy (callback) |

## ElevenLabs v3 version (tags added)
Use with [[ElevenLabs settings]]: Eleven v3, Stability 0.5, Similarity 0.8, Style 0.3, Speed 1.05, a young storyteller voice from the Voice Library (a stock voice, never a clone of a real person).
```text
[excited] In this town, your lantern shows how brave you are.
You see, on your tenth birthday, the old lamp-maker hands you a lantern, and it lights itself. Brave kids glow like bonfires. [laughs] Mrs. Vance's lantern is so bright the moths wear sunglasses. Mr. Ortiz's lantern once set his own mustache on fire.
[serious] And there's only one rule. Never let your lantern go out after dark. That's when the Night Wind comes.
[whispers] But here's the weird part. This week, every moth in town flew away from the lanterns. Straight toward the old mine on the hill.
[shy] My name is Pip. My lantern lit up with a tiny blue flame. Smaller than a birthday candle. It doesn't roar. It just sits there.
Bruno's lantern is a roaring red fire the size of a beach ball. He holds it next to mine and laughs. [sad] He calls me Candle. Now everyone calls me Candle.
[softly] Grandma always says one thing. Big fires are hungry. Small flames last all night.
Then came the Lantern Parade. The whole town marched up the hill, a thousand lanterns in a line. Halfway up, the sky went black.
[shouts] Whoosh!
The Night Wind hit like a train. Everyone ran into the old mine to hide. Deeper. Deeper. The wind howled at the door.
Then the big lanterns started gasping. Bruno's fire roared, then shrank, then went out. [fast] Pop. Pop. Pop. One by one, every bonfire in the tunnel died.
[whispers] Total darkness. Kids crying. Parents shouting names.
Except one little blue light. Mine.
[slowly] That's when I understood. Big fires are hungry. They ate all the air. And the moths weren't running away. They had found the way out.
I held up my lantern. On the tunnel wall sat a tiny gray moth. A trail of them, leading deeper into the dark.
[excited] "Follow the moths," I said. "Follow Candle."
Nobody moved. Then a hand grabbed my sleeve. Bruno.
[whispers] "I can't see," he whispered.
[calm] "Hold on," I said. "Small flames last all night."
We walked. Two hundred people in a line behind one tiny blue flame. Under a fallen beam. Over a cold underground stream.
[relieved] Then fresh air. Stars. The moths burst out into the sky like confetti.
We came out on the other side of the hill. Every single one of us.
Bruno looked at his dead lantern. Then at mine. Then he lit his wick from my flame.
It came out tiny. And blue.
[happy] Now, every lantern here is small and blue. Bruno says it's cooler. And the moths? [laughs] They follow me home.
```

## 5 titles (3–6 words + one emoji)
1. Follow The Tiny Blue Flame 🔵
2. Your Lantern Shows Your Courage 🏮
3. The Night Wind Is Coming 🌬️
4. They Called Me Candle 🕯️
5. Big Fires Are Hungry 🔥

## Other ending (Video 2's advice: end on the next danger, no moral)
SensBlox ends on a warm "Now…" button, and that is what the script above does. Video 2 says to end on a cliffhanger instead. If you want that, swap the last two lines for:
```text
Now, every lantern here is small and blue. Bruno says it's cooler.
But last night, a moth landed on my lantern. It wasn't gray. It was red. And it was flying away from the mine.
```


---

# FILE: 6 Setup/Mascot - blue dino.md

---
tags: [mascot, branding]
updated: 2026-11-29
---
# Mascot - blue dino

Our main character. No name, the same one in every Short, like GreenBroRants' green alien kid. You picked him on 2026-11-29.

## Look
| Part | What | Catalog |
|---|---|---|
| Hat | **Blue Dino Hat** by ZGSS: blue hood, dark navy spikes, cream teeth, black eye dot | asset `98316231065662` |
| Face (default) | **Happy Smile Face** by Beyithirr: ^ᴗ^ eyes, open red smile | bundle `741296` · head `138883984718508` · mood `14618207727` |
| Head + arms | White (body colour) | — |
| Torso | Blue, matching the hood (body colour, no shirt needed) | — |
| Legs | Black (body colour) | — |

You don't need to buy anything. In Studio the items go on a character by number using a HumanoidDescription, which is the same thing try-on uses.

## Why blue and not green
GreenBroRants (1.53M subscribers) owns "green hooded Roblox kid" in this niche. Our first version was a green dino hood with a green shirt and looked like a copy at thumbnail size. Blue with white and black is different and still reads instantly.

## Other faces from the same creator (for reactions in stories)
- Scribble Smug Face: head `138897916874378` (cocky, for the profile picture pose)
- Embarrassed Blush Face: head `109495732539927`
- Scribble Angry Face: head `80314874367570`
- Super Happy Anime Face: head `132701181307706`

## Profile picture plan (Roblox Studio)
Copy the layout of GreenBro's drawn profile picture, not his character:
- Arms crossed, body turned slightly, head tilted toward the camera
- A thick white outline around the character (Highlight effect)
- Puffy clouds behind in light blue, white and a little orange
- A tight square close-up from the chest up, bright soft light

## Username ideas (looked free on YouTube on 2026-11-29)
@BluRawr (top pick) · @ChompTown · @RawrTownTales · @InThisDinoTown · @DinoDropStories. Also check TikTok and Instagram before deciding.


---

# FILE: 6 Setup/Mistakes to avoid.md

---
tags: [mistakes, rules]
---
# Mistakes to avoid

Rules from your feedback on Claw Town, plus the common bugs in Kreelux's [[QA checklist]]. Check this before every build.

## From your Claw Town feedback
- People walking in the background must **never vanish** mid-shot, must walk naturally, and must stay **on sidewalks**, not the road.
- Roads need **cars** on them.
- Signs must be **3D**, not flat cards.
- A sign must **never cover windows**, and window shutters must not glow.
- Put each scene in the right **place**: a party belongs in a backyard (pool, grill, string lights, beach chairs) with the partiers *in* it.
- Meme sounds go **only where the action happens** (huss only while playing the claw machine) and at the **same pace as the original**.
- Meme clips must be the **real clip**, which you add yourself. Never an AI voice copying a streamer.

## Same bugs in Kreelux's checklist
| Bug | Fix |
|---|---|
| Characters vanish mid-shot | No key on the cut frame: end every key at the shot's last frame − 1 |
| Backs of heads | Camera on the side the character faces |
| Feet in the floor / floating | Use the real floor height |
| Rider slides off what it rides | Same keyframe type as the vehicle |
| Camera inside a prop or character | Re-stage, remove props in the way |
| Wrong render settings | EEVEE 16 · 100% · 24 fps · PNG, not Workbench / 50% / 30 fps / FFmpeg |
| Catalog item is the wrong thing | Always check the contact sheet (his "shirts" were a hood and hair) |

## Capture lessons (Roblox Studio route)
- Studio must be **on screen**, not minimized, or it stops rendering.
- Let lighting warm up for about 20 frames after Play starts.
- Record in chunks of 25 s or less with overlap, or the end gets lost.

## Studio lessons (2026-11-30)
- **Save the place right away** (File › Save to File As…). Studio restarted once and the unsaved place, with the mascot, profile picture scene and banner city, was lost.
- Keep rebuild code in the vault ([[Mascot builder code]], [[AnimLibrary code]]) so anything lost takes seconds to rebuild.
- When posing R6 in edit mode, change Motor6D **C0**, not Transform, and anchor **only** the HumanoidRootPart.
- Arm angles: tip sideways **before** raising forward, or "out" flips to "in" once the arm goes above the shoulder (fixed in the library).
- Roblox animation easing has no "Back" style. Use Cubic Out for a snappy pose.
- The catalog search blocks you (error 429) after many quick searches. Look up faces a few at a time.

## Animation and face lessons (2026-12-05)
- **Hood hides the face:** keep head nods ≤ 15°; tilt sideways instead.
- **Choppy animation:** key each part only at its own extremes. Easing every part at every key makes limbs stop mid-move.
- Roblox easing has CubicV2 (smoothest), not "Back".
- **Recording a preview:** a Scriptable camera resets when the command ends. Start video capture, then run the whole camera cycle inside one command, then stop capture. Capture caps at about 30 s.
- `_G` set by a LocalScript is not visible to Studio commands. Define helper functions in the command itself.
- Studio restarts wipe the capture temp folder. Copy recordings out right away.
- Use the soft pink Blush, not BlushRed (looks like clown dots).

## First video feedback (2026-12-05)
- **Never build models from code** (no part-built towers, rooms or props). Use Toolbox / Creator Store models only.
- **Pacing must match RevanRants exactly.** Measure his shot lengths before cutting ours.
- **Nothing may pop in on camera:** no characters spawning, no clothes or models loading in. Place and preload every actor before recording.
- **The monster must be animated** (walk, lean, laugh), never a stiff statue.
- **Match the format** in [[RevanRants - viral formula]] shot by shot.
- **Make videos from the Obsidian vault**: read the vault notes first, not chat memory.


---

# FILE: 6 Setup/Setup checklist.md

---
tags: [setup, checklist]
---
# Setup checklist

What has to be on your PC before [[The 10 steps]] 4–10 can run. Nothing here costs money unless marked.

## Route A: Blender (Video 1's way)
- [ ] **Blender 5.1+**: blender.org/download (free)
- [ ] **Blender MCP add-on**: the link on his page (blender.org/lab/mcp-server). Install it in Blender and press start on its server
- [ ] Connect it to Claude so Claude can run Python inside Blender
- [ ] **Roblox Starter Rigs** (free, softgb on Gumroad): Edit › Preferences › Add-ons › Install from Disk › the zip. Then in the 3D view press N › Starter Rigs › **Blocky rig** (scale 0.22). Comes with 300+ HD faces. Don't redistribute the rigs or the faces
- [ ] Project folder `RobloxShort/` with `01_research/ 02_script/ 03_audio/ 04_blender/ 05_output/`
- [ ] **Sketchfab** free account → Settings › Password & API → copy the token → save it in `RobloxShort/.sketchfab_token`. **Never paste it into chat**
- [ ] **ffmpeg**: `winget install Gyan.FFmpeg`
- [ ] **Python** (python.org) + `pip install faster-whisper` for word timings
- [ ] **ElevenLabs** account. Free credits to start; Starter ($6/mo) is the cheapest plan with a commercial licence
- [ ] For the final render: computer plugged in, sleep set to Never, space for about 3,500 PNG frames

## Route B: Roblox Studio (Video 2's way, already connected)
- [x] Roblox Studio with the Studio MCP (it shows as **Roblox_Studio**, connected)
- [ ] A screen recorder, or our frame-by-frame capture from Claw Town
- [ ] ElevenLabs for the voice (same settings, see [[ElevenLabs settings]])
- [ ] ffmpeg on the PC (optional; the cloud workspace already has it)

## Same for both routes
- Voice: a **stock** ElevenLabs voice. Never a clone of a real person.
- Meme or other people's audio: you add it yourself. I don't rip it.
- Captions: one word at a time, white with a black outline (SensBlox) or yellow (Video 2). Rule text written big in the first second.
- Title: 3–6 words + one emoji.


---

# FILE: 7 GreenBroRants style/Face research - 6 more Shorts.md

---
tags: [faces, research, greenbro]
created: 2026-12-05
---
# Face research: 6 more Shorts

Raw notes: which face GreenBroRants used at each line. Summary in [[Face scenarios]].


## The Brain Collector (AMn-2VJ1BX8, 2:51)
| t | line | who | face |
|---|---|---|---|
| 32.4 | "I am the dumbest kid in this town, officially" | narrator, holding sign | content: dot eyes, small smile (proud) |
| 38.2 | "I thought the moon was a lamp" (report card) | narrator | dot eyes + small red "o" (oblivious) |
| 64.3 | "He tried acting dumb… 'I like soup' shirt" | Ezra | glasses, wavy nervous mouth |
| 70.1 | "And then I had an idea. It was a dumb idea" | narrator | big toothy grin (idea!) |
| 78.8 | "The whole town said, 'How?'" | townswoman | one brow up, half-lid, small "o" (skeptical/confused) |
| 113.1 | "I dove in front of him… poured it on my own head" | narrator | worried brows + small red open mouth (alarm/action) |
| 116.0 | "Soup hat. The brain collector… stared at me" | narrator | eyes closed, calm smile (playing it cool) |
| 118.9 | "then rolled away / Ezra whispered 63" | narrator | brows raised, side-glance, small flat mouth (nervous, holding breath) |
| 130.5 | "Me still wearing soup" | narrator | wink + smile (cheeky) |
| 156.6 | freed scientists climb out | man | big smile (relief/joy) |
| 168.2 | "Ezra says it's a statue" | Ezra | U-mouth grin (teasing) |

## Lies Become Creatures (fG080WlfhMU, 2:33)
| t | line | who | face |
|---|---|---|---|
| 13.5 | "The mayor has so many lies…" | mayor | eyes closed, sly wide grin (smug liar) |
| 42.1 | "Everyone in town whispers… What did he do?" | gossip lady | shocked open red mouth (gasp/gossip) |
| 44.7 | "Some people say he stole money" | mean kid | raised brow + toothy smirk (mean gossip) |
| 60.3 | "Every year it got bigger…" | narrator | worried brows, small open mouth, eyes down |
| 62.9 | "So I started watching him" | narrator | side-glance + flat smirk (suspicious/determined) |
| 75.9 | "That was the lie" | narrator | dot eyes + small red "o" (realization) |
| 78.5 | "Just two words. I'm fine." | narrator | shiny wide eyes + small red open mouth (shock) |
| 86.3 | "Then I looked down at my own feet" | narrator | angled brows + tiny "o" (uh-oh, about himself) |
| 114.9 | "'I'm not fine.' His voice cracked" | dad | sad brows, glossy eyes, red open mouth (breaking) |
| 117.5 | "And he cried. Really cried" | dad | glossy eyes + big BLUE TEAR DROPS + open red mouth |
| 120.1 | crying continues | dad | eyes shut + tears + open mouth |
| 125.3 | "No, I'm not." | narrator | tears + open mouth (cries too) |
| 135.7 | "Are you really fine?" | dad | glossy eyes, small sad open mouth (gentle sad) |
Pattern: sadness builds in steps: realization "o" → glossy eyes + small open mouth → tears added on top (tears are a separate overlay) → eyes shut wailing.

## Giggle Corp (tmoJ1dfRkls, 2:48)
| t | line | who | face |
|---|---|---|---|
| 25.7 | "My name's Max and I've solved every mystery" | narrator | wink + smirk + blush (confident intro) |
| 67.7 | "found a shoe box… a red nose" | narrator | dot eyes + tiny "o" + blush (curious discovery) |
| 70.5 | "My dad used to be a clown" | narrator | outlined eyes + open mouth w/ teeth (shock reveal) |
| 76.1 | "Property of the Laugh Bureau. The government." | narrator | brows down + frown (serious/angry) |
| 84.5 | "he quit. And he never laughed again" | narrator | worried brows + frown + blush (sympathy/sad) |
| 95.7 | "I didn't sleep that night. I needed more proof" | narrator | worried brows, droopy eyes, flat line (anxious, tired) |
| 112.5 | "Then the alarms went off" | narrator | side-glance + gritted grimace (caught! panic) |
| 126.1 | "It's Olly's birthday, I wanted to save it" | dad | one eye shut + small open mouth (bittersweet) |
| 129.1 | "for the first time… my dad smiled" | dad | dot eyes + simple smile (warm) |
| 143.3 | dad's joke / laughs | dad | open red mouth (laugh/surprise) |
Pattern: blush cheeks are an overlay he keeps on cute characters; the same base face gets different mouths.

## Family Ratings (PwT3rciHIc4, 2:47)
| t | line | who | face |
|---|---|---|---|
| 36.9 | "My neighbor sets his hair on fire" | neighbor | sunglasses + big grin (show-off) |
| 39.7 | "fakes her own kidnapping" | lady | wide eyes + open mouth (fake panic) |
| 59.3 | "Final warning. 6 days until cancellation" | dad | open red mouth (alarm) |
| 62.1 | "Dad read it three times" | dad | dot eyes + flat line (blank, stunned) |
| 64.9 | "slammed his hand… I can't take this family" | dad | angry squint + open red mouth (yelling) |
| 67.7 | "she screamed and threw a plate" | mom | angry brows + gritted teeth (rage) |
| 73.3 | "faked losing his job and crying in the rain" | dad | eyes shut, blue tears, open mouth (wailing) |
| 76.1 | "Mom faked running away" | mom | eyes shut + tear, open mouth (crying) |
| 95.7 | "every night I ate it alone in my room" | narrator | sad brows + frown (lonely) |
| 104.1 | Mr. Pell, old neighbor | old man | squint + smile (kind elder) |
| 109.7 | "90 billion" | narrator | big shiny eyes + open mouth w/ teeth (amazed) |
| 120.9 | "You know what's rare? Quiet." | old lady | closed-smile + glasses (wise, warm) |
| 129.3 | "Bea was crying for real" | sister | sad open mouth + tears (real crying) |
| 146.1 | "Mom snorted" | mom | big open laugh |
Pattern: same character goes yelling → crying → laughing; anger always = angled brows + open/gritted mouth; old/wise = eyes closed smile.

## The Monster Picks A Word (rsP1IZEAG4s, 2:45)
| t | line | who | face |
|---|---|---|---|
| 6.1 | "We lost half the high school" | townsperson | huge outlined eyes + gritted teeth (terror) |
| 17.3 | "I'm the rudest kid in town" | narrator | half-lid eyes + smug flat smile (cocky) |
| 28.5 | "stuck in a vending machine… Get me out" | narrator | squint + gritted teeth (strain/annoyed) |
| 31.3 | "At dinner I say 'Salt.' Just salt." | narrator | half-lid, unimpressed flat mouth (deadpan) |
| 48.1 | "Pass the salt. Pleasant day" | dad | dot eyes + big smile (oblivious happy) |
| 70.5 | "I told him to tape his mouth shut" | narrator | angry squint brows + wavy grimace (frustrated) |
| 81.7 | "I'm lost… find my mommy" | girl | worried brows + frown + tear (fake crying) |
| 101.3 | "No, I said." | narrator | wide eye, neutral (firm, unblinking) |
| 132.1 | "Say it… No." | narrator | dot eyes + tiny o (holding steady, scared) |
| 157.3 | "Can we have pancakes, please?" | mom/narrator | blush + wavy little smile (shy/sweet) |
| 160.1 | final | narrator | closed-eye big smile (happy ending) |
| 162.9 | "Then he started crying too" | dad | shocked dot eyes + small o (surprised, touched) |
Pattern: the narrator's deadpan "half-lid + flat line" is his signature comic face; terror = huge outlined eyes + gritted teeth.

## The House Consumes You (HlOt2bKPgVE, 2:32): horror/mystery
| t | line | who | face |
|---|---|---|---|
| 17.3 | "then it digests you slowly" | victim | hollow ring eyes + wavy mouth (dread/being consumed) |
| 28.5 | "He says she ran out of secrets" (dad lying) | dad | one eye hidden + calm closed smile (fake-nice villain) |
| 39.7 | "She has 2 months left" | narrator | sad brows + frown (grief countdown) |
| 56.5 | dad listening, menacing | dad | narrow eye / red eye in shadow (sinister) |
| 78.9 | "I climbed onto our roof and listened" | narrator | dot eyes + flat line, side-look (sneaky/listening) |
| 95.7 | "He hadn't told… 1,400 secrets" | narrator | side-glance + tight mouth (realization, betrayal) |
| 126.5 | reunion with mom | narrator + mom | half-lid + open mouth (exhausted relief); mom = wavy smile + blush (weak, tender) |
| 132.1 | "Dad grabbed for me" | dad | yellow glowing eyes + gritted teeth (villain rage) |
Pattern: villain reveal = same character switches calm smile → glowing/red eyes + gritted teeth. Horror victims get hollow ring eyes.


---

# FILE: 7 GreenBroRants style/GreenBro - Face library.md

---
tags: [faces, roblox, reference]
created: 2026-11-30
---
# Face library

GreenBro uses ordinary **Roblox catalog faces**. He doesn't own special ones, and we can use the same ones. In Studio you don't need to buy a face to put it on a character in your own place: the catalog number goes into a HumanoidDescription.

## How to put a face on a character
- **Classic 2D face** (what GreenBro mostly uses): `desc.Face = <number>`
- **Dynamic head** (like our mascot's): `desc.Head = <head number>` and `desc.MoodAnimation = <mood number>`
- **Where to get the number:** open the item on roblox.com/catalog; it's the number in the web address, `roblox.com/catalog/`**`12345`**`/Name`.
- **Swap the face per shot:** rebuild the character with the new description, or call `humanoid:ApplyDescription(desc)` in Play mode.

## Known numbers (the mascot's face is tested on our R6 rig; the rest were found in the catalog)
| Face | Type | Numbers | Use |
|---|---|---|---|
| Happy Smile Face (Beyithirr) | dynamic head | Head 138883984718508, Mood 14618207727 | **Mascot default** |
| Scribble Smug (Beyithirr) | dynamic head | Head 138897916874378 | Smirk / plan |
| Embarrassed Blush (Beyithirr) | dynamic head | Head 109495732539927 | Awkward gag |
| Scribble Angry (Beyithirr) | dynamic head | Head 80314874367570 | Mad |
| Super Happy Anime (Beyithirr) | dynamic head | Head 132701181307706 | Big win |
| Shocked (Roblox), *not tested yet* | dynamic head bundle | Bundle 111115989581357, Head 131227297250373, Mood 87667610535139 | Reveal |

The Beyithirr faces are from the same creator as the mascot, so the mascot can change expression and keep his look.

## Classic faces seen in his videos (numbers still to look up)
The Roblox catalog blocked further searches today after too many in a row (error 429). Next time, look these up one at a time in the catalog (Category: Head & Body › Faces) and fill in the numbers:

| Emotion in his videos | Search the catalog for |
|---|---|
| Angry brows, flat mouth | "Grr!", "Angry" |
| Gritted teeth | "Gritted", "Grr" |
| Flat, unimpressed | "Unamused", "Skeptic", "Err…" |
| Shocked "o" | "Shocked", "Disbelief", "Uh Oh" |
| Crying with tears | "Tears", "Crying", "Sad" |
| Worried wavy mouth | "Worried" |
| Grimace | "Awkward", "Grimace" |
| Side-eye | "Suspicious", "Side Eye" |
| Big toothy grin | "Big Grin", "Know-It-All Grin", "Joyful Smile" |
| Smirk | "Smirk", "Chill" |

Fill in this table as numbers are confirmed: | Face name | Number | Free? |


---

# FILE: 7 GreenBroRants style/GreenBro - Style guide.md

---
tags: [style, greenbrorants, reference]
created: 2026-11-30
---
# GreenBroRants style guide

Built from 4 Shorts, read frame by frame with contact sheets and cut detection:
[[Short 1 - Tag Toucher]] · [[Short 2 - Rank For Winning]] · [[Short 3 - Invisible When Still]] · [[Short 4 - String To Who You Love]]

**What to copy:** the format, pacing, camera language and animation feel.
**What not to copy:** his narrator (the green three-eyed alien hood), his titles, or his stories. Our narrator is [[Mascot - blue dino]].

## 1. Characters
- Every character is an **R6 avatar** built from catalog items: hats, hair, shirts and faces. Nothing is modelled in code. He then animates them by hand.
- **The narrator is in every "I / me" line.** Each time the narrator talks about himself, we see him.
- Side characters are plain, readable types: the mom, the mayor, the coach in a tracksuit, the principal, the rich lady, guards in black, kids in school clothes.
- Giants and creatures are **scaled-up avatars** or simple big models, shot from a low angle.

## 2. Faces (classic 2D Roblox faces, swapped per shot)
The face changes with the line. One emotion per shot.

| Moment | Face |
|---|---|
| Hook / normal narration | Neutral, or a small smile |
| Bully, villain, giant | Angry brows with a flat mouth, or gritted teeth |
| "Everybody already knew" | Flat, unimpressed |
| Reveal / surprise | Shocked, small "o" mouth |
| Sad backstory (sister, framed) | Crying: tears and open mouth |
| Suspense (clock ticking) | Worried wavy mouth, grimace |
| Suspicion | Side-eye |
| Win / payoff | Big toothy grin |
| Clever plan | Smirk |

Names and IDs: [[GreenBro - Face library]].

## 3. Pacing
| Short | Length | Shots (detected) | Average shot |
|---|---|---|---|
| Tag Toucher | 2:41 | 109 | 1.48 s |
| Rank For Winning | 0:40 | 20 | 2.0 s |
| Invisible When Still | 2:03 | 73 | 1.69 s |
| String To Who You Love | 1:47 | 47 | 2.28 s |

- **Rule of thumb: a new shot every 1.5–2 s.** Action and chases go down to about **0.8 s** per shot.
- Cut detection undercounts dark or fast scenes, so the real numbers are a bit higher.
- He cuts **on the word**. When the line names a thing (the bell tower, the jar, the clock), that thing is on screen right then.
- There's no dead air. The narration never pauses for more than a beat.

## 4. Shot types he uses
| Shot | When he uses it |
|---|---|
| Wide establishing shot | The opening "In this town…" line: town square, school, mansion |
| Low-angle hero/giant shot | Giants, villains, the narrator's big moment |
| Extreme close-up on a face | Every emotional beat; the face fills the frame |
| Extreme close-up on a prop | Shoelace, jar, key, string, rank number |
| Insert shot of a sign or plaque | The rule written in-world: rule stone "YOU'RE SAFE ON BASE", "DENNIS 1986", "TOWN RECORD HOLDING BREATH 9:00 COACH PIKE", "CLASS TRIP $4,000", "PRIVATE PROPERTY - VANE ESTATE" |
| Over-the-shoulder | Conversations and confrontations |
| Dutch angle (tilted) | Something is wrong: framed, villain arrives |
| POV | The door opens by itself (Invisible) |
| Front-tracking run | Camera dollies backward in front of a running character |
| Repeated clock inserts | Suspense; each insert is tighter than the last |
| Spin-around reveal | "I spun around" → camera whips with him |
| Tilt-up | Ending shot, from the characters up to the sky or giant |
| Loop ending | The final shot matches the first so the Short loops |

## 5. Camera moves
- Slow push-in on faces during reveals.
- Fast whip or snap cut on surprises.
- Backward dolly in front of runners.
- Small handheld shake when the giant walks or the ground shakes.
- Crane/tilt up for size (giant, bell tower) and for the ending.

## 6. Character movement (what our animations copy)
- **Run:** big alternating arm swings about 60–80°, legs about 45°, a slight forward lean, a full stride pair about every 0.6–0.75 s, and a small bounce each step.
- **Walk:** relaxed, arms about 30°.
- **Victory:** both arms straight up.
- **Reactions:**
  - shocked recoil (leans back, hands up)
  - crying (hands to face, head down)
  - arms crossed
  - pointing
  - holding paper
  - hugging
  - sitting
  - climbing (ivy, bell tower)
  - running down stairs
  - hobbling (cast on leg)
- **Hold, then snap:** each pose is held, then changes fast. Nothing floats.

All of these are in [[Animation library - how to use]].

## 7. Story format (all 4 follow it)
1. **Hook (0–5 s):** "In this town / In this world…" plus one visible rule.
2. **"You see…":** 2–3 quick funny examples of the rule ("Teachers tap their feet so the class can find them").
3. **The catch:** "But there's one rule / one catch…"
4. **The narrator is the underdog**, with funny specifics ("came last 11 years in a row; a kid on crutches beat me").
5. **Stakes:** something bad has happened or is coming (sister turned to stone, framed for theft, chosen by the creature).
6. **The plan:** uses a loophole in the rule from beat 3.
7. **Confrontation:** suspense inserts (clock, giant's hand an inch away).
8. **Twist/payoff:** the rule turns against the villain.
9. **Warm or funny callback ending:** "…and for the first time in 400 years, the giant laughed", "Now kids line up every day to challenge me", the new record plaque, "Eli tugs the string".

- Length 0:40–2:41. Titles are short, with one emoji: "Tag Toucher 🪨", "A String Ties To Who You Love Most 😯".
- Names are short and plain: Ava, Dennis, Coach Pike, Eli, Mrs. Vane.

## 8. On-screen text
- **Captions:** one word at a time, white bold, dark outline, centred at about 70% of the height. Every word gets one.
- In-world signs carry the rule. The rule appears on screen as an object, not just a caption.

## 9. Effects
- Invisibility fade
- Glowing string beams
- Rank "pill" UI above heads
- White smoke puffs
- Stone statues with grey material
- Lightning cracks when the statues break

## 10. Locations and light
- **Locations:**
  - European town square with a fountain and bell tower
  - Tudor houses
  - School hallway, classroom and principal's office
  - Mansion
  - Woods
  - Hospital
- **Light:** almost always sunny and warm, with bright saturated colours. Night only for sneaking scenes.


---

# FILE: 7 GreenBroRants style/Short 1 - Tag Toucher.md

---
tags: [greenbrorants, short, reference]
created: 2026-11-30
source: https://youtube.com/shorts/K0BpfmiLatM
---
# Short 1 - Tag Toucher

**Length:** 2:41 · **Pacing:** 109 shots, average 1.48 s (fastest cutting of the 4)
Style rules taken from all 4: [[GreenBro - Style guide]]

## Beat map (with what's on screen)
| Beat | Time | What happens | Shots |
|---|---|---|---|
| Hook + rule | 0:00–0:12 | Giant plays tag once a year; rule stone "YOU'RE SAFE ON BASE" | Wide of the hills, giant silhouette, insert of the rule stone |
| You see… | 0:12–0:30 | Tree, house, church, all thrown; statues; pigeons; Dennis picking his nose | Fast inserts, plaque "DENNIS 1986", statue close-ups |
| Stakes | 0:30–0:40 | Sister Ava picked the bell tower; shaken out "like a piggy bank"; scarf on her statue | Low-angle tower, tilt, crying close-up |
| Underdog | 0:40–0:57 | Slowest kid; cast on leg; mayor's sympathy card, participation medal, neighbors measuring the lawn | Quick gag shots, flat unimpressed face |
| Plan | 0:57–1:13 | Rereads the rule: it can never touch a kid on base | Insert of the rule again, thinking pose, night bedroom |
| Confrontation | 1:13–1:33 | Ground shakes, giant kneels: "Pick your base"; he hobbles at it | Camera shake, low angle, giant face close-up, front-tracking hobble |
| Twist | 1:33–1:53 | Dives on the shoe: "base". Kicking is touching; can't take off base | Extreme close-up of the shoelace, hand frozen an inch above head |
| Payoff | 1:53–2:08 | Statues crack, Dennis finishes his nose, Ava hugs him | Lightning cracks, smoke puffs, hug |
| Callback ending | 2:08–2:41 | Never got off the shoe; giant walks him to school, learned long division, came 2nd in the race; "the giant laughed" | Montage of 1–2 s gags, tilt up to the giant laughing |

## What to take from it
- The rule appears **as an object in the world** (stone, plaque, sign, UI), not only in a caption.
- Every "I" line cuts to the narrator's face, with the matching emotion.
- The loophole comes from the exact words of the rule said in the hook.
- The ending calls back to the hook and adds one last joke or warm moment.

## Transcript (auto captions)
0:00 In this town, once a year, a giant comes out of the hills and plays tag with one kid. If it tags you, you turn to stone forever. There's only one rule carved into the rock in the town square. You're
0:08 safe on base. That's it. It never says what base is. Every kid picks something.
0:12 A tree, a house, a church, and every year, the giant just picks up the base and throws it into the next town. The town square is full of statues. Kids frozen mid-run, arms out, mouths open.
0:21 Pigeons live on all of them. One statue is still picking his nose. He's been picking it for 40 years. His name was Dennis. Last year, it was my big sister, Ava. She was the fastest kid in town.
0:30 She picked the bell tower as base. She made it to the top. The giant picked up the whole tower, tipped it upside down, and shook her out like a piggy bank.
0:36 She's the third statue from the fountain. I put a scarf on her in winter. And this year, it picked me. I am the slowest kid in this town. I came in last in the school race 11 years in a
0:44 row. One year, a kid on crutches beat me. He stopped to tie his shoe. Right now, I have a cast on my leg. I broke it falling up the stairs up. So, when I woke up and saw the Giant's handprint on our front door, everybody already knew.
0:54 The mayor gave mom a sympathy card. My coach gave me a medal for participation.
0:57 The neighbors started measuring our lawn for my statue. I spent the whole week trying to figure out a base the giant couldn't throw. A boulder thrown a lake. Drank it. Then I read the rules again.
1:05 You're safe on base. And the giant can never touch a kid on base. Never. That's the one thing it's never broken in 400 years. That night, I couldn't sleep. I
1:13 kept thinking about it. What's the only thing the giant can't pick up and throw away? On game day, the whole town was in the square. The ground started shaking.
1:19 Then it came over the hill. It was so tall the clouds touched its shoulders.
1:22 It knelt down in front of me and its voice sounded like a mountain cracking.
1:25 Pick your base. I'll tell you when I get there, I said. Run. I didn't run. I can't run. I hobbled straight at it. The whole town screamed. It reached down for
1:33 me and I dove right onto its giant shoe and I grabbed the shoelace and screamed face. Everything stopped. Its hand froze an inch above my head. The giant stared
1:41 at me, then at its shoe, then at me. It tried to kick me off, but kicking is touching. It tried to shake me off. I tied my cast to its shoelace. It tried to take its shoe off, but you can't take
1:49 off base. That's not fair. And it always plays fair. It stood there for 3 hours.
1:53 Then it said, "What do you want?" I said, "Turn them all back." It thought about it for a long time. Then it snapped its fingers and all over the square, the statues started cracking.
2:01 Stone fell off like eggshells. Kids stretched. Kids screamed. Dennis finally finished picking his nose. And Ava ran across the square and hugged me so hard
2:08 my cast cracked. Then the giant looked down at me. Now get off my shoe. And I said, "No, because I'm not stupid. The second I let go, I'm it." So that was 2 years ago. I still haven't gotten off.
2:17 The giant walks me everywhere now, very slowly, very carefully. It walks me to school every morning. I have never been late since. It waits outside the window during math. It learned long division.
2:26 It helped me win the school race. I came in first. It came in second because it was carrying me. Every night, it lies down in the field behind our house and I sleep on its shoe in a little tent. Last
2:34 week, it asked me if we could play again next year. I said, "Only if I get to pick the base." And for the first time in 400 years, the giant laughed.


---

# FILE: 7 GreenBroRants style/Short 2 - Rank For Winning.md

---
tags: [greenbrorants, short, reference]
created: 2026-11-30
source: https://youtube.com/shorts/bYkbbcBSMBg
---
# Short 2 - Rank For Winning

**Length:** 0:40 · **Pacing:** 20 shots, average 2.0 s
Style rules taken from all 4: [[GreenBro - Style guide]]

## Beat map (with what's on screen)
| Beat | Time | What happens | Shots |
|---|---|---|---|
| Hook + rule | 0:00–0:05 | Everyone has a rank over their head; beat someone and take it | Crowd with rank pills over heads |
| Underdog | 0:05–0:08 | "I'm number 10,000. Dead last." | Close-up on his rank, sad face |
| Stakes | 0:08–0:17 | Number one creature, unbeaten for 300 years; loser is taken; it points at him | Low angle on the creature, point, town goes quiet |
| Catch/plan | 0:17–0:22 | Challenged person picks the game: "First one to lose wins" | Smirk close-up |
| Payoff | 0:22–0:35 | Rock vs scissors; he loses instantly; its rank shakes; 10,000 ↔ 1; creature shrinks and runs | Hand inserts, rank number flip, shrink |
| Callback ending | 0:35–0:40 | Kids line up to challenge him | Wide of the queue, grin |

Shortest format: one gag premise and one loophole, no backstory.

## What to take from it
- The rule appears **as an object in the world** (stone, plaque, sign, UI), not only in a caption.
- Every "I" line cuts to the narrator's face, with the matching emotion.
- The loophole comes from the exact words of the rule said in the hook.
- The ending calls back to the hook and adds one last joke or warm moment.

## Transcript (auto captions)
0:00 In this world, everyone has a rank over their head. Beat someone [music] at anything and you take their rank. I'm number 10,000. Dead last. I've lost every race, every test, every game of
0:08 rock, paper, scissors. Number one is a creature that hasn't lost in 300 years.
0:11 [music] Every year, it comes to town and challenges someone. Whoever loses gets taken by him when he leaves, and they never [music] come back. This year, it pointed at me. The whole town went quiet. But here's the rule. The person
0:20 challenged picks [music] the game. So, I looked up at it and said, "First one to lose wins." It laughed and threw rock. I threw scissors. I lost instantly like I always do. Its [music] rank started to
0:28 shake because it had never lost in 300 years and it didn't know how. My number flipped from 10,000 to 1. The creature shrank [music] down to 10,000 and ran
0:35 back into the woods. Now kids line up every day to challenge me.


---

# FILE: 7 GreenBroRants style/Short 3 - Invisible When Still.md

---
tags: [greenbrorants, short, reference]
created: 2026-11-30
source: https://youtube.com/shorts/z1ptZ8n7uHs
---
# Short 3 - Invisible When Still

**Length:** 2:03 · **Pacing:** 73 shots, average 1.69 s
Style rules taken from all 4: [[GreenBro - Style guide]]

## Beat map (with what's on screen)
| Beat | Time | What happens | Shots |
|---|---|---|---|
| Hook + rule | 0:00–0:08 | Stand perfectly still and you turn invisible | Fade-out effect on a still person |
| You see… | 0:08–0:12 | Teachers tap their feet; dad vanishes when asked to take out the trash | Quick gag shots |
| Catch | 0:12–0:26 | Breathing counts; most last a minute; Coach Pike's record is 9 minutes | Plaque insert "TOWN RECORD HOLDING BREATH 9:00 COACH PIKE" |
| Stakes | 0:26–0:47 | Class trip jar "$4,000" empty; he's framed and suspended; best friend won't sit with him | Jar insert, Dutch angle, crying |
| Realization/plan | 0:47–1:07 | Someone was standing still for 6 minutes; principal laughs; new jar | Thinking at night, principal close-up |
| Confrontation | 1:07–1:42 | Hides under desk; POV door opens by itself; locks the door: "I know you're in here, coach"; clock 1, 3, 5, 7, 8, 8½, 9 | POV door, key in pocket, clock inserts tighter each time, banging door |
| Twist | 1:42–1:49 | Gasp right behind him; spin-around reveal of the coach holding the jar | Spin-around whip, coach bent over |
| Payoff + callback | 1:49–2:03 | Money in his car, coach taken away; new record plaque: "Longest anyone has ever waited for someone to breathe" | Principal drops coffee, plaque swap |

## What to take from it
- The rule appears **as an object in the world** (stone, plaque, sign, UI), not only in a caption.
- Every "I" line cuts to the narrator's face, with the matching emotion.
- The loophole comes from the exact words of the rule said in the hook.
- The ending calls back to the hook and adds one last joke or warm moment.

## Transcript (auto captions)
0:00 In this world, every person turns invisible [music] when they stand perfectly still. You see, the second you stop moving, you're gone. Move one finger and you're back, so everyone makes sure to move all the time.
0:08 Teachers [music] tap their feet while they teach so the class can find them.
0:10 My dad vanishes every time my mom asks him to take out the trash. But there's one catch. Breathing counts as moving, so you can only stay invisible as long as you can hold your breath. Most people
0:18 last about a minute. Then they pop back into sight, gasping for air. Except Coach Pike. He's the swim coach at my school, and he holds the town record. 9 minutes. His picture hangs in the front
0:26 hall. Everybody loves him. Every spring, our school raises money for the class trip. And this year, we raised more than ever. $4,000 in a big glass jar on the
0:34 teacher's desk. On Friday, I stayed after [music] class to clean the whiteboard. I was alone in that room for about 6 minutes. When the teacher came back, the jar was empty. Every head in the school turned [music] to me. I
0:42 didn't take it. But I was the only one in the room. They suspended me. My own best friend wouldn't sit with me. And that night, I couldn't stop thinking. I wasn't the only one in the room. Someone
0:50 had been standing in that classroom the whole time, perfectly still, holding their breath, waiting for me to turn around for 6 minutes. Nobody in town can hold their breath for 6 minutes. Nobody except one person. I told the principal.
1:00 She laughed. Coach Pike, he donated to that jar himself, so I'd have to catch him myself. On Monday, the school held a second fundraiser to replace the money.
1:07 The new jar went in the principal's office. And during lunch, I snuck in and hid under her desk. 20 minutes passed. Then the door opened all by itself.
1:14 Nobody walked in. [music] The door closed again softly. And then nothing.
1:17 No footsteps, no sound. He was in the room with me [music] somewhere. He just needed me to leave, so I didn't. I climbed out from under the desk, walked to the door, and locked it. Then I put
1:24 the key in my pocket, sat down on the desk, and said it out loud. I know you're in here, coach. Silence. [music] I'm not going anywhere. 1 minute. 3 minutes. The clock on the wall ticked
1:32 louder than anything I'd ever heard. 5 minutes. Somewhere in that room, a grown man was running out of air. 7 minutes.
1:37 Someone banged on the door. The principal. Who's in there? Open this door. Not yet. 8 minutes. 8 and 1/2. 9.
1:42 And then right behind me, gasp. I spun around. [music] Coach Pike was standing 6 in from my back, bent over, sucking in air, holding the new jar under his arm.
1:49 I unlocked the door. The principal walked in and dropped her coffee. The money from Friday was in Coach Pike's car. Every single dollar. They took him away that afternoon. The next morning, they took his picture down from the
1:58 front hall and they hung up a brand new record in its place. Longest anyone has ever waited for someone to breathe. Mind.


---

# FILE: 7 GreenBroRants style/Short 4 - String To Who You Love.md

---
tags: [greenbrorants, short, reference]
created: 2026-11-30
source: https://youtube.com/shorts/UrEV3J5qeUA
---
# Short 4 - String To Who You Love

**Length:** 1:47 · **Pacing:** 47 shots, average 2.28 s; the run to town drops to about 0.8 s per shot
Style rules taken from all 4: [[GreenBro - Style guide]]

## Beat map (with what's on screen)
| Beat | Time | What happens | Shots |
|---|---|---|---|
| Hook + rule | 0:00–0:07 | Glowing string from your chest to who you love most | String beam effect, wide of the town |
| You see… | 0:07–0:12 | Moms to babies, old couples, neighbor to his dog | Quick gag shots |
| Catch | 0:12–0:23 | His string goes into the woods behind the Vane mansion; "it's probably broken" | Sign insert "PRIVATE PROPERTY - VANE ESTATE" |
| Plan | 0:23–0:31 | Follows it at night, climbs the ivy | Climb, night sneaking |
| Reveal | 0:31–0:54 | A boy identical to him: Eli; Mrs. Vane stole a twin at birth | Window reveal, shocked face, flashback |
| Confrontation | 0:54–1:11 | Door slams, Mrs. Vane with guards; they run | Low angle on Mrs. Vane, guards, run down stairs |
| Twist | 1:11–1:31 | Town square: "Then why isn't his string tied to you?" Hers goes to her safe of gold | Crowd wide, string to the safe |
| Payoff + callback | 1:31–1:47 | Mom grows a new string to Eli; Eli tugs the string every night | New string effect, hug, bedroom ending |

## What to take from it
- The rule appears **as an object in the world** (stone, plaque, sign, UI), not only in a caption.
- Every "I" line cuts to the narrator's face, with the matching emotion.
- The loophole comes from the exact words of the rule said in the hook.
- The ending calls back to the hook and adds one last joke or warm moment.

## Transcript (auto captions)
0:00 In this town, every person has a glowing string tied to the person they love most. You see, the second you're born, a string comes out of your chest and connects to whoever you love most in the
0:07 world. And it never lies. Moms are tied to their babies. Old couples are tied to each other. [music] My neighbor's string goes straight to his dog. But my string was weird. It didn't go to my mom. It
0:15 didn't go to my dad. It went out my window, over the fence, and deep into the woods behind the vein mansion where nobody's allowed to [music] go. "It's probably broken," my mom said. But I
0:23 could feel it. Every night the string would tug just a little, like somebody was pulling back. So, one night I followed it over the fence, through the trees, right up to the back of the mansion, and it went through a window on
0:31 the very top floor. I climbed the ivy and looked inside. There was a boy sitting on the bed. Same shirt, same hair, same everything. He looked exactly like me and coming out of his chest was
0:39 a string tied to mine. "Who are you?" I whispered. "I'm Eli," he said. "I've been pulling on this string my whole life. I thought nobody was ever going to come." Eli told me everything. "Mrs.
0:47 Vain, the richest woman in town, always wanted a son. So, the night we were born, she paid the doctor to tell my parents one of their twins didn't make it, and she took Eli home. "Come with
0:54 me," [music] I said. "Right now." But the door slammed open. Mrs. Vain in her bathrobe with two guards. "Get that boy out of my house. He's my brother. He's my son." She snapped. [music] "I've
1:03 raised him for 10 years, and nobody in this town will believe a word you say." And she was right. Unless they could see it. I grabbed Eli's hand, and we ran down the stairs, out the front door,
1:11 straight into [music] town. And by the time we got to the town square, everyone was out of their houses, staring at us.
1:16 Two boys exactly the same, tied together by one glowing string. [music] Mrs. Vain came storming down the street. "That boy belongs to me. Then why isn't his string
1:23 tied to [music] you?" I said. Everyone looked at her chest. Her string was there, glowing, stretching all the way back to her mansion, back to her giant safe [music] full of gold. And then my
1:31 mom pushed through the crowd. She took one look at Eli, and something happened that nobody in town had ever seen before. A brand new string shot out of her chest, straight to Eli, because
1:39 strings never lie. Eli lives with us now in my room, in the bed right next to mine. And every [music] night before we fall asleep, he still tugs on the string
1:45 just to make sure I'm still


---

# FILE: 8 Animation library/AnimLibrary code.md

---
tags: [animation, code, roblox]
created: 2026-11-30
updated: 2026-12-05
---
# AnimLibrary code (Luau), v2

ModuleScript at **ServerStorage › BluDinoKit › AnimLibrary**. 72 animations. If the place is lost, paste this into a new ModuleScript with that name, then run `Lib.saveAllFor(rig)` on the rig from [[Mascot builder code]].

To add or change an animation, edit its `def(...)` key list. Guide: [[Animation library - how to use]].

```lua
-- BluDino R6 Animation Library v2 (smooth)
-- Saves KeyframeSequences where the Animation Editor looks (ServerStorage > RBX_ANIMSAVES > <RigName>).
--
-- Body terms (degrees; studs for "up"):
--   RA / LA = arm  {forward, out, swing}   forward 90 = straight ahead, 170 = overhead; out < 0 = across chest
--   RL / LL = leg  {forward, out}          forward < 0 = behind
--   H       = head {nod, turn, tilt}       nod + = look down
--   T       = body {lean, up, turn, tilt}  lean + = bend forward, up = studs
--
-- What makes v2 smoother than v1:
--   * Each body part is keyed only where IT changes direction (per-part tracks). v1 eased in/out
--     on every part at every key, so limbs slowed to a stop several times per step.
--   * Ease on a key = how the part travels to its NEXT key ("Out" = fast start, soft landing).
--   * Overlap: head and torso lag the arms; anticipation before big moves; overshoot then settle.
--   * "Moving holds": held poses keep drifting a few degrees instead of freezing.

local Lib = {}
local r = math.rad

local function armCF(side, a)
	a = a or {}
	local fwd, out, sw = a[1] or 0, a[2] or 0, a[3] or 0
	if side == "R" then return CFrame.Angles(0, r(sw), 0) * CFrame.Angles(0, 0, r(fwd)) * CFrame.Angles(r(-out), 0, 0) end
	return CFrame.Angles(0, r(-sw), 0) * CFrame.Angles(0, 0, r(-fwd)) * CFrame.Angles(r(-out), 0, 0)
end
local function legCF(side, a)
	a = a or {}
	local fwd, out = a[1] or 0, a[2] or 0
	if side == "R" then return CFrame.Angles(0, 0, r(fwd)) * CFrame.Angles(r(-out), 0, 0) end
	return CFrame.Angles(0, 0, r(-fwd)) * CFrame.Angles(r(-out), 0, 0)
end
local function headCF(a) a = a or {}; return CFrame.Angles(r(a[1] or 0), r(a[3] or 0), r(a[2] or 0)) end
local function rootCF(a) a = a or {}; return CFrame.new(0, 0, a[2] or 0) * CFrame.Angles(r(a[1] or 0), r(a[4] or 0), r(a[3] or 0)) end
Lib.armCF, Lib.legCF, Lib.headCF, Lib.rootCF = armCF, legCF, headCF, rootCF

local PARTS = {"RA","LA","RL","LL","H","T"}
local NEUTRAL = {RA={0,3}, LA={0,3}, RL={0}, LL={0}, H={0,0,0}, T={0,0,0,0}}
local P = Enum.AnimationPriority

---------------------------------------------------------------- helpers
-- keys form: { {t, {RA=..., H=...}, ease}, ... }  parts left out are not keyed at that time.
-- An empty table {} means "everything back to neutral". The first key is filled with neutral.
local function keysToTracks(keys)
	local tracks = {}
	for i, k in ipairs(keys) do
		local t, pose, ease = k[1], k[2] or {}, k[3]
		local full = (next(pose) == nil) or i == 1
		for _, part in ipairs(PARTS) do
			local v = pose[part]
			if v == nil and full then v = NEUTRAL[part] end
			if v ~= nil then
				tracks[part] = tracks[part] or {}
				table.insert(tracks[part], {t, v, ease})
			end
		end
	end
	return tracks
end
Lib.keysToTracks = keysToTracks

-- merge track tables (later wins per part)
local function merge(a, b) local m = {}; for k, v in pairs(a) do m[k] = v end; for k, v in pairs(b) do m[k] = v end; return m end

-- Walk / run cycle generator. Limbs keyed at their extremes only; body bounces on the quarter beats.
local function gait(o)
	local per = o.period
	local tr = {RA={}, LA={}, RL={}, LL={}, T={}, H={}}
	for i, t in ipairs({0, per/2, per}) do
		local s = (i == 2) and -1 or 1
		table.insert(tr.RL, {t, {o.leg*s + (o.legBias or 0), o.legOut or 0}})
		table.insert(tr.LL, {t, {-o.leg*s + (o.legBias or 0), o.legOut or 0}})
		table.insert(tr.RA, {t, {-o.arm*s + (o.armBias or 0), o.armOut or 4, o.armSwing or 0}})
		table.insert(tr.LA, {t, {o.arm*s + (o.armBias or 0), o.armOut or 4, o.armSwing or 0}})
	end
	for i = 0, 4 do
		local t = i * per / 4
		local contact = (i % 2 == 0)
		local s = (i == 0 or i == 4) and 1 or (i == 2 and -1 or 0)
		local side = (i == 1) and 1 or (i == 3 and -1 or 0)
		table.insert(tr.T, {t, {o.lean or 0, (o.upBase or 0) + (contact and 0 or (o.bounce or 0)), (o.twist or 0) * s, (o.sway or 0) * side}})
		-- head lags a little: dips just after contact, keeps facing forward against the twist
		table.insert(tr.H, {t, {(o.nod or 0) + (contact and (o.nodBob or 1.5) or -(o.nodBob or 1.5)*0.5), -(o.twist or 0)*0.8*s, -(o.sway or 0)*0.6*side}})
	end
	return tr
end
Lib.gait = gait

---------------------------------------------------------------- animations
local A = {}
local function def(name, loop, pri, keys, extra)
	A[name] = {loop = loop, priority = pri, tracks = extra and merge(keysToTracks(keys), extra) or keysToTracks(keys)}
end
local function defTracks(name, loop, pri, tracks) A[name] = {loop = loop, priority = pri, tracks = tracks} end

-- ===== MOVING =====
defTracks("Walk",      true, P.Movement, gait{period=1.0, arm=28, armOut=4, leg=28, lean=3, bounce=0.12, twist=4, sway=1.5, nod=1})
defTracks("WalkHappy", true, P.Movement, gait{period=0.8, arm=36, armOut=10, leg=30, lean=-1, bounce=0.26, twist=6, sway=4, nod=-5, nodBob=2.5})
defTracks("WalkSad",   true, P.Movement, gait{period=1.5, arm=8, armOut=2, leg=18, lean=8, bounce=0.05, twist=2, sway=1, nod=12, nodBob=1})
defTracks("Run",       true, P.Movement, gait{period=0.62, arm=70, armBias=5, armOut=8, leg=50, lean=12, bounce=0.35, twist=7, sway=2, nod=-4, nodBob=2.5})
defTracks("Sprint",    true, P.Movement, gait{period=0.46, arm=88, armBias=6, armOut=10, leg=62, lean=22, bounce=0.42, twist=9, sway=2, nod=-12, nodBob=3})
defTracks("Tiptoe",    true, P.Movement, gait{period=1.1, arm=10, armBias=22, armOut=20, leg=20, lean=10, bounce=0.2, upBase=0.12, twist=3, sway=3, nod=6})
defTracks("Sneak",     true, P.Movement, gait{period=1.3, arm=12, armBias=45, armOut=-10, leg=22, lean=25, bounce=0.08, upBase=-0.5, twist=3, sway=1.5, nod=-14})
do -- arms flailing over the head while the legs run
	local g = gait{period=0.5, arm=0, leg=55, lean=6, bounce=0.35, twist=5, sway=3, nod=-10, nodBob=3}
	g.RA = {{0,{170,30}},{0.125,{140,50}},{0.25,{170,25}},{0.375,{145,45}},{0.5,{170,30}}}
	g.LA = {{0,{145,45}},{0.125,{170,25}},{0.25,{140,50}},{0.375,{170,30}},{0.5,{145,45}}}
	defTracks("PanicRun", true, P.Movement, g)
end
-- limping on a cast (right leg stiff): quick step on the bad leg, slow step on the good one
def("Hobble", true, P.Movement, {
	{0,    {RL={15}, LL={-25}, RA={-12,6}, LA={14,6}, T={4,0,0,0}, H={2,0,0}}},
	{0.25, {RL={0},  LL={0},   T={6,-0.18,0,-7}, H={6,0,5}}, "Out"},
	{0.45, {RL={-12},LL={28},  RA={14,6}, LA={-12,6}, T={4,0.05,0,2}, H={1,0,-2}}},
	{0.85, {RL={8},  LL={0},   T={3,0.1,0,3}}},
	{1.2,  {RL={15}, LL={-25}, RA={-12,6}, LA={14,6}, T={4,0,0,0}, H={2,0,0}}},
})
def("Climb", true, P.Movement, {
	{0,   {RA={168,5}, LA={100,5}, RL={48}, LL={0},  H={-18,4,0}, T={0,0,0,3}}},
	{0.5, {RA={100,5}, LA={168,5}, RL={0},  LL={48}, H={-18,-4,0}, T={0,0.25,0,-3}}},
	{1.0, {RA={168,5}, LA={100,5}, RL={48}, LL={0},  H={-18,4,0}, T={0,0,0,3}}},
})
def("Fall", true, P.Action, {
	{0,   {RA={150,30}, LA={115,45}, RL={30},  LL={-20}, H={-16,0,6},  T={-8,0,0,4}}},
	{0.2, {RA={115,45}, LA={150,30}, RL={-20}, LL={30},  H={-16,0,-6}, T={-8,0,0,-4}}},
	{0.4, {RA={150,30}, LA={115,45}, RL={30},  LL={-20}, H={-16,0,6},  T={-8,0,0,4}}},
})
def("Breathless", true, P.Action, {
	{0,{RA={26,-12},LA={26,-12},RL={4},LL={-4},H={-14,0,0},T={36,-0.3,0,0}}}, {0.45,{RA={22,-12},LA={22,-12},H={-20,0,0},T={30,-0.22,0,0}},"Out"},
	{1.2,{RA={26,-12},LA={26,-12},H={-14,0,0},T={36,-0.3,0,0}}}})
def("Jump", false, P.Action, {
	{0,    {}},
	{0.14, {RA={-35,12}, LA={-35,12}, RL={22}, LL={22}, H={10}, T={20,-0.5}}, "Out"},
	{0.3,  {RA={168,12}, LA={168,12}, RL={-12}, LL={-12}, H={-12}, T={-5,0.45}}},
	{0.52, {RA={140,26}, LA={140,26}, RL={45}, LL={38}, H={-4}, T={2,0.35}}},
	{0.74, {RA={40,40},  LA={40,40},  RL={18}, LL={18}, H={4}, T={8,0}}, "Out"},
	{0.84, {RA={22,42},  LA={22,42},  RL={26}, LL={26}, H={12}, T={18,-0.5}}},
	{1.04, {RA={6,8},    LA={6,8},    RL={-2}, LL={-2}, H={-3}, T={-3,0.05}}},
	{1.25, {}},
})
def("Land", false, P.Action, {
	{0,    {RA={30,45}, LA={30,45}, RL={25}, LL={25}, H={12}, T={18,-0.5}}},
	{0.22, {RA={4,8}, LA={4,8}, RL={-2}, LL={-2}, H={-3}, T={-3,0.05}}},
	{0.4,  {}},
})
def("Trip", false, P.Action, {
	{0,    {RL={25}, LL={-25}, RA={-25,6}, LA={25,6}}},
	{0.15, {RL={-35}, LL={10}, RA={60,30}, LA={70,30}, H={-10}, T={25,0}}, "In"},
	{0.35, {RA={140,40}, LA={130,45}, RL={-20}, LL={20}, H={-20,0,8}, T={55,-0.6,0,4}}, "In"},
	{0.55, {RA={170,12}, LA={170,12}, RL={0}, LL={5}, H={-25}, T={86,-2.2,0,0}}, "Bounce"},
	{0.85, {RA={165,15}, LA={168,10}, H={-20}, T={84,-2.15,0,0}}},
	{1.6,  {RA={163,16}, H={-18,6,0}, T={84,-2.15,0,1}}},
})
def("Faint", false, P.Action, {
	{0,    {}},
	{0.35, {H={6,0,14}, T={-3,-0.15,0,4}, RA={8,10}, LA={8,10}}, "In"},
	{0.55, {H={-10,0,18}, T={-12,-0.3,0,5}, RL={10}, LL={6}}, "In"},
	{1.0,  {RA={45,60}, LA={50,55}, RL={18}, LL={12}, H={-25,0,10}, T={-86,-2.2,0,3}}, "Bounce"},
	{1.4,  {RA={40,62}, LA={45,58}, H={-22,0,12}}},
	{2.2,  {H={-22,0,14}}},
})
def("Dodge", false, P.Action, {
	{0,    {}},
	{0.12, {RA={40,50}, LA={20,30}, RL={0,10}, LL={0,25}, H={-8,0,-14}, T={0,-0.15,0,24}}, "Out"},
	{0.3,  {RA={35,45}, LA={18,28}, T={0,-0.12,0,20}}},
	{0.7,  {RA={30,40}, T={0,-0.1,0,18}}},
	{1.0,  {}},
})

-- ===== STANDING / IDLE =====
def("Idle", true, P.Idle, {
	{0,   {RA={0,4}, LA={0,4}, H={0,0,0}, T={0,0,0,0}}},
	{1.1, {H={2,4,1}}},
	{2.0, {RA={2,6}, LA={2,6}, T={0,0.04,0,1.2}}},
	{2.7, {H={1,-3,-1}}},
	{4.0, {RA={0,4}, LA={0,4}, H={0,0,0}, T={0,0,0,0}}},
})
def("IdleBored", true, P.Idle, {
	{0,   {RA={0,3}, LA={0,3}, RL={0,4}, LL={0,4}, H={4,0,0}, T={0,0,0,3}}},
	{1.6, {H={6,-25,4}, T={0,0,0,3}}},
	{2.5, {RA={6,8}, T={0,0.02,0,-3}}, "Out"},
	{3.4, {H={6,22,-3}}},
	{5.0, {RA={0,3}, LA={0,3}, H={4,0,0}, T={0,0,0,3}}},
})
def("LookAround", true, P.Idle, {
	{0,   {H={0,-42,0}, T={0,0,-12,0}}},
	{1.0, {H={2,-46,2}, T={0,0,-14,0}}},
	{1.45,{H={-2,42,0}}, "Out"},
	{1.7, {T={0,0,12,0}}},
	{2.6, {H={1,46,-2}, T={0,0,14,0}}},
	{3.05,{H={0,-42,0}}, "Out"},
	{3.3, {T={0,0,-12,0}}},
})
-- re-key the loop ends so the head/body wrap cleanly
A.LookAround.tracks.H[#A.LookAround.tracks.H+1] = {4.0, {0,-42,0}}
A.LookAround.tracks.T[#A.LookAround.tracks.T+1] = {4.0, {0,0,-12,0}}
def("Nervous", true, P.Idle, {
	{0,   {RA={30,-5,40}, LA={30,-5,40}, H={4,0,0}, T={2,0,0,2}}},
	{0.5, {RA={32,-5,46}, LA={32,-5,34}, H={6,18,3}}, "Out"},
	{1.0, {RA={30,-5,40}, LA={30,-5,40}, T={2,0,0,-2}}},
	{1.5, {RA={32,-5,34}, LA={32,-5,46}, H={6,-16,-3}}, "Out"},
	{2.0, {RA={30,-5,40}, LA={30,-5,40}, H={4,0,0}, T={2,0,0,2}}},
})
def("Scared", true, P.Action, {
	{0,    {RA={70,-30}, LA={70,-30}, RL={6}, LL={-4}, H={8,0,0}, T={-6,-0.15,0,1.5}}, "Linear"},
	{0.06, {RA={72,-28}, LA={68,-32}, H={8,2,0}, T={-6,-0.15,0,-1.5}}, "Linear"},
	{0.12, {RA={68,-32}, LA={72,-28}, H={8,-2,0}, T={-6,-0.16,0,1.5}}, "Linear"},
	{0.18, {RA={71,-29}, LA={69,-31}, H={8,1,0}, T={-6,-0.15,0,-1.5}}, "Linear"},
	{0.24, {RA={70,-30}, LA={70,-30}, H={8,0,0}, T={-6,-0.15,0,1.5}}, "Linear"},
})
def("Cower", true, P.Action, {
	{0,{RA={165,-25},LA={165,-25},RL={30},LL={30},H={6,0,0},T={28,-0.9,0,1.5}},"Linear"}, {0.08,{RA={163,-23},LA={167,-27},T={28,-0.92,0,-1.5}},"Linear"},
	{0.16,{RA={166,-26},LA={164,-24},T={28,-0.9,0,1.5}},"Linear"}, {0.24,{RA={165,-25},LA={165,-25},T={28,-0.9,0,1.5}},"Linear"}})
def("Angry", true, P.Action, {
	{0,    {RA={-8,14}, LA={-8,14}, RL={0,6}, LL={0,6}, H={10,0,0}, T={4,0.05,0,0}}, "Linear"},
	{0.08, {RA={-7,15}, LA={-9,13}, T={4,0.06,0,1}}, "Linear"},
	{0.16, {RA={-9,13}, LA={-7,15}, T={4,0.05,0,-1}}, "Linear"},
	{0.24, {RA={-8,14}, LA={-8,14}, T={4,0.05,0,0}}, "Linear"},
})
def("AnnoyedTap", true, P.Action, {
	{0,    {RA={80,0,55}, LA={80,0,55}, RL={0}, H={-4,-8,8}, T={-3,0,0,0}}},
	{0.2,  {RL={14}}, "Out"},
	{0.4,  {RL={0}, H={-4,-8,10}}, "In"},
	{0.6,  {RL={14}}, "Out"},
	{0.8,  {RA={80,0,55}, LA={80,0,55}, RL={0}, H={-4,-8,8}, T={-3,0,0,0}}},
})
def("Dizzy", true, P.Action, {
	{0,   {RA={22,28}, LA={22,28}, RL={0,6}, LL={0,6}, H={0,0,-10}, T={0,0,0,6}}},
	{0.6, {RA={28,22}, H={10,0,0}, T={6,0,0,0}}},
	{1.2, {LA={28,22}, H={0,0,10}, T={0,0,0,-6}}},
	{1.8, {RA={18,30}, H={-10,0,0}, T={-6,0,0,0}}},
	{2.4, {RA={22,28}, LA={22,28}, H={0,0,-10}, T={0,0,0,6}}},
})

-- ===== EMOTIONS =====
def("Shocked", false, P.Action, {
	{0,    {}},
	{0.06, {T={2,-0.05}, H={4}}, "Out"},
	{0.16, {RA={52,42}, LA={52,42}, RL={-6}, LL={4}, H={-16}, T={-17,0.12}}},
	{0.34, {RA={42,34}, LA={42,34}, H={-10}, T={-10,0.03}}},
	{1.3,  {RA={40,32}, LA={40,31}, H={-9,3,0}, T={-9,0.02}}},
})
def("Gasp", false, P.Action, {
	{0,    {}},
	{0.1,  {T={-6,0.08}, H={-6}}, "Out"},
	{0.24, {RA={136,-22,14}, LA={130,-22,14}, H={-8}, T={-9,0.06}}},
	{0.4,  {RA={132,-20,12}, LA={127,-20,12}, H={-5}, T={-6,0.03}}},
	{1.4,  {RA={131,-20,12}, H={-4,4,2}, T={-5,0.02}}},
})
def("Startle", false, P.Action, {
	{0,    {}},
	{0.08, {RA={72,58}, LA={72,58}, RL={14}, LL={-6}, H={-14}, T={-10,0.45}}, "Out"},
	{0.28, {RA={55,45}, LA={55,45}, RL={4}, LL={0}, H={-10}, T={-8,-0.1}}},
	{0.5,  {RA={44,36}, LA={44,36}, H={-8}, T={-7,0.02}}},
	{1.2,  {RA={42,34}, H={-8,4,0}}},
})
def("Cry", true, P.Action, {
	{0,{RA={150,-30},LA={150,-30},H={14,0,0},T={10,0,0,2}}}, {0.25,{RA={146,-33},LA={154,-27},H={18,0,0},T={13,-0.06,0,-1}},"Out"}, {0.5,{T={11,-0.02,0,1}}},
	{0.9,{RA={150,-30},LA={150,-30},H={14,0,0},T={10,0,0,2}}}})
def("Sob", true, P.Action, {
	{0,{RA={6,2},LA={6,2},H={14,0,0},T={12,-0.08,0,0}}}, {0.15,{H={8,0,2},T={8,0.04,0,1}},"Out"}, {0.3,{H={14,0,0},T={13,-0.08,0,0}}},
	{0.45,{H={7,0,-2},T={7,0.05,0,-1}},"Out"}, {1.1,{RA={6,2},LA={6,2},H={14,0,0},T={12,-0.08,0,0}}}})
def("Sad", true, P.Idle, {
	{0,{RA={-3,2},LA={-3,2},H={12,0,0},T={9,0,0,0}}}, {1.8,{RA={-1,3},LA={-1,3},H={10,2,2},T={8,0.03,0,1}}}, {3.6,{RA={-3,2},LA={-3,2},H={12,0,0},T={9,0,0,0}}}})
def("Sigh", false, P.Action, {
	{0,{}}, {0.6,{RA={4,7},LA={4,7},H={-8},T={-4,0.08}}}, {1.3,{RA={-4,2},LA={-4,2},H={12,0,3},T={10,-0.1}},"Out"}, {2.2,{RA={-3,2},H={13,2,4},T={10,-0.1}}}})
def("Laugh", true, P.Action, {
	{0,    {RA={35,-10,55}, LA={20,16}, H={-18,0,4}, T={-10,0.06,0,0}}},
	{0.12, {H={-6,0,-2}, T={-2,0,0,1}}, "Out"},
	{0.25, {RA={38,-10,52}, LA={24,18}, H={-18,0,4}, T={-10,0.06,0,0}}},
	{0.37, {H={-6,0,-2}, T={-2,0,0,-1}}, "Out"},
	{0.5,  {RA={35,-10,55}, LA={20,16}, H={-18,0,4}, T={-10,0.06,0,0}}},
})
def("Giggle", true, P.Action, {
	{0,   {RA={132,-18,10}, LA={10,6}, H={10,0,6}, T={6,0,0,0}}},
	{0.1, {T={6,0.05,0,1}}, "Out"},
	{0.2, {T={6,0,0,0}}},
	{0.3, {T={6,0.05,0,-1}}, "Out"},
	{0.4, {RA={132,-18,10}, LA={10,6}, H={10,0,6}, T={6,0,0,0}}},
})
def("Cheer", true, P.Action, {
	{0,    {RA={170,15}, LA={155,32}, RL={6}, LL={6}, H={-14}, T={-4,-0.05}}},
	{0.25, {RA={155,32}, LA={170,15}, RL={0}, LL={0}, H={-18}, T={-4,0.3}}, "Out"},
	{0.5,  {RA={170,15}, LA={155,32}, RL={6}, LL={6}, H={-14}, T={-4,-0.05}}},
})
def("Celebrate", true, P.Action, {
	{0,    {RA={60,20}, LA={60,20}, RL={22}, LL={22}, H={6}, T={14,-0.35}}, "Out"},
	{0.28, {RA={175,25}, LA={175,25}, RL={28}, LL={-14}, H={-16}, T={-4,1.0}}},
	{0.48, {RA={168,30}, LA={168,30}, RL={10}, LL={10}, H={-12}, T={-2,0.7}}, "In"},
	{0.62, {RA={70,24}, LA={70,24}, RL={24}, LL={24}, H={8}, T={14,-0.35}}},
	{0.8,  {RA={60,20}, LA={60,20}, RL={22}, LL={22}, H={6}, T={14,-0.35}}},
})
def("Victory", false, P.Action, {
	{0,    {}},
	{0.14, {RA={20,20}, LA={20,20}, RL={12}, LL={12}, T={8,-0.2}}, "Out"},
	{0.3,  {RA={172,22}, LA={172,22}, RL={0}, LL={0}, H={-16}, T={-7,0.25}}},
	{0.5,  {RA={165,26}, LA={165,26}, H={-12}, T={-5,0.08}}},
	{1.0,  {RA={160,30}, LA={168,24}, H={-14,4,0}}},
	{1.6,  {RA={166,25}, LA={162,28}, H={-12,-3,0}}},
})
def("Proud", false, P.Action, {
	{0,   {}},
	{0.3, {RA={-18,32}, LA={-18,32}, RL={0,8}, LL={0,8}, H={-10}, T={-7,0.05}}},
	{0.45,{H={-8}, T={-6,0.04}}},
	{1.6, {H={-9,6,0}, T={-6,0.05}}},
})
def("Embarrassed", true, P.Action, {
	{0,   {RA={170,35,-20}, LA={-2,4}, H={14,0,10}, T={2,0,0,2}}},
	{0.4, {RA={166,37,-14}, H={16,4,12}}, "Out"},
	{0.8, {RA={170,35,-20}, T={2,0,0,-1}}},
	{1.2, {RA={166,37,-14}, H={14,-3,9}}, "Out"},
	{1.6, {RA={170,35,-20}, LA={-2,4}, H={14,0,10}, T={2,0,0,2}}},
})
def("HeadScratch", true, P.Action, {
	{0,    {RA={165,28}, LA={0,3}, H={4,0,12}, T={0,0,0,2}}},
	{0.15, {RA={165,28,10}}, "Linear"},
	{0.3,  {RA={165,28,-6}}, "Linear"},
	{0.45, {RA={165,28,10}}, "Linear"},
	{0.6,  {RA={165,28}, LA={0,3}, H={4,0,12}, T={0,0,0,2}}},
})
def("Beg", true, P.Action, {
	{0,   {RA={85,-10,40}, LA={85,-10,40}, H={-12,0,6}, T={6,0,0,0}}},
	{0.3, {RA={93,-10,40}, LA={93,-10,40}, H={-14,0,8}, T={8,0.05,0,0}}, "Out"},
	{0.6, {RA={85,-10,40}, LA={85,-10,40}, H={-12,0,6}, T={6,0,0,0}}},
})
def("Facepalm", false, P.Action, {
	{0,    {}},
	{0.24, {RA={118,-20}, H={6}}, "In"},
	{0.36, {RA={158,-25}, H={26}, T={12,0}}},
	{0.5,  {RA={156,-25}, H={24}, T={11,0}}},
	{0.9,  {H={25,7,0}}},
	{1.3,  {H={25,-7,0}}},
	{1.7,  {RA={157,-25}, H={26,0,0}}},
})
def("Shrug", false, P.Action, {
	{0,    {}},
	{0.12, {T={0,-0.05}}, "Out"},
	{0.3,  {RA={32,42,-42}, LA={32,42,-42}, H={-4,0,11}, T={0,0.16}}},
	{0.48, {RA={27,37,-37}, LA={27,37,-37}, H={-2,0,9}, T={0,0.1}}},
	{1.1,  {RA={26,36,-36}, H={-2,3,9}}},
})
def("Think", false, P.Action, {
	{0,   {}},
	{0.4, {RA={140,-40}, LA={64,-45}, H={-8,-12,10}, T={0,0,0,1}}},
	{0.55,{H={-6,-10,9}}},
	{1.4, {H={-10,-16,8}}},
	{2.2, {H={-7,-8,10}}},
})
def("ArmsCrossed", false, P.Action, {
	{0,   {}},
	{0.28,{RA={82,0,56}, LA={78,0,54}, H={-6,-10,10}, T={-4,0}}},
	{0.42,{RA={80,0,55}, LA={80,0,55}, H={-5,-9,9}, T={-3,0}}},
	{1.6, {H={-6,-12,11}, T={-3,0,0,1}}},
})

-- ===== HEAD =====
def("Nod", false, P.Action, {
	{0,{}}, {0.14,{H={18}, T={2,0}}, "Out"}, {0.3,{H={-2}}}, {0.44,{H={14}, T={1,0}}, "Out"}, {0.62,{H={0}, T={0,0}}},
})
def("HeadShake", false, P.Action, {
	{0,{}}, {0.12,{H={2,24,0}}, "Out"}, {0.26,{H={2,-24,0}}}, {0.4,{H={2,18,0}}}, {0.52,{H={2,-12,0}}}, {0.66,{H={0,0,0}}},
})
def("TurnAround", false, P.Action, {
	{0,    {}},
	{0.08, {H={-4,70,0}}, "Out"},
	{0.26, {RA={22,16}, LA={18,16}, H={-6,82,0}, T={-6,0,62}}, "Out"},
	{0.42, {RA={14,10}, LA={10,10}, H={-4,78,0}, T={-5,0,58}}},
	{1.0,  {H={-4,80,2}, T={-5,0,60}}},
})
def("Peek", false, P.Action, {
	{0,    {}},
	{0.45, {RA={20,8}, LA={30,-10}, RL={0,4}, LL={0,14}, H={-4,14,-22}, T={6,0,8,26}}},
	{0.9,  {H={-2,20,-24}}},
	{1.5,  {H={-5,10,-20}}},
})

-- ===== TALKING =====
def("Talk", true, P.Action, {
	{0,   {RA={25,10}, LA={8,6}, H={0,0,0}, T={2,0,0,0}}},
	{0.35,{RA={55,18}}, "Out"},
	{0.55,{LA={16,9}, H={5,4,2}}},
	{0.8, {RA={32,8}, T={4,0.03,0,1}}},
	{1.15,{RA={48,16}, H={-3,-3,0}}, "Out"},
	{1.3, {LA={22,10}}},
	{1.6, {T={2,0,0,0}, H={4,2,-2}}},
	{2.0, {RA={25,10}, LA={8,6}, H={0,0,0}, T={2,0,0,0}}},
})
def("TalkExcited", true, P.Action, {
	{0,   {RA={60,26}, LA={22,12}, H={-4,0,4}, T={0,0,0,0}}},
	{0.3, {RA={30,14}, LA={62,26}, H={-6,4,-4}, T={0,0.08,0,2}}, "Out"},
	{0.6, {RA={65,30}, LA={25,12}, H={-4,-3,4}, T={0,0,0,0}}},
	{0.9, {RA={28,12}, LA={60,28}, H={-6,3,-3}, T={0,0.08,0,-2}}, "Out"},
	{1.2, {RA={60,26}, LA={22,12}, H={-4,0,4}, T={0,0,0,0}}},
})
def("Whisper", true, P.Action, {
	{0,   {RA={140,-5,25}, LA={4,4}, H={2,20,10}, T={10,0,15,0}}},
	{0.75,{RA={142,-5,22}, H={4,22,11}, T={11,0.02,16,0}}},
	{1.5, {RA={140,-5,25}, LA={4,4}, H={2,20,10}, T={10,0,15,0}}},
})
def("Yell", false, P.Action, {
	{0,    {}},
	{0.15, {RA={10,10}, LA={10,10}, H={-10}, T={-8,0.08}}, "Out"},
	{0.3,  {RA={-26,16}, LA={-26,16}, H={-2}, T={15,0}}},
	{0.45, {RA={-22,14}, LA={-22,14}, T={13,0}}},
	{0.55, {T={13,0,0,1}}, "Linear"},
	{0.65, {T={13,0,0,-1}}, "Linear"},
	{1.4,  {RA={-20,14}, LA={-20,14}, T={12,0,0,0}}},
})
def("Rant", true, P.Action, {
	{0,   {RA={100,20}, LA={30,10}, H={-5,0,0}, T={8,0,0,0}}, "Out"},
	{0.4, {RA={40,10}, LA={95,22}, H={-3,6,0}, T={9,0,0,1}}, "Out"},
	{0.8, {RA={100,20}, LA={30,10}, H={-5,-6,0}, T={8,0,0,-1}}, "Out"},
	{1.2, {RA={45,12}, LA={100,20}, H={-3,4,0}, T={9,0,0,1}}, "Out"},
	{1.6, {RA={100,20}, LA={30,10}, H={-5,0,0}, T={8,0,0,0}}},
})
def("Point", false, P.Action, {
	{0,    {}},
	{0.12, {RA={40,10}, T={0,0,-8,0}}, "Out"},
	{0.24, {RA={96,-5}, H={-4,8,0}, T={8,0,10,0}}},
	{0.36, {RA={90,-5}, T={5,0,8,0}}},
	{1.3,  {RA={91,-4}, H={-5,9,1}}},
})
def("PointSelf", false, P.Action, {
	{0,   {}},
	{0.25,{RA={56,-10,76}, H={-5,0,12}, T={-4,0}}},
	{0.4, {RA={54,-10,74}, H={-4,0,11}}},
	{1.3, {H={-6,3,13}}},
})
def("Wave", true, P.Action, {
	{0,    {RA={12,150}, H={-2,0,6}, T={-2,0,0,-2}}},
	{0.3,  {RA={12,175}, H={-2,0,8}}, "Out"},
	{0.6,  {RA={12,150}, H={-2,0,6}, T={-2,0,0,-2}}},
})
def("Clap", true, P.Action, {
	{0,   {RA={85,10,18}, LA={85,10,18}, H={-4,0,0}, T={0,0,0,0}}, "In"},
	{0.2, {RA={80,0,38}, LA={80,0,38}, H={-2,0,0}, T={1,0.02,0,0}}, "Out"},
	{0.4, {RA={85,10,18}, LA={85,10,18}, H={-4,0,0}, T={0,0,0,0}}},
})

-- ===== ACTIONS =====
def("Hug", false, P.Action, {
	{0,    {}},
	{0.2,  {RA={82,42}, LA={82,42}, T={-3,0}}},
	{0.45, {RA={92,-32}, LA={92,-32}, H={8}, T={11,0}}, "Out"},
	{0.6,  {RA={90,-29}, LA={90,-29}, H={6}, T={9,0}}},
	{1.1,  {T={9,0,0,3}}},
	{1.6,  {T={9,0,0,-3}}},
})
def("Grab", false, P.Action, {
	{0,    {}},
	{0.1,  {RA={60,30}, LA={60,30}, T={-4,0}}, "Out"},
	{0.24, {RA={96,-15}, LA={96,-15}, H={8}, T={20,0}}},
	{0.45, {RA={70,-25}, LA={70,-25}, H={4}, T={5,0}}},
	{1.1,  {RA={68,-26}, H={5,3,0}}},
})
def("Throw", false, P.Action, {
	{0,    {}},
	{0.3,  {RA={-52,16}, LA={30,10}, H={-2,12,0}, T={-8,0,-20}}, "Out"},
	{0.42, {RA={160,0}, LA={-10,10}, H={-6,-6,0}, T={15,0,20}}},
	{0.62, {RA={80,5}, H={-4,-4,0}, T={10,0,12}}},
	{1.1,  {RA={30,6}, LA={6,6}, H={0,0,0}, T={3,0,4}}},
})
def("Stomp", false, P.Action, {
	{0,    {}},
	{0.25, {RA={30,36}, LA={30,36}, RL={74}, H={-6}, T={-6,0.25}}, "In"},
	{0.36, {RA={34,38}, LA={34,38}, RL={4}, H={10}, T={13,-0.22}}},
	{0.52, {RA={26,30}, LA={26,30}, RL={0}, H={6}, T={8,-0.08}}},
	{0.9,  {}},
})
def("Push", false, P.Action, {
	{0,    {}},
	{0.15, {RA={28,12}, LA={28,12}, RL={8}, LL={-8}, T={4,-0.1}}, "Out"},
	{0.32, {RA={90,2}, LA={90,2}, RL={-22}, LL={26}, H={-6}, T={22,-0.05}}},
	{0.5,  {RA={88,2}, LA={88,2}, T={20,-0.05}}},
	{0.6,  {T={21,-0.05,0,1}}, "Linear"},
	{0.7,  {T={21,-0.05,0,-1}}, "Linear"},
	{1.4,  {RA={90,2}, LA={90,2}, T={21,-0.05,0,0}}},
})
def("SlamTable", false, P.Action, {
	{0,    {}},
	{0.2,  {RA={165,10}, H={-8}, T={-6,0.1}}, "In"},
	{0.3,  {RA={55,0}, H={10}, T={18,-0.05}}},
	{0.42, {RA={64,2}, H={6}, T={14,0}}},
	{1.3,  {RA={62,2}, H={7,3,0}, T={14,0}}},
})
def("Knock", true, P.Action, {
	{0,    {RA={95,0}, LA={4,4}, H={2,0,0}, T={4,0,0,0}}, "In"},
	{0.12, {RA={78,0}}, "Out"},
	{0.25, {RA={95,0}}, "In"},
	{0.37, {RA={78,0}}, "Out"},
	{0.5,  {RA={95,0}, LA={4,4}, H={2,0,0}, T={4,0,0,0}}},
})
def("Eat", true, P.Action, {
	{0,   {RA={50,-5,30}, LA={60,-5,30}, H={14,0,0}, T={6,0,0,0}}},
	{0.5, {RA={136,-15,20}, H={-2,0,0}}, "Out"},
	{0.9, {RA={134,-15,20}, H={0,0,2}}},
	{1.25,{RA={50,-5,30}, H={14,0,0}}},
	{1.6, {RA={50,-5,30}, LA={60,-5,30}, H={14,0,0}, T={6,0,0,0}}},
})
def("Read", true, P.Action, {
	{0,{RA={70,-5,22},LA={70,-5,22},H={12,-8,0},T={2,0,0,0}}}, {1.1,{H={12,8,0}}}, {1.3,{H={13,-8,0}},"Out"}, {2.4,{H={13,8,0}}},
	{3.0,{RA={70,-5,22},LA={70,-5,22},H={12,-8,0},T={2,0,0,0}}}})
def("Stretch", false, P.Action, {
	{0,   {}},
	{0.8, {RA={176,20}, LA={176,20}, H={-20}, T={-10,0.12}}},
	{1.3, {RA={174,24}, LA={178,18}, H={-22,0,4}, T={-11,0.13,0,2}}},
	{1.9, {RA={170,22}, LA={172,22}, H={-18,0,-3}, T={-9,0.1,0,-2}}},
	{2.6, {}},
})

-- ===== SITTING =====
def("Sit", true, P.Idle, {
	{0,   {RA={10,4}, LA={10,4}, RL={90}, LL={90}, H={0,0,0}, T={0,-1,0,0}}},
	{1.5, {RA={12,5}, LA={12,5}, H={3,3,0}, T={0,-0.97,0,0}}},
	{3.0, {RA={10,4}, LA={10,4}, RL={90}, LL={90}, H={0,0,0}, T={0,-1,0,0}}},
})
def("SitSad", true, P.Idle, {
	{0,{RA={25,-10,20},LA={25,-10,20},RL={90},LL={90},H={12,0,0},T={15,-1,0,0}}}, {2.0,{H={10,2,2},T={14,-0.98,0,0}}},
	{4.0,{RA={25,-10,20},LA={25,-10,20},RL={90},LL={90},H={12,0,0},T={15,-1,0,0}}}})
def("Sleep", true, P.Idle, {
	{0,   {RA={8,4}, LA={8,4}, RL={90}, LL={90}, H={6,0,24}, T={6,-1,0,0}}},
	{1.8, {H={10,0,28}, T={8,-1.04,0,0}}},
	{3.6, {RA={8,4}, LA={8,4}, RL={90}, LL={90}, H={6,0,24}, T={6,-1,0,0}}},
})

Lib.Anims = A

---------------------------------------------------------------- builder
local function easing(name)
	local style, dir = "CubicV2", "InOut"
	if name == "Out" then dir = "Out" elseif name == "In" then dir = "In"
	elseif name == "Linear" or name == "Constant" then style = name
	elseif name == "Bounce" or name == "Elastic" then style = name; dir = "Out" end
	local ok, s = pcall(function() return Enum.PoseEasingStyle[style] end)
	if not ok then s = Enum.PoseEasingStyle.Cubic end
	return s, Enum.PoseEasingDirection[dir]
end

local PARTNAME = {RA="Right Arm", LA="Left Arm", RL="Right Leg", LL="Left Leg", H="Head"}
local CF = {RA=function(v) return armCF("R", v) end, LA=function(v) return armCF("L", v) end,
	RL=function(v) return legCF("R", v) end, LL=function(v) return legCF("L", v) end, H=headCF, T=rootCF}

function Lib.build(name, d)
	local ks = Instance.new("KeyframeSequence")
	ks.Name = name; ks.Loop = d.loop or false; ks.Priority = d.priority or P.Action
	local times, at = {}, {}
	for part, track in pairs(d.tracks) do
		for _, k in ipairs(track) do
			local t = math.floor(k[1] * 1000 + 0.5) / 1000
			if not at[t] then at[t] = {}; table.insert(times, t) end
			at[t][part] = k
		end
	end
	table.sort(times)
	for _, t in ipairs(times) do
		local kf = Instance.new("Keyframe"); kf.Time = t; kf.Parent = ks
		local hrp = Instance.new("Pose"); hrp.Name = "HumanoidRootPart"; hrp.Weight = 0; hrp.Parent = kf
		local torso = Instance.new("Pose"); torso.Name = "Torso"; torso.Parent = hrp
		local tk = at[t].T
		if tk then
			torso.CFrame = rootCF(tk[2]); torso.Weight = 1
			torso.EasingStyle, torso.EasingDirection = easing(tk[3])
		else
			torso.Weight = 0 -- container only: the body is not keyed at this time
		end
		for part, pname in pairs(PARTNAME) do
			local k = at[t][part]
			if k then
				local pose = Instance.new("Pose"); pose.Name = pname; pose.CFrame = CF[part](k[2])
				pose.EasingStyle, pose.EasingDirection = easing(k[3])
				pose.Parent = torso
			end
		end
	end
	return ks
end

function Lib.saveAllFor(rig)
	local SS = game:GetService("ServerStorage")
	local saves = SS:FindFirstChild("RBX_ANIMSAVES") or Instance.new("Model", SS); saves.Name = "RBX_ANIMSAVES"
	local holder = saves:FindFirstChild(rig.Name) or Instance.new("ObjectValue", saves); holder.Name = rig.Name; holder.Value = rig
	local n = 0
	for name, d in pairs(A) do
		local old = holder:FindFirstChild(name); if old then old:Destroy() end
		Lib.build(name, d).Parent = holder; n += 1
	end
	return holder, n
end

-- value of one part at time t (for still previews); uses the nearest key at or before t
local function sample(track, t)
	local best = track[1]
	for _, k in ipairs(track) do if k[1] <= t + 1e-6 then best = k end end
	return best[2]
end
function Lib.posePreview(rig, name, t)
	local d = A[name]; t = t or 0
	local T = rig.Torso
	local map = {["Right Shoulder"]="RA", ["Left Shoulder"]="LA", ["Right Hip"]="RL", ["Left Hip"]="LL", ["Neck"]="H"}
	for jn, part in pairs(map) do
		local j = T[jn]; if j:GetAttribute("C0o") == nil then j:SetAttribute("C0o", j.C0) end
		local tr = d.tracks[part]
		j.C0 = j:GetAttribute("C0o") * CF[part](tr and sample(tr, t) or NEUTRAL[part])
	end
	local rj = rig.HumanoidRootPart.RootJoint; if rj:GetAttribute("C0o") == nil then rj:SetAttribute("C0o", rj.C0) end
	rj.C0 = rj:GetAttribute("C0o") * rootCF(d.tracks.T and sample(d.tracks.T, t) or NEUTRAL.T)
end
function Lib.resetPose(rig)
	for _, j in ipairs(rig.Torso:GetChildren()) do if j:IsA("Motor6D") and j:GetAttribute("C0o") then j.C0 = j:GetAttribute("C0o") end end
	local rj = rig.HumanoidRootPart.RootJoint; if rj:GetAttribute("C0o") then rj.C0 = rj:GetAttribute("C0o") end
end

-- Play (Play mode). face: emotion name from FaceLib; nil = the animation's default face; false = leave it.
function Lib.play(rig, name, speed, face, fade)
	if face ~= false then
		local okF, F = pcall(function() return require(script.Parent.FaceLib) end)
		local f = face or (okF and F.AnimFace[name])
		if okF and f then F.setFace(rig, f) end
	end
	local KSP = game:GetService("KeyframeSequenceProvider")
	local anim = Instance.new("Animation"); anim.AnimationId = KSP:RegisterKeyframeSequence(Lib.build(name, A[name]))
	local hum = rig:FindFirstChildOfClass("Humanoid")
	local animator = hum:FindFirstChildOfClass("Animator") or Instance.new("Animator", hum)
	local track = animator:LoadAnimation(anim)
	track:Play(fade or 0.2, 1, speed or 1)
	return track
end

return Lib

```


---

# FILE: 8 Animation library/Animation library - how to use.md

---
tags: [animation, roblox, index]
created: 2026-11-30
updated: 2026-12-05
---
# Animation library: how to use

72 reusable R6 animations, v2 (smooth). Made in **Roblox Studio** as KeyframeSequences, so they open in the **Animation Editor**. Every animation has a matching face from [[Face kit - how to use]]. Movement style from [[GreenBro - Style guide]].

![[BluDino 72 animations with faces.mp4]]

## Where they are
- **Studio:** ServerStorage › RBX_ANIMSAVES › BluDinoVid (72 animations). Code: ServerStorage › BluDinoKit › AnimLibrary and FaceLib. Copies for Play mode: ReplicatedStorage › BluDinoAnims and BluDinoFaces.
- **Vault (backup):** [[AnimLibrary code]], [[FaceLib code]], [[Mascot builder code]].
- ⚠️ **Save the Studio place** (Ctrl+S, it is saved to Roblox, placeId 140626025309072).

## Use them
- Open in the Animation Editor: Avatar tab › Animation Editor › click the rig › ⋯ › Load › pick a name.
- Still pose: `Lib.posePreview(rig, "Shocked", 0.4)` (time in seconds). `Lib.resetPose(rig)` undoes it.
- Play mode: `Lib.play(rig, "Cry")` plays it with its face. `Lib.play(rig, "Cry", 1, "Bawl")` picks another face; `false` leaves the face alone. Uses a temporary Studio-only ID, nothing is uploaded.
- Rebuild all after editing the code: `Lib.saveAllFor(rig)`.

## The list
| Group | Animations (face) |
|---|---|
| Moving | Walk (Happy), WalkHappy (Excited), WalkSad (Sad), Run (Determined), Sprint (Panic), PanicRun (Scream), Tiptoe (Sly), Sneak (Suspicious), Hobble (Sweating), Climb (Determined), Fall (Scream), Breathless (Tired), Jump (Grin), Land (Determined), Trip (Shocked), Faint (Dizzy), Dodge (Startled) |
| Standing | Idle (Happy), IdleBored (Bored), LookAround (Suspicious), Nervous (Nervous), Scared (Scared), Cower (Terrified), Angry (Rage), AnnoyedTap (Annoyed), Dizzy (Dizzy) |
| Emotions | Shocked, Gasp, Startle (Startled), Cry, Sob, Sad, Sigh (SadClosed), Laugh, Giggle (Shy), Cheer (Excited), Celebrate (Beaming), Victory (Cocky), Proud (Smug), Embarrassed, HeadScratch (Confused), Beg (Worried), Facepalm (SadClosed), Shrug (Meh), Think (Puzzled), ArmsCrossed (Unimpressed) |
| Head | Nod (Content), HeadShake (Deadpan), TurnAround (Realize), Peek (Suspicious) |
| Talking | Talk (Excited), TalkExcited (Delighted), Whisper (Sly), Yell, Rant (Furious), Point (Angry), PointSelf (Stunned), Wave (Happy), Clap (Beaming) |
| Actions | Hug (HappyTears), Grab (Determined), Throw (Rage), Stomp (Furious), Push (Determined), SlamTable (AngryMark), Knock (Uneasy), Eat (Content), Read (Skeptical), Stretch (Sleepy) |
| Sitting | Sit (Happy), SitSad (Gloomy), Sleep (Sleepy) |

## Shot recipe: which animation for each story beat
| Beat | Narrator | Others |
|---|---|---|
| Hook "In this town…" | Idle, Walk, Talk | Walk (crowd), IdleBored |
| You see… gags | Talk, TalkExcited, Shrug | gag-specific, Laugh |
| Underdog line | Facepalm, Sigh, HeadShake (Deadpan) | Point, Laugh |
| Gossip | Whisper | Gasp |
| Stakes | Shocked, then Cry or Sob | Point, Yell |
| Plan | Think, HeadScratch, then ArmsCrossed | |
| Sneaking | Tiptoe, Sneak, Peek, LookAround | |
| Confrontation | Scared, Cower, Nervous, PanicRun | Stomp, Rant, SlamTable, Angry |
| Twist | TurnAround, Startle, Grab, Jump | Shocked |
| Ending | Cheer, Celebrate, Victory, Hug, Wave | Clap, Laugh |

## Why v2 is smoother
- Each body part is keyed only where **it** changes direction. v1 eased in and out on every part at every key, so limbs stopped several times per step.
- A key's easing sets how the part travels **to the next key** (default CubicV2 InOut, "Out" = fast start, soft landing).
- Overlap: head and torso lag the arms. Anticipation before big moves, overshoot, then settle.
- Holds keep drifting a few degrees instead of freezing.
- Walks and runs come from one gait generator: limbs keyed at 0, half and full period; body bounce, twist, sway and head counter-turn at quarter beats.
- A Torso pose with Weight 0 is only a container: the body is not keyed at that time and keeps interpolating.

## Hood rule
The dino hood hides the face when the head nods down more than about **15°**, worse with a forward lean. Keep `H` nod ≤ 14 and tilt sideways instead. Sob, SitSad, Sad, Cry, Sigh, Read, Cower, Breathless, WalkSad and Sleep were fixed this way. Fall, Trip and Faint end face-down on purpose.

## How the angles work
- **RA / LA** (arms) = `{forward, out, swing}`. Forward 90 = straight ahead, 170 = overhead.
- **RL / LL** (legs) = `{forward, out}`. Negative forward = behind.
- **H** (head) = `{nod down, turn, tilt}`.
- **T** (torso) = `{lean forward, up in studs, turn, tilt}`.
- Key form: `{t, {RA=..., H=...}, ease}`. Parts left out are not keyed at that time. `{}` = back to neutral.


---

# FILE: 8 Animation library/Mascot builder code.md

---
tags: [animation, code, roblox, mascot]
created: 2026-11-30
---
# Mascot builder code + rebuild

Paste this into the Studio **command bar** (View › Command Bar). It:
- builds the blue dino mascot as an R6 rig called `BluDino`
- saves all animations under ServerStorage › RBX_ANIMSAVES › BluDino, where the Animation Editor finds them

It needs [[AnimLibrary code]] at ServerStorage › BluDinoKit › AnimLibrary first.

```lua
local Players = game:GetService("Players")
local SS = game:GetService("ServerStorage")
local clone = SS.BluDinoKit.AnimLibrary:Clone(); clone.Parent = SS.BluDinoKit
local Lib = require(clone); clone:Destroy()   -- clone so edits to the module are picked up

local function makeMascot(name, pos, parent)
  local d = Instance.new("HumanoidDescription")
  d.HatAccessory = "98316231065662"     -- Blue Dino Hat (ZGSS)
  d.Head = 138883984718508              -- Happy Smile Face dynamic head (Beyithirr)
  d.MoodAnimation = 14618207727
  local white = Color3.fromRGB(242,243,243)
  d.HeadColor = white; d.LeftArmColor = white; d.RightArmColor = white
  d.TorsoColor = Color3.fromRGB(31,111,196)
  d.LeftLegColor = Color3.fromRGB(27,28,30); d.RightLegColor = Color3.fromRGB(27,28,30)
  local m = Players:CreateHumanoidModelFromDescription(d, Enum.HumanoidRigType.R6)
  m.Name = name; m.Parent = parent or workspace
  m.HumanoidRootPart.Anchored = true                  -- anchor ONLY the root part
  m:PivotTo(CFrame.new(pos) * CFrame.Angles(0, math.pi, 0))   -- faces +Z
  local bottom = m["Right Leg"].Position.Y - 1
  m:PivotTo(m:GetPivot() + Vector3.new(0, 0.5 - bottom, 0))   -- feet on the baseplate
  return m
end

local old = workspace:FindFirstChild("BluDino"); if old then old:Destroy() end
local rig = makeMascot("BluDino", Vector3.new(0, 0, 0))
local holder, n = Lib.saveAllFor(rig)
print("Saved", n, "animations to", holder:GetFullName())
```

## Use the same animations on any other R6 character
The animations only use the standard R6 joints, so they work on every R6 avatar: side characters, villains, the giant.
- **Easiest:** in the Animation Editor, select the other rig, then use **⋯ › Load** and pick the animation. It loads onto any R6 rig.
- **By code:** `Lib.saveAllFor(otherRig)` makes a copy of every animation for that rig.

## Other characters
Same builder, different HumanoidDescription items. Faces: [[GreenBro - Face library]].


---

# FILE: 9 Faces/Face kit - how to use.md

---
tags: [faces, roblox, index]
created: 2026-11-30
updated: 2026-12-05
---
# Face kit: how to use

![[BluDino 72 animations with faces.mp4]]

74 named faces in FaceLib v3. Which face fits which story moment: **[[Face scenarios]]**.

## Where the faces come from
**AltiWyre's Face Pack** is the pack Roblox story YouTubers use. Toolbox model **6557969904**, search "AltiWyre's Face Pack".
- Use the **Previous Version** wall, which has 5 sections:

| Section | Pieces |
|---|---|
| Brows | 6 |
| Mouths | 28 |
| Random | 80 full faces |
| Eyes | 82 |
| Additional | 16 effects |

- The newer wall in the same model splits faces into eyes, pupils, brows, still mouths and speech mouths. Use it to build a face that isn't in Random.
- In Studio it's at Workspace › AltiWyrePack (or ServerStorage › FaceResearch). F1–F80 below are the Random faces, counted left to right and top to bottom.
- These are decals: they go on a **normal R6 head**. FaceLib swaps the dino's head to a normal head automatically.

## Use it
- Add an overlay: `F.setFace(rig, "Sad", {"Tears"})`. Overlays: Tears, Blush, BlushRed, BlushLines, AngerMark, Gloom, Shadow, Bruise, Blood, Scratch.
- Blink: `F.blink(rig)` (closes to Content for a moment).
- One face now: `F.setFace(rig, "Shocked")`
- Faces through a shot: `F.timeline(rig, {{0,"Talk"},{1.2,"Shocked"},{2.4,"Cry"}})`
- An animation brings its own face: `Lib.play(rig, "Cry")` switches to the crying face. `Lib.play(rig, "Cry", 1, "Scream")` picks a different one, and `false` leaves the face alone.
- Any face from the pack works too: `F.setFace(rig, "rbxassetid://<texture id>")`

## Which face goes with which animation (all 72)
**Main smile = F45** (big eyes, open smile). Pairings redone 2026-12-05 after RevanRants research: worried or nervous faces for danger, big smiles only for wins.

| Animations | Face | Pack # |
|---|---|---|
| Idle, Walk, Nod, Talk, Wave, Eat, Sit | Happy | F45 |
| IdleBored | Bored | F36 |
| LookAround, Knock | Uneasy | F43 |
| Nervous, Tiptoe | Nervous | F27 |
| WalkHappy, Celebrate, Clap | Beaming | F18 |
| WalkSad, Sad, SitSad | Sad | F76 |
| Run, Climb, Grab, Push | Determined | F33 |
| Sprint, Scared | Scared | F59 |
| PanicRun | Panic | F17 |
| Sneak, Peek | Suspicious | F62 |
| Hobble | Sweating | F27 |
| Fall | Scream | F53 |
| Breathless | Exhausted | F77 |
| Jump, Cheer, TalkExcited | Excited | F25 |
| Land | Grin | F7 |
| Trip, Shocked | Shocked | F2 |
| Faint, Dizzy | Dizzy | F55 |
| Dodge, Startle | Startled | F24 |
| Cower | Terrified | F4 |
| Angry, Point | Angry | F33 |
| AnnoyedTap, Facepalm | Annoyed | F3 |
| Gasp | Gasp | F39 |
| Cry | Cry | F22 |
| Sob | Sob | F21 |
| Sigh | Tired | F11 |
| Laugh | Laugh | F10 |
| Giggle | Blush | F45 |
| Victory | Cocky | F13 |
| Proud | Smug | F51 |
| Embarrassed | Embarrassed | F43 |
| HeadScratch | Confused | F15 |
| Beg | Worried | F24 |
| Shrug | Meh | F70 |
| Think, Read | Skeptical | F12 |
| ArmsCrossed, HeadShake | Unimpressed | F31 |
| TurnAround, PointSelf | Realize | F5 |
| Whisper | Sly | F1 |
| Yell | Yell | F58 |
| Rant, Throw | Rage | F19 |
| Hug | HappyTears | F18 |
| Stomp, SlamTable | Furious | F19 |
| Stretch, Sleep | Sleepy | F30 |

Fixed 2026-12-05 after checking every pack face: Sad = F76, Nervous = F27, Worried = F24, Determined = F33 (the old picks did not match their names).

Change a pairing in `F.AnimFace`. Change which picture a face name uses in `F.Faces`.

## Lessons
- **Head turned invisible:** clearing a SpecialMesh's MeshId flips it back to FileMesh, which renders nothing. Clear the IDs first, then set MeshType = Head.
- **Faces looked dark:** in this place the sun sits low toward −Z, so face characters toward it when shooting.
- **Video recording:** capture is capped at 30 s, and the scripted camera only holds while a script runs. Trim the start, or record in parts.
- **Hood hides the face:** the dino hood covers the face if the head nods down more than about 15°. Keep head nods small, tilt sideways instead (Sleep, Sob, SitSad were fixed this way).
- **Red blush looked like clown dots.** Use the soft pink Blush overlay.


---

# FILE: 9 Faces/Face scenarios.md

---
tags: [faces, roblox, research]
created: 2026-12-05
---
# Face scenarios: which face for which moment

Built from 6 more GreenBroRants Shorts watched frame by frame (raw notes in [[Face research - 6 more Shorts]]) plus the first 4 in [[GreenBro - Face library]]. All faces come from **AltiWyre's Face Pack** (see [[Face kit - how to use]]).

![[72 animations contact sheet.png]]

## Scenario guide
| Story moment | Face to use | Notes |
|---|---|---|
| Default smile, narrator intro | Happy (F45), Content | dot eyes + small smile |
| Confident intro ("I've solved every mystery") | Smirk or Cocky + Blush | wink/smirk, cheeks for cute characters |
| Dry comic line (signature narrator joke) | Deadpan, Unimpressed | half-lid + flat line: GreenBro's most used comic face |
| Oblivious / clueless | Derp, Realize | dot eyes + small red "o" |
| Got an idea | Grin | big toothy grin |
| Gossip, "did you hear…" | Gasp (listener), Sly or Smirk (teller) | |
| Skeptical town, "How?" | Skeptical, Confused | one brow up |
| Sneaking, watching, listening | Suspicious, Sly | side-glance + tight mouth |
| Realization / uh-oh | Realize, then Stunned | tiny "o" first, big eyes after |
| Shock reveal | Shocked, Startled | outlined eyes + open mouth with teeth |
| Caught, alarms go off | Suspicious or Panic | side-glance + gritted grimace |
| Nervous, holding breath | Nervous, Sweating, Uneasy | |
| Terror, monster appears | Terrified, Scream, Panic | huge outlined eyes + gritted teeth or screaming |
| Horror victim, being consumed | Dread (Scared + Gloom) | hollow ring eyes + dark gloom |
| Sad, grief countdown | Sad, WorriedSad | sad brows + frown |
| Sadness building | Realize, then Cry, then Sob, then Bawl | step up: "o", glossy eyes, add tears, eyes shut wailing |
| Lonely | Gloomy (Sad + Gloom) | |
| Yelling at family | Yell, Rage | angry brows + open or gritted mouth |
| Throwing things, rage | Furious (Rage + AngerMark) | |
| Fake-nice villain | Content, Blank | calm closed smile, one eye hidden |
| Villain reveal | Evil, Zapped | switch from calm smile to glowing eyes + gritted teeth |
| Wise elder, kind neighbor | Content | eyes closed + smile |
| Amazed ("90 billion") | Delighted, Excited | big shiny eyes + open mouth |
| Cute, shy, sweet ask | Shy (Cute + Blush) | blush + wavy little smile |
| Embarrassed | Embarrassed (Uneasy + soft Blush) | not BlushRed: it looks like clown dots |
| Laughing | Laugh, Beaming | |
| Happy ending, touched | HappyTears, Beaming | |
| Exhausted relief | Tired, Exhausted | half-lid + open mouth |
| Show-off neighbor | Cool, Cocky | sunglasses |

## Rules
- One character can swing yelling, then crying, then laughing in one Short. Change the face on every emotional beat.
- Overlays (tears, blush, gloom, anger mark) stack on any base face. Use them to step an emotion up without changing the base.
- Blush is a cute-character habit: kids and moms get it, the narrator's jokes don't.
- Other channels (Rulevale) use anime faces. The AltiWyre look is what makes it read as GreenBro style.

## All 74 faces
`F.setFace(rig, "<Face>")`. Pack # is the Random board number. Overlay IDs are in [[FaceLib code]].

### Happy
| Face | Pack # | Overlay | Looks like |
|---|---|---|---|
| Happy | F45 |  | main smile (owner pick) |
| Content | F52 |  | eyes closed, soft smile: warm, wise, relieved |
| Beaming | F18 |  | eyes closed, big toothy smile |
| Grin | F7 |  | happy eyes, toothy grin: idea! |
| Laugh | F10 |  | squint, big open laugh |
| Excited | F25 |  | big eyes, open smile |
| Delighted | F45 |  | big eyes, open mouth: 'oh!' |
| Manic | F60 |  | crazy toothy grin |
| Cute | F72 |  | w-mouth smile |
| CuteCat | F44 |  | :3 |
| Blush | F45 | Blush | smile + pink cheeks |
| Shy | F72 | Blush | w-mouth + blush |
| HappyTears | F18 | Tears | beaming + tears: happy ending |
| Lovestruck | F57 |  | sparkle eyes + blush |
| Cool | F69 |  | sunglasses |

### Confident
| Face | Pack # | Overlay | Looks like |
|---|---|---|---|
| Cocky | F13 |  | half-lid + toothy grin: show-off |
| Smug | F51 |  | half-lid smirk |
| Smirk | F48 |  | black eyes + side smirk |
| Sly | F1 |  | squint grin: scheming |
| Determined | F33 |  | eyes squeezed (><), strain: effort |

### Meh
| Face | Pack # | Overlay | Looks like |
|---|---|---|---|
| Unimpressed | F31 |  | droopy lids, slight smile |
| Bored | F36 |  | half-lid, small mouth |
| Deadpan | F47 |  | flat line eyes + mouth: dry joke face |
| Meh | F70 |  | raised brows, flat line |
| Grumpy | F67 |  | flat mouth, stubble |
| Annoyed | F3 |  | one-eye squint, side mouth |

### Thinking
| Face | Pack # | Overlay | Looks like |
|---|---|---|---|
| Skeptical | F12 |  | one brow up, wavy mouth |
| Suspicious | F62 |  | side-eye, gritted |
| Confused | F15 |  | one eye squint |
| Puzzled | F20 |  | mismatched eyes, flat |
| Uneasy | F43 |  | worried brows, flat mouth |

### Surprise
| Face | Pack # | Overlay | Looks like |
|---|---|---|---|
| Realize | F5 |  | brows up, tiny 'o' |
| Startled | F24 |  | one eye wide, open frown |
| Gasp | F39 |  | dot eyes, triangle mouth |
| Shocked | F2 |  | huge eyes, big open mouth |
| Stunned | F41 |  | huge eyes, tiny mouth |
| ShockWorry | F78 |  | round eyes, small frown |
| Blank | F66 |  | big black eyes: creepy calm |
| Derp | F42 |  | dot eyes, L mouth |

### Fear
| Face | Pack # | Overlay | Looks like |
|---|---|---|---|
| Worried | F24 |  | raised brows, open frown |
| WorriedSad | F76 |  | worried brows, tiny eyes, frown |
| Nervous | F27 |  | sweat drops, wavy mouth |
| Sweating | F27 |  | sweat drops, wavy mouth |
| Tiny | F34 |  | tiny eyes + sweat: small and scared |
| Scared | F59 |  | big ring eyes, worried mouth |
| Terrified | F4 |  | wide eyes, big open mouth |
| Panic | F17 |  | huge eyes, screaming |
| Scream | F53 |  | giant screaming mouth |
| Zapped | F16 |  | glowing eyes, grimace |
| Dread | F59 | Gloom | scared + dark gloom: horror |

### Sad
| Face | Pack # | Overlay | Looks like |
|---|---|---|---|
| Sad | F76 |  | sad brows, small eyes, frown |
| SadClosed | F21 |  | eyes closed, frown |
| Cry | F22 |  | glossy eyes, tear, frown |
| Sob | F21 | Tears | eyes closed + tears |
| Bawl | F53 | Tears | screaming mouth + tears |
| Gloomy | F76 | Gloom | sad + dark gloom |

### Angry
| Face | Pack # | Overlay | Looks like |
|---|---|---|---|
| Angry | F33 |  | angry closed eyes, flat |
| AngryMark | F33 | AngerMark | angry + anime anger mark |
| Rage | F19 |  | furious brows, gritted teeth |
| Furious | F19 | AngerMark | rage + anger mark |
| Yell | F58 |  | V brows, shouting |
| Evil | F23 |  | crazy angry grin: villain |

### Tired
| Face | Pack # | Overlay | Looks like |
|---|---|---|---|
| Tired | F11 |  | droopy eyes, wavy line |
| Sleepy | F30 |  | half-closed, wavy smile |
| Exhausted | F77 |  | old, worn out |
| Embarrassed | F43 | Blush | worried + red cheeks |

### Hurt
| Face | Pack # | Overlay | Looks like |
|---|---|---|---|
| Hurt | F49 |  | x eye, bandage, blood |
| BeatUp | F68 |  | bandaged grin |
| Dizzy | F55 |  | swirl eyes |
| Dead | F54 |  | X X |
| Disgusted | F79 |  | gross grimace |
| Drool | F8 |  | drooling |

### Weird
| Face | Pack # | Overlay | Looks like |
|---|---|---|---|
| Creepy | F80 |  | skull grin |
| Monster | F40 |  | wild red monster mouth |


---

# FILE: 9 Faces/FaceLib code.md

---
tags: [faces, code, roblox]
created: 2026-11-30
updated: 2026-12-05
---
# FaceLib code (Luau), v3

ModuleScript at **ServerStorage › BluDinoKit › FaceLib**. 74 faces, 10 overlays, a face for every animation. Main smile = F45. Guide: [[Face kit - how to use]] · [[Face scenarios]].

```lua
-- BluDino Face Library v3
-- GreenBro-style faces: AltiWyre's Face Pack (Toolbox 6557969904), "Previous Version" wall.
-- A face = one full-face decal (F1-F80 from the "Random" board) + optional overlays from the
-- "Additional" board (tears, blush, anger mark, gloom...). Overlays stack on top as extra decals.
-- Which face fits which story moment: see the vault note "Face scenarios".
local F = {}
local function aid(n) return "rbxassetid://"..tostring(n) end
local X = {
	Tears=6557496811,
	Blush=6557565075,
	BlushRed=7803544260,
	BlushLines=7803544470,
	AngerMark=6557500423,
	Gloom=6557748104,
	Shadow=6557748195,
	Bruise=6557490345,
	Blood=6375863986,
	Scratch=6375862286,
}
F.X = X
F.Faces = {
	-- Happy
	Happy       = {id=7802852757, fx={}, n="F45"}, -- main smile (owner pick)
	Content     = {id=7802851861, fx={}, n="F52"}, -- eyes closed, soft smile: warm, wise, relieved
	Beaming     = {id=6443708593, fx={}, n="F18"}, -- eyes closed, big toothy smile
	Grin        = {id=6375861659, fx={}, n="F7"}, -- happy eyes, toothy grin: idea!
	Laugh       = {id=6443709596, fx={}, n="F10"}, -- squint, big open laugh
	Excited     = {id=6443746699, fx={}, n="F25"}, -- big eyes, open smile
	Delighted   = {id=7802852757, fx={}, n="F45"}, -- big eyes, open mouth: 'oh!'
	Manic       = {id=10150887492, fx={}, n="F60"}, -- crazy toothy grin
	Cute        = {id=10685557363, fx={}, n="F72"}, -- w-mouth smile
	CuteCat     = {id=7802852853, fx={}, n="F44"}, -- :3
	Blush       = {id=7802852757, fx={X.Blush}, n="F45"}, -- smile + pink cheeks
	Shy         = {id=10685557363, fx={X.Blush}, n="F72"}, -- w-mouth + blush
	HappyTears  = {id=6443708593, fx={X.Tears}, n="F18"}, -- beaming + tears: happy ending
	Lovestruck  = {id=7806022869, fx={}, n="F57"}, -- sparkle eyes + blush
	Cool        = {id=10151323452, fx={}, n="F69"}, -- sunglasses
	-- Confident
	Cocky       = {id=6443709163, fx={}, n="F13"}, -- half-lid + toothy grin: show-off
	Smug        = {id=7802851702, fx={}, n="F51"}, -- half-lid smirk
	Smirk       = {id=7802852346, fx={}, n="F48"}, -- black eyes + side smirk
	Sly         = {id=6375864169, fx={}, n="F1"}, -- squint grin: scheming
	Determined  = {id=6557885985, fx={}, n="F33"}, -- eyes squeezed (><), strain: effort
	-- Meh
	Unimpressed = {id=6511108957, fx={}, n="F31"}, -- droopy lids, slight smile
	Bored       = {id=6557922777, fx={}, n="F36"}, -- half-lid, small mouth
	Deadpan     = {id=7802852507, fx={}, n="F47"}, -- flat line eyes + mouth: dry joke face
	Meh         = {id=10685555492, fx={}, n="F70"}, -- raised brows, flat line
	Grumpy      = {id=10151306767, fx={}, n="F67"}, -- flat mouth, stubble
	Annoyed     = {id=6375863539, fx={}, n="F3"}, -- one-eye squint, side mouth
	-- Thinking
	Skeptical   = {id=6443709309, fx={}, n="F12"}, -- one brow up, wavy mouth
	Suspicious  = {id=10150909824, fx={}, n="F62"}, -- side-eye, gritted
	Confused    = {id=6553092869, fx={}, n="F15"}, -- one eye squint
	Puzzled     = {id=6443708320, fx={}, n="F20"}, -- mismatched eyes, flat
	Uneasy      = {id=7802853058, fx={}, n="F43"}, -- worried brows, flat mouth
	-- Surprise
	Realize     = {id=6375862182, fx={}, n="F5"}, -- brows up, tiny 'o'
	Startled    = {id=6443747109, fx={}, n="F24"}, -- one eye wide, open frown
	Gasp        = {id=7802853826, fx={}, n="F39"}, -- dot eyes, triangle mouth
	Shocked     = {id=6375863850, fx={}, n="F2"}, -- huge eyes, big open mouth
	Stunned     = {id=7802853361, fx={}, n="F41"}, -- huge eyes, tiny mouth
	ShockWorry  = {id=10685557118, fx={}, n="F78"}, -- round eyes, small frown
	Blank       = {id=10151317201, fx={}, n="F66"}, -- big black eyes: creepy calm
	Derp        = {id=7802853180, fx={}, n="F42"}, -- dot eyes, L mouth
	-- Fear
	Worried     = {id=6443747109, fx={}, n="F24"}, -- raised brows, open frown
	WorriedSad  = {id=10685556584, fx={}, n="F76"}, -- worried brows, tiny eyes, frown
	Nervous     = {id=6443758038, fx={}, n="F27"}, -- sweat drops, wavy mouth
	Sweating    = {id=6443758038, fx={}, n="F27"}, -- sweat drops, wavy mouth
	Tiny        = {id=6557910673, fx={}, n="F34"}, -- tiny eyes + sweat: small and scared
	Scared      = {id=10685555064, fx={}, n="F59"}, -- big ring eyes, worried mouth
	Terrified   = {id=6375862389, fx={}, n="F4"}, -- wide eyes, big open mouth
	Panic       = {id=6443708737, fx={}, n="F17"}, -- huge eyes, screaming
	Scream      = {id=7802852009, fx={}, n="F53"}, -- giant screaming mouth
	Zapped      = {id=6443708849, fx={}, n="F16"}, -- glowing eyes, grimace
	Dread       = {id=10685555064, fx={X.Gloom}, n="F59"}, -- scared + dark gloom: horror
	-- Sad
	Sad         = {id=10685556584, fx={}, n="F76"}, -- sad brows, small eyes, frown
	SadClosed   = {id=6443717181, fx={}, n="F21"}, -- eyes closed, frown
	Cry         = {id=6443732008, fx={}, n="F22"}, -- glossy eyes, tear, frown
	Sob         = {id=6443717181, fx={X.Tears}, n="F21"}, -- eyes closed + tears
	Bawl        = {id=7802852009, fx={X.Tears}, n="F53"}, -- screaming mouth + tears
	Gloomy      = {id=10685556584, fx={X.Gloom}, n="F76"}, -- sad + dark gloom
	-- Angry
	Angry       = {id=6557885985, fx={}, n="F33"}, -- angry closed eyes, flat
	AngryMark   = {id=6557885985, fx={X.AngerMark}, n="F33"}, -- angry + anime anger mark
	Rage        = {id=6443708470, fx={}, n="F19"}, -- furious brows, gritted teeth
	Furious     = {id=6443708470, fx={X.AngerMark}, n="F19"}, -- rage + anger mark
	Yell        = {id=10150888210, fx={}, n="F58"}, -- V brows, shouting
	Evil        = {id=6443736604, fx={}, n="F23"}, -- crazy angry grin: villain
	-- Tired
	Tired       = {id=6443709454, fx={}, n="F11"}, -- droopy eyes, wavy line
	Sleepy      = {id=6511105730, fx={}, n="F30"}, -- half-closed, wavy smile
	Exhausted   = {id=10685556781, fx={}, n="F77"}, -- old, worn out
	Embarrassed = {id=7802853058, fx={X.Blush}, n="F43"}, -- worried + red cheeks
	-- Hurt
	Hurt        = {id=7802851014, fx={}, n="F49"}, -- x eye, bandage, blood
	BeatUp      = {id=10151306474, fx={}, n="F68"}, -- bandaged grin
	Dizzy       = {id=6375867177, fx={}, n="F55"}, -- swirl eyes
	Dead        = {id=6375867280, fx={}, n="F54"}, -- X X
	Disgusted   = {id=10779046350, fx={}, n="F79"}, -- gross grimace
	Drool       = {id=6375861436, fx={}, n="F8"}, -- drooling
	-- Weird
	Creepy      = {id=10779047338, fx={}, n="F80"}, -- skull grin
	Monster     = {id=7802853591, fx={}, n="F40"}, -- wild red monster mouth
}
F.AnimFace = {
	Idle="Happy",
	IdleBored="Bored",
	LookAround="Uneasy",
	Nervous="Nervous",
	Walk="Happy",
	WalkHappy="Beaming",
	WalkSad="Sad",
	Run="Determined",
	Sprint="Scared",
	PanicRun="Panic",
	Tiptoe="Nervous",
	Sneak="Suspicious",
	Hobble="Sweating",
	Climb="Determined",
	Fall="Scream",
	Breathless="Exhausted",
	Jump="Excited",
	Land="Grin",
	Trip="Shocked",
	Faint="Dizzy",
	Dodge="Startled",
	Scared="Scared",
	Cower="Terrified",
	Angry="Angry",
	AnnoyedTap="Annoyed",
	Dizzy="Dizzy",
	Shocked="Shocked",
	Gasp="Gasp",
	Startle="Startled",
	Cry="Cry",
	Sob="Sob",
	Sad="Sad",
	Sigh="Tired",
	Laugh="Laugh",
	Giggle="Blush",
	Cheer="Excited",
	Celebrate="Beaming",
	Victory="Cocky",
	Proud="Smug",
	Embarrassed="Embarrassed",
	HeadScratch="Confused",
	Beg="Worried",
	Facepalm="Annoyed",
	Shrug="Meh",
	Think="Skeptical",
	ArmsCrossed="Unimpressed",
	Nod="Happy",
	HeadShake="Unimpressed",
	TurnAround="Realize",
	Peek="Suspicious",
	Talk="Happy",
	TalkExcited="Excited",
	Whisper="Sly",
	Yell="Yell",
	Rant="Rage",
	Point="Angry",
	PointSelf="Realize",
	Wave="Happy",
	Clap="Beaming",
	Hug="HappyTears",
	Grab="Determined",
	Throw="Rage",
	Stomp="Furious",
	Push="Determined",
	SlamTable="Furious",
	Knock="Uneasy",
	Eat="Happy",
	Read="Skeptical",
	Stretch="Sleepy",
	Sit="Happy",
	SitSad="Sad",
	Sleep="Sleepy",
}

-- Make the head a plain R6 head so decals show (removes any dynamic-head mesh).
-- Order matters: clearing MeshId flips MeshType back to FileMesh, so clear first, then set Head.
function F.prepHead(rig)
	local head = rig:FindFirstChild("Head"); local sm = head:FindFirstChildOfClass("SpecialMesh")
	if not sm then sm = Instance.new("SpecialMesh", head) end
	if sm.MeshType ~= Enum.MeshType.Head or sm.MeshId ~= "" or sm.TextureId ~= "" then
		sm.MeshId = ""; sm.TextureId = ""; sm.MeshType = Enum.MeshType.Head; sm.Scale = Vector3.new(1.25, 1.25, 1.25)
	end
	local d = head:FindFirstChild("face") or Instance.new("Decal")
	d.Name = "face"; d.Face = Enum.NormalId.Front; d.Transparency = 0; d.ZIndex = 1; d.Parent = head
	return d
end

-- F.setFace(rig, "Cry")                     named face (with its overlays)
-- F.setFace(rig, "Happy", {"Blush"})        named face + extra overlays
-- F.setFace(rig, "rbxassetid://123")        any decal from the pack
function F.setFace(rig, emotion, extra)
	local spec = F.Faces[emotion]
	local base = spec and aid(spec.id) or (string.find(tostring(emotion), "rbxassetid") and emotion)
	assert(base, "unknown face: "..tostring(emotion))
	local head = rig:FindFirstChild("Head")
	F.prepHead(rig).Texture = base
	for _, c in ipairs(head:GetChildren()) do if c:IsA("Decal") and string.sub(c.Name, 1, 3) == "fx_" then c:Destroy() end end
	local list = {}
	if spec then for _, x in ipairs(spec.fx) do table.insert(list, x) end end
	for _, x in ipairs(extra or {}) do table.insert(list, F.X[x] or x) end
	for i, x in ipairs(list) do
		local d = Instance.new("Decal"); d.Name = "fx_"..i; d.Face = Enum.NormalId.Front; d.ZIndex = 1 + i; d.Texture = aid(x); d.Parent = head
	end
	rig:SetAttribute("Face", emotion)
end

-- Faces changing during a shot: F.timeline(rig, {{0,"Talk"}, {1.2,"Realize"}, {2.0,"Cry"}})
function F.timeline(rig, keys) for _, k in ipairs(keys) do task.delay(k[1], function() F.setFace(rig, k[2], k[3]) end) end end

-- Blink: quickly swap to a closed-eye face and back (adds life to long held shots)
function F.blink(rig, closedFace)
	local cur = rig:GetAttribute("Face")
	F.setFace(rig, closedFace or "Content"); task.delay(0.1, function() if cur then F.setFace(rig, cur) end end)
end
return F

```


---

# FILE: Home.md

---
tags: [index]
created: 2026-11-29
---
# Roblox Story Shorts

A vault for making 2-minute Roblox-style story Shorts ("In this world…" / "In this town…") with Claude. Built from two videos, watched frame by frame, plus the SensBlox channel they copy.

## Start here
- **[[The 10 steps]]**: the whole workflow, the prompt for each step, and what's done
- **[[Script v1 - The Lantern Town]]**: our first original script, waiting for your OK
- **[[Setup checklist]]**: what to install (Blender route or Roblox Studio route)
- **[[Mistakes to avoid]]**: read before every build
- **[[Mascot - blue dino]]**: our main character, item numbers, profile picture plan
- **[[GreenBro - Style guide]]**: faces, shots, pacing, movement and story format from 4 GreenBroRants Shorts
- **[[Animation library - how to use]]**: 72 smooth R6 animations, each with a matching face
- **[[Face scenarios]]**: which face for which story moment (74 faces)

## 1 · Video 1: Kreelux, the SensBlox workflow (all 8:01)
- [[Video 1 - Overview]]: claim, chapters, tools, cost, money, style
- [[Video 1 - Frame by frame]]: what's on screen every ~7 s
- [[Video 1 - Transcript]]
- [[The 10 steps]]

## 2 · Video 2: That Guy Animation, the "In This Town" format (first 2:30)
- [[Video 2 - Format (first 2-30)]]: rule, shape, length, look
- [[Video 2 - Frame by frame]]: every 5 s to 2:30
- [[Video 2 - Transcript (to 2-30)]]

## 3 · SensBlox research
- [[SensBlox top 10]]: views, titles, patterns
- [[Formula table (step 1)]]: the beats every story shares
- Transcripts: [[01 The Ocean Pulls Back]] · [[02 Water And Fire Don't Mix]] · [[03 Don't Cross The Blue Line]] · [[04 The Stone Gives You Animal Powers]] · [[05 I Became A Roman Soldier]] · [[06 Your Pets Turn Into Ghosts]] · [[07 Midnight Radio Tower]] · [[08 I Woke Up On A Gigantic Ship]] · [[09 The Thunder Scares Me]] · [[10 Powers Come From Stars]]

## 4 · Prompts and templates (Kreelux's 17 files, word for word)
- Prompts: [[01 Find the formula]] · [[02 Write the script]] · [[03 Word timings]] · [[04 Project rules]] · [[05 Rig facts]] · [[05 Dress the characters]] · [[06 Build the world]] · [[08 Animate shots]] · [[10 QA round]]
- Templates: [[Story formula - 10 beats]] · [[ElevenLabs settings]] · [[Render settings]] · [[Shot list template]]
- Checklists: [[QA checklist]] · [[Final render checklist]]
- [[Commands]] · [[README (files)]]

## 5 · Our Shorts
- [[Script v1 - The Lantern Town]]

## 6 · Setup
- [[Setup checklist]] · [[Mistakes to avoid]] · [[Mascot - blue dino]]

## 7 · GreenBroRants style (4 Shorts, frame by frame)
- [[GreenBro - Style guide]] · [[GreenBro - Face library]]
- [[Face research - 6 more Shorts]]
- [[Short 1 - Tag Toucher]] · [[Short 2 - Rank For Winning]] · [[Short 3 - Invisible When Still]] · [[Short 4 - String To Who You Love]]

## 8 · Animation library (Roblox Studio)
- [[Animation library - how to use]]: the list, which animation for which beat, how to edit
- [[AnimLibrary code]] · [[Mascot builder code]]: rebuild everything if the Studio place is lost

## 10 · RevanRants style
- [[RevanRants - viral formula]] · [[Model library]]

## 9 · Faces (AltiWyre's Face Pack)
- [[Face kit - how to use]] · [[Face scenarios]] · [[FaceLib code]]

## The format in 6 lines
1. First sentence and first second: **one visible rule**, written big on screen.
2. "You see…": 3 quick funny examples. Then the one rule and an odd omen.
3. The kid with the "useless" power and a nickname; a bully with the best power; an elder's saying.
4. Disaster: every strong kid fails. The twist explains the omen.
5. The useless power saves everyone, with the saying repeated. End on "Now…" or the next danger.
6. About 410 words, 2:00–2:30, one-word captions, title of 3–6 words + emoji, and a **series** in the same world.

