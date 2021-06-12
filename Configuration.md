## Configuration

```yml
# Config version, used internally for auto-updating the config. Do not edit this.
version: 1
# The language that will be used, defaulting to English when a message has not been translated.
# Currently supported: en (English), bg (български), nl (Nederlands), fr (Français), de (Deutsch),
#                      pl (Polskie), pt (Português), ru (русский), zh_CN (简体中文), es (Español),
#                      tr (Türkçe).
language: en
# Should saved tasks be automatically continued when the server is restarted?
continue-on-restart: false
# Tasks saved by the plugin.
# These are not in the config by default, but will appear when a task is saved.
# Do not change anything here unless you know what you are doing.
tasks:
  # World name
  world:
    # Determines whether the task can be continued
    cancelled: false
    # The distance (in blocks) from the center to generate chunks
    radius: 500
    # X and Z coordinates for the center block
    x-center: 0
    z-center: 0
    # Progress measured in number of chunks generated so far
    count: 2203
    # The generation pattern
    iterator: concentric
    # The shape to generate
    shape: square
    # Total time taken (in milliseconds) so far
    time: 28108
```