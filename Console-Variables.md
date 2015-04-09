GZ3Doom adds several console variables, in addition to the standard ones provided by [zdoom](http://zdoom.org/wiki/CVARs) and gzdoom.

## Console Variables Specific to GZ3Doom:


| CVAR         | Type     | Default Value | Units | Description |
| -------------|----------|-------|---------------|-------------|
| vr_device    | Int  | 2     |               | 1 for DK1, 2 for DK2, automatically detected if present |
| vr_hud_scale | Float    | 0.4   | screen widths | menu/message size |
| vr_ipd       | Float    | 0.062 | meters        | distance between player's eyes, used for stereo 3D, read from Rift SDK, if available |
| vr_lowpersist | Bool | true | | Uses "low persistence" mode on the Oculus Rift DK2 |
| vr_mode      | Int | 0 | | Chooses various [[stereoscopic modes|Stereoscopic-Modes-for-GZ3Doom-(vr_mode)]] |
| vr_player_height_meters | Float | 1.75f | meters | Player's height. read from Rift SDK, if available |
| vr_rift_aspect | Float | 0.8 |  | Used for stereo 3D |
| vr_rift_fov  | Float | 117.4f | degrees | |
| vr_screendist | | |
| vr_sprite_scale | Float | 0.4 | screen widths | weapon size |
| vr_swap      | Bool | false | | |
| vr_view_yoffset | Float | 4.0 | MAP UNITS | raises your head to be closer to soldier height |
| vr_weapon_height | Float | 0.0 | | Used for oculus rift |
| vr_weapondist | Float | 0.6 | METERS | |

