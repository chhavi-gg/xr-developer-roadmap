# XR Developer Roadmap

A step-by-step path from "I can code a little" to "I can build and ship an AR or VR app". At every step: what to learn, one small project, and how to know you're ready to move on.

![Roadmap with seven steps, from foundations to showing your work](docs/roadmap.svg)

## Contents

- [What is XR?](#what-is-xr)
- [Choose your lane](#choose-your-lane)
- [Step 1: Foundations](#step-1-foundations)
- [Step 2: 3D basics](#step-2-3d-basics)
- [Step 3: Your lane](#step-3-your-lane)
- [Step 4: XR skills](#step-4-xr-skills)
- [Step 5: Performance](#step-5-performance)
- [Step 6: Specialise](#step-6-specialise)
- [Step 7: Show your work](#step-7-show-your-work)
- [No headset? Start anyway](#no-headset-start-anyway)
- [Mistakes that cost months](#mistakes-that-cost-months)

## What is XR?

![AR, MR and VR on one line from reality to a virtual world](docs/spectrum.svg)

XR covers all of them. The skills overlap heavily, so you don't have to choose between AR and VR at the start.

It also helps to see what sits under your code:

![Your app, engine, standard, runtime and device](docs/stack.svg)

The middle layer is the important one. **WebXR** and **OpenXR** are shared standards, so what you learn on one headset mostly works on the next.

## Choose your lane

| Lane | Choose it if | You write | Good for | The hard part |
|---|---|---|---|---|
| **Web** | You know some JavaScript, or want to share with a link | JavaScript | Product viewers, campaigns, learning tools, demos | Less power, and gaps between browsers |
| **Unity** | You want the most XR examples and tutorials | C# | Games, training, most headset apps | A big tool with many versions |
| **Unreal** | Visual quality comes first | Blueprints, C++ | Film, architecture, high-end PC VR | Heavy, and harder on mobile headsets |
| **Native** | You want one platform's newest features | Swift or Kotlin | Vision Pro, Android XR, phone AR | Doesn't move to other platforms |

**Can't decide?** Take the web lane. There is nothing to install, and you'll have something running today.

**One warning for web:** as of December 2026, [Safari on iPhone doesn't support WebXR AR](https://caniuse.com/wf-webxr-ar). Apple Vision Pro supports the VR mode. On iPhones, use [AR Quick Look](https://developer.apple.com/augmented-reality/quick-look/) for placing models.

## Step 1: Foundations

**Learn**
- One language well: JavaScript for web, C# for Unity
- Git: commit, branch, undo
- Vectors, angles, and what a quaternion is *for*. You don't need to derive it

**Build:** a page or small program where something follows the mouse smoothly.

**Ready when** you can explain why movement must be multiplied by the time since the last frame.

## Step 2: 3D basics

**Learn**
- Scene, camera, mesh, material, light
- Parent and child objects
- glTF, the standard file for 3D models
- Basic Blender: open, scale, clean up, export

**Build:** a room made of simple shapes, with one downloaded model at its correct real size.

**Ready when** you can answer: why is my model black? Why is it huge? Why is it facing the wrong way?

**Use:** [three.js manual](https://threejs.org/manual/), [Blender](https://www.blender.org), [Khronos sample models](https://github.com/KhronosGroup/glTF-Sample-Assets)

## Step 3: Your lane

Pick one. Finish its project before opening another.

<details open><summary><b>Web</b></summary>

1. [three.js manual](https://threejs.org/manual/), or [A-Frame](https://aframe.io/docs/) if you prefer HTML
2. [WebXR samples](https://immersive-web.github.io/webxr-samples/), then [WebXR on MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebXR_Device_API)
3. [pmndrs/xr](https://github.com/pmndrs/xr) if you use React

**Build:** a page that places a plant on your real floor.
</details>

<details><summary><b>Unity</b></summary>

1. [Unity Learn](https://learn.unity.com)
2. [XR Interaction Toolkit](https://docs.unity3d.com/Packages/com.unity.xr.interaction.toolkit@3.0/manual/index.html) for headsets
3. [AR Foundation](https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@6.0/manual/index.html) for phones

**Build:** a table with four objects you can pick up, throw and reset.
</details>

<details><summary><b>Unreal</b></summary>

1. Start from the engine's VR template
2. [XR development in Unreal](https://dev.epicgames.com/documentation/en-us/unreal-engine/developing-for-xr-experiences-in-unreal-engine)

**Build:** a small gallery you can teleport around.
</details>

<details><summary><b>Native</b></summary>

- Apple: [visionOS](https://developer.apple.com/visionos/) and [ARKit](https://developer.apple.com/augmented-reality/arkit/)
- Google: [Android XR](https://developer.android.com/develop/xr) and [ARCore](https://developers.google.com/ar)
- Engine makers: [OpenXR](https://www.khronos.org/openxr/)

**Build:** one window plus one 3D object that react to each other.
</details>

Also worth knowing: [Godot XR](https://docs.godotengine.org/en/stable/tutorials/xr/index.html) (free, open source), [Babylon.js](https://doc.babylonjs.com/features/featuresDeepDive/webXR/) and [StereoKit](https://stereokit.net).

## Step 4: XR skills

This is where XR stops being "3D with a headset".

| Skill | Know how to |
|---|---|
| Input | Point, grab, press, and support both hands and controllers |
| Space | Find the floor, place an object and keep it there with an anchor |
| Movement | Teleport, snap turn, and never move the camera yourself |
| Comfort | Choose distances and text sizes that don't tire people |
| Sound | Make sounds come from where things are |
| Failure | Handle lost tracking, refused permission and no floor found |

**Build:** one tiny task done well. For example: water three plants. No menus, no levels.

**Ready when** someone who has never worn a headset finishes your task without help.

## Step 5: Performance

At 72 frames per second you have **13.9 ms** for everything, for both eyes. At 90 it is 11.1 ms.

Starting limits for a standalone headset, from [Meta's Quest 3 and Quest 2 comparison](https://developers.meta.com/vr/resources/device-optimization-comparison/):

| | Quest 2 | Quest 3 |
|---|---|---|
| Draw calls per frame | under 100 | under 200 |
| Triangles per frame | under 750,000 | under 1.5 million |

Other Meta pages give higher ranges for simple scenes, so treat these as a safe start and measure your own.

**Fix in this order:** fewer draw calls, smaller textures, less transparency, simpler shadows, fewer triangles.

**Build:** take your step 4 project and halve its frame time. Write down each change and what it saved.

**Ready when** you measure before you optimise.

## Step 6: Specialise

| Path | Study | Start with |
|---|---|---|
| Computer vision | tracking, face and hand landmarks, mapping | [MediaPipe](https://ai.google.dev/edge/mediapipe/solutions/vision/face_landmarker), [OpenCV](https://opencv.org) |
| Capturing reality | photogrammetry, Gaussian splats | [COLMAP](https://colmap.github.io), [Nerfstudio](https://docs.nerf.studio) |
| Graphics | shaders, lighting | [The Book of Shaders](https://thebookofshaders.com), [LearnOpenGL](https://learnopengl.com) |
| Interaction design | comfort, accessibility, testing | [Apple](https://developer.apple.com/design/human-interface-guidelines/spatial-layout), [Android XR](https://developer.android.com/design/ui/xr) |
| Multiplayer | syncing, voice, avatars, safety | your engine's networking guide |
| Social AR | face and world effects | [Lens Studio](https://developers.snap.com/lens-studio/home) |

## Step 7: Show your work

- **Three finished projects** beat ten started ones.
- Record a **30-second video** for each. Most people who look won't have a headset.
- In the README, say what it does, how to run it, what was hard, and what doesn't work yet.
- Show one project where you **measured and improved** something.

Ideas, from small to large: AR business card, room measuring tool, VR drum kit, furniture preview, hand-tracked puzzle, museum guide, safety training scene, shared whiteboard.

## No headset? Start anyway

- **Web:** Meta's [Immersive Web Emulator](https://github.com/meta-quest/immersive-web-emulator) is a browser extension that pretends to be a headset.
- **Unity:** the XR Interaction Toolkit includes a device simulator.
- **AR:** a recent Android phone is enough for WebXR and ARCore.
- Borrow a headset before you call it finished. Scale, comfort and text size can't be judged on a monitor.

## Mistakes that cost months

1. Learning Unity, Unreal and WebXR at the same time.
2. Starting with a multiplayer world.
3. Watching tutorials without closing them and rebuilding from memory.
4. Testing on the device only at the end.
5. Copying a flat interface into 3D and calling it spatial.
6. Buying models before checking their licence.

## Keep up

[Immersive Web](https://immersiveweb.dev) for browser standards, [Khronos](https://www.khronos.org/openxr/) for OpenXR, and the release notes for your engine. Read them monthly, not daily.

## Contributing

Found a dead link or an out-of-date step? Open an issue with the link and what changed.

## Licence

MIT. See [LICENSE](LICENSE). Links and support notes were checked in December 2026.
