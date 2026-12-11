# UIC Time Machine

An augmented reality (AR) app for iPhone that lets users compare how two University of Illinois Chicago campus locations looked in the past with how they look today.

**Course:** CS 428, University of Illinois Chicago  
**Team:** Rishi Shah and Antonio Angeles Franco  
**Platform:** iOS  
**Exhibition:** Hosted by UIC's Electronic Visualization Laboratory ([read the EVL news story](https://www.evl.uic.edu/news/2026/2026-12-03-3039/))

## Project Overview

Archival photos show how the UIC campus has changed, but a flat photo makes it hard to understand scale, layout and how a space felt to walk through. UIC Time Machine places 3D models of each era in AR so they can be viewed from any angle and at any scale.

The app covers two locations:

| Location | Past | Present |
|---|---|---|
| UIC Quad | The raised 1960s Great Court with its amphitheater and elevated walkways | The open, green quad of today |
| CDRLC site | The parking lot that stood there before construction | The Computer Design Research and Learning Center |

## Key Features

- **Tabletop Model:** Place a model of either site on a detected surface. Move it with a tap, resize it with a two finger pinch and rotate it with a two finger twist. Real time shadows make it sit on the table.
- **Site Selection:** Switch between the UIC Quad and the CDRLC site. The new model takes the place, rotation and size of the old one.
- **Era Switching:** Switch between the past and the present. Only the structures that changed sink into the ground and rise back up; buildings that exist in both eras stay still.
- **Show Changes:** Color removed structures red and added structures green, on the table or at life size.
- **Step Inside:** Grow the model to life size around you, with its ground aligned to the real floor, and walk through the space.
- **Mini Map:** A top down map shows your position and heading while inside. Tap any point on the map to jump there.
- **Information Markers:** Tap a marker above a building to open a card with its history and a photo.
- **Photographer's Viewpoint:** At the Quad, a guide leads you to where a reference photo was taken. Stand there facing the same way and the photo fades in over the model.
- **People Occlusion:** People walking in front of the camera appear in front of the virtual buildings.

## Project Screenshots

The first image is rendered in Unity; the rest are screenshots from an iPhone.

### The Four 3D Models

![The four 3D models](screenshots/models.png)

The 1960s Great Court, the UIC Quad today, the CDRLC site as a parking lot, and the CDRLC today.

### Show Changes

![Show Changes](screenshots/show_changes.png)

Life size at the Quad: structures removed since the 1960s in red (top), and structures added since then in green (bottom).

### Step Inside

![Step Inside](screenshots/step_inside.png)

Walking through both sites at life size in each era, with the tap to jump mini map in the corner.

### Information Cards

![Information cards](screenshots/info_cards.png)

Cards with history and photos, including an archival photo of the Great Court.

### Photographer's Viewpoint

![Photographer's viewpoint](screenshots/photographer_viewpoint.png)

Standing where the reference photo of the Quad was taken, the photo fades in over the life size model.

## Technologies Used

| Technology | Purpose |
|---|---|
| C# | Application logic and interactive features |
| Unity 6 | Application and 3D environment development |
| AR Foundation | Augmented reality functionality |
| Apple ARKit | iOS augmented reality support |
| Universal Render Pipeline | Rendering and shadows |
| Python | Generating the CDRLC models |
| Xcode | Building and deploying the iOS app |
| Git and GitHub | Version control and collaboration |
| XR Simulation | Testing AR features in the Unity Editor |

## Future Improvements

- Anchor the life size models to their real locations, so the past can be seen overlaid on the real campus
- Add more campus locations and eras
- Match the virtual lighting to the real room with ARKit light estimation
- Add audio narration to the information cards

## Credits

- **Developers:** Rishi Shah and Antonio Angeles Franco
- **UIC Quad 3D models:** Aaqel Shaik Abdul Mazeed
- **CDRLC 3D models:** Rishi Shah and Antonio Angeles Franco
- **Historical photographs:** UIC Archives
- **University:** University of Illinois Chicago
