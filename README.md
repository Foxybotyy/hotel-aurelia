# Hôtel Aurelia

**[Play in your browser](https://foxybotyy.github.io/hotel-aurelia/)**

![Sunlight falls across the abandoned swimming pool at Hôtel Aurelia](./aurelia.png)

Hôtel Aurelia is a first-person exploration by Inverse. The hotel is empty. The pool still holds water, the last guest register lies open, and sunlight reaches down the service stairs through two cracks in the plaster.

There’s no timer. Start in the pool hall, swim under the glass roof or follow the route through reception. Walk past the bookshelves in the Palm Salon, turn left up the stairs and cross the linen room. Open the green doors to look down into the pool from the balcony.

## How to play

Wait for the hotel to load and select **Enter the hotel**. The game uses its highest web quality preset on desktop and touchscreens. A browser with WebGL 2 and hardware acceleration gives the best experience. The first visit downloads the player and full-resolution texture packs. The audio bank loads separately when you turn on Sound. Previously downloaded packs can be reused when you return.

| Control | Action |
| --- | --- |
| W A S D, Shift | Walk or move faster |
| Drag the view or use arrow keys | Look around |
| Mouse wheel | Move forward or back |
| Swim, then W | Swim where you look, including downwards |
| Space | Rise toward the surface while swimming |
| E | Interact with a door, the desk lamp or a pool exit |
| J / G | Jump to the stairs or balcony |
| 9 / 0 | Visit the entrance or face the Palm Salon |
| 1 | Return to the pool hall |
| H / K | Hide the controls or take a photo |
| Esc | Pause and open the menu |

Select **Sound off** to turn on audio. A breeze carries through the windows. Your steps change as you cross loose plaster on the stairs. Dive for a moment and resurface to hear the swimmer catch their breath. The pool goes quiet when you stop swimming. **Tour** follows a camera route. On touchscreens, hold the direction buttons and drag to look.

## How it works

Inverse uses Aether to assemble the hotel from reusable architecture, materials, lights and props. This public release contains the browser player for one finished environment. It runs locally on your device.

The renderer combines a precomputed light field with changing sun shadows, water reflections and first-person movement. On the service stairs, the same fracture profiles shape both the openings in the masonry and the shafts of light. Fragments rest on a height grid for each tread. Dives, kicks and arm strokes move the same pool surface you see from above and below. Look up underwater to see each wave bend the roof through refraction, then follow the bubbles as they rise and break the surface.

## Credits

Built with [Three.js](https://threejs.org/). Surface scans and botanical materials include CC0 assets from [Poly Haven](https://polyhaven.com/) and [ambientCG](https://ambientcg.com/). The breeze, footsteps, loose rubble, breath, pool and metal sounds were generated with ElevenLabs Sound Effects v3 through fal, then cut and mixed for the hotel. See [third-party notices](./NOTICES.txt).
