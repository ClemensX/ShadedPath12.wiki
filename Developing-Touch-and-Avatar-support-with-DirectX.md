Oculus gave us a great example on how to use touch in C++ native code in their Mirror.cpp example from Avatar SDK.

It covers most things you want to know about. Initializing, downloading asset data, displaying and animating all the avatar parts. Avatar parts are the avatar itself, including accessory assets like glasses and clothes. And most importantly displaying the touch controllers and hands. Controllers and Hands are animated, that means you get animation data sent to your application that can be used to correctly animate your objects according to current movement and button use of the touch controllers.

This is all fine. And, as the API documentation usually is only a one-liner for each method, is really needed to understand what needs to be done to support touch.

Only problem is that we only get the Mirror example as an OpenGL application. Developers wanting to do this for DirectX have to change several details. For me it was a lengthy process until I got everything right, so I wanted to describe the necessary steps here in order to help other developers do the same.

Unlike the Mirror example I didn't write a stand-alone avatar example, but wrote the touch support code for my DirectX 12 Rift engine. As the engine is a lot more code than the mirror example it might be more difficult to analyze the code than for the OpenGL example. This is why I describe the process here - hopefully good enough so that every DirectX developer can more easily develop touch support in his code.

Most of the code can be reviewed in the VR class. Unless I explicitly mention another class you will find the implementation of all the following topics there.

# Loading Assets

The OpenGL Mirror example loads all assets every time you start the app. This is not as bad as it sounds: Apparently the assets get cached somewhere on your local machine. You can test like this: After having run the Mirror app at least one time, you still get all the avatar asset data delivered, even if you disconnect your machine from the internet. However, you get about 2.5 MB mesh data and 26 MB texture data delivered to your app every time you start. Even if that comes from the local machine, it still needs to be consumed properly. 

I decided to save all asset data in binary files and the app can decide if the data should be loaded again or not. 

Texture data is saved in standard .dds files with format RGB24, DXT1 or DXT5. See method writeOVRTexture(). Mesh data is saved in the custom binary format of ShadedPath engine. It is a straightforward format and should be easy to understand if you look at the code in writeOVRMesh().

### Conversion to left-handed, part 1: Vertices and Inverse Bind Poses

We have to deal with a transition from the right handed OpenGL system to the left handed of DirectX. While DirectX is certainly capable of using right-handed orientation also, it is still common to use DirectX for a left-handed system. That is also the case for ShadedPath engine. Of course, if you are Using DirectX with right-handed orientation, just don't use the transformations described here. Also, if your setup differs from mine, you will have to adapt the transformations slightly to accommodate. Shaded Path uses this system: Positive X to the right, positive Y to the top, positive Z into the screen (away from you). HMD and touch controllers will start with a look-at vector of (0, 0, 1) when an application starts and no movement has been applied.

The following is applied before the mesh data read from Oculus is written to disk:
* flip z coordinate of all vertices
* change triangle orientation by swapping 2nd and 3rd index for every triangle in the index buffer.
* computeWorldPose() needs to multiply the parent pose with the one from the child. We need to flip operands compared to the version in Mirror.cpp
* inverse bind poses never need to be recalculated, so they are also stored on disk. But their calculation must be corrected for left handed system: The DirectX code mimics the calculation of bind matrices from Mirror.cpp, except that the resulting matrix is scaled with a z-inverting scale matrix:


`    XMMATRIX fixScale = XMMatrixScaling(1.0f, 1.0f, -1.0f);`  
    `bind = fixScale * bind * fixScale;`

### Conversion to left-handed, part 2: Updating Poses

Maybe you are familiar with keyframe animation: An animated bone structure is defined by specifying the rotations at each joint in certain time intervals. Any intermediate animation between the keyframes is interpolated. Usually it is a lot of work to define and calculate the keyframe rotation data, even more so if multiple animations get mixed together. The good news: for touch controller and hands is you don't need to do that yourself. Oculus will send you updates for every joint in all the bone hierarchies of touch and hand controllers. This has nothing to do with what is happening on your screen or the HMD. As soon as the touch controllers are recognized by the sensors you will get the data.

There is no need to recalculate the rotations according to the parent hierarchy as you would normally need to for keyframe animation. Oculus has this already done. All you need to do is multiply the joint rotation you  get as live data with the inverse bind pose and you get the final position of your bone in model space.

During that process you have to convert for left-handed again:

* computeWorldPose() needs to multiply the parent pose with the one from the child. We need to flip operands compared to the version in Mirror.cpp
* for the final top-level rotation that puts the whole model in world pose we have to modify the rotation quaternion we get from Oculus by negating x and y. See VR.updateAvatar()

