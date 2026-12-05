# Sentinel Eye

A photoreal, wet human eye set into a living circuit board. It's built with three.js, WebGPU and TSL node shaders, and falls back to WebGL2 automatically.

**Live:** https://jameskeithharwood.com/sentinel-eye/

## What it does

- **Realistic eye, no textures.** Everything is procedural: the iris stroma (crossing fibres, starburst, collarette, crypts, furrows, limbal ring), the sclera with its veins, and the tear film. The iris is seen through a real refracting cornea (IOR 1.376), so it shifts with your viewing angle the way a real one does.
- **Real optics.** The cornea focuses light into a glowing crescent on the far side of the iris, while the limbus shades the near side. The iris fibres have real relief and self-shadowing, and the iris wobbles for a split second after each fast eye movement.
- **A living tear film.** It's glossiest right after a blink, then dulls and breaks up in patches the longer it goes without one. Stare it down, or hit it with the penlight, and a tear wells up and rolls over the bezel onto the board, leaving a wet trail that dries.
- **Wet seal and lashes.** Pale, veined tissue joins the eyeball to the steel bezel, and the lids have curled, clumped lashes and a moist rim.
- **Behaves like an eye.** Saccades with natural latency, smooth pursuit, microsaccades and tremor. Blinks at a natural rhythm, with occasional double blinks.
- **Social gaze.** It looks you in the eyes, flicking between your left and right eye like people do, and now and then glances at your mouth. It breaks eye contact naturally (often when calm, never when suspicious), glances at your hand when it moves, and answers a wave with a double blink. With several people in the room it follows each one, watches the closest or most active, and glances at the others. A **Glances** slider sets how much it looks around, from Focused (steady, intent watching; the default) to Lively.
- **Pupil light reflex.** About 200 ms latency, fast constriction and slow dilation, plus hippus (the small resting oscillation of the pupil). Tap or click for a penlight flash.
- **Camera tracking (optional).** MediaPipe pose tracking follows the closest person anywhere in the room. It falls back to motion detection, then to wandering.
- **Nearest wins.** By default it watches the closest person. Switch on **Objects** and it also follows things you hold up to show it; switch on **Penlight** and it follows a moving flashlight or lighter. Both are off by default so the eye stays locked on people. It watches whoever or whatever is closest. If someone steps in front of you, it switches to them. Hold a cup, phone or book out toward it and it tracks the object; pull it back and it returns to your face. Pets walking by get watched too. Objects are found with MediaPipe's object detector, and their typical sizes give their distance.
- **The doctor's penlight exam.** It sees bright lights (a flashlight, even a lighter flame) and follows one with smooth pursuit as you move it side to side, like a patient in a neuro exam. Shine it straight in and the pupil snaps down after a real reflex delay; keep it there and it squints, blinks and may tear up. Lamps already in view, or lights that sit still, are learned as background.
- **Room light.** The camera doubles as a light meter. Dim the room and the pupil opens; shine a light at it and the pupil snaps down. The scene lighting follows your room too.
- **Your reflection.** With the camera on, you see a ghost of yourself and your room in the wet cornea, mirror-reversed like a real reflection. It has an on/off toggle that's remembered between visits.
- **Moods.** It dozes off when nobody's around and wakes up when you arrive. It gets curious (wider pupil, more glances), startles at sudden movement, and squints when you get too close or rest the cursor on it. You can also pick a mood by hand.
- **The board is its nervous system.** Every blink sends a ring of light through the copper, fast eye movements fire pulses the way it looked, LEDs flash as the rings pass, and the whole board breathes slowly while it sleeps.
- **3D window mode.** Head-coupled perspective, so the eye seems to come out of the screen.
- **Your iris.** Presets plus custom outer and starburst colours. "New iris pattern" makes a unique one every time.
- **Cyber board.** A dark procedural PCB with chips, SMD parts, copper traces with data pulses, and LEDs that blink and change colour (four moods). The LEDs near the eye cast real light, which glints on the cornea.
- **Lite / High quality.** Lite for phones, High for strong GPUs. Shadows, resolution and detail scale with the setting.

## Files

- `index.html`: the app (a single file)
- `ROADMAP.md`: what's done and what's next
- `archive/`: earlier versions, kept so we can go back

Camera frames never leave the device. All tracking runs locally in the browser.
