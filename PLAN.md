# 🎅 Christmas Delivery: Project Plan

## The idea
You're Santa in a reindeer sleigh, flying freely over a snowy village at night. Tap a house and the sleigh flies itself there. Santa goes down the chimney and the gift is delivered: the house lights up and the counter goes up. Deliver to every house to win.

Later, the same game gets a **Nigerian theme**: harmattan haze, zinc roofs, compounds, palm trees, "Father Christmas".

## Core loop
**Fly → pick a house → fly to it → go down the chimney → deliver → house reacts → repeat**

## Rules for the build
- **Theme in one place.** Colours, fog, weather, house models and gift types live in a single config/theme module, so the Nigerian version is a reskin, not a rewrite.
- **Fake the physics first.** Flight and falling use simple maths (velocity, gravity, delta time). A physics engine is a stretch goal.
- **Blender for simple things only** (gift box, house). Use free models for the sleigh and reindeer.
- **Commit when each piece works.**

## Done on Dec 24 (essential)
- [ ] A snowy night village: ground, houses, trees, fog, falling snow
- [ ] Free flight with a smooth follow camera
- [ ] Tap a house → autopilot to its chimney
- [ ] Chimney delivery and a visible house reaction
- [ ] Gift counter, start screen and "all delivered" ending
- [ ] Works on desktop and mobile
- [ ] Deployed live

## Extras (only if there's time)
- [ ] Sound: jingle bells, wind, a delivery chime
- [ ] At least one model made in Blender
- [ ] A custom shader (twinkling lights or sky)
- [ ] Bloom/glow post-processing
- [ ] Rapier physics for the gifts

## After Christmas
- [ ] Nigerian theme
- [ ] Physics engine
- [ ] More shaders

## Milestones

### Week 1 (Dec 8–13): the world and flying
- Project setup, code structure, git
- Blockout: ground, box houses with roofs and chimneys, cone trees
- Night lighting, fog, falling snow (particles)
- Free flight: move in the facing direction, steer, camera follows smoothly
- **Learn:** local vs world space, direction vectors, delta time, lerp

### Week 2 (Dec 14–19): the gameplay
- Raycasting: detect which house was tapped
- Autopilot: smooth flight to the chimney
- Chimney delivery and house reaction
- State machine for the sleigh
- First Blender session → export GLTF → load it in
- Swap in free sleigh and reindeer models
- **Learn:** Raycaster, state machines, curves and easing, GLTFLoader, Blender basics

### Week 3 (Dec 20–24): polish and launch
- UI layer (counter, start screen, ending)
- Mobile controls
- Performance: draw calls, instancing, pixel ratio
- Deploy (Vercel or Netlify) and test on real phones
- **Dec 23–24 are buffer days**

## Sleigh state machine (first draft, to be finished on paper)
```
FREE_FLYING --(tap a house)--> AUTOPILOT --(reached the chimney)--> DELIVERING --(done)--> FREE_FLYING
```
Open questions:
- What happens if a different house is tapped during autopilot?
- What happens if an already-delivered house is tapped?
- Can the player cancel autopilot by steering?
- Is there a START/INTRO state before free flying, and an END state?

## Study list (Three.js Journey and other sources)
- [ ] Raycaster and mouse events
- [ ] Imported models (GLTF)
- [ ] Blender basics → export
- [ ] Code structuring for bigger projects
- [ ] Performance tips
- [ ] (Extra) Physics, shaders, post-processing

## Progress log
- **Dec 8:** Idea and plan agreed. Vite project created, template cleaned up.
