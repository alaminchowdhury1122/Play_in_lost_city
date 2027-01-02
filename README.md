# Cosmos 3D

Cosmos 3D is a browser-based space explorer. Search and visit stars, planets,
galaxies, and other objects; inspect exoplanet data; take guided tours; or land
on Earth and explore a 3D world with a driveable car.

## Features

- Explore a 3D universe with searchable objects, labels, and object details.
- Browse discoveries and a catalogue of exoplanets.
- Follow a guided tour through notable space objects.
- Land on Earth to look around its surface and explore the World mode.
- In World mode, drive your Dodge Challenger across rough Amazon terrain, collect
  trail markers, find fuel, and explore the Lost City.
- Tune the car paint, weather, time of day, and rendering quality.
- The Dodge Challenger model loads from the included assets on the first World visit.
- World mode layers procedural HDRI lighting, displacement and roughness
  terrain maps, ambient occlusion, a planar puddle reflection, tire-dust
  particles, depth-based volumetric fog, motion blur, and color grading.
- Toggle the cinematic post-processing from the World controls.

## Run locally

No build step or JavaScript package installation is required. The app loads
Three.js and fonts from CDNs, so an internet connection is needed for those
resources.

From the repository directory, start a local web server:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000> in a modern desktop browser. You can also open
`index.html` directly, but using a local server is recommended for consistent
browser behavior.

## Controls

### Space explorer

- Drag to orbit the view; scroll to zoom.
- Click a space object to visit it. 
- Use the search box to find objects.
- Press `+` / `-` to zoom, and `H` or `F` to show or hide the interface.

### Off-road driving

- Select **World** and click **Start Trail Run** to drive your Dodge Challenger.
- Use `W`/`↑` to accelerate, `S`/`↓` to brake or reverse, and `A`/`D` or the
  arrow keys to steer. Off-trail terrain slows the car and rocks its suspension.
- Press `C` to cycle camera views, `H` to honk, and `Esc` to leave the car.
- Gather trail markers and fuel cans while navigating to the Lost City.
- Use **Find Home Base**, **Find Lost City**, and **Garage** to navigate.

## Project files

- `index.html` — main application, interface, and space scene.
- `world.js` — Earth World mode, off-road driving, and rendering effects.
- `assets/dodge_challenger_modified_truck/` — Dodge Challenger model and license.

This work is based on ["dodge challenger modified truck"](https://sketchfab.com/3d-models/dodge-challenger-modified-truck-06d653a0c9bd4e2ab10f2d9792149415)
by carmodifier, licensed under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/).
Credit is required, and commercial use is not permitted.
