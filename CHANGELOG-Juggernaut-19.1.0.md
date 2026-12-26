# Juggernaut 19.1.0 — December 25, 2026

What you see now looks like a photograph of the real thing. Training rules, saved data and the service worker are unchanged: in the training app only the version line differs from 19.0.4.

- **Bar and plates.** Real steel and rubber, traced in Blender. On Today and in a workout the plates of one side are named under the bar.
- **The number.** Brushed steel around clear, glowing liquid, lit as in a studio.
- **Goals.** The plates stand apart along the bar, each with the weight it brings you to, with a scale underneath. Every lift says its percent. A max you only typed in, at or above the goal, now reads "There on paper, a test has to prove it" instead of a negative "lb to go".
- **Blocks.** Painted metal for done, steel for reps you added, molten for now, glass in the wave's colour for what is still to come. On Cycle, Coach and in a workout.

**Every one can be switched off:** menu, Settings, Look, New looks. Off is how it was in 19.0.4. The switches count for this phone only.

| switch | off gives you |
|---|---|
| Photographed bar and plates | the drawn bar, and with it the goals page as it was |
| Studio light on the number | the molten metal from before |
| Goals plate by plate | the packed bar, no percent |
| Blocks of metal and glass | the plain blocks |

If the phone's graphics chip refuses the new blocks or the glass plates, that look stays off by itself and its row under Look says so; the 3D room goes on. The Look page now keeps its preview in place while the list scrolls under it.

Tested in desktop Chrome, and the main screens in WebKitGTK 2.52 (Safari's engine), both with software graphics; not against the live bridge. The owner opened the preview on his iPhone and found the Goals scale's labels cut off, fixed here and confirmed in WebKit. With all four switches off, 19 screens match 19.0.4 to within 0.12 % of the pixels (the flowing metal of the number; Rest differs by its clock). An update from 19.0.4 with a full log and a workout in progress keeps history, lifts, program, settings, accessories, records and the workout unchanged.

- Release HTML SHA-256: `bc73ea5590902be446871b99ba2dced3e2bcce6d630987277e6a164533967d2f` (2,713,288 bytes). Previous release: `adce5c2` (19.0.4). No service-worker change.
