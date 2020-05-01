### Unnamed Blocks
loads mods and works with `RHR` to run the editor
### RHR
stands for "Runtime, Handlers, and Registries". This library contains the editor functionality and most of `Unnamed Blocks`'s information.
### Espresso
contains all modding classes. This library also has classes that are used in `RHR` and `Cappuccino` for runtime.
### Cappuccino
is the runtime environment. Uses classes from `Espresso` that `RHR` passes so it can have the information to compile and run the program.