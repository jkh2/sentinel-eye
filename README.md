# Sentinel Eye

A photoreal, wet human eye set into a living circuit board. It watches you, follows you around the room, and its pupil breathes with the light. Built with three.js, WebGPU and TSL node shaders, it falls back to WebGL2 automatically.

**Live:** https://jameskeithharwood.com/sentinel-eye/

## Try it

1. Open the live page on a desktop browser. Chrome or Edge with WebGPU looks best.
2. Click **Track me with the camera** and allow camera access.
3. Walk around the room. The eye locks onto whoever is closest and follows them.
4. Dim the lights and watch the pupil open. Shine a light at the camera and watch it snap down.

Without the camera, the eye holds eye contact with whoever is in front of the screen. Tap or click anywhere for a penlight flash.

## The eye

- **No textures, all procedural.** The iris (crossing fibres, a jagged starburst around the pupil, crypts, furrows, a dark limbal ring), the veined sclera and the tear film are all generated in shaders. The iris is seen through a real refracting cornea, so it shifts with your viewing angle like a real one.
- **Real optics.** The cornea focuses light into a glowing crescent on the far side of the iris while the limbus shades the near side. The iris fibres have real relief, and the iris wobbles for a split second after every fast eye movement.
- **A living tear film.** It's glossiest right after a blink, then dulls and breaks up in patches the longer it goes without one. Out-stare it or keep a bright light on it, and a tear wells up and rolls over the steel bezel onto the board, leaving a wet trail that dries.
- **Lids and tissue.** Lids with curled, clumped lashes slide out from under the bezel to blink. Pale, veined tissue joins the eyeball to the steel.
- **Your iris.** Pick a preset or set your own outer and starburst colours. **New iris pattern** makes a unique iris every time, like a fingerprint.

## How it watches

- **It tracks the closest person.** MediaPipe pose tracking works across a room. When someone steps in front of you, it switches to them. It commits to whoever it's watching for at least a second, so it never flickers between people.
- **Smooth and steady.** It glides along as you move (smooth pursuit) and only jumps for big moves, like a real eye. A filter removes tracker jitter while staying responsive.
- **It looks you in the eyes.** It holds on one of your eyes, switches now and then, and breaks eye contact naturally once in a while. The **Glances** slider sets how much it looks around, from **Focused** (steady and intent, the default) to **Lively**.
- **It notices you.** It answers a wave with a double blink, gets curious when you step closer, gives a settling blink when you stop, and does a "there you are" double blink when you come back into view.
- **Optional extras**, both off by default:
  - **Objects**: also follows things you hold up to show it (cups, bottles, phones, books, toys) and pets that walk by.
  - **Penlight**: follows a moving flashlight or lighter flame, like a patient in a doctor's eye exam.

## Light and the pupil

- **A real light reflex.** About 200 ms of latency, fast constriction and slow re-opening, plus the small resting oscillation of a living pupil.
- **It reacts to your room.** With the camera on, **Room light** turns the webcam into a light meter. Dim the room and the pupil opens wide; brighten it and the pupil narrows. The scene's own lighting follows your room too.
- **Shine a light in.** Aim a flashlight at the camera and the pupil snaps to a pinpoint, the lids squint, it blinks more, and a long glare brings a tear. Lamps that are already on, or that sit still, are learned as background.

## Moods

The mood shows in the panel, and you can also pick one by hand.

- **Drowsy, then asleep:** when nobody's around (camera on), the lids grow heavy, then close. The eye rolls up and the board breathes slow blue.
- **Waking:** someone arrives, and it snaps open with a double blink and a quick look around.
- **Curious:** wider pupil, fewer blinks.
- **Startled:** a truly sudden movement makes it blink, dart and flash red through the board.
- **Suspicious:** get very close, or rest the cursor on it, and it squints at you.

## The board

- A dark procedural circuit board with chips, SMD parts, copper traces and a brushed-steel bezel with screws.
- **LEDs** blink and drift through colours in four moods (Cyber, Rainbow, Alert, Calm). The ones nearest the eye cast real light, which glints on the wet cornea.
- **The board is its nervous system.** Every blink sends a ring of light through the copper, big eye movements fire a pulse the way it looked, and the LEDs flash as the rings pass.

## More camera features

- **Your reflection:** a faint ghost of you and your room in the wet cornea, mirror-reversed like a real reflection. Toggle it with **Reflection**.
- **3D window:** head-coupled perspective that shifts with your head, so the eye seems to come out of the screen.

## Settings

Light, pupil (auto or manual), redness, blink rate, LED mood, Glances, and **Lite / High** quality. High is the full-beauty version for strong GPUs; Lite is a best-effort fallback for weaker devices. The app remembers your iris colours, quality, gaze mode, Glances and camera toggles between visits.

## Privacy

Camera frames never leave your device. All tracking, light sensing and reflections run locally in the browser.

## Files

- `index.html`: the whole app, in a single file
- `ROADMAP.md`: what's done and what's next
- `archive/`: every earlier version, kept so we can always go back
