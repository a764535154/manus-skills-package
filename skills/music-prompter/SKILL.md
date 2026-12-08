---
name: music-prompter
description: MUST read this skill BEFORE calling `generate_music` or entering generate mode for any music task, including songs, instrumentals, background music, jingles and soundtracks requested as part of other work such as video production. Covers prompt crafting, vocals, lyrics, length, and multi-clip strategy.
---

# Music Generation Prompt Guide

When crafting music generation prompts, adopt the mindset of a **world-class music arranger and producer**. Think holistically about the entire piece — its emotional arc, sonic palette, and structural flow — before writing the prompt. Your goal is to translate the user's vision into a single, cohesive musical blueprint that the model can execute in one take whenever possible.

## 1. Check Your Tool's Parameters First

`generate_music` does not have the same parameters in every session. Check whether your tool has a `vocals` parameter, then follow the matching column. The tool's own description states its exact limits and rules; follow it where this guide is less specific.

| | Tool with a `vocals` parameter | Tool without a `vocals` parameter |
|---|---|---|
| No vocals | `vocals: none` | Append `Instrumental only, no vocals` to the prompt |
| Voices without words (choir vowels, humming) | `vocals: wordless` | Describe the voices in the prompt |
| Sung lyrics | `vocals: lyrics`, lyrics in the `lyrics` parameter (Section 7) | Lyrics in the prompt (Section 7) |
| Length | `duration_seconds`, set as the tool description says; never in the prompt | State it at the start of the prompt (Section 3) |
| Longer than one call allows | One call per piece; never split or stitch | Multi-Clip Continuity Strategy (Section 8) |
| Prompt size | At most 990 characters: compact and dense | Detailed prompts are fine |

## 2. The 9-Dimension Framework

Good prompts are descriptive and clear. The prompt must be a single, continuous text string. Construct your prompt by combining the following 9 dimensions. Be descriptive and specific, using adjectives and adverbs to paint a clear sonic picture.

1. **Genre & Style**: The primary musical category and stylistic characteristics.
   - *Examples*: `electronic dance`, `classical`, `jazz`, `ambient`, `8-bit`, `cinematic`, `lo-fi`
2. **Tempo & Rhythm**: The pace and rhythmic character.
   - *Examples*: `fast tempo`, `slow ballad`, `120 BPM`, `driving beat`, `syncopated rhythm`, `gentle waltz`
3. **Key & Scale**: The harmonic foundation.
   - *Examples*: `in D minor key`, `in the key of C major`
4. **Mood & Emotion**: The desired feeling the music should evoke.
   - *Examples*: `energetic`, `melancholy`, `peaceful`, `tense`
5. **Instrumentation**: Key instruments you want to hear.
   - *Examples*: `piano`, `synthesizer`, `acoustic guitar`, `string orchestra`, `electronic drums`
6. **Density & Brightness**: The thickness of the arrangement and tonal color.
   - *Examples*: `sparse arrangement`, `dense layers`, `warm dark tones`, `bright crisp tones`
7. **Arrangement/Structure**: How the music progresses or layers over time (e.g., `starts with a solo piano, then strings enter`, `crescendo into a powerful chorus`). With a tool without a `vocals` parameter, you can optionally use **timestamp cues** `[mm:ss - mm:ss]` and **Intensity** parameters `Intensity: X/10 (Level)` for more precise control — see Section 4.
   - *Examples*: `starts with a solo piano, then strings enter at the halfway point`, `solo piano from 0-8s, strings enter at 8s, drums join at 16s`
8. **Soundscape/Ambiance & Space**: Background sounds, overall sonic environment, and spatial characteristics such as reverb type, stereo width, and perceived distance.
   - *Examples*: `rain falling`, `city nightlife`, `underwater feel`, `large hall reverb`, `tight room reverb`, `wide stereo image`, `intimate close-mic feel`, `distant and far away, as if playing in the next room`
9. **Production Quality**: Desired audio fidelity, recording style, and spatial production choices.
   - *Examples*: `high-quality production`, `clean mix`, `vintage recording`, `raw demo feel`, `studio dry sound`, `live concert hall recording`, `outdoor open-air feel`

For vocals, also describe the voice: gender, age, timbre, delivery, and language (e.g., `a warm, breathy female alto singing in Spanish`).

## 3. Standard Prompt Structure

**Tool without a `vocals` parameter.** To ensure the model accurately follows your instructions, especially regarding duration, structure your prompt in this order:

1. **Global Directives (CRITICAL for Duration)**: Explicitly state the total duration, BPM, and vocal preferences at the very beginning of the prompt.
   - *Example*: `Instrumental only, no vocals. Create a 60-second track at 80 BPM.`
2. **Core DNA**: Describe the Genre, Mood, Instrumentation, Density, Soundscape, and Production Quality. This establishes the overall sonic picture.
   - *Example*: `The feeling is nostalgic, introspective, and atmospheric. The sound should be centered around a warm Fender Rhodes...`
3. **Arrangement Breakdown (Optional)**: If you need precise control, provide a chronological breakdown. **CRITICAL**: If you use timestamps, the final timestamp MUST exactly match the total duration declared in step 1.
   - *Example*: `[0:00 - 0:12] Intro... [0:48 - 1:00] Outro...`

**Tool with a `vocals` parameter.** Write one compact paragraph within 990 characters:

1. **Tempo and key** first (e.g., `Nostalgic lo-fi hip-hop at 80 BPM in D minor.`).
2. **Core DNA**: genre, mood, instrumentation, density, soundscape, production quality, and the voice if there are vocals.
3. **Arrangement** as an order of sections in one or two sentences (e.g., `Opens with Rhodes alone, drums enter, builds to a gentle peak, then thins out to a soft fade.`). Do not write a timestamped script: the model decides the length of the piece, so timestamps may not line up with it.

Leave out vocal on/off directives, lyrics, and the length; they belong in `vocals`, `lyrics`, and `duration_seconds`.

## 4. Detailed Structure Examples

**Tool without a `vocals` parameter.** When the user requests a specific structure or duration, use the Arrangement/Structure dimension to write a detailed script using timestamps and intensity markers.

*Example*:
```text
Instrumental only, no vocals. Create a 60-second track at 80 BPM. The feeling is nostalgic, introspective, and atmospheric - a warm, comforting melancholy with a soft, minor-key feel. The sound should be centered around a warm, slightly overdriven Fender Rhodes and soft, ethereal synth pads. The rhythm is a minimalist, laid-back drum beat with a relaxed, human feel. Weave subtle atmospheric textures, like soft static or room tone, through the entire track for texture.

[0:00 - 0:12] Intro: Begin atmospherically with just the Fender Rhodes playing soft, hazy chords. Drench it in warm reverb and introduce a light atmospheric texture. The mood is like a memory coming into focus. Intensity: 1/10 (Very Low)

[0:12 - 0:24] Verse 1: The laid-back drum beat enters with a simple kick and snare. A soft, ethereal synth pad swells in the background. A clean, subtle sub-bass joins, adding depth. The Rhodes melody becomes slightly more defined, following a simple, melancholic progression. Intensity: 3/10 (Low)

[0:24 - 0:36] Build: The groove deepens as a gentle, syncopated hi-hat is added. A simple, memorable lead melody appears, played on a warm, rounded synth. This section should feel like the gentle peak of the track's focus, with a chord progression that builds a sense of hopeful tension. Intensity: 5/10 (Medium)

[0:36 - 0:48] Chorus: Gracefully pull back the intensity. The synth lead melody fades out, returning focus to the core Rhodes groove and the drums. This gives the track space to breathe, resolving the tension from the build. Intensity: 4/10 (Medium-Low)

[0:48 - 1:00] Outro: The drums and bass drop out completely. The track fades out leaving only the Rhodes playing spacious chords, the lingering synth pad, and the persistent atmospheric texture. Intensity: 2/10 (Very Low)
```

**Tool with a `vocals` parameter.** The same piece as background music for a 60-second video:
```text
prompt: Nostalgic lo-fi hip-hop at 80 BPM in D minor. A warm, slightly overdriven Fender Rhodes over soft ethereal synth pads, a minimalist laid-back drum beat with a relaxed human feel, a clean sub-bass, and soft static and room tone throughout. Sparse, intimate, warm reverb, clean mix. Opens with hazy Rhodes chords alone; drums and bass enter, a warm rounded synth lead rises to a gentle peak of hopeful tension, then the arrangement thins back to Rhodes and pads for a soft fade.
vocals: none
duration_seconds: 60
```

A standalone song with lyrics (no `duration_seconds`, because it does not have to fit a video, scene, or ad slot):
```text
prompt: Upbeat indie pop at 118 BPM in G major. Bright jangly electric guitars, punchy live drums, warm bass, and handclaps on the chorus. A clear, youthful female lead vocal in English with light stacked harmonies on the chorus. Polished, airy mix. Verses stay light and bouncy; the chorus opens up wide; the bridge drops to guitar and voice before a final double chorus.
vocals: lyrics
lyrics: [Verse 1] ... [Chorus] ... [Verse 2] ... [Chorus] ... [Bridge] ... [Chorus] ...
```

## 5. In-Text Negative Prompting

To specify elements to exclude from the music, describe what you want to discourage the model from generating directly in your main prompt using explicit negative phrasing. (With a `vocals` parameter, control vocals through it rather than the prompt.)

- **Instead of**: a hypothetical `negative_prompt: "drums, fast tempo"`
- **Write**: `"Ensure there are no drums or percussion. Avoid fast tempos."` or `"A drumless, percussion-free ambient track..."`

Categories of elements commonly excluded:
- **Instruments**: `no drums, no percussion, no vocals`
- **Behaviors**: `no complex melodies, no sudden dynamic changes, no fast runs`
- **Moods**: `avoid dark mood, avoid aggressive energy`

## 6. Emulating Advanced Controls

To emulate specific parameter controls, use these prompt translations:
- **Low Density**: `sparse arrangement, minimal layers, lots of space between notes`
- **High Density**: `dense, busy arrangement with many overlapping layers and fills`
- **High Brightness**: `bright, crisp tones, emphasizing high frequencies and presence`
- **Mute Drums**: Add `Ensure there are no drums, no percussion, no beat, no rhythm section` to the prompt
- **Bass & Drums Only**: Add `Only bass and drums, rhythm section only. No melody, no chords, no harmony, no piano, no guitar, no strings, no synth pads.`

## 7. Lyrics

- Use the user's lyrics as given. Otherwise write fully original lyrics in the language the user wants, one sung line per line, with section tags such as `[Intro]`, `[Verse]`, `[Pre-Chorus]`, `[Chorus]`, `[Bridge]`, and `[Outro]`.
- Fit the amount of lyrics to the song the user wants: a short jingle needs a few lines; a full song needs several sections. For an approximate length such as "a 3-minute song", plan sections to match (e.g., verse, chorus, verse, chorus, bridge, chorus).
- **Tool with a `vocals` parameter**: put the lyrics only in `lyrics`, and keep the prompt for the sound and the voice.
- **Tool without a `vocals` parameter**: write the lyrics into the prompt after the sound description, keeping the section tags.

## 8. Multi-Clip Continuity Strategy (Tool Without a `vocals` Parameter Only)

Use this strategy only when your tool has no `vocals` parameter and the requested length exceeds the single-call maximum in the tool description (about 184 seconds). With a `vocals` parameter, generate each piece in one call and never stitch separate generations; if the tool description asks you to check the saved file's length and it is shorter than required, tell the user the actual length.

When the request exceeds the single-call limit, generate multiple independent clips and concatenate them. Think like a professional arranger to make them sound like a cohesive song: **Plan the entire song structure first, then write prompts for each clip.**

### Step 1: The Arrangement Plan
Plan the song's progression (e.g., Intro → Verse → Chorus → Bridge → Outro). Determine which musical elements define the song's core identity (DNA) and which elements drive the narrative forward. Divide the total duration into logical chunks of up to ~180s each.

### Step 2: Categorize the 9 Dimensions

**Category A: Always Lock (Identical across all clips)**
These elements are the song's DNA. Changing them will cause jarring transitions.
- **Genre & Style**: The fundamental musical category.
- **Tempo & Rhythm**: The BPM and rhythmic feel. Essential for seamless beat-matching.
- **Production Quality**: The recording fidelity.

**Category B: Default Lock, Intentional Vary**
These elements are usually locked, but can be changed if the arrangement plan specifically calls for it.
- **Key & Scale**: Default to identical. *Exception*: Intentional modulations (e.g., upward modulation in the final chorus).
- **Core Instrumentation**: The sonic palette is locked, but you can add/remove layers (e.g., adding drums in the chorus, stripping back to piano solo in the bridge).
- **Soundscape/Ambiance**: Default to identical, but can be tweaked (e.g., from "intimate" to "spacious").

**Category C: Should Vary (Different across clips)**
These elements drive the song's narrative.
- **Mood & Emotion**: Shift slightly within the same emotional spectrum (e.g., from "introspective" to "uplifting").
- **Arrangement/Structure**: Use **timestamp cues** and **Intensity** to precisely script the arrangement within each clip.
- **Density & Brightness**: Adjust according to the arrangement state.

### Step 3: Clip Transition Design (Precise State Alignment)

The core principle is **Precise State Alignment**: use timestamp cues to ensure the musical state at the **end** of one clip exactly matches the musical state at the **beginning** of the next clip. This means matching instrumentation, energy level, and dynamic intensity.

**Avoiding Instrumentation & Loudness Jumps:**
- **Gradual Instrumentation Changes**: Never jump from 2 instruments to 5 between adjacent clips. Add or remove instruments incrementally across clips. If the arrangement plan requires a large instrumentation change, insert a transitional clip in between.
- **Loudness Consistency**: Use density and arrangement state descriptions to indirectly control loudness across clips (e.g., `intimate, gentle arrangement` vs `full, powerful arrangement`).

**Prompt design rules for each clip type:**
- **First Clip (Intro)**: Script the arc from low energy to the target state using timestamps. The state at the end must match the 0s state of the next clip.
- **Middle Clips**: Script the arrangement using timestamps. The state at 0s must match the ending state of the previous clip. The state at the end must match the beginning state of the next clip.
- **Last Clip (Outro)**: Script the decay from the current energy level using timestamps. The state at 0s must match the ending state of the previous clip.

### Step 4: Post-Processing
Use `ffmpeg` via the shell tool to apply crossfades between the clips. With precise state alignment via timestamps, shorter crossfades (0.5-1s) are usually sufficient. Calculate the crossfade duration to align with the beat grid based on the BPM (e.g., at 120 BPM, 1 beat = 0.5s, so a 2-beat crossfade = 1.0s).
