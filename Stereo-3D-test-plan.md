Process for testing correctness of stereoscopic 3D modes

Test each of the 3D Modes:
* Mono (vr_mode 0)
* Anaglyph Green/Magenta (vr_mode 1)
* Anaglyph Red/Cyan (vr_mode 2)
* Anaglyph Blue/Yellow (vr_mode 10)
* Left Eye (vr_mode 5)
* Right Eye (vr_mode 6)
* Quad buffered (vr_mode 7)

In each of these conditions:
* Normal
* Invulnerability Mode (type 'idbeholdv' during doom play)
* Radiation suit (type 'idbeholdr' during doom play)
* Using menus (press ESCAPE etc.)
* With automap shown (TAB)
* With console open (~)
* Across a range of screenblock sizes (+/- during doom play)
* Both full-screen and in-window modes
* Invoking the 3D mode on the command line at startup (include "+vr_mode 7", say, on command line)
* When quad buffered stereo is enabled/disabled (gl_enable_quadbuffered 1/0)
