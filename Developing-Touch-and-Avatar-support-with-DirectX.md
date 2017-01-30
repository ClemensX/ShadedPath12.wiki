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

...to be continued