# Where do I start with AR and VR?

![Seven steps, from foundations to showing your work](docs/how.jpg)

This is a path from "I've seen a headset once" to "I can build and share an AR or VR app". It tells you what to learn, in what order, what to build and which jobs use it. You don't need a headset to begin.

## Start here

| You are | Your first three steps |
|---|---|
| **A student** | 1. Try [Furniture in AR](https://chhavi-gg.github.io/ar-furniture-configurator/) on your phone or computer<br>2. Do step 1 of [three.js, Step by Step](https://chhavi-gg.github.io/threejs-step-by-step/)<br>3. Change one of the [Ten WebXR Projects](https://chhavi-gg.github.io/ten-webxr-projects/) |
| **Working in tech** | 1. [WebXR Lessons](https://chhavi-gg.github.io/webxr-lessons/), if you know JavaScript<br>2. [Choose your lane](#choose-your-lane): web, Unity, Unreal or native<br>3. Build one small thing for your own field |
| **Not technical, or a designer** | 1. Try [Glasses Try-On](https://chhavi-gg.github.io/glasses-try-on-ar/) and [Portal Worlds](https://chhavi-gg.github.io/ar-portal-worlds/)<br>2. Read the [XR Design Guide](https://github.com/chhavi-gg/xr-ux-design-guide), no code<br>3. Draw one idea on paper and test it on a friend |

**On this page:** [What is XR?](#what-is-xr) · [Why care?](#why-should-i-care) · [See it](#what-does-it-look-like) · [Roadmap](#the-roadmap) · [No headset?](#no-headset-start-anyway) · [Project ideas](#what-can-i-build) · [Jobs](#which-jobs-use-this) · [What next](#what-next)

## What is XR?

- **AR** adds things to your real room. You point your phone at the floor and see a sofa there.
- **VR** replaces your room. You put on a headset and stand somewhere else.
- **MR** is in between: digital things that know where your walls and table are.

**XR** is the short name for all of them. The skills overlap heavily, so you don't have to choose at the start.

![AR, MR and VR on one line from reality to a virtual world](docs/spectrum.svg)

## Why should I care?

- **Glasses are bringing it to more people.** Shipments of XR headsets and glasses rose [35.3% in a year](https://www.idc.com/resource-center/blog/smart-glasses-growth-cools-to-35-as-meta-doubles-down-on-distribution/) in the second quarter of 2026, and most were glasses. (IDC)
- **More growth is expected.** IDC forecasts [26.3% more units in 2026 and 40.5% more in 2027](https://www.idc.com/resource-center/blog/smart-glasses-growth-cools-to-35-as-meta-doubles-down-on-distribution/).
- **It can teach faster.** In a PwC study, people trained in VR finished [up to four times faster](https://www.cornerstoneondemand.com/resources/article/vr-soft-skills-training-study/) than in a classroom. It was one company and one course, so treat it as a hint, not a rule.

**The other side:** this is a smaller field than AI or cloud, and most of those glasses have [no display at all](https://www.idc.com/resource-center/blog/smart-glasses-growth-cools-to-35-as-meta-doubles-down-on-distribution/). Learn skills that also work elsewhere: 3D, JavaScript, Unity, design.

## What does it look like?

All of these open in your browser.

| Open this | The idea behind it |
|---|---|
| [Furniture in AR](https://chhavi-gg.github.io/ar-furniture-configurator/) | See a product at real size before you buy |
| [Glasses Try-On](https://chhavi-gg.github.io/glasses-try-on-ar/) | Put something on a moving face |
| [Portal Worlds](https://chhavi-gg.github.io/ar-portal-worlds/) | Step from your room into another place |
| [Hand Tracking](https://chhavi-gg.github.io/hand-tracking-playground/) | Use your hands with no controller |
| [Physics Game](https://chhavi-gg.github.io/xr-physics-sandbox/) | Learn by doing, in 18 small steps |
| [Cyberattack Globe](https://chhavi-gg.github.io/cyber-attack-globe/) | Turn a list of facts into something you explore |

## The roadmap

About six months at five hours a week. The times are estimates. Everything here can be learnt free.

| Step | You learn | Time | Use |
|---|---|---|---|
| 1 | Foundations: one language, Git, a little maths | 4 weeks | [XR Maths](https://github.com/chhavi-gg/xr-math-visualized) |
| 2 | 3D basics | 4 weeks | [three.js, Step by Step](https://chhavi-gg.github.io/threejs-step-by-step/) |
| 3 | Your lane: web, Unity, Unreal or native | 4 to 6 weeks | [WebXR Lessons](https://chhavi-gg.github.io/webxr-lessons/) for web |
| 4 | What makes XR different | 3 weeks | [XR Design Guide](https://github.com/chhavi-gg/xr-ux-design-guide) |
| 5 | Keep it fast | 2 weeks | Your own project |
| 6 | Specialise | 4 weeks | [XR Toolkit](https://github.com/chhavi-gg/awesome-xr-toolkit) |
| 7 | Show your work | 1 week | GitHub and a short video |

### Choose your lane

| Lane | Choose it if | You write | Good for | The hard part |
|---|---|---|---|---|
| **Web** | You know some JavaScript, or want to share with a link | JavaScript | Product viewers, campaigns, learning tools, demos | Less power, and gaps between browsers |
| **Unity** | You want the most XR examples and tutorials | C# | Games, training, most headset apps | A big tool with many versions |
| **Unreal** | Visual quality comes first | Blueprints, C++ | Film, architecture, high-end PC VR | Heavy, and harder on mobile headsets |
| **Native** | You want one platform's newest features | Swift or Kotlin | Vision Pro, Android XR, phone AR | Doesn't move to other platforms |

**Can't decide?** Take the web lane. There is nothing to install, and you'll have something running today.

**One warning for web:** as of December 2026, [Safari on iPhone doesn't support WebXR AR](https://caniuse.com/wf-webxr-ar). Apple Vision Pro supports the VR mode. On iPhones, use [AR Quick Look](https://developer.apple.com/augmented-reality/quick-look/) for placing models.

It also helps to see what sits under your code:

![Your app, engine, standard, runtime and device](docs/stack.svg)

The middle layer is the important one. **WebXR** and **OpenXR** are shared standards, so what you learn on one headset mostly works on the next.

### Step 1: Foundations

**Learn**
- One language well: JavaScript for web, C# for Unity
- Git: commit, branch, undo
- Vectors, angles, and what a quaternion is *for*. You don't need to derive it

**Build:** a page or small program where something follows the mouse smoothly.

**Ready when** you can explain why movement must be multiplied by the time since the last frame.

### Step 2: 3D basics

**Learn**
- Scene, camera, mesh, material, light
- Parent and child objects
- glTF, the standard file for 3D models
- Basic Blender: open, scale, clean up, export

**Build:** a room made of simple shapes, with one downloaded model at its correct real size.

**Ready when** you can answer: why is my model black? Why is it huge? Why is it facing the wrong way?

**Use:** [three.js manual](https://threejs.org/manual/), [Blender](https://www.blender.org), [Khronos sample models](https://github.com/KhronosGroup/glTF-Sample-Assets)

### Step 3: Your lane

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

### Step 4: XR skills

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

### Step 5: Performance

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

### Step 6: Specialise

| Path | Study | Start with |
|---|---|---|
| Computer vision | tracking, face and hand landmarks, mapping | [MediaPipe](https://ai.google.dev/edge/mediapipe/solutions/vision/face_landmarker), [OpenCV](https://opencv.org) |
| Capturing reality | photogrammetry, Gaussian splats | [COLMAP](https://colmap.github.io), [Nerfstudio](https://docs.nerf.studio) |
| Graphics | shaders, lighting | [The Book of Shaders](https://thebookofshaders.com), [LearnOpenGL](https://learnopengl.com) |
| Interaction design | comfort, accessibility, testing | [Apple](https://developer.apple.com/design/human-interface-guidelines/spatial-layout), [Android XR](https://developer.android.com/design/ui/xr) |
| Multiplayer | syncing, voice, avatars, safety | your engine's networking guide |
| Social AR | face and world effects | [Lens Studio](https://developers.snap.com/lens-studio/home) |

### Step 7: Show your work

- **Three finished projects** beat ten started ones.
- Record a **30-second video** for each. Most people who look won't have a headset.
- In the README, say what it does, how to run it, what was hard, and what doesn't work yet.
- Show one project where you **measured and improved** something.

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

## What can I build?

| Level | Ideas |
|---|---|
| **Easy** (a weekend) | An AR business card. A room measuring tool. A planet that sits on your table. |
| **Medium** (2 to 4 weeks) | A VR drum kit. A furniture preview for one local shop. A museum guide for five objects. |
| **Advanced** (a month or more) | A safety training scene that scores the learner. A hand-tracked puzzle. A shared whiteboard for two people. |

Need starting code? [Ten WebXR Projects](https://github.com/chhavi-gg/ten-webxr-projects) for headsets and browsers, [WebAR Starter](https://github.com/chhavi-gg/webar-starter) for phones.

## Which jobs use this?

| Role | What the work is | Show this |
|---|---|---|
| **XR developer** | Builds apps in Unity, Unreal or on the web | Three finished projects, each with a 30-second video |
| **AR creator** | Makes face and world effects for brands | A set of published effects |
| **3D artist** | Makes models that look good and run fast | One model, before and after you made it lighter |
| **XR designer** | Decides where things go and how people use them | A tested idea: what confused people, what you changed |
| **Learning or training designer** | Turns a task into something people practise | One short training scene with a clear goal |

**Where they work:** games, training, shops, architecture, museums, health and marketing studios.

**Search for:** "XR developer", "Unity developer", "AR creator", "3D web developer", "immersive learning", for example on [LinkedIn Jobs](https://www.linkedin.com/jobs/). Fewer adverts say "XR" than you'd expect, so search for Unity and three.js too.

## What next?

**Free courses:** [Unity VR Development](https://learn.unity.com/pathway/vr-development), [three.js manual](https://threejs.org/manual/), [official WebXR samples](https://immersive-web.github.io/webxr-samples/), [Lens Studio guides](https://docs.lensstudio.com/) for social AR.

**People to learn with:** [Bharat XR](https://bharatxr.co), [three.js forum](https://discourse.threejs.org/), [Immersive Web](https://immersiveweb.dev/). For the industry side, [Augmented World Expo](https://www.awexr.com/).

**Keep up:** [Khronos](https://www.khronos.org/openxr/) for OpenXR, and the release notes for your engine. Read them monthly, not daily.

**Add AI to it:** [the AI path](https://github.com/chhavi-gg/agentic-ai-learning-path). **Put a server behind it:** [the cloud path](https://github.com/chhavi-gg/cloud-learning-path).

## Contributing

Found a dead link or an out-of-date step? Open an issue with the link and what changed.

## Licence

MIT. See [LICENSE](LICENSE). Links and numbers were checked in December 2026.
