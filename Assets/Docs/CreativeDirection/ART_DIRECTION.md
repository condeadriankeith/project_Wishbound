# Wishbound: Creative Direction v2

Nov 30, 2026

Story and gameplay for the full game: [GAME_DESIGN.md](GAME_DESIGN.md) · Original manuscript: [CANON_STORY_v1.md](CANON_STORY_v1.md)

## Direction at a glance

Wishbound becomes a sunlit miniature adventure where a fallen Star causes kind trouble while winning back its light. The comet, the Child, the Tether/Roots choice and the roughly five-minute length stay.

- **A living miniature.** The world reads like a handmade diorama seen from above.
- **Soft, lush daylight.** Deep greens, cool shadows and small warm accents.
- **Kind trouble.** Harmless physical mischief that people react to.
- **Small stories with heart.** A joke first, then one quiet moment.

| Area | Today | New direction |
| --- | --- | --- |
| Camera | Third person, mouse orbit | High diorama view with tilt-shift |
| Rendering | Painterly toon, banded shading | Soft stylised light, gentle bands |
| World | Spread-out island village | Same village, dense and compact on the story path |
| Tone | Wistful storybook fantasy | Cozy comedy with bittersweet beats |
| Interaction | Quest steps and button holds | Quest steps plus carry, bump and startle |
| Interface | Cutout title font, wisp menu | Bold rounded type, wisp kept, lighter HUD |

## Reference and originality

Borrow the feel of [Tiny Delivery](https://store.steampowered.com/app/3812830/Tiny_Delivery/) by Sinica, and none of its identity. Its store page describes a cozy narrative adventure with a small delivery robot, heartfelt moments and optional chaos. The visual notes below are a reading of its trailer frame and screenshots.

| Quality seen in the reference | Wishbound's own version |
| --- | --- |
| High angled view, blurred near and far edges | A diorama camera framing the Star and Child |
| Layered greenery spilling over paths and walls | Meadow, orchard and cliff planting we model ourselves |
| Cool, deep shadows against bright ground | Our palette, tuned to a seaside medieval village |
| Small readable hero among everyday townsfolk | A glowing Star among busy villagers |
| Bright yellow and red props that catch the eye | Honey-gold marks things the Star can touch |
| Mischief with objects and neighbours | Starlight pulses, bumps and borrowed things |

**Do not copy:** the robot courier, its horn gag, the title or logo style, characters, level layouts, the modern street setting, or any asset, sound or text.

## Story, tone and errands

The Star is a well-meaning newcomer who does not yet know how gentle to be. Working line: *A fallen star, a small village, and a lot of well-meant trouble.*

Each existing quest step keeps its controls and completion rule, and gains one playful complication.

| Route | Step in code | New errand | Trouble | Quiet beat |
| --- | --- | --- | --- | --- |
| Tether | Parcel (seed delivery) | The restless parcel | It hops when lit; ducks scatter | The seeds reach a quiet doorstep |
| Tether | Garden (water carry) | The sloshing can | A splash wakes a sleeping goat | The Child helps water the vines |
| Tether | Last fragment | The climb home | Wind steals the Child's scarf | The Child says goodbye |
| Roots | Hearth (well clue) | The lost clapper | The bell rings at the wrong moment | The story of Gran's bucket signal |
| Roots | Murals (missing stone) | Echo hunt | Pulses set off echoes and startled birds | Gran's name in the carving |
| Roots | Wish (lantern ember) | The runaway ember | The ember drifts through hanging laundry | The Child asks if the Star heard her |

**Mischief rules**

- Harmless, and reset within a few seconds.
- Always answered by a look, hop, gasp or laugh.
- Never blocks the main path or costs progress.
- Never frightens the Child in a lasting way or hurts animals.
- Optional: a first run still finishes in about five minutes.

**Verbs:** move, jump, crouch (C), reach (E) and pulse (F), plus a new walking bump. The pulse doubles as the attention-getter, so no extra button is needed.

**Writing:** speech lines stay under 12 words. Show feelings through gesture first. Each errand gets one quiet beat, with the music thinned and no joke on top.

## Camera

The high view becomes the default for all gameplay. The existing mode 3 is the closest starting point. New values are proposed starting points, to be tuned by eye.

| Setting | Default today (mode 2) | Mode 3 today | New diorama default |
| --- | --- | --- | --- |
| Pitch | 22° | 52° | 45° |
| Distance (m) | 12 | 34 | 24 |
| Field of view | Current profile | Current profile | 30° |
| Tilt-shift strength | 1.0 | 1.8 | 1.3 |
| Heading | Free mouse orbit | Free mouse orbit | 45° start, gentle orbit |

- The Star and Child sit inside the sharp focus band at all times.
- Fade foliage that covers either of them, using the existing occlusion fader.
- Keep modes 1 and 2 as optional views. Low angles belong to cutscenes and finales.
- Compose each errand so its goal is visible from the entry point.

## Light, colour and shading

Default to clear late-morning sun with coloured shadows. Save golden hour for the finales and night for the comet opening. The hex values are original starting targets.

| Role | Hex | Use |
| --- | --- | --- |
| Sunlit grass | `#8DBF4A` | Open ground |
| Deep foliage | `#2F6B45` | Canopies and hedges |
| Shadow tint | `#3E5C73` | Ambient and shadow side |
| Warm paving | `#C9B8AE` | Paths and squares |
| Water | `#2E7FA8` | River and sea |
| Roof red | `#B9533F` | Roofs and cloth |
| Honey gold | `#F2B233` | Touchable objects |
| Starlight | `#FFD27A` | Star, wisp and fragments |

- **Shading:** replace hard toon bands with a soft wrap. Try band softness 0.15 (now 0.035 in the village shader).
- **Contact depth:** try ambient occlusion intensity 0.6 and radius 0.5 (now 0.26 and 0.3).
- **Ink and brush filter:** leave it off. Its material exists, but the PC renderer's feature list does not include it.
- **Post:** restrained bloom, mild saturation, light haze only at distance.
- **Test:** in greyscale, the Star, Child, path and goal still separate.

## World, vegetation and characters

Keep the medieval island village, and make the story path feel lived in and overgrown.

- **Three plant layers:** ground cover and flowers, waist-high shrubs, then canopies framing the screen edges.
- **Soft edges:** grass and vines break every long path, wall and bank line.
- **Daily life:** laundry, crates, stalls, carts, fences, buckets, gardens and animals.
- **Clear play space:** keep about 2 m open around every interaction.
- **Imported assets:** nothing. Every model, texture and material is made in-house; see Original asset redesign below.
- **Characters:** fully redesigned in the layered-winter-clothing style below.
- **Crowd:** stage fewer, more expressive villagers near each errand. Aim for 6 to 12 on screen.
- **Reactions:** every nearby villager can notice, turn, startle, laugh or help.
- **Performance target:** 60 fps at 1080p on a GTX 1060, using instancing and distance detail levels.

## Original asset redesign

Every asset in further development is original: the Child, the settlers, houses, trees, bushes, grass and props. Imported packs stay only as blockout placeholders and none ship. Licensed fonts and sound are allowed.

### Character style

Characters follow the attached reference sheet's approach, adapted to our own cast rather than copying any character.

![Character style reference sheet: layered winter clothing, small painted faces, muted earth tones](character-reference.png)

- **Proportions:** tall, slender adults with small heads; the Child about half an adult's height.
- **Clothing carries the design:** heavy, oversized wool layers (long coats, ponchos, cloaks, shawls and scarves), so each figure reads as one simple shape from the diorama camera.
- **Faces:** small and quiet, a few painted marks for eyes, brows, nose and beard. No large cartoon eyes.
- **Palette:** muted earth tones (brown, rust, ochre, olive, cream, slate blue), with one accent cloth per person.
- **Surface:** soft hand-painted colour blocks, no outlines, little texture noise.
- **Crowd variety:** from layering, hats (hoods, caps, wide straw hats), scarf colour and height, not from faces.
- **Story fit:** the valley is freezing, so heavy layers explain themselves.

| Character | Design notes |
| --- | --- |
| The Child | Burlap coat three sizes too big, rope belt, worn boots, tangled hair, a dark scarf |
| Corvane | Tall, long iron-grey keeper's coat, siphon lantern at the hip |
| Hesk | Thin wool shawl, toddler bundled against her chest |
| Gran (Isolde) | Seen only in memories and the lens vision; patched cloak, ridge lantern |
| Settlers | 20 to 30 outfits built from shared body and clothing parts |

### Asset families to replace

| Family | Placeholder today | Original replacement |
| --- | --- | --- |
| Child | `Characters/ChildAnimated`, `ChildToon` models | New model, rig and animation set |
| Settlers | `Characters/ChibiBase` mesh with primitive wardrobe parts | Modular body plus layered clothing kit |
| Houses | `LowPolyMedievalStarterPack` | Own modular kit: timber, stone, thatch, shutters |
| Trees, bushes, flowers | `3D set of stylized nature - GHIBLI style` | Own tree and shrub kit with painted foliage cards |
| Grass and ground | Project shaders and generated meshes (already ours) | Keep, repaint to the new palette |
| Props | Mixed pack props | Own prop kit: lanterns, chains, crates, carts, tools |

- Keep the existing generators (village, trees, grass) and feed them new meshes, instead of rewriting them.
- Model in Blender, paint in Substance Painter or by hand, import to Unity with the same prefab names.
- Delete each pack once its replacement lands.

## Interface, wisp and audio

The interface turns friendly and quiet so the world carries the screen.

| Element | Direction |
| --- | --- |
| Type | Bold rounded sans, white with a soft shadow. Candidates: Baloo 2 for titles, Nunito for text |
| Title | Live diorama behind the logo, after the comet pause |
| HUD | One contextual prompt near the target; nothing else by default |
| Speech | Rounded bubbles with a small tail and one gesture per line |
| Wisp | Smaller, with a darker rim and short trail so it reads in daylight |
| Music | Light plucked and woodwind bed; piano or strings for quiet beats |
| Ambience | Birds, water, wind and village chatter layered by area |
| Comedy sound | Soft pops, squeaks, flaps and surprised voices, never harsh |

Start from the existing forest, woodland, birds and route music files, then replace what clashes with the new tone.

## Implementation spec

Build one test area first, the parcel delivery route, and expand only after it is approved. Work on a new branch, and keep asset GUIDs and prefab names so replacements drop into existing code.

| Phase | Work | Files to start with | Exit check |
| --- | --- | --- | --- |
| 1. Test area | Camera, daylight, tilt-shift, dense dressing along the delivery route | `IslandThirdPersonController.cs`, `IsoCameraRig.cs`, `LivingDayNight.cs`, `TiltShift.mat`, `Island.unity` | 3 screenshots and a short clip approved |
| 2. Look | Soft shading, palette, foliage, water | `GhibliToon.shader`, `GhibliToonLit.shader`, `IslandToon*.shader`, `IslandStylized*.cs`, `PC_Renderer.asset` | Same palette in 4 locations, no missing materials |
| 3. Mischief | Bump, pulse reactions, parcel errand | new `MischiefProp.cs`, `SettlerBrain.cs`, `MountainJourney.cs` | Parcel step playable with 3 reactions |
| 4. Faces and UI | Villagers, type, bubbles, wisp, audio | `SettlerWardrobe.cs`, `SpeechBubble.cs`, `WishboundTitleMenu.cs`, `PauseMenu.cs`, `GuideWisp.cs` | Readable at 1080p from the diorama view |
| 5. Roll-out | Other five errands, both finales, full runs | `MountainJourney*.cs`, `CottageChoiceScene.cs` | Both routes completed by hand, timed and profiled |

- Camera values saved in `Island.unity` override script defaults, so change both.
- This direction replaces the art target in `CODEX_MASTER_SPEC.md` and `ART_BIBLE.md`. Its story, choice-ownership and testing rules still apply unless this doc says otherwise.
- Report every check as PASS, FAIL or NOT RUN, with a screenshot or log.

## Acceptance checks and open items

The overhaul is done when all of these pass in a real play session.

- [ ] A single screenshot reads as a miniature village, with no bare slopes on the story path.
- [ ] The Star, Child and current goal are found at a glance.
- [ ] Each errand has a harmless gag, a visible reaction and one quiet beat.
- [ ] Tether and Roots both finish in about five minutes.
- [ ] No pink materials, camera pop or blocked interaction.
- [ ] Nothing is recognisably taken from the reference game.

**Open items**

- The TikTok videos have not been viewed. Share a screen recording of the clips you like, so motion, sound and pacing can be checked.
- The game was not run for this document. Current values come from code, project files and earlier notes.
- Imported packs stay only as placeholders and must all be removed before release. Fonts and sound are exempt from the no-import rule.
