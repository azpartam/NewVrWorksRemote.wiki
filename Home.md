## **IMPORTANT - How to use & Pitfalls:**


If MultiRes is enabled SPS is automatically disabled ( no matter what setting you have - you can check it in sceneview.cpp comment “// Disable SPS if MultiRes is enabled”


If you want to use **Multires** you have to have it checked in the project settings; You cannot modify it in the console; 
To actually use the feature call console command vr.MultiResRendering = 0 -3 
0: off (default)
1: conservative (saves 28% pixels)
2: balanced (saves 42% pixels)
3: aggressive (saves 60% pixels)

To use **LMS** you need to have both multires and LMS turned on in the project settings;  
Also use vr.LensMatchedShadingRendering 1 to enable. (internally only the conservative version was implemented - so when comparing with multires, make sure you compare with multires 1).

You should be able to combine these with instanced stereo. I did not look into what happens if you enable instanced stereo and SPS at the same time, since I want to focus more on the other options. 

To enable **SPS** (make sure LMS and multires are off) , and SPS is checked in the project settings. 
Use vr.SinglePassStereoRendering =1; 

**SLI:**

Make sure you have your cards connected through sli, and that everything checks out in the Nvidia control panel.
Use vr.MGPU =1 to enable. No project setting option. 
You **must** have stereo on for this to work. 


### **Known Issues:**

My test scene: I tried a simple scene created from the FirstPersonShooter template. In order to make the scene expensive I added a bunch of particles from the starter content. 

**Oculus:**
* Did **not** try SLI so don’t know if it works. Let me know if you try it.
* With deferred rendering all valid combinations of the options(see above) seem to work. If you encounter issues, please share.
* With Forward SPS has some issues with shadows on the right eye. 

**Vive:**
* No crashes with SPS, MultiRes LMS  using deferred. If you encounter issues, please share.
* No crashes with any options using forward rendering. If you encounter issues, please share.
* With SLI enabled GPU particles work only on right eye;
* When using SLI, the slate flush always is displayed as starting with a delay in the gpuprofile view. This issue has been in 4.14 and 4.12 version as well. 

**Other notes:**
* The editor is sometimes freezing for few frames. Don’t spam it and it will recover. 
* In a private project in which I also had substance and renderdoc enabled I experienced issues with the GPU profile giving me huge timings for the prepass. However while using the stat command stat SceneRendering I would actually get an expected value for prepass.  I was comparing the values against the same levels run in a 4.14 version of the private project. In another level in the basepass also displays one of the textures to take a huge amount of time. It was not consistent which texture would take time. That’s why I would like you to share your experiences with it, so I can narrow down on the issues faster.

I leave the integration of substance and renderdoc out of the shared repo since I’ve only been testing it for a few days and seems like it might have introduced new bugs. 









