# Default Lighting
By default, the Gunquin file includes a basic front and back light.

![image](https://user-images.githubusercontent.com/46326918/202820471-aa38d1a0-b044-4c4c-a018-43471f5ece79.png)

(Image taken from the Rendering Workspace Tab)

![c43d270397dc57c36573c29d660e23dc](https://user-images.githubusercontent.com/46326918/202819196-d515ae93-e782-454a-8788-fc0696462b4b.gif)

You can rotate the lights either together or one by one to making some simple variations on the lighting.

# Creating New Lights

![image](https://user-images.githubusercontent.com/46326918/202819368-f5986738-f8f7-49fb-8281-85cc6492d7e2.png)

If you hit "shift+A" it will bring up a creation menu. You can select a light preset from here.

It will create the light wherever your cursor is.

![image](https://user-images.githubusercontent.com/46326918/202819436-5f36b2d2-24cd-43fd-a1a8-a37c80d22476.png)

You can edit the light settings here : 

![image](https://user-images.githubusercontent.com/46326918/202819527-d99f669e-113c-471e-8bbe-62faf9720faf.png)

# Editing Lights

## Strength
The strength of the light is a bit self explanatory, something to note is that if you are switching between a Point light and a Sun or another light type, it uses different units. This is because Suns put even light over the entire virtual space, with no falloff, while other lights have falloff. Just keep this in mind so if you're switching, know you'll need to play with it!

## Angle/Radius
Depending on the light type this slider will say angle or radius. Either way, it effects how soft the shadows are.

It also determines the light’s virtual “size” in reflections.
A larger angle/radius will take longer to render

![image](https://user-images.githubusercontent.com/46326918/202819742-8a77c2fb-44fc-4c6d-92ad-9189f978d63d.png)

## Bounce Settings
Default lights have 1024 bounces or something ridiculously high. We only need 1 or 2. The more bounces, the longer the render and the harder it is to render.

![image](https://user-images.githubusercontent.com/46326918/202819556-286de47a-e76f-4099-8aba-14328373e6d7.png)

Having no bounces can look a bit boring though!

## Cast Shadow
Turning this off means you won't have any shadows being cast- it might help performance but it'll be less realistic and any bounce light will illuminate the inside of meshes such as the skull.
![image](https://user-images.githubusercontent.com/46326918/202820290-3f4244fd-731b-4d9d-a9d3-60a959e00092.png)

