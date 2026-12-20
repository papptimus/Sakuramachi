# Sakuramachi 🌸 桜町

A Japanese neighborhood in miniature, built with [Tripo Studio](https://studio.tripo3d.ai/) and [Three.js](https://threejs.org/). Watch the crossing arms drop as a red commuter train rolls past the shops, then switch to dusk and follow the lantern light down the street.

[![A red two-car train passes the shops and cherry trees of Sakuramachi](./preview.jpg)](./Sakuramachi.mp4)

[Watch the 20-second showcase](./Sakuramachi.mp4) · [View the interactive scene file](./index.html)

## Explore the block

Open `index.html` in a browser with WebGL 2 support. The scene includes its models, textures, and rendering code, so it runs offline without a build step or a Tripo account.

| Control | Action |
| --- | --- |
| Drag | Orbit the camera |
| Scroll | Zoom in or out |
| Sakura Mart, Neko Ramen, Bakery, or Florist | Move in for a closer look at a storefront |
| Microvan or Vending machine | Inspect a street prop |
| Neighborhood | Return to the wide view |
| Dusk / Day | Switch the lighting |
| Pause / Play | Stop or resume the train, crossing, and falling petals |
| **H** | Hide or restore the interface for screenshots |

Try pausing as the train reaches the crossing. You can still orbit the scene and switch between day and dusk.

## How I built it

I made Sakuramachi as a Tripo Ambassador to explore a question. **Could someone build a small 3D neighborhood without prior modeling experience?**

I started with AI-generated reference images, used Tripo Canvas to generate and texture meshes, and assembled the exported GLBs in Three.js with help from ChatGPT. The finished scene uses 12 distinct Tripo assets.

Three choices made the biggest difference.

- **Show the building from multiple sides.** Early generations lost walls and put an awning on the back of a shop. Multiview references gave Tripo more information about the parts hidden from the front.
- **Save small details for texturing.** Curtains, signs, and window displays sometimes became unwanted geometry. I simplified the storefront references for Smart Mesh, then added details in the texture pass. The florist’s shelves of potted flowers are part of the window texture.
- **Build reusable props separately.** The same planter model sits beneath each florist window. One cherry tree appears four times at different sizes and angles. Two copies of one railcar form the train.

Three.js handles the roads, sidewalks, tracks, animated barriers, flashing signals, falling petals, lighting, and camera controls.

## Host a copy on GitHub Pages

1. Put `index.html`, `README.md`, `preview.jpg`, and `Sakuramachi.mp4` in the repository root. Only `index.html` is required to run the scene.
2. Open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select the branch containing the files and **/(root)**, then save.
4. Once the deployment finishes, open the site link shown in Pages settings.

[GitHub Pages publishing guide](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Troubleshooting

If GitHub shows HTML source, open the published Pages site or download `index.html` and open it locally. If the scene stays blank, check that the download finished and that your browser has WebGL 2 and hardware acceleration available.

