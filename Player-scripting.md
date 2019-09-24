# Player scripting
**Welcome to the player scripting section** - I'm sure you're here because you want to get into the 'meat and potatoes' of Sonic '06 hacking surely, but there's a lot to talk about here regarding what the scripts do and how to be precise with them. Let's get started with first unpacking `player.arc`.

## Functions
For more detailed information on functions themselves, see the [Lua scripting](https://github.com/HyperPolygon64/Sonic-06-Toolkit/wiki/Lua-scripting) guide. We'll just be going over the basics here so you can get the hang of things.

### `SetupModuleSub`
The first function you'll come across in most player scripts - this just sets the variables the game should load for the respective character.

- `OpenGameMaster` - determines if the character is a player or boss.
- `OpenLockOn` - wraps another plugin to determine how it works.
- `OpenOther` - miscellaneous plugin register.
- `OpenLightDash` - can't really say what this does? 🤔
- `OpenEffect` - determines what particle system will be used.
- `OpenSound` - determines what CSB will be used for character sounds.
- `OpenGauge` - determines what gauge will be used.
- `OpenWeapons` - determines what weapons the character uses.
- `OpenKynapse` - determines what AI will be used; utilises [Autodesk](https://www.autodesk.com/) [Gameware Navigation](https://en.wikipedia.org/wiki/Autodesk_Gameware#Products) (formerly known as [Kynapse](https://en.wikipedia.org/wiki/Kynapse)).
- `OpenInput` - determines what additional input systems can be used.
- `OpenAI` - determines what AI module should be used; separate from [Kynapse](https://en.wikipedia.org/wiki/Kynapse).

For a more comprehensive list of values you can use for these plugins, see `common.lub` (you'll get the gist of it, don't worry).

## Commands & Variables
### Global
- `script.reload()` - reloads another script file from the game's file system and the code listed below the reload will override whatever variables are shared between the Lua files.
- `debug` - determines if debug mode will be active (uses a Boolean value with `use`/`not_use` terminology).
- `c_module_state` - determines the state that will be used for the character's abilities.
- `c_posture_control` - determines the character's posture state.
- `c_input_system` - determines the control system for the character.
- `c_module_gravity` - determines if gravity will be enabled or not for the character.
- `c_model_package` - determines what PKG will be used for the character.
- `c_item_table` - determines if the unlockables should be rendered on the character.
- `c_hair` - determines what bones should be dynamic on the model.
- `c_gauge_max` - maximum value for the Action Gauge.
- `c_rotation_method` - determines what rotation method should be used for the character; doesn't make a difference.
- `c_rotation_speed` - determines how fast the character can rotate.
- `c_weight` - determines the weight of the character in... Kilograms?
- `c_downforce` - basically like `c_weight`, except lower values will make you fall quicker.
- `c_brake_acc` - brake acceleration.
- `c_walk_border` - how far should the analog stick be moved before the character walks?
- `c_run_border` - how far should the analog stick be moved before the character runs?
- `c_walk_speed_max` - maximum walk speed.
- `c_run_speed_max` - maximum run speed.

### Sonic
- `c_gauge_[gem]` - depletion value for a Gem (incorrect variable, rename to `c_[gem]` to use it).
- `c_gauge_heal` - determines the amount of points the Action Gauge should replenish per second.
- `c_gauge_heal_delay` - broken variable; should determine the delay before the Action Gauge starts to replenish.
- `c_sliding_power` - determines the force given from Antigravity.
- `c_sliding_damage` - determines how many hit points Antigravity will deal to enemies.
- `c_boundattack_power` - determines the force given from the Bound Attack.
- `c_boundattack_damage` - determines how many hit points the Bound Attack will deal to enemies.
- `c_tornado_power` - determines the force given from the Tornado (Green Gem).
- `c_tornado_damage` - determines how many hit points the Tornado (Green Gem) will deal to enemies.

**This thread is incomplete - will add more information later.**