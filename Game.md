# GPhaseSystem

The gaame uses a `GPhaseSystem` to split the logic into game sections. 

## GPhase Layers

First of all, there are 6 layers (`GPHASE_LAYER`) that represent game states :

```cpp
/// Regroups game logic into game modes or utilities.
enum GPHASE_LAYER : int
{
  /// GPHASE: 0
  SYSTEM_INIT,

  /// GPHASE: 1 - 10
  GAME_INIT,

  /// GPHASE: 11 - 48
  STORY,

  /// GPHASE: 49 - 78
  TITLE,

  /// GPHASE: 79 - 83
  SAVE,

  /// GPHASE: 84 - 88
  MISSION
};
```

Those layers regroup a collection of `GPHASEs` that are related to game functions in their name.

## GPHASEs

A GPHASE is represented by a `GPHASE_ID`, an enum list of all possible game phases, here are the first few phases of the game:

```cpp
/// Game Phases (GPHASE) of the game.
/// Used to layout the game logic and group functions goals.
enum GPHASE_ID : int
{
  DEFAULT = -1,
  SUPER,
  BOOT_INIT,
  AUTOLOAD_MAIN,
  OUT_GAME_MAIN,
  STORY_MAIN,
  GAME_OVER_MENU,
  ENDING_MOVIE,
  GAME_RESULT,
  CLEAR_MENU,
  SOFT_RESET_MAIN,
  DEBUG_MENU,
  TECMO_MODE,
  PROJECT_MODE,
  TITLE_MODE,
  TITLE_MOVIE_MODE,
  STORY_NOW_LOADING,
  STORY_NORMAL,
  STORY_DAMAGE,
  STORY_DOOR_OPEN,
  STORY_DEBUG,
  STORY_DEBUG_CAM,
  STORY_PAUSE,
  STORY_PAUSE_MISSION,
  STORY_MENU,
  STORY_MAP
};
```

Each `GPHASE` has 4 methods: `ini_func`, `pre_func`, `after_func` and `end_func`.

`ini_func` and `pre_func` have no arguments while `after_func` and `end_func` take a `GPHASE_ID` as an argument.

When implementing a new `GPHASE`, make sure to add your functions to the array of the appropriate `xx_func` and *ABSOLUTELY* make sure that the function's position/index in the array is the *same* as the `GPHASE_ID`.

For example: 
```cpp
inline void (*ini_func[gphase_num])() =
    {
        init_super,
        init_Boot_Init
};

inline void (*end_func[gphase_num])() =
    {
        end_super,
        end_Boot_Init
};

inline GPHASE_ID (*pre_func[gphase_num])(GPHASE_ID) =
    {
        pre_super,
        nullptr
};

inline GPHASE_ID (*after_func[gphase_num])(GPHASE_ID) =
    {
        after_super,
        one_Boot_Init
};
``` 
Take note that the `SUPER GPHASE` is at **position 0** just like its enum.