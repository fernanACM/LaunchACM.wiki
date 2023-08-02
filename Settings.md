## This is the configuration section
* Here you can have more information while configuring the plugin

> This this is found [here](https://github.com/fernanACM/LaunchACM/blob/PM5/resources/config.yml)
* Particles
> This is where you can configure the particle theme and how to disable them.
```yml
Settings:
  # Particle systems in the launchpad and trampoline
  # Valid modes:
  # - happy
  # - blaze
  # - heart
  # - angry
  particle-type: heart
  
  # Activate/deactivate particle systems on the launchpad and trampoline
  # Use "true" or "false" to enable/disable this option
  particle: true
```

* Sound
> It is only to activate / deactivate the sound in the launchpads or the trampoline
```yml
Settings:
  # ==(SOUNDS)==
  # Use "true" or "false" to enable/disable this option
  launchpad-no-sound: true
  # Use "true" or "false" to enable/disable this option
  trampoline-no-sound: true
```

* WorldManager
> This section allows you to enable/disable the launch pad or springboard features on all worlds using a "whitelist" and "blacklist"
```yml
Settings:
  WorldManager:
    # Valid modes:
    # - whitelist
    # - blacklist
    mode: whitelist
    # Add the names of worlds that are in the whitelist
    worlds-whitelist:
      - "world"
      - "world-2"
      - "ACM"
    # Add the names of worlds that are in the blacklist
    worlds-blacklist:
      - "MinePvP"
      - "ZonePvP"
```

