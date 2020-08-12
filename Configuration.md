## Configuration

```
# Config version, used internally for auto-updating the config. Do not edit this.
version: 1
# The language that will be used, defaulting to English when a message has not been translated.
# Currently supported: en (English), fr (Français), de (Deutsch), pt (Português), ru (русский), zh_CN (简体中文),
#                      tr (Türkçe).
language: en
# Tasks saved by the plugin.
# These are not in the config by default, but will appear when a task is saved.
# Do not change anything here unless you know what you are doing.
tasks:
  # World name
  world:
    # Determines whether the task can be continued
    cancelled: false
    # Determines how far from the center chunks generate
    radius: 500
    # Center X coordinate
    x-center: 0
    # Center Z coordinate
    z-center: 0
    # Number of chunks generated so far
    count: 2203
    # Total time taken so far (in milliseconds)
    time: 28108
```