# If I Do Say So Myself… — trailer production plan

Memoir trailer for *If I Do Say So Myself…* by Florence K.

## Locked state

| Item | Status | Detail |
|------|--------|--------|
| Voice | **LOCKED / APPROVED** | `40m0yZHrpTK4pMlys5YA` (Flotjie Voice Clone #1) |
| Narration | **LOCKED / APPROVED** | Take A, `eleven_v4`, six beats, 53.995s total. Do not regenerate. |
| ElevenLabs flow | active | `ouI1BFv2ROZPnHtSSDwr` |
| Cover reference | library asset | `RWjkzQsZ5gFGkCjYF9Wt` |
| Previous Scene 1 still | **retired — do not animate** | gen `IuT4ljAAW51SzdLGADF7` |
| Previous Scene 1 still-life keyframe | **retired** | gen `yPE5ol82dp7j1JeHHPaT` |
| Previous Scene 1 1080p clip | **retired** | gen `NHSQcOQknuItgOyKxyXs` |
| Keyframes 2–6 | **LOCKED / APPROVED** | Use existing stills. Do not regenerate. |
| Scene 2 video | **LOCKED / APPROVED** | `video/scene2_clip.mp4` |
| Scene 3 video | **LOCKED / APPROVED** | `video/scene3_clip.mp4` |

## Take A narration (approved)

| Beat | File | Duration | Generation ID | Line |
|------|------|----------|---------------|------|
| 1 | `audio/beat1_takeA.mp3` | 8.202s | `nw0RsrtxaPvmMnSJ6kN2` | [reflective] [softly] The day I became a wife, I was only fifteen. [pause] I nodded… though inside, I wasn't sure. |
| 2 | `audio/beat2_takeA.mp3` | 10.031s | `XTnqxY1EeUmZwoxskmZI` | [sad] [softly] I poured every ounce of love I had into him. [pause] Then one day, he was gone. No goodbye. Just silence. |
| 3 | `audio/beat3_takeA.mp3` | 7.967s | `PkuCmC8FI7nturkhXM46` | [determined] Raising six children alone was never the life I dreamed of. [pause] Survival itself became my greatest achievement. |
| 4 | `audio/beat4_takeA.mp3` | 9.326s | `6EcReF2dhFVFrOcYix3E` | [tired] [determined] Nights were my classroom. Textbooks beside half-empty cups of tea. [pause] One day, this will make life better for us. |
| 5 | `audio/beat5_takeA.mp3` | 9.953s | `9l4bHbooasXqunHyAGA2` | [whispers] Lord, give me strength… because I cannot do this alone. [pause] [quiet strength] Faith gave me resilience. Loneliness gave me longing. |
| 6 | `audio/beat6_takeA.mp3` | 8.516s | `SbiLB2XKch5ECkgs8eHu` | [quiet strength] [slowly] Even if I say so myself… I have lived. I have endured. And I am still here. |

## Keyframes (2752×1536, `gemini-3-pro-image`, 16:9, 2K)

| Scene | File | Generation ID | Node | Picture |
|-------|------|---------------|------|---------|
| 1 | `keyframes/scene1_keyframe.png` | `8i0w729XXjzJqYKX0Y9T` | `CLi9aeVjl3f3Y0I0Bi8d` | Adult woman matching Scene 2 likeness, twilight window, streetlamp glow, headwrap, gold earring, looking toward camera. |
| 2 | `keyframes/scene2_keyframe.png` | `wNyluSMpwfBUU2mc6gsW` | `v8SzsPkrTjA54gZ5Gsoq` | Adult woman, empty chair, folded cloth, dusk window. |
| 3 | `keyframes/scene3_keyframe.png` | `Es70TZOjnpKgqauWZoBY` | `hzfvOmLnQOuYgdjM2qvO` | Adult mother in the kitchen; six satchels and shoes by the door. |
| 4 | `keyframes/scene4_keyframe.png` | `OYdTxxTogh7XjoCRFKoT` | `qq7yEYh6Rf583VfdwDLq` | Adult woman studying at night, textbooks and tea. |
| 5 | `keyframes/scene5_keyframe.png` | `l6ky9vJWXBCmZzKDJeF5` | `3oPx2Z6tNhVK5NDnBmSL` | Adult woman in quiet prayer at the window. |
| 6 | `keyframes/scene6_keyframe.png` | `nWYchaWT86J3PBBDTVEp` | `qAVSlp9o4GByk9JKWrHQ` | Adult woman, quiet strength, streetlamp rim light. |

## Scene 1 video

| Item | Value |
|------|--------|
| File | `video/scene1_clip.mp4` |
| Generation ID | `bVuui5CrUeY2h4AJSd4h` |
| Node | `xuTK4BlbYOp27JN0ekqf` |
| Model | `kling-4` |
| Start frame | Scene 1 keyframe `8i0w729XXjzJqYKX0Y9T` |
| Duration | 8s (nearest Kling length to Beat 1's 8.202s) |
| Resolution | 720p, 16:9 |
| Actual length | 8.042s, 1280×716 |
| Status | generated this pass |

## Scene 1 lip-sync

| Item | Value |
|------|--------|
| File | `video/scene1_lipsync.mp4` |
| Generation ID | `7L4IeCgKeQbhb2lPg3NA` |
| Node | `xnPsiKit4SZWWIwZ92lQ` |
| Model | `sync-lipsync-v3` |
| Source video | Scene 1 clip `bVuui5CrUeY2h4AJSd4h` |
| Drive audio | Beat 1 Take A, trimmed to 8.042s for sync |
| Actual length | 8.042s, 1280×716 |
| Status | generated this pass |
| Note | `eleven_lipsync_v1` gen `VNnJHEz4UL73kpubdiHD` was blocked by internal moderation; Sync 3 completed the lip-sync. |

## Scene 2 video

| Item | Value |
|------|--------|
| File | `video/scene2_clip.mp4` |
| Generation ID | `YKYZnXfQywgV8FzBdp5I` |
| Node | `hLKgdqOiPlx33mab8b0O` |
| Model | `kling-4` |
| Start frame | Scene 2 keyframe `wNyluSMpwfBUU2mc6gsW` |
| Duration | 10s (nearest Kling length to Beat 2's 10.031s) |
| Resolution | 720p, 16:9 |
| Actual length | 10.042s, 1280×716 |
| Status | **LOCKED / APPROVED** |

## Scene 3 video

| Item | Value |
|------|--------|
| File | `video/scene3_clip.mp4` |
| Generation ID | `V00wqxRJHFOUZtyijk1I` |
| Node | `PhP6SDDWvmkP4Od1himF` |
| Model | `kling-4` |
| Start frame | Scene 3 keyframe `Es70TZOjnpKgqauWZoBY` |
| Duration | 8s (nearest Kling length to Beat 3's 7.967s) |
| Resolution | 720p, 16:9 |
| Actual length | 8.042s, 1280×716 |
| Status | **LOCKED / APPROVED** |

## Score and SFX (Beats 1–3)

| Item | File | Generation ID | Node | Model | Duration |
|------|------|---------------|------|-------|----------|
| Underscore | `audio/score_beats_1_3.mp3` | `juXjJEB7agTycnB0bQmL` | `MhRR8PnHrsttNkoyv2rk` | `eleven_music_v2_5` | 30.024s |
| Window night SFX | `audio/sfx_window_night.mp3` | `D6aw0Km7eUobKROdFOXg` | `4L2qSBFgDf8mwsAiJGHo` | `eleven_text_to_sound_v3` | 12.042s |
| Kitchen dusk SFX | `audio/sfx_kitchen_dusk.mp3` | `arFq8OJQbw0SzT9sW6bc` | `TeMyoKzVpEuH3e1ya8rj` | `eleven_text_to_sound_v3` | 8.046s |

## Preview assembly

| Item | Value |
|------|--------|
| File | `video/preview_scenes_1_3.mp4` |
| Duration | 28.792s, 1280×716 |
| Picture | Scene 1 lip-sync, Scene 2 clip, Scene 3 clip, temporary end card `"If I Do Say So Myself..."` |
| Audio | Beat 1–3 Take A, ducked underscore, subtle window and kitchen SFX |

## End-card replacements (FFmpeg only)

Local FFmpeg only. **0 ElevenLabs credits** used. Scenes 1–3 picture, lip-sync, voiceover, music, and SFX kept from `video/preview_scenes_1_3.mp4`; only the temporary tail end card was removed (cut at 26.292s).

| Item | Path | Detail |
|------|------|--------|
| Image end card | `assets/end_card_image.jpg` | Attached still, 1792×1008 source |
| Video end card | `assets/end_card_video.mp4` | Attached 8.042s card, 1280×720 source |
| Version A | `video/preview_scenes_1_3_end_image.mp4` | 30.292s, 1280×720, 24 fps, AAC 44.1 kHz stereo. Image held 4.0s with music fade-out. |
| Version B | `video/preview_scenes_1_3_end_video.mp4` | 34.334s, 1280×720, 24 fps, AAC 44.1 kHz stereo. 8.042s video card with music tail/crossfade. |

## Generation credits this pass

Remaining account balance was not queried.

| Generation | Credits |
|------------|---------|
| Scene 1 keyframe `8i0w729XXjzJqYKX0Y9T` | 3044.85 |
| Score `juXjJEB7agTycnB0bQmL` | 224.95 |
| Window SFX `D6aw0Km7eUobKROdFOXg` | 20.00 |
| Kitchen SFX `arFq8OJQbw0SzT9sW6bc` | 13.33 |
| Scene 1 video `bVuui5CrUeY2h4AJSd4h` | 7610.60 |
| Eleven lipsync `VNnJHEz4UL73kpubdiHD` (blocked) | 2432.60 |
| Sync 3 lipsync `7L4IeCgKeQbhb2lPg3NA` | 6480.77 |
| **Pass total** | **19827.10** |
| End-card preview replacements (FFmpeg) | **0** |

## Held for later

Do not generate yet: Scene 4–6 video clips.
