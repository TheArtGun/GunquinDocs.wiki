# Rig Layers
The Rig Layer panel tells you which bones are visible. 
At least one layer must be selected at any given time, you can click and hold to remove or add multiple layers. 
At times, the panel will jump up or down if you have bones selected while doing this. Certain bones have specific options that also appear in the options and therefore move the layers panel around. It's annoying but hard to avoid.

![613937548f2b8477144483c376f7f5b8](https://user-images.githubusercontent.com/46326918/202813901-73e37ec1-00c3-469b-91aa-ed6ff95bbd3f.gif)

The Rightmost panel where all these UI options are can get a bit messy, you can collapse the options to make your life a little more organized

![image](https://user-images.githubusercontent.com/46326918/202814160-b99fbf7c-5e79-47e7-87a9-89ee49cf86a0.png)

## Pose Mode
You can only move bones to pose the character while you are in pose mode.
To enter pose mode, click on the top left dropdown and select "pose"
You can also press "Cntrl+Tab" in order to enter (or exit) pose mode.

![image](https://user-images.githubusercontent.com/46326918/202815042-458ab1a3-14e9-4b7b-97b0-78f2102f8a23.png)

## Rig Main Properties 
The rig main properties show options specific to the controller/bone you have selected.

![image](https://user-images.githubusercontent.com/46326918/202815245-7f0cac03-d36d-4942-ab6d-96d6070a3d4e.png)

There are several types of properties. The main ones are IK/FK sliders and switches, "X Follow" sliders, and IK parent switches.

### IK/FK, Sliders and Snapping

There are two ways to control arms and legs, IK or FK.

IK(Inverse Kinematics) works by having two 'floating' points in space, and it'll rotate the limb so it automatically starts at point 1 and ends at point 2. This lets you move, for example, the hand, and the elbow will automatically position itself so the arm bends correctly. This lets us position the hand freely, or attach it to other parts of the body like the leg, and when we move the leg, the hand and arm will move correctly with it.

![IK](https://user-images.githubusercontent.com/46326918/202815617-47d3316a-b704-4cb4-a8f0-f1e88a159dce.gif)

FK (Forward Kinematics) works by hierarchical rotation. Rotating the upper arm will rotate the forearm and the hand with it, rotating the forearm rotates the hand, but doesn't affect the upper arm etc. This mode may feel stiffer than IK but it allows for arcing motion very well, making it ideal for arms during walk cycles or jumping in animation where the arms are free floating and have no specific purpose (not grabbing or reaching for anything specific)

![FK](https://user-images.githubusercontent.com/46326918/202815814-7aa5d7fd-6e22-4d71-b72d-58a838c19730.gif)

You can switch between these two modes with sliders. The slider will appear with (almost) any of the arm or leg bones selected. They won't appear if you have fingers or toes selected as those have their own controls.

The slider will directly blend from the IK position to the FK position

![21435c85fbbaed0defc366ffa2f1431b](https://user-images.githubusercontent.com/46326918/202816229-850a2380-1a93-4f18-b5ff-00453e62987b.gif)

To avoid this, you can "snap" the FK to the IK position, or the IK to the FK Position.

![IK to FK](https://user-images.githubusercontent.com/46326918/202816268-6d82b29e-4a2f-477e-ad9b-98b4130ab8cf.gif)

IK to FK

![FK to IK](https://user-images.githubusercontent.com/46326918/202816276-2cff80ba-fcc9-4a13-8009-59b5185ca2a9.gif)

FK to IK

NOTE : These can break slightly with the arm length and leg length, hand size and foot size sliders. It mostly works, but can be slightly off due to the way it copies scale while snapping.

![e61358dafa0c4f49e1618bee3ac921a8](https://user-images.githubusercontent.com/46326918/202816503-319391d0-bb1e-410f-a835-b685dc2d6a22.gif)

While it's slight, there's a bit of a difference. Normally it's perfect, but to allow for character customization I had to break it a bit. 