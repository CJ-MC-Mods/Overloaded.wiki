# WIP

11x11 Sphere Enitty in the middle. Surrounded by casing / glass. The glass should be opaque but should allow the entity in the middle to be visible. If any of the casing is broken (Not unloaded) _**bad things happen**_.

* If any of the block is unloaded should just turn off nicely
* Top / Bottom are for fluid input
* Horizontal directions are for Energy Input/Output.
* Any block inside the inner chamber should be destroyed on startup, past that don't really care to watch / check for those events.


### Code Comments

* Ticking TE for the controller
* Non-Ticking TE on every corner / cardinal direction to detect unloads
* TE spawns Entity in middle just for rendering (Client side)