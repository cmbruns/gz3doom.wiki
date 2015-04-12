* Install GZ3Doom 1.8.6_i (or later version) https://github.com/cmbruns/gz3doom/releases
* If you have the Oculus VR service installed, run "Configuration Utility"
  * Click Tools->Rift Display Mode...
    * Select "Extend Desktop to the HMD"
    * Check "DK1 Legacy App Support"
    * Close Rift Display Mode Window
  * Tools->Service->Pause (ONLY FOR GZ3DOOM VERSIONS 1.8.6_k and earlier)
    * Yes, I'm Sure
* Run GZ3Doom. 
    * Use one of the installed Rift startup macros to set everything up just so, on the correct monitor.
* The following command line options can be very useful:
  * "+fullscreen 1" -- launches game in full screen mode (required for Oculus Rift)
  * "+vr_mode 8" -- launch in Oculus Rift mode
  * "+vid_adapter 2" -- uses your second monitor. Use whatever monitor corresponds to your Oculus Rift
  * "-width 1920 -height 1080" -- sets basic video resolution. Use these values for the Rift. Notice these options use a minus "-" rather than a plus "+". (Options with a plus can also be typed at the doom console ("~") at while playing)
  * "-iwad doom -warp 1 1 -skill 3" -- Uses game file "doom.wad" (if you have it), starts in episode 1, level 1, at difficulty 3.

### Troubleshooting:
* If the image judders in the DK2, try setting the DK2 as your primary monitor.
  * Tip: After setting the DK2 as your primary monitor, you can switch back and forth to another primary monitor by switching the DK2 power switch on and off.