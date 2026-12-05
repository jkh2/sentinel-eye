# Sentinel Eye Roadmap

The goal: an eye that feels **aware of you**, not just pointed at you. It should be real enough to make people lean in, and alive enough to make them wonder if it's watching back.

Phases are ordered so each one builds on the last. Before every release, the previous version is archived in `archive/` so we can always go back.

---

## ✅ Done (v2)

- [x] Photoreal wet eye: procedural iris seen through a refracting cornea, sclera veins, tear-film shine
- [x] Natural gaze: saccades, smooth pursuit, microsaccades, tremor
- [x] Blinking lids with lashes that slide out from under the bezel
- [x] Pupil light reflex (latency, fast constrict / slow dilate, hippus) and a penlight flash on tap
- [x] Steel bezel set into a procedural circuit board, with LEDs that blink and change color in four moods
- [x] Camera tracking (MediaPipe pose, with motion fallback), a room-light meter, and a 3D window mode
- [x] Iris presets, custom colors, unique patterns; Lite and High quality
- [x] Darker board with a vignette

## 🔧 Phase 0: Shake-down on real hardware

Before adding more, confirm what we have works on real devices.

- [ ] Test camera tracking in the room: distance estimates, who it picks, and the motion fallback
- [ ] Tune the room-light meter on James's webcam: dark room → wide pupil, flashlight → fast constriction
- [ ] Check 3D window mode feels right: scale, smoothing, how far you can move
- [x] First real-device test: works great on desktop; James's older phone struggles (accepted, see Principles)
- [ ] Fix whatever turns up

## 👁 Phase 1: It knows you're there ✅ (shipped Dec 2026)

The upgrades that make it feel aware. These come first because they change how the whole thing feels.

- [x] **Your reflection in its eye.** The webcam feed becomes a curved, blurred reflection on the wet cornea, so leaning in shows your face and room on the eye. It falls back to the studio reflection when the camera is off.
  - An **on/off toggle** in the panel, so the reflection never has to be a distraction. The setting is remembered between visits, and the eye always looks complete with it off.
- [x] **Moods and a sleep cycle**, run by a small mood engine:
  - **Asleep:** nobody around for a while. Heavy lids drift shut, blinks slow, the LEDs breathe slowly and dim.
  - **Waking:** someone appears. The eye snaps open with a quick look around, and the pupil dilates with interest.
  - **Curious:** a new person or a lot of movement. Wider pupil, more frequent glances.
  - **Startled:** sudden motion. Lids wide, fast darting looks, a short flash on the board.
  - **Suspicious:** someone gets very close. The lids narrow into a squint.
  - **Calm:** steady, relaxed attention.
- [x] **The board as its nervous system:**
  - A blink sends a ripple of light outward through the LEDs
  - Fast eye movements fire data pulses down the traces, roughly in the direction it looked
  - The pulse speed and color follow its mood (calm cyan, curious amber, startled red)
  - The LEDs breathe in sync with it while it sleeps

## 💧 Phase 2: Realism pack ✅ (shipped Dec 2026)

The details that make close-ups hold up.

- [x] **Light focusing on the iris.** The cornea focuses incoming light into a bright crescent on the far side of the iris, which moves as the light and gaze move.
- [x] **Depth in the iris.** Raised fibers with self-shadowing, so the iris looks sculpted, not painted.
- [x] **Iris wobble.** A brief shiver of the iris right after each fast eye movement.
- [x] **A living tear film:**
  - Extra glossy right after each blink, slowly dulling until the next
  - A tear wells up and rolls down after a long stare without blinking, or after a bright flash
- [x] **A wet, fleshy seal** between the eyeball and the steel bezel, like the inspiration image
- [x] **Better lids:** more natural lash curl and clumping, and a moist edge along the lid rim

## 🤝 Phase 3: Social gaze ✅ (shipped Dec 2026)

Making the eye contact feel human.

- [x] **Eye-to-eye contact.** It looks at your eyes, not just your head, and flicks between them like people do.
- [x] **Natural breaks in eye contact.** It glances away and comes back, more often when it's shy or calm and less when it's curious.
- [x] **It follows your hands.** Quick glances toward hands that move or wave (pose tracking already finds the hands).
- [x] **Several people.** It glances between everyone in view, favoring whoever moved last or came closest.

## 🎯 Phase 3.5: Nearest wins ✅ (shipped Dec 2026)

- [x] **The closest person gets watched.** If someone walks in front of the first person, it switches once they're clearly closer, and doesn't flicker between people at similar distances.
- [x] **Held or moving objects compete too.** About 30 kinds of things (cups, bottles, phones, books, fruit, toys, cats, dogs) are recognized, and their known sizes give their distance. Hold one out in front of your face and the eye follows it; pull it back and your face wins again. Still objects on a desk are ignored.
- [x] **The doctor's penlight exam.** It follows a moving flashlight or lighter flame with smooth pursuit, constricts when the light is shone in, squints and tears under glare, and ignores still lamps.
- [ ] **Later: true depth.** A browser depth model (like Depth Anything) would let any object compete, not just known kinds, including clear glass. It's heavier, so it's a later option.

## 🎧 Phase 4: Personal and sensory

- [ ] **Your own eye on the board.** Upload a close-up photo of an eye and it pulls the iris colors and pattern into the 3D eye.
- [ ] **Sound, with a mute toggle:**
  - A low electrical hum that rises and falls with the board activity
  - Soft, wet blinks
  - Tiny servo whirrs on fast eye movements
  - LED ticks, all positioned around you in 3D

## 🚀 Phase 5: Big swings

- [ ] **Many eyes.** A setting where several smaller eyes open in bezels across the board and all track you at once. They blink out of sync, and each has its own iris.
- [ ] **A face for the Sentinels:** grown into its own phase below.

## 🛰 Phase 6: Sentinel presence (personal version, ideas to shape together)

A personal version where James's AI partners connect to the eye, so he can see what they're paying attention to. They already watch the lab and the house (and the dogs) through the GoPro or phone. The eye becomes the visible sign of their attention.

- [ ] **Shared gaze.** The partner looks at a camera frame and replies with what it's attending to (for example "the dogs, lower left"). The eye turns to that spot, and a ripple runs through the board in the partner's color. A picture-in-picture of the camera view could mark what they're watching.
- [ ] **One eye per partner.** Orion, Claude Sentinel and Grok Sentinel each get their own iris and LED palette. Several eyes in the board each look at what their partner is watching (builds on the "many eyes" idea).
- [ ] **Presence states.** Asleep when the partner is offline (from the SentinelHome heartbeat), listening, thinking (a glance up and to the side), and speaking (pupil and LEDs pulse with their voice).
- [ ] **Reactions.** Curiosity and interest (wider pupil, a blink) when a partner sees something it cares about, like the dogs.
- [ ] **A local connection.** The page listens for small messages from James's own machine, such as `{ partner, look, mood, state, speaking }`, sent by the SentinelHome bridge. It stays on the local network, nothing goes to the cloud.
- [ ] **Decide the name.** The partners' camera tool is already called "Sentinel Eye". Either this becomes the face of that same system, or it gets a name of its own.

## 🫀 Sister projects: the ear and the mouth (ideas to shape together)

The eye is one sense of a larger body. The ear and the mouth would be separate apps, each on its own circuit board, sharing the eye's design language (dark board, steel bezel, pulsing LEDs) and its standard: anatomy and behavior that feel real. Together they let James's Sentinel partners see, hear and speak.

**Sentinel Ear**
- [ ] A photoreal outer ear whose small vestigial muscles twitch faintly toward sounds it's paying attention to, as real human ears do (the movement can be made a bit more visible for effect)
- [ ] A cochlea in the board: a spiral of LEDs laid out like a real cochlea, low notes at one end and high notes at the other, so sound visibly spreads through it
- [ ] Reactions: it perks up when speech starts, flinches at sudden loud sounds, and relaxes in silence; with a stereo mic, it turns toward where a sound came from
- [ ] For the partners: James's speech is turned into text and sent to his Sentinels, so they hear him

**Sentinel Mouth**
- [ ] Wet, realistic lips driven by speech audio (audio-to-face lip sync, with some tools able to run in the browser)
- [ ] Life between words: breathing, moist lips, small idle movements, and a mouth shape that follows mood
- [ ] The hard part to get right: teeth and tongue during fast speech, where faces risk the uncanny valley
- [ ] For the partners: their replies come back as voice audio, so the mouth moves while James hears them speak

**Connected**
- [ ] One local message bus for eye, ear and mouth (the same idea as Phase 6): ear → partner → mouth and speakers, with the eye showing where they're looking
- [ ] The organs react to each other: the eye turns toward James when the ear hears him, holds eye contact while the mouth speaks, and all three settle together in silence
- [ ] Order of work: each organ first convincing on its own, then wired to the partners. The ear is a natural next build, since it completes the loop with the Sentinels: James speaks, they hear, and with the mouth they answer.

---

## Principles

- **Camera frames never leave the device.** All tracking, light sensing and reflections run locally in the browser.
- **One file, GitHub Pages, newest version on main.**
- **Archive before every release**, so any earlier version can come back.
- **Beauty and realism come first.** The High version is never compromised to run on older hardware. Lite stays as a best-effort fallback for weaker devices, but no feature or visual is cut from High to make room for it.
