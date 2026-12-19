# Turbo Tide

[Race the latest build](https://raw.githack.com/pavan20006/turbo-tide/main/index.html) or download and open `index.html` offline.

Race seven rivals in a single sprint or enter Turbo Cup. The garage offers three setups for the same coupe. Rush GT launches quickly, Volt R turns sharply and Sol RS has the highest cruising speed.

## Controls

The car accelerates automatically. Use the arrow keys or A and D to steer, and Down or S to brake. Press P to pause. Phones have on-screen controls.

- Hold X or Drift while steering at speed to slide and refill nitro.
- Hold Space or Nitro for a speed boost. Double-tap with at least 48% charge for 2.1 seconds of overdrive and collision protection.
- Follow the lane cues to blue pads. Each gives a 1.6-second burst and restores 25% nitro.
- Take the pink ramps above 101 km/h to jump over rivals and recover 30% nitro.

## Audio

Use the slider on the menu or pause screen to set the volume. Tap the speaker to mute or restore sound during a race. The browser saves your settings when local storage is available.

## Asset credits

- [Generic V8 Engine Sound](https://opengameart.org/content/generic-v8-engine-sound) by DerMeehdrescher / Meehdrescher Studios. The acceleration and deceleration loops were converted to mono, filtered, and smoothed at their loop boundaries. These adapted audio samples are licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). They are embedded as base64-encoded signed little-endian 16-bit PCM, 48 kHz, in the two motorLayer calls in index.html.
- [Asphalt 02](https://polyhaven.com/a/asphalt_02) from Poly Haven, [CC0](https://creativecommons.org/publicdomain/zero/1.0/), with procedural tire wear and lighting.

## Turbo Cup

Select a course on the title screen for a single race, or select **Turbo Cup** and press **Start Cup** to race all three.

| Course | Distance | Conditions |
| --- | --- | --- |
| Pacific Sprint | 3.2 km | Coastal sunset |
| Alpine Run | 2.6 km | Tight mountain bends |
| Neon Harbor | 3.7 km | Night racing |

Finishing positions earn 15, 12, 10, 8, 6, 4, 2 or 1 point. Ties go to the better finisher in the latest round. Returning to the menu ends the cup. The browser saves your best time for each course.

Drive 5–22 metres behind a rival above 108 km/h to recharge nitro in their slipstream. The cyan bar under your speed shows your charge. White dots on the course bar show rivals.

## Graphics

Use **3D / HIGH** on the title or pause screen for the WebGL 2 chase camera, modeled cars, elevated roads and trackside scenery. Tap that button to switch to **2D / LITE** if the frame rate drops. Browsers without WebGL 2 start in Lite mode. Your browser remembers the selection when local storage is available.

The single HTML file includes Three.js r160 and its MIT license. The distant scenery uses panoramic images.

## Time Trial and bumper camera

Select **Time Trial**, choose a course and finish a solo run. Next time, a cyan ghost replays your best run on that course. A green negative time means you are ahead. A red positive time means you are behind. Ghosts are stored locally in this browser, separately from race records.

In **3D / HIGH**, tap the camera icon during a race or press **C** to switch between the chase and bumper cameras.
