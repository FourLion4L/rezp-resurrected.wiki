### This will be created automatically by the Mod if there's no main.cfg in rezombieplague to be found. It's gonna look something like this.
```
{
    "server_browser_info": "Re Zombie Plague",
    "sky_name": "blue",
    "global_lighting": "c",
    "nightvision_lighting": "z",
    "roundover_ct_win": false,
    "award_notice": true,
    "chat_prefix": "[RZ]",
    "prepare_time": 20,
    "round_time": 180,
    "warmup_time": 10,
    "default_gamemode": 1000,
    "ammopacks": {
        "enabled": false,
        "join_amount": 100
    },
    "useless_entities": [
        "func_bomb_target",
        "info_bomb_target",
        "info_vip_start",
        "func_vip_safetyzone",
        "func_escapezone",
        "func_hostage_rescue",
        "info_hostage_rescue",
        "hostage_entity",
        "armoury_entity",
        "player_weaponstrip",
        "game_player_equip",
        "env_fog",
        "env_rain",
        "env_snow",
        "monster_scientist",
        "weaponbox"
    ]
}
```
### Going below are explanations of what every property of this config does.

***
**PROPERTY**: `default_gamemode`

_Purpose_: The game mode that's going to happen when no other game modes were picked randomly when countdown reached zero.

Default value: `1000` (P.S.: the first game mode written in "plugins-rezombieplague.ini", so third one of them would be 1002)

***
**PROPERTY**: `sigma`

_Purpose_: Testing brainrot for markdowns

Default value: `rizz`
***
TODO: *do the rest*