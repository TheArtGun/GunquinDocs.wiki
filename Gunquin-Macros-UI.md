Special thanks to [DillonGoo](https://twitter.com/DillonGoo) for creating the custom UI!
# Overlay Settings
## Show Overlays
Enables and disables the viewport UI, this toggles the Armature and light UI leaving only what's seen in renders. 

![image](https://user-images.githubusercontent.com/46326918/202788871-c3d61d7a-6273-44fe-8a3b-21781e0bd7a3.png)
## Silhouette Mode
Turns the model black- this only works in pose mode.
![image](https://user-images.githubusercontent.com/46326918/202789174-b7050fc7-657c-4343-8e77-2613763a502e.png)

![570c8219d282be984e2aa56acae25435](https://user-images.githubusercontent.com/46326918/202789067-fd2174ce-0cc7-43db-a1b4-8f1fec1f17e8.gif)

# Camera Settings
## Focal Length and Sensor Width
These essentially do the same thing and effect the Field of View (How large the view angle is).

![c2f7fad98b33ded348b8d7b37155ccba](https://user-images.githubusercontent.com/46326918/202790106-70b8a5f9-94d0-433b-9966-60931a0bdbda.gif)

## Shift XY
Shift X/Y allows you to pan the camera without changing perspective. Another way to think about it would be changing the location of a 1 point perspective ruler. It allows you to move the camera without changing the perspective of the character.

![4dfac9ab959cdfa347d0a878e1c975a8](https://user-images.githubusercontent.com/46326918/202816890-9c503b0c-29e3-4418-a05a-82ca63ea2c5e.gif)


## Show Thirds, Darken Outside View
Shows the thirds composition guide, and the slider darkens the view outside of the camera so you can isolate what will be in the final render.

![63ead9aecb43fde41a3299abd61bb1f7](https://user-images.githubusercontent.com/46326918/202790201-9b3b784c-a8bd-4244-8908-4d6bb41686a8.gif)

## Depth of Field
Blurs close and far objects
### Object
Allows you to choose an object to control the distance at which the camera is in focus - for more advanced users

![SWISH](https://user-images.githubusercontent.com/46326918/202791971-9dda593c-946f-4f4b-9410-22761c7ca219.gif)

### Distance
Manual focus distance control
The distance can also be visually adjusted with the Cross visual coming from the camera

![6da5b02581de8f285a559cbe70602a10](https://user-images.githubusercontent.com/46326918/202791529-cb08f4ab-b6a3-436f-955e-d4d2ece83f3c.gif)
### F-Stop
Blur amount - the lower the number the more blur is applied

![402140f063a38aeaa6e6b300305764f8](https://user-images.githubusercontent.com/46326918/202792816-350d75af-2d94-49f5-8de4-ee95666646ab.gif)

## Camera Follows View
When the camera is selected, it will follow the viewport navigation. Normally, using any viewport navigation will exit from the camera. With this option checked, the camera will stay with navigation.

![Cmera](https://user-images.githubusercontent.com/46326918/202793238-9af0326f-97bf-45a6-890e-5881729bace5.gif)

# Render Settings
## Engine 
Switches between Cycles and Eevee

![image](https://user-images.githubusercontent.com/46326918/202813638-b566a10b-b4a9-445a-8f82-aede40794f7d.png)

## Resolution X/Y
Changes the Pixel size of the rendered image and aspect ratio of the camera

![e43b3ba9f6f03345aca76d2aff0e03ab](https://user-images.githubusercontent.com/46326918/202800952-f5463187-7294-41d8-9de6-9d26916af901.gif)

## Render Samples
Changes the Render quality- More samples means longer but more accurate renders. 32 should be fine for the default scene and shouldn't need adjusting.

## Denoise Viewport Rendering
Denoising in the viewport rendering can cause it to be slow, if you have a worse GPU, consider turning this off to help performance. Even if it looks noisy, the render will still use denoising and look okay.

## Simplify Viewport
The meshes have very high polycounts with all the sculpting/subdivision visible, it's recommended to keep this off for better performance while posing.
Once you've completed posing, or would like to see how the muscle look in high definition, turning this off will produce a nice result for study.

## View Type
Changes between the standard non-shaded viewport and other view modes, including material and rendered.

![e4f8cccd6e396070268db5fed12c26fe](https://user-images.githubusercontent.com/46326918/202801591-29c901b9-6e02-4804-af3b-13c4814fc53d.gif)

## Transparent Background, Background Color
Transparent Toggle will allow you to render a transparent background instead of a solid color. 
The Background color will still affect bounce light even if transparency is turned on.

![723b58331b85a8b0f3c5ac396a4b8795](https://user-images.githubusercontent.com/46326918/202801790-2f8c4e51-ca91-4dd7-8b51-18f31fe8295a.gif)

## Render Button/Saving
Clicking this button will render out your image, by default this may replace your 3D viewport with the image viewer. 
You can swap to the rendering tab to help make your life a bit easier, otherwise you can switch back to the main 3D view by clicking the Top-Left corner of the screen and selecting "3D View" **after saving your file**.
To save your file, find the "Image" tab, and click "Save As" You can then name your file and choose where to save it

![image](https://user-images.githubusercontent.com/46326918/202802327-4e1a09f2-b520-4fdf-8d36-37c489316132.png)

To return to the 3D View, click the icon on the far left.

![image](https://user-images.githubusercontent.com/46326918/202802428-3468fc33-4072-488a-8240-e570b04e6516.png)

### Rendering Tab
Alternatively, you can go to the Rendering workspace tab (located on the very top of the Blender Program) where both the 3D view and the image window are open by default. This tab has the armature(posing object) hidden so you can focus on camera and lighting.

![image](https://user-images.githubusercontent.com/46326918/202802730-e8e60930-220d-480e-b1a0-17564a51f44b.png)


# Rig Settings

These are only available if you have the rig selected!

![image](https://user-images.githubusercontent.com/46326918/202803047-fab24faf-64a8-4a16-8421-96d343c55e28.png)

## Switching between Skeleton, Muscle, and Soft.
This allows you to view different "levels" of the model. 

![934a5958655bd07632e92bc8b88f85e4](https://user-images.githubusercontent.com/46326918/202803402-fb396a38-c312-4cfb-9530-568c2212fa06.gif)

## Switching the Head
There are 4 heads available, the Skeleton, a couple faces, and a Reference Head that has no features.

![1888b86b2a72916cb92d28c13b6c8d18](https://user-images.githubusercontent.com/46326918/202803702-91b5deae-fdc1-4e0b-b35e-601558a103bb.gif)

## Body Sliders

There are a number of sliders, which change the proportions and features of the Gunquin.
Some of the sliders don't affect the Muscular version of the character, but effect the Soft version. The Muscular version doesn't feature any fat deposits (aside from the Breasts) and as such, features that rely on fat such as stomach size are not affected. 

![c2f7fad98b33ded348b8d7b37155ccba](https://user-images.githubusercontent.com/46326918/202810469-f6d575a8-c820-48d4-b043-429b11ca2bac.gif)

The Arm Length, Leg Length, Hand Size, and Foot Size sliders can cause issues with IK/FK snapping. It should mostly work but things might be offset slightly due to the large number of transformations that are happening on abnormal scales. This was the closest I could get it!

