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

### Follow 
The "Follow" sliders essentially allow specific FK rotations to ignore their parent. This is primarily for the FK arms and the head.

![c89ca328b785d5759a25645e09f19536](https://user-images.githubusercontent.com/46326918/202817271-c7edd92e-c2f7-497b-91f8-a1b19e17d698.gif)

The left arm and head aren't following the body. 

![2e925cc4cb2fc571416d0b64089646db](https://user-images.githubusercontent.com/46326918/202817401-dc2d1baa-fc4e-4fc9-9c1a-aef544e165e6.gif)

The neck also has a follow control, by default it's at .5 so it blends between the head and the torso.

### Parent Switching
For the arms, legs, and eyes, the IK "Targets" can be attached to different parts of the body. When switching, the location of the hand/foot/eye target should not change, but it will now move with the new parent.

![7d476ffee3330571893ff40f7de58578](https://user-images.githubusercontent.com/46326918/202817811-cf361bfd-a243-45ba-985d-525b622ae77a.gif)

### IK Pole Target Toggle/Usage
The pole target is where the "elbow" or "Knee" will point to (if enabled). It's represented by a red sphere and can be moved and parented like the hand IK target. If not enabled, the big red arrows on the upper arms/thighs can be rotated to control the elbow direction.

![Toggle Pole](https://user-images.githubusercontent.com/46326918/202818121-42241e97-75ea-44f7-9121-cb07d19e0c7b.gif)

## Animating the Properties

The IK/FK slider, the Follows, and the parents can all be keyframed. The information is stored on specific bones, so if you want to modify the keyframes after making them you'll have to select these bones.
The arm and leg settings are stored per limb on the red gears on the body

![image](https://user-images.githubusercontent.com/46326918/202818267-0a212218-5905-4d01-8857-c976b7387974.png)

The head/neck/torso settings are stored on the yellow cube

![image](https://user-images.githubusercontent.com/46326918/202818306-22408299-cb38-429a-bfd2-e0914eb6e526.png)

The eye settings are stored in the green circle in the face

![image](https://user-images.githubusercontent.com/46326918/202818321-af0078ba-6590-4386-93cb-0a256c84f503.png)


## Mirroring the properties/poses

To mirror the properties or the pose, select all the bones you'd like to mirror. Hit control C, and then Control+Shift+V to paste to the opposite side.
Remember, properties are stored on the bones mentioned above so if you want to mirror your IK/FK settings, make sure you select the right bones!

# Rigify Posing Hacks

## Fingers/Toes
Scaling the orange sticks with squares on the end will curl the finger/toe. 

![Finger Bends](https://user-images.githubusercontent.com/46326918/202818628-03cc71c1-a86a-43ee-b77c-1965a6345467.gif)

Moving and rotating the orange boxes on the hands/feet will give the toes/hand some bend and help it feel less stiff in some poses.

![8b53e061ef19bb0f30dc46a2b1902560](https://user-images.githubusercontent.com/46326918/202818727-d3774ec0-5a8a-48e4-8f56-d2fb10d7298e.gif)

## Walking the Feet

Rotating the funny little red arrows on the back of the foot back and forth will keep the toes planted
Rotating these arrows to the side will rock/tilt the foot.

![627366f51e891969f8d45114f5afe0c2](https://user-images.githubusercontent.com/46326918/202818833-25d27017-1a22-46c7-a616-299ae7cf3ec6.gif)

# Pose Library

Make sure you set up the pose library correctly, you can find it on it's own page in this wiki via the index on the top right or by [clicking here](https://github.com/TheArtGun/GunquinDocs/wiki/Pose-Library-Set-Up-(IMPORTANT)) 

## Applying poses
Select a pose from the library, click "select" to select the related bones, and either "Apply" Or "Interactive Blend"
Blend will blend between the current pose and the pose library pose, you can control how much by sliding your mouse left or right and clicking to confirm.
Apply will just swap instantly to the pose. 
If the pose looks odd, make sure you have all the Rig Layers enabled so no bones are being left behind. Pose Library poses will only affect selected and visible bones. 

![Hand Posing](https://user-images.githubusercontent.com/46326918/202824299-6f096d7a-c6f0-491c-8b24-0816eca7c517.gif)

## Mirroring the Pose
Just click the little "Flip" checkbox in the Pose Library panel. This will select and apply poses to the opposite side, or for full-bodied poses it'll mirror everything.

![c43d270397dc57c36573c29d660e23dc](https://user-images.githubusercontent.com/46326918/202824481-cda01951-b391-4c6b-b2e8-b153bbaa4aa5.gif)

## Reset Pose
To reset the pose, use the "RESET_ALL" Pose. This will return the Gunquin to it's default pose. This won't affect the body sliders, only the pose bones.
**It will however reset the poses that change the character's proportions so keep that in mind** 