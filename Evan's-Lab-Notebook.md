# Week of 6/12

# 6/07-9/2017
* Refactored and re-organized code to be maintainable and readable 
* Watched many lectures and learned about Kalman Filtering 
* Worked on implementing Kalman Filtering into project
* Investigated using different colliders for realistic fabric simulation using Unity Clothing Simulation 
> Did you still want to talk about Kalman filtering at some point?

# 6/06/2017
* Started working on solution for "Jittering" of hat/dress
* Added scaling for hat and dress

# 6/05/2017
* Got face tracking data working
* Now hat rotates accurately with head
* Added dress which rotates with body 
* Started testing simulated clothing on the dress.  The result is the stuff of nightmares

# 6/02/2017
* Got accurate coordinate mapping working
* hat now justifies to body's head

# 6/01/2017
Can finally access kinect body data, working on coordinate mapping to "project" 3D coordinates in a 2D context in order to accurately map 3D Models to the 2D color view
* My body and head are detected sometimes but the position is till zeroed out for some reason.  May be that the frame
is disposed of too early sometimes?  Need to hunt down this bug



# 5/31/2017
* Resolved C# reference problems, was due to needing another unity plugin import, found in readme.txt included w/ Kinect plugin files
* Can now access face tracking portion of the kinect API in unity
* If we want to access kinect gestures, we also must import the gestures plugin (same location as face tracking plugin)
* Watched Microsoft Kinect Programming modules, getting a grasp on Kinect Objects and Classes and how they work together
* It's very Verbose

# 5/30/2017
* Development Environment Woes
* Can't access Face tracking portion of the API (necessary for getting Pitch, Yaw, Roll, etc from head)
* Emailed Microsoft's "Most Valuable Professional" and prolific Kinect Expert Vangos Pterneas 
* He said I must be targeting the wrong version of .NET, need .NET  4.5+
* Find out Unity doesn't yet support .NET 4.5
* Find out Unity Beta (5.61f1) does, When installing the Beta, the installer informed me that Unity WebGL player was unable to install correctly 
* Install Unity Beta 
* Still doesn't work
* Created C# stand-alone application 
* Still can't access face tracking, or any part of the SDK from the standalone application
* I must be missing some preference or setting in either Unity or Visual Studio.  Need to learn more about C# references
* I was able to find 1-2 people on Google and Stack overflow with a similar issue but it was never resolved
* The issue is reproducible on Lucy's Windows Surface 2
* I will be curious to see if the issue persists on the newly ordered Windows Machine
* Tomorrow I will try and see if I can find an older version of the Kinect v2 SDK that doesn't have this issue
* Will email Vangos Pterneas about further thoughts on the issue 

# 5/26/2017
* Got hat model to justify position based off of skeleton tracking, "sort of" follows your head

# 5/25/2017 
* Installed Kinect v2 SDK, Installed Unity3D Kinect Plugin, successfully ran Unity w/ Kinect Demo 