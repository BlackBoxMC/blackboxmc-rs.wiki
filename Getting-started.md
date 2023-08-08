Spigot is an event based API. When using it via Java, plugin development is done by creating callback functions, and overloading select Java classes.

The BlackboxMC plugin replicates this behavior by searching for functions that a shared library exports, according to a certain format:
- `__on__EventName` - for Event Functions.
- `__extends__[EXTENDED_CLASS_NAME]__[CLASS_NAME]__[METHOD_NAME]` - for Class Extensions.

# Event Functions

An event function is a function that is fired when Spigot fires a certain event, such as [BlockBreakEvent](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/block/BlockBreakEvent.html).

We can start to make such a function via the following syntax:

```rust
use jni::{objects::JObject, JNIEnv};

#[no_mangle]
pub extern "system" fn __on__BlockBreakEvent(env: JNIEnv<'_>, obj: JObject<'_>) {
    # ...
}
```

The first argument is a reference to the JNI pointer, and is used as you might expect: to call back to the Java VM. In the JNI crate, this pointer is bound to a struct that is mutably borrowed for every single method. We need to be able to pass this reference to multiple function calls, so the `blackboxmc_rs_general` crate contains a wrapper struct that uses interior mutability, allowing us to pass a non-mutable reference to methods.

```rust
use blackboxmc_general::SharedJNIEnv;

pub extern "system" fn __on__BlockBreakEvent(env: JNIEnv<'_>, obj: JObject<'_>) {
    let e = SharedJNIEnv::new(env);
    # ...
```

The second object is the event that the game would normally pass into your overloaded function. In this case, `obj` is BlockBreakEvent. Each bound function in blackboxmc-rs has an error-checked "from_raw" function that lets you create structs via a shared JNI reference and a JObject.

```rust
let mut event = blackboxmc_bukkit::event::block::BlockBreakEvent::from_raw(&e, obj).unwrap();
```

The event functions do not return anything, meaning that you have to handle errors yourself. For this example, we'll use `.unwrap()`, but it's recommended that you handle errors properly Java doesn't properly catch crashes from libraries, meaning that `unwrap()` will ungracefully stop the entire server.

Since we don't have to worry about return functions, the rest of the function is up to you. Here's the full example code:

```rust
use blackboxmc_general::SharedJNIEnv;
use jni::{objects::JObject, JNIEnv};

#[no_mangle]
pub extern "system" fn __on__BlockBreakEvent(env: JNIEnv<'_>, obj: JObject<'_>) {
    let e = SharedJNIEnv::new(env);
    let mut event = blackboxmc_bukkit::event::block::BlockBreakEvent::from_raw(&e, obj).unwrap();

    // Cancel the event.
    event.set_cancelled(true).expect("Couldn't cancel event");

    let mut player = event.player().expect("Couldn't get player");
    println!(
        "{}",
        *player
            .inventory()
            .expect("Couldn't get inventory")
            .item_in_hand()
            .expect("Couldn't get item in hand")
            .get_type()
            .expect("Couldn't get type")
    );
}
```