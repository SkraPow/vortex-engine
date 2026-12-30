# Patch notes

## 0.3.1

December 30, 2026. New versions now arrive by themselves.

### Updates

- The engine looks for a new version on GitHub each time it starts, installs it and carries on. You no longer have to save update files in your Downloads folder.
- Only versions signed by the studio are accepted. If a new version does not start, the engine goes back to the one that worked.
- You can switch this off, or check at any time, under Settings, Updates.

## 0.3.0

December 30, 2026. Build together, model, animate, and write in nine languages.

### Build together

- Accounts with your own name, picture and color. You stay signed in, and names are checked for rude words.
- Shared projects: find people by username and build in the same scene at the same time. You see where everyone is, what they have selected and which script they have open.
- Every change is written down. Leave notes on changes and objects, and chat while you work.
- Owners and their managers add and remove people, and choose what each person may change.
- The engine can run the server on your own computer, or you can put it on the internet. Google and Apple sign-in are ready for your studio’s own keys. The guide is in the server folder.

### New in the scene

- Folders for objects, with the usual ones ready to use. New things go to the right place by themselves.
- Hide, lock or show only what you are working on, and a much longer right-click menu: arrange, align, copy materials, change shape, prefabs and more.
- The Library shows everything in your project: meshes, materials, textures, sounds, effects, scripts, prefabs. It has folders of its own.
- Ready-made characters that walk, talk and wave, ready-made props, and a car you can drive straight away.
- Trees, rocks and plants leave room around other objects. Move a house and the forest makes way for it.
- 22 ways to look at the scene, such as lit, unlit, no textures, geometry, wireframe, normals and overdraw. They work in the material editor too.
- Viewport options: grid, icons, names, collision shapes, framing guides, remembered views and looking through a camera.
- A camera speed slider that goes up to 200 times the normal speed.
- Record clips of the view, or save the last moments after they happened.

### New in Create

- A full 3D modeler: extrude, inset, bevel, loop cuts, bridge, mirror, soft selection, unwrapping and more. The Shape Sculptor is still there, still the default, and has many more shapes to start from.
- A material editor made of blocks, with 57 kinds of blocks and 13 materials to start from.
- Automatic rigging: place a few joints, or let the engine find them, and your character can use all the built-in movements.
- Particle effects rebuilt: 41 effects, detailed sprites, your own textures, trails, light, bouncing and colors over time. Their editor shows the same glow as the game.
- Sprite Painter: a brush size slider and any canvas size up to 512 pixels.

### New tabs

- Game UI: design menus, health bars and shops, and wire their buttons to screens and actions, just like in Flow.
- Animate: keyframes for any object or character, and cutscenes with cameras, movement, sound, titles and fades on one timeline.
- Variables: make them once, use them in Flow, scripts and screens. Every object can have its own as well.

### Logic and code

- Flow has 232 blocks: objects, behaviors, animation, physics, camera, sound, screens, lists, saved games and blocks of your own.
- Drag over the canvas to select blocks. Show all and Add block work.
- GDScript and Verse join Hurricane, JavaScript, TypeScript, Python, Lua, C# and C++.
- Switch a script to another language. You see both versions side by side before you decide.
- 76 behaviors, up from 15: field of view, health, shooting, enemies, conversations, doors, cars, planes, boats, checkpoints and many more, each with far more settings.

### Playing

- Every game works with keyboard, mouse, controller and touch. Vortex can set the controls up by itself, or you decide in Project settings.
- Physics rebuilt on Rapier: joints, motors, cloth and jelly, vehicles, wind, gravity zones, buoyancy, breakable things and collision layers.
- 152 recorded sound effects to use in your games.
- Two new starter games: Ember Valley, a small story with a cutscene, and Canyon Rally, a race against the clock.

### Graphics

- Six quality levels for the project and, separately, for the editor. Performance mode for both. Change them at any time, even while playing.
- Anti-aliasing: FXAA, SMAA, MSAA and TAA. Upscaling: AMD FSR 1 and a temporal upscaler. Frame generation for a smoother picture.
- Choose the graphics system: automatic, Direct3D 11, Direct3D 12, Vulkan or OpenGL. If one does not work on a computer, the engine goes back by itself.
- DLSS, FSR 3 and FSR 4 are not included. They need a different kind of renderer than the one Vortex uses today.

### Comfort

- “Still Water”, music for the start screen. It sounds as if under water while a project is open, and the button at the top turns it off.
- Interface sounds are softer and rounder, and switching tabs is quicker and calmer.
- Your own keys for every command, with sets that feel like Unity, Unreal or Blender.
- The whole editor can be used with a controller.
- Project settings: name, window, start screen, physics, sound, controls, saving, accessibility and more.
- Settings to skip the splash screen and to keep the music off at launch, and a new color style: Extra Deep.
- The wave under the Viewport tab shows how long each frame takes. It rises when the scene gets heavy.

### Fixed

- The Play button has a fixed place next to the tabs.
- Players no longer sink into the ground or get stuck when a game starts.
- Alpine Lake starts with a view over the lake, not inside a tree.
- Undo now also covers folders, settings, scripts and everything in Create.

## 0.2.0

December 30, 2026. The interface learned to flow, and the engine learned to code.

### New

- Hurricane, our own programming language: simple to read, checked as you type, with fast functions that compile to machine code.
- Write scripts in JavaScript, TypeScript, Python, Lua, C# or C++ too, and mix languages in one project.
- Every function you write becomes a block in Flow, and Flow shows your blocks as Hurricane code.
- A script stuck in an endless loop is stopped with a message, in every language, instead of freezing the editor.
- Move any panel by its tab: dock it, stack it, float it, or drop it on another screen.
- Automatic updates, these patch notes, and a splash screen.
- Recovery of unsaved work if the engine closes unexpectedly.

### Changed

- The scene camera now uses WASD to move and right-click with the mouse to look around.
- Move, turn and resize tools are on keys 1 to 4.
- A new look: living water, sharper lettering, and buttons, menus and sliders that move like liquid.
- Interface sounds made from recorded water, switches and glass. Adjust them in Settings.
- The Console can run a line of Hurricane while you play.

### Fixed

- Flow blocks are kept when something they depend on is missing, instead of being removed.

## 0.1.0

December 30, 2026. The first version.

### New

- Scene editor with realistic and stylized rendering, terrain, water, particles and thousands of instanced plants.
- Flow visual scripting, no-code behaviors, and play mode.
- Material Lab, Sprite Painter and Shape Sculptor.
- Seven game templates and eleven one-click looks.
