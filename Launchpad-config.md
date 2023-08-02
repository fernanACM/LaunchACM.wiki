# This is the launchpad configuration area
* Here you can configure the launchpad much better

* Default settings
> It is the default configuration in case you forget to put something or do not want to make more changes.
```yml
LaunchPad:
  launchpad:
    # Default setting in case you haven't 
    # added "knockback", "height", "soundName" or "soundPitch"
    default-settings:
      # Knockback that is triggered by the launchpad
      knockback: 2.0
      # Height has reach on the launchpad
      height: 3.0
      # Sound when being propelled by the launchpad
      # https://www.digminecraft.com/lists/sound_list_pe.php
      soundName: "mob.irongolem.walk"
      # Sound distortion
      soundPitch: 2.4
```

* Launchpad use
> Activate or deactivate the launchpad function
```yml
LaunchPad:
  LaunchPads:
    # Type: stone
    stone_pressure_plate: true
    # Type: acacia
    acacia_pressure_plate: true
    # Type: birch
    birch_pressure_plate: true
    # Type: dark_oak
    dark_oak_pressure_plate: true
    # Type: jungle
    jungle_pressure_plate: true
    # Type: oak
    oak_pressure_plate: true
    # more...
```

* Launchpad per worlds
> Launchpad adjustments per worlds, height, knockback change and sound.
```yml
LaunchPad:
    # ==(LAUNCHPAD FOR WORLDS)==
    # This is a boost customization feature on the launchpad

    # [EXAMPLE]:
    # worldName:
    #   knockback: 3
    #   height: 3
    #   soundName: "mob.blaze.hit"
    #   soundPitch: 2
    
    # Remember that "soundName" and "soundPitch" are optional, 
    # but you can use them if you want to make it much nicer.
  launchpad:
    0:
      stone_pressure_plate:
        world:
          knockback: 3
          height: 2
          soundName: "mob.irongolem.walk"
          soundPitch: 1.3
        world-2:
          knockback: 3
          height: 2
    1:
      acacia_pressure_plate:
        world:
          knockback: 3
          soundName: "mob.irongolem.walk"
        world-2:
          knockback: 3
          height: 2
          soundPitch: 1.3
    2:
      birch_pressure_plate:
        world:
          knockback: 3
    # more...
```