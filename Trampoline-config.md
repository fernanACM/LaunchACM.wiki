# This is the trampoline configuration area
* Here you can configure the trampoline much better

* Default settings
> It is the default configuration in case you forget to put something or do not want to make more changes.
```yml
Trampoline:
  # Default setting in case you haven't 
  # added "height", "soundName" or "soundPitch"
  default-settings:
    # Height has reach on the trampoline.
    height: 3.0
    # Sound when being propelled by the trampoline
    # https://www.digminecraft.com/lists/sound_list_pe.php
    soundName: "mob.blaze.shoot"
    # Sound distortion
    soundPitch: 2.4
```

* Trampoline use
> Activate or deactivate the trampoline function
```yml
Trampoline:
  # Enable/disable trampoline
  # Use "true" or "false" to enable/disable this option
  trampoline-use: true
```

* Trampoline per worlds
> Trampoline adjustments per worlds, height change and sound.
```yml
Trampoline:
  trampoline:
    # [EXAMPLE]:
    # worldName:
    #   height: 3
    #   soundName: "mob.blaze.hit"
    #   soundPitch: 2
    
    # Remember that "soundName" and "soundPitch" are optional, 
    # but you can use them if you want to make it much nicer.
    world:
      height: 2
      soundName: "mob.blaze.shoot"
      soundPitch: 1.3
    world_2:
      height: 3
```