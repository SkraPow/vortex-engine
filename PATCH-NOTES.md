# Patch notes

## 0.8.9

January 2, 2027. Fixes from the first day with 0.8.0: shooting, freezes, things that went missing, and a new sky for block worlds.

### Fixed

- Zombie Template: every click shoots, also while you aim, and the fire animation plays once instead of forever. The same fix reaches every model with movements of its own.
- Rhythm Template: the Play button starts the song.
- Opening the Space Template, explosions and changing weather no longer freeze the engine while the graphics card builds materials. They are built in the background, with a small note that counts down.
- A material the graphics card refuses is replaced by a simple one, so objects do not disappear.
- Crowds and trees no longer go missing at the edge of the picture when you turn.
- Clouds stay smooth while the weather changes.
- Shadows start right at the object, and the light of an explosion is where the explosion is.
- Crowds find their way around walls.

### New look

- Block worlds: a square sun and moon, shaded clouds in two layers, and new colors for day, evening and night.
- Voxel Template: you start in an open place, and the menu looks over the land.
- New pictures for the Voxel and Zombie templates, and weapons stay hidden while a menu is open.

## 0.8.0

January 1, 2027. The power update: crowds of thousands, light that bounces, lamps and shadows in 2D games, and every core of your processor at work.

### Crowds

- A new object, Crowd: hundreds or thousands of people, undead, animals, bats or fish that walk, fly or swim on their own. In a test, 2,000 zombies took under two thousandths of a second per frame to think.
- They follow somebody around every wall, run away, circle, or stroll. They keep apart, step out of the player’s way, attack, get hurt and fall over.
- Use anybody: the character creator makes crowds of different people with one click, and every model, animal or creature with animations works too. In 2D games they are your own sprites, seen from above.
- Shots, explosions and everything that hurts already works on them. A new group of blocks and script functions sends them places, adds more, counts them and finds the nearest one, in Flow and all nine languages.
- Close ones are drawn in full, those far away in simpler shapes, by the graphics card in a few big steps.

### Bounced light

- Light is now followed from surface to surface while the game runs. Rooms without windows are really dark, sunlight through a door lights them up, colored walls tint what is beside them, and glowing things light their surroundings.
- It follows changes: open a door, move a wall, switch a lamp, and the light in the room changes with it.
- The work is done on processor cores that the game leaves free. New 3D projects and the Space Template have it switched on. In your own projects, find Bounced light in the world settings under Light from everywhere.

### Lamps and shadows in 2D games

- Switch on Lamps and shadows in the scene settings of a 2D game: it gets dark, and lamps and spotlights light it up.
- Everything solid throws soft shadows, also painted tiles. Each object can be told whether it blocks light.
- Lamps find the bumps in flat pictures, so bricks, stones and pixels look carved.
- Scenes with many sprites are drawn much faster: 600 sprites now need 24 drawing steps instead of 1,800.

### See what your game costs

- Frames, a new panel: where the time of every frame goes, which script takes how long, how busy each core of the processor is, and a tip in plain words about what to do.
- Project size, another new panel: what makes your project big, what of it nobody uses, and two buttons that make it smaller. Pictures and recorded sounds are saved in better formats, and unused things are removed after asking you.
- It can also measure how big a finished game would be, without building one.

### Finished games in more places

- Linux: one file that unpacks and runs on 64-bit Linux, such as Ubuntu or the Steam Deck. The first time, the engine downloads the runtime for it.
- Phones: a web version on your own website can be installed like an app. It starts from the home screen in full screen, works without internet, and shows touch controls.
- Web games load faster, and use all processor cores where the browser allows it.

### Under the hood

- A new core: work is split among all processor cores that share one memory, with fast math that handles four numbers at once.
- New questions for physics, in blocks and scripts: all objects in a ball or a box, what a flying ball would hit, and how steep the ground is.
- Two new movements for characters: Stagger and Grab at somebody. They also work outside of crowds.
- Carbon, glass and grille materials of cars now get the sun’s shadows like everything else.

### Learn

- Two new lessons: A crowd of zombies, and Light in a 2D game.

## 0.7.0

January 1, 2027. The creation update: a music studio, an audio editor, a character creator, Flow and code that follow each other, and videos that show you how.

### Flow and code are one

- Every script of your project now shows up in Flow as blocks, in all nine languages. Change a block and the script changes. Type in the script and the blocks change.
- Your code stays yours: changing a block changes only the lines it stands for. Comments, empty lines and your own style are left alone.
- All six game templates open in Flow with their complete logic as blocks: more than 3,700 of them, sorted into titled frames. Take a real game apart and see how it works.
- New blocks for everything code can say: functions inside functions, kinds of things (classes) with what they remember and what they can do, lists of names, steps handed to another function, try, match, loops, waiting, formulas in any field, and notes.
- The blocks of your whole game can be opened and edited as a script as well.
- Typing “on” in a Hurricane script now offers the events and completes them properly.

### Blocks for the screen

- A new group of blocks puts things on the player's screen without drawing a menu first: text, bars, hearts and other icons, pictures, buttons, titles, numbers that float up, a crosshair, and markers that point to a place in the world.
- They work the same way in all script languages.

### Character creator

- Shape a person with more than 90 sliders: body, age, height, muscles, head, eyes, nose, mouth, ears.
- Skin, freckles, wrinkles, scars, make-up, face paint, eyes that glow, ten hairstyles, beards, eyebrows and lashes.
- Dress them in real clothes, or cut your own from 12 fabrics and 7 patterns: shirts, dresses, robes, armor, helmets, capes, boots and more.
- 19 ready-made people to begin with, from a knight to a grandmother, and a button for somebody new by chance.
- They can walk, run, climb, swim and dance right away, they blink, and two new blocks let them show feelings and talk.
- Put them into your game as the player or as somebody who walks around. Three levels of detail, down to one for big crowds.

### Music studio

- A full studio for your game's music: a rack of channels with a step sequencer, a piano roll, a song view with tracks and automation, and a mixer.
- 186 instruments: a complete orchestra, pianos, guitars, basses, choirs, world instruments, synthesizers and drum machines. Layer as many as you like.
- Every synthesizer can be opened and shaped, and every mixer channel takes effects, with a live equalizer.
- No idea how to start? Pick one of 18 styles and the studio writes a whole piece that you can change note by note.
- One click puts the music into your game. It loops without a gap, and its parts can fade in and out while you play, for music that follows the action.
- Opens and saves MIDI files, and exports WAV and OGG.

### Audio editor

- See and edit any sound: cut, copy, fade, turn around, stretch, change the pitch, take out noise, and undo every step.
- More than 40 effects with live preview, from echo and reverb to robot voices, old radios and underwater.
- Record with your microphone, or make arcade sounds from scratch.
- You can also change the sounds that come with the engine. Your version then plays everywhere instead.

### Learn

- Videos in the Learn tab show the most important things in under a minute each, with captions. From every video you can go straight to trying it yourself.
- New lessons for the new tools.

### Small things

- The Library has New character, New song and New sound.
- The editor no longer grows wider than its window when a project has many scripts.

## 0.6.0

January 1, 2027. Every template rebuilt from scratch: realistic racing, a wild valley with photorealistic animals, an endless block world, a real spaceship, and much more.

### New on the start screen

- Blank 3D and Blank 2D now sit at the top center, above all templates.
- Both are really blank. Blank 3D gives you a wide floor with a grid to measure by, open sea that you can swim in, and sky. Blank 2D starts with nothing but a deep blue background.
- The templates are now simply called what they are: Survival, Race, Zombie, Voxel, Space and Rhythm Template.
- New cover pictures for all of them.
- The opening animation runs smoothly now and plays to its end.
- Updates are smaller from now on: after this one, the engine only downloads what has changed.

### Survival Template

- A mountain lake, a waterfall, a stream through the woods, a slow river and two more lakes. You can swim everywhere, and the stream carries you along.
- Cabins, ruins, a lookout, a stone tower, standing stones, camps, a plane wreck, an old mine and a pier stand in different places in every new game. Look inside: somebody left crates behind.
- Ten wild animals with real fur: bear, wolf, boar, moose, buck, doe, ibex, lynx, fox and hare. Shy ones run, strong ones warn you first and then attack, and wolves hunt at night.
- You have a dog. It stays close, barks when danger is near and fights off wolves.
- New things to do: spear fish, roast meat over a fire, take hides and sew a warm coat, find tins, medicine and an axe.

### Race Template

- A new mountain road around a lake in autumn, with five rivals that drive their own line.
- Cars with real weight: six gears, tires that grip and slide, drifts you can hold and catch, and nitro.
- Realistic car models, real engine recordings, and a dashboard in MPH.
- Asphalt with real stones, cracks and puddles, wild grass and bushes at the roadside, steel rails, and light that shines through the leaves.

### Voxel Template

- A new land every time you start a new game. One of a million.
- 24 biomes with canyons, volcanoes, floating islands, villages and temples, and dozens of blocky animals, creatures and monsters.
- Survival with hunger, thirst, armor, farming, cooking, crafting and building.
- Water you can see into, bushy leaves, falling leaves that pile up, long shadows and block clouds.
- Your hands hold real 3D tools. Attacks run into combos, wide weapons hit several enemies, and heavy ones stagger them.
- Full swimming, and blocks with see-through parts such as glass, doors and ladders.

### Zombie Template

- A bus depot at night in the rough look of the first 3D consoles.
- Your own arms and eight new weapons with full reloads. Buy them off the walls or try the lucky box.
- Nail the boards back onto the windows, drink what the old machines still sell, and improve weapons at the forge.
- The dead lose arms, legs and heads, and blood stays on walls and floors.

### Space Template

- A real ship with halls, cabins, a reactor, a hangar and a bridge, and panels that have real depth.
- Parts of the ship have no gravity: push yourself off, grab rails, and mind your momentum. You can also climb the outer hull.
- The planet, its rings and the asteroids now look like photos from a space probe.

### Rhythm Template

- A completely new game: a glowing fish leaps from lantern to lantern through the deep sea, and every leap you time well plays a note of the melody.
- Hop, dive and glide, keep your run going, and watch the whole sea dance to the song. The Relaxed mode gives you more time for every note.

### Zoom and outlines in the editor

- What you select now gets an outline that follows its real shape instead of a box. It stays faintly visible behind walls.
- Whatever the mouse is over gets a softer outline, so you see what a click will select. Pointing at a name in the Objects list shows it in the scene too.
- Choose the color and thickness of the outline in Settings, under Look and motion.
- Point at something and roll the mouse wheel: the view moves closer to exactly that spot, from across the map down to a pebble.
- The plus and minus buttons above the view magnify the picture without moving the camera, up to 40 times. Ctrl with plus or minus does the same, and Alt with the mouse wheel. Ctrl+0 goes back to 100%.
- Press Z and drag a box around something to see it up close. Home shows the whole scene.
- All of this works in 3D and 2D, and only while you edit. Your games keep their own camera.

### Menus

- All six templates share one main menu in the Vortex style: flowing water, the game's own scene moving behind it, settings, and the keys of the game.
- The same parts are yours to use in Game UI: Flowing water, Key hints, slanted and wide lettering that fades between two colors, and buttons with wave corners. The ready-made Main menu uses them too.
- A screen can show the scene through a camera of its own that sways gently, send other screens away while it is open, and let its parts flow in one after the other.

### New objects and tools

- River: running water along a line of points, with rapids and waterfalls where it is steep. One button digs its bed into the land. Players and floating things drift with it.
- Under water, everything fades into the color of the water and the surface shines above you.
- Background: works like a tiled background. Make it bigger and the picture repeats instead of stretching. Choose one of six ready pictures, draw your own or import one.
- Tile maps start with a finished set of tiles and a small level to paint on.
- Sprite frames: drag them anywhere, or use the arrows on both sides of the selected frame.
- Eleven animals with fur, ten of them wild and a Labrador, and sixteen old buildings and props are in the Library, all free to use in your own games.
- Roads can have guard rails, marker posts, a power line and wet patches.
- Planets with seas, clouds and rings, and a behavior called Weightless movement for everything without gravity.

### Cars

- Acceleration replaces Engine and Horsepower, and Top speed is now simply Speed, shown in MPH. You can switch to KM/H.
- Older projects are converted for you.

### Graphics

- Clouds throw moving shadows on the ground. Look under Sky for Shadows on the ground.
- Surface depth: gravel, asphalt and panels have real height close up. You can set it in the graphics settings.
- Real volumetric clouds, reflections that follow the scene, lens effects, film colors and finer grass.
- A rough look with big pixels and wobbling corners, as on old consoles.

### For your scripts

- level_ground, clear_plants and water_level shape and measure the land while a game runs, and create_prefab can turn what it places.
- keep_value and kept_value store a single value, such as a high score, until the next time the game is played.
- in_water tells whether something is in the water, and pow calculates powers.

### Fixed

- Finished games showed plain boxes where models should be. If you made a game with version 0.5.0, make it again.
- Projects with many models loaded every model several times. They open much faster now and need far less memory.
- Finished games carried along every built-in model, used or not. An empty game is now about four times smaller.
- Small plants such as ferns and reeds could not be picked up, so the stone axe could never be made.
- New world in the block game kept a patch of the old land around the player.
- Sprites with soft edges turned hard when a script changed their opacity.
- A double-click on something in the Library added it twice.
- Particle effects showed too few or too large particles in some scenes.

## 0.5.0

December 31, 2026. A new 2D side with its own sprite editor, finished games as Windows programs, objects that do things, and a real moon.

### 2D is its own world now

- 2D projects have their own toolbar, panels, Inspector and Library. Nothing from 3D gets in the way, and 3D projects stay free of 2D tools.
- Click a sprite and drag it, straight away. Handles on the corners and sides change its size, the round one turns it, and lines appear when it lines up with something else.
- Arrow keys move the selection by one pixel, with Shift by ten. Dragging over empty space selects everything inside the frame.
- Layers: hide, lock, reorder, fade, and let them move slower or faster than the camera for depth.
- Tile maps: paint levels from the squares of one picture, with a rectangle, fill, mirrored and turned squares, random mixes, squares that join their neighbors, and animated ones. Squares can be solid, sloped or half height.
- New objects: tile maps, repeating pictures, frames that stretch without blurring, picture fonts, and drawn shapes such as stars, hearts, arrows and your own outlines.
- Thirteen new 2D behaviors, among them camera follow, jump-through platforms, wrap around, move on a grid, top-down car, and animations that change by themselves when the character runs, jumps or falls.

### New sprite editor

- Double-click a sprite, or right-click it and choose Edit sprite.
- Frames: drag them into another order, select several, delete them with Delete, and copy and paste them with Ctrl+C and Ctrl+V.
- Sprite sheets: bring in a sheet and the editor finds out how big its frames are. It can also cut out drawings that do not sit on a grid, and save everything as a sheet again.
- Several animations in one sprite, each with its own speed, loops, and frames that stay longer. Animated GIFs come in frame by frame.
- Collision outlines: made automatically and as tight as you like, or drawn by hand, point by point.
- Points on a sprite, such as a hand or a gun barrel, that your game can ask for. The center point can be moved as well.
- Mirror, turn, crop, resize, onion skin, symmetrical drawing, selections, shapes and fill.

### Finished games

- File, Make a finished game: your project becomes a Windows program with its own name, icon and version. Players do not need Vortex Engine.
- Or make a web page that you can put on a website or on itch.io.

### Objects that do things

- The Objects panel starts with functions: Mouse, Keyboard, Gamepad, Touch, Microphone, Audio, Speech, Timer, Clock, Storage, Random, Table, Language, Screen, Clipboard, Score and lives, Waves, Achievements, Day and night, Weather, and Physics.
- Each one lists what it can do. A click puts it into Flow, and every script language has the same functions.
- After that come shapes, lights, text, effects and nature, from most to least used. The ready-made game objects are gone.

### Collisions for 3D models

- See and edit what a model collides with. One click fits a box, ball, capsule, cylinder or tight skin, or many small pieces for hollow models like a tent.
- Add, move, turn and size the pieces in the view.

### Sky and light

- The moon is the real moon, made from NASA pictures. Choose its phase, or let it change a little every night with the Day and night function.
- Sun and moon can be placed anywhere, with their own size, color, glow and halo.
- New in the sky: Milky Way, northern lights, shooting stars, rainbows, high clouds, and your own sky pictures, HDR included.
- Eight skies to start from, such as Golden hour, Full moon and Storm.
- Lights have warmth in degrees, soft edges, pictures they project, and halos. New kinds: windows that shine softly, and light from far away.

### Lens, color and film

- Film grain looks like film: real clumps of grain that sit in the shadows and midtones, with size, color and amount.
- Color Fringes is now called Chromatic Aberration, and it splits light into its colors the way a lens does.
- New: lens flares, curved glass, film stocks, separate colors for shadows, midtones and highlights, film glow, old tape, glitches, printed dots, and cinema bars.

### The editor

- Project cards show the last thing you saw before you left. Opening a project brings you back to the same view.
- Full screen button next to Play, and a setting that always tests in full screen. It is off at first.
- Notes for every project, not only shared ones: to-dos, ideas and problems, pinned to objects if you like.
- The chat box is at the bottom, and new messages rise above it.
- Many more sliders for sound: clicks, movement, messages, building, water, room, brightness, and music for each place.
- 256 commands, all of which can have keys of your choice.
- Choose the color of the editor, how round its corners are, its letters, which tabs you see and in which order.
- The title bar fits any window width.
- The scroll bar of the patch notes no longer runs over the title.

### Fixed

- SVG and TGA pictures can be brought in.
- Walking no longer catches on seams in the floor. Going up slopes and stairs is smooth, at full speed.
- Rails in the space station stop at the doors.

### Coming next

- The big rebuild of all six templates is version 0.6. After that: the audio editor, the music studio, the character creator, game screens in Flow, Flow and code that stay in step by themselves, and videos in Learn.

## 0.4.0

December 31, 2026. Six real games to start from, a terrain editor, a new 3D modeler, new graphics, and editing while the game runs.

### Six new templates, all written in Hurricane

- Summit Circuit: a race against five rivals on a mountain track, with real suspension, drifting, nitro, laps and best times.
- Cold Valley: survival in a realistic forest valley. Chop trees, gather, craft, build a shelter, light a fire and keep the wolves away.
- Blockland: an endless land made of blocks, worked out while you walk. Dig, build, craft and save your world.
- Dead Depot: rounds of the undead in an old depot, with the grainy look of a game from the nineties. Earn points, buy weapons, board up the windows.
- Echo Station: a story. Wake up on a silent space station, decide what to answer, repair it and fly out through the rings of a planet.
- Pulse Dash: a fast 2D game of jumps and spikes, in time with the music.
- The old templates are gone. Projects you made with them still open as before.

### Terrain

- A new Terrain tab: raise, lower, smooth, flatten, carve, stamp and let rain wash the slopes with brushes, all in the 3D view.
- Paint up to eight ground materials, or let them appear by themselves on slopes and heights. Real grass grows on them and bends as you walk through it.
- Plant trees, bushes, flowers and rocks with a brush.
- Height maps: load PNG with 8 or 16 bits, JPG, RAW and R16, and save your land as a height map again.
- Nine kinds of land to start from, and roads you shape by dragging their points and press into the land.

### Graphics

- A realistic sky that works out how sunlight scatters in the air, with clouds, sunsets, stars and haze. There is a space sky as well, and the soft sky for stylized games.
- Bounce light, soft shadows that get blurrier with distance, sharp shadows far away, reflections on wet and polished surfaces, and light that shows in mist and dust.
- Eyes that adapt to dark and bright places, fog that lies in valleys, and deeper water with foam at the shore.
- Old-school looks: few lines, few colors, dithering and scan lines.
- Models can be tinted without losing their own details, and every light has a Fading setting for how quickly it gets weaker with distance.
- More than eighty ready-made models: people, creatures, animals, cars, spaceships, buildings and items, plus realistic trees and plants.

### Live editing

- Change anything while the game runs. Objects, materials, behaviors, physics, the sky, Flow blocks and screens all update in the running game.
- Code goes into the game as soon as it has no mistakes, and variables keep their values. New scripts start right away.
- Press F8 to let go of the game: fly around, click things and move them while everything keeps running.
- What you change stays after you stop and can be undone. One switch puts everything back instead.

### 3D modeler

- Build with parts: drag in shapes, pull their sides, type exact sizes, and let some of them cut holes. Everything can still be changed later.
- Melt parts together like clay, and add finishing touches such as mirror, repeat, bend, twist, hollow, round edges and rough stone.
- Shapes for text, gears, stairs, arches, cups, bendy pipes, and anything you draw.
- Pull faces straight out with the mouse, slice with a line, sculpt with eight brushes on an even skin, and paint face by face.
- Eleven finished models to take apart, and pictures to trace.

### Learning

- A tutorial with eight short lessons, right inside the editor. It shows where to click and notices when you did it. You find it under Learn on the start screen, and it is offered the first time you start.
- All settings are visible now. Simple and Pro are gone.
- Hurricane is marked as the recommended language when you make a script.

### When something goes wrong

- Crash reports in plain words: what happened, why, and what you can do. If the editor closes, a window tells you that your work is safe and opens the engine again.
- Reports stay on your computer. You can read, copy, save and delete them in Settings, Crash reports.

### Also new

- A button to close a project, next to its name. It asks about unsaved changes first.
- A new splash screen in the colors of the logo, with moving water, and new music: long, calm chords without water sounds.
- Your own pictures can be used in the texture editor.
- “Kind of game” is now “Genre”, and variables live in Flow.
- Accounts no longer have password rules, and there is a button to show the password.

### Fixed

- Accounts could not be created on some computers.
- Blocks in Flow, materials and screens could jump out of place or disappear after some actions.
- Settings and other windows did not scroll, and showed water ripples when clicked.
- Selecting with a dragged box was slow in big scenes.
- Compressed GLB models (Draco) never finished loading when you imported them.
- Names in the particle editor and on other buttons were squeezed or cut off.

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
