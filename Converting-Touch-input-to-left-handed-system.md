Oculus gave us a great example on how to use touch in C++ native code in their Mirror.cpp example from Avatar SDK.

It covers most things you want to know about. Initializing, downloading asset data, displaying and animating all the avatar parts. Avatar parts are the avatar itself, including accessory assets like glasses and clothes. And most importantly displaying the touch controllers and hands. Controllers and Hands are animated, that means you get animation data sent to your application that can be used to correctly animate your view according to current movement and button user of the touch controllers.

This is all fine. And, as the API documentation usually is only a one-liner for each method is really needed to understand what needs to be done to support touch.

Only problem is that we only get the Mirror example as an OpenGL application. Developers wanting to do this for DirectX have to change several details. For me it was a lengthy process until I got everything right, so I wanted to describe the necessary steps here in order to help other developers do the same.

Unlike the Mirror example I didn't write a stand-alone avatar example, but wrote the touch support code for my DirectX 12 Rift engine. As the engine is a lot more code than the mirror example it might be more difficult to analyize the code than for the OpenGL example. This is why I describe the process here - hopefully good enough so that every DirectX developer can more easily develop touch support in his code.