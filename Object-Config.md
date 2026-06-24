# `CustomObjectConfig` Class

The `CustomObjectConfig` class is how you register new custom objects and is the main interface for changing high-level properties of your objects without writing a new class. The goal for this class was to enable developers to easily create any basic object that isn't a complex trigger or anything not seen in the vanilla game.

To register a custom object and obtain its `CustomObjectConfig` is extremely simple. Just make sure to include the API header, and then register your object immediately when your mod loads using `$execute` or `$on_mod(Loaded)`:

```cpp
#include <glow12.custom-objects-api/include/CustomObjectsAPI.hpp>

// Run when your mod loads to properly register a new object
$execute {
    // You can configure your object inline
    CustomObjectsAPI::registerCustomObject("my_custom_object.png"_spr).setBoxSize(20, 20);

    // You can also save a variable and configure your object on multiple lines
    auto object1 = CustomObjectsAPI::registerCustomObject("my_other_object.png"_spr);
    object1.setBoxSize(20, 20);
}
```
