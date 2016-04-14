* Install recent display driver version for your video card
* Install the Oculus Rift Runtime version 1.3 https://www.oculus.com/en-us/setup/
* Test the Oculus Rift Home scene in the Oculus Rift to make sure your Rift functions
* On the desktop Oculus app, select (Gear Icon)->Settings->General->Unknown Sources->Enabled
* Install GZ3Doom 1.8.6_d (or later version) https://github.com/cmbruns/gz3doom/releases
* Obtain a .WAD file for the game you want to play (http://zdoom.org/wiki/IWAD), and place the .WAD file in the same folder you installed GZ3Doom to.
* Set your default computer sound output to use the Oculus Rift headset. Start->Control Panel->Sound->Playback->"Headphones Rift Audio"->"Set Default"
* Run GZ3Doom. 
    * Use the installed Rift startup macro to set everything up just so. Start->All Programs->GZ3Doom[version]->"GZ3Doom on Oculus Rift"
* (Optional) Configure a wireless controller using (Doom Menu)->Options->Configure Controls, and play standing up. Consider configuring turning controls using the "snap 45 left" and "snap 45 right" controls, for increased comfort.
* Report problems at https://github.com/cmbruns/gz3doom/issues
* The following command line options can be very useful:
  * "+vr_mode 8" -- launch in Oculus Rift mode
  * "-width 640 -height 480" -- sets basic video resolution. Use these values for the Rift. Notice these options use a minus "-" rather than a plus "+". (Options with a plus can also be typed at the doom console ("~") at while playing)
  * "-iwad doom -warp 1 1 -skill 3" -- Uses game file "doom.wad" (if you have it), starts in episode 1, level 1, at difficulty 3.