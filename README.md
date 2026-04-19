# Cinemorph — Build From Scratch

A guide for reconstructing an AR film-director app in the same style as Cinemorph. This is written for a hackathon timeframe (≤48h, solo or small team). It covers the architecture, the APIs, and the hard parts — not code.

Built as part of a hackathon-winning project 🥇, Cinemorph focuses on real-time AI orchestration, AR interaction, and seamless user experience under strict time constraints.

---

## What you are building

A mobile AR app where the user:

1. Speaks characters into existence (voice → 3D model)
2. Speaks a world/environment into existence (voice → 360° skybox)
3. Places the characters in AR on a physical surface
4. Walks around them as a cinematographer, tapping buttons to capture shots (wide, close-up, OTS, etc.)
5. Generates a final 10–15 second cinematic clip from those captured frames

The magic is that **nothing blocks the camera**. All generation runs in the background while the user continues to interact with the live AR view.

Cinemorph is designed to feel like a real-time creative tool rather than a generation pipeline.

---

## Core principles (pick these before writing code)

1. **Camera is always live.** No loading screens, no modal waits. Every long-running job is a background task, and the UI updates when the result lands.
2. **Phase transitions are driven by asset readiness, not by user taps.** When the skybox arrives, the app auto-advances to "place world". When a character USDZ downloads, it auto-enters "place character". Taps are a secondary trigger.
3. **2 characters, 3–6 shots, 1 clip.** Scope discipline is what makes this demoable in 30 seconds on stage. Don't try to stream voice, don't try for 4 characters, don't try to stitch clips.
4. **Cache aggressively before the demo.** Pre-generate your known characters and environments. Live generation is shown in one path, but your demo path uses pre-warmed assets.

---

## Stack

| Layer               | Choice                                        | Why                                                                                                         |
| ------------------- | --------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| Mobile platform     | Native iOS (Swift + SwiftUI)                  | ARKit + RealityKit are best-in-class; USDZ is the path of least resistance for dynamic 3D                   |
| AR                  | ARKit + RealityKit                            | Plane detection, world tracking, entity rendering, one framework                                            |
| STT                 | OpenAI Whisper (REST)                         | Accurate enough for short commands; <1s round-trip on Wi-Fi                                                 |
| Intent parsing      | GPT-4o or GPT-5 (chat completions, JSON mode) | Turns "make him angrier and do a close-up" into a structured action                                         |
| Image stylization   | fal.ai FLUX img2img                           | Turns a real photo into a Pixar-style reference. Optional in v1.                                            |
| 3D model generation | Hyper3D Rodin v2 or TRELLIS via fal.ai        | Returns a USDZ/GLB you can drop straight into RealityKit                                                    |
| 360° environment    | Blockade Labs Skybox AI                       | Equirectangular HDR / JPEG that wraps a sky sphere                                                          |
| Video generation    | Kling (via fal.ai)                            | Multi-frame-reference video models let you pass 3 captured AR frames + a prompt and get one continuous clip |

All generation APIs on fal.ai are **queue-based**: you submit, get a request ID, and poll. Designing around asynchronous pipelines is critical for maintaining a smooth user experience.

---

## High-level architecture

```
Voice → Whisper STT → GPT intent parse → fal.ai / Blockade
                                           ├── 3D character (USDZ)
                                           ├── 360° skybox
                                           └── final video (MP4)

AR rendering: ARKit session + RealityKit scene
    ├── Sky sphere (inverted, equirectangular-mapped)
    ├── Ground plane (detected or synthetic)
    └── ModelEntity per character
```

### Suggested module layout

```
App/
├── App entry (SwiftUI)
├── Config (API keys, feature flags)
│
├── Models/
│   ├── Character        (id, prompt, modelURL, entity ref)
│   ├── Shot             (shotType, capturedFrame, cameraTransform)
│   ├── Project          (characters, shots, generatedVideoURL)
│   ├── ProductionPhase  (enum: idle → generatingWorld → … → reviewingClip)
│   └── DirectorAction   (intent parse result)
│
├── Services/
│   ├── FalService              (submit + poll for 3D + video)
│   ├── BlockadeService         (skybox generation)
│   ├── OpenAIService           (Whisper + GPT intent)
│   ├── VoiceService            (AVAudioEngine → WAV → transcribe → parse)
│   ├── ModelLoader             (download USDZ → load ModelEntity)
│   └── CameraService           (optional: photo capture outside AR)
│
├── AR/
│   ├── ARSessionManager        (ARKit config, plane detection, tap-to-place)
│   └── CharacterEntity         (ModelEntity wrapper + placeholder)
│
└── Views/
    ├── IdlePanel / Welcome
    ├── DirectorView            (main AR view + overlays + shot buttons)
    ├── GenerateView            (prompt + submit + progress)
    └── PlaybackView            (AVPlayer + save/share)
```

---

## State machine

One `@Observable` singleton (call it `ProjectState`) owns a `ProductionPhase` enum:

```
idle
  → generatingWorld         (awaiting skybox)
  → placingWorld            (skybox loaded, user looks around)
  → generatingCharacter     (awaiting USDZ)
  → placingCharacters       (tap AR plane to place)
  → takingShots             (walk around, tap shot buttons)
  → generatingClip          (Kling running)
  → reviewingClip           (playback)
```

Transitions happen when:

* A background task completes (`skybox ready → placingWorld`)
* The user confirms placement (`placed → generatingCharacter`)
* A shot threshold is hit (`shots.count == 3 → ready to generate`)

Do **not** let the user wait on any phase. While they're in `placingWorld`, the next character's generation should already be in flight.

---

## The hard parts (and how to beat them)

### 1. fal.ai queue polling

fal.ai returns a `request_id`. You poll `/status` until `status == "COMPLETED"`, then fetch `/result`.

Build one generic `submit(endpoint, input) -> AsyncStream<Progress>` helper. All three generators (3D, skybox, video) use the same pattern. Don't write three copies.

Poll every 2s with exponential backoff up to 5s. Cancel on view dismissal.

### 2. Loading a USDZ from a URL at runtime

`ModelEntity.load(contentsOf:)` wants a local file URL. Steps:
- Download to `FileManager.default.temporaryDirectory`
- Call `ModelEntity.loadAsync(contentsOf:)` (Combine) or the async/await variant on iOS 17+
- If the model comes back facing the wrong way, apply a yaw correction (`entity.orientation = simd_quatf(angle: .pi, axis: [0,1,0])`) — Hyper3D outputs tend to face -Z

### 3. 360° skybox in RealityKit

RealityKit doesn't have a built-in skybox. You build one:
- Create a large `MeshResource.generateSphere(radius: 1000)`
- Flip the normals (scale by -1 on one axis) so it renders inside-out
- Apply an `UnlitMaterial` with the equirectangular texture
- Parent it to the camera anchor so it stays centered on the user

Blockade returns a JPEG or HDR — JPEG is fine for the demo.

### 4. Voice pipeline latency

Naive path: record → stop → upload → transcribe → parse → act. This takes 2–4s per command.

Keep it simple for v1: push-to-talk button. `AVAudioEngine` tap → PCM buffer → encode as 16-bit 16kHz WAV → POST to Whisper `/v1/audio/transcriptions` → feed result into GPT with a tight system prompt that returns JSON:

```json
{ "action": "generate_character" | "place_world" | "capture_shot" | "change_expression" | …,
  "params": { … } }
```

Streaming Whisper is a post-hackathon optimization. Do not attempt it in 48 hours.

### 5. Capturing AR shots for the video model

Kling's multi-frame-reference endpoint takes N reference images + a prompt and returns one video. Your "shots" are:
- Snapshots of the current `ARView`'s rendered content (`arView.snapshot(saveToHDR:completion:)`)
- Stored with their camera transform (for debug/replay, not required by Kling)

Pass 3 snapshots + a scene prompt (user-provided or GPT-authored from the voice session) → MP4 URL → download → play with `AVPlayer`.

### 6. Keeping the UI snappy while 5 async tasks are in flight

- Use Swift `actor`s for every API client. One actor per service.
- Use a `TaskGroup` for parallel jobs (character + skybox generate at once).
- Surface progress with `AsyncStream<Double>` per job; bind to SwiftUI with a small `@Observable` progress wrapper.
- Never block the main actor on a network call. Ever.

---

## Build order (48-hour plan)

**Day 1 — Pipes**
1. Xcode project, SwiftUI + ARKit entitlements, camera/mic permissions
2. `FalService.submit + poll` — test by generating one 3D model from a hardcoded prompt
3. `OpenAIService.transcribe + parseIntent` — test with one hardcoded audio file
4. `ARSessionManager` — plane detection + tap-to-place a built-in cube
5. Load a real USDZ (use a bundled one first, then a fal.ai-generated one)

**Day 2 — Flow**
6. Skybox generation + sky sphere in the AR scene
7. `ProductionPhase` state machine + automatic transitions
8. Voice button → character generation happy path
9. Shot capture (tap button → `arView.snapshot`) + shot thumbnail strip
10. Kling video generation from 3 shots + prompt
11. `PlaybackView` with AVPlayer + share sheet

**Buffer — Demo prep**
- Pre-cache 2 characters + 1 skybox that match your demo script
- Pre-warm the fal.ai queue with a no-op submission before going on stage
- Test on the actual venue Wi-Fi if possible — hackathon wifi is where demos die

---

## Things to cut ruthlessly

- Live voice streaming (push-to-talk is fine)
- More than 2 characters (the UX gets confusing)
- Character editing after placement (pose/expression changes are a rabbit hole)
- Custom shaders, DOF, cinematic post-processing (RealityKit's defaults are good enough)
- Any cross-platform ambition (React Native, WebXR). Native iOS only.

---

## API costs (rough, as of early 2026)

- Whisper: ~$0.006 / minute of audio
- GPT-4o/5 intent parsing: negligible
- Hyper3D Rodin v2: ~$0.40–0.80 per model
- Blockade skybox: ~$0.10–0.20 per render
- Kling video: ~$0.80–2.00 per 5s clip depending on resolution

Budget ~$20–40 for development, ~$10 for the actual demo.

---

## Anchor moment

When you pitch it: the user speaks a character into existence, places it on the judging table, walks around it, taps three shot buttons, and 30 seconds later a cinematic clip plays with that character in it.

Cinemorph is built to deliver that moment consistently — fast, interactive, and believable.

That's the one thing everything serves. Every feature you're tempted to add — ask whether it makes that 30 seconds more magical. If not, cut it.

Good luck.
