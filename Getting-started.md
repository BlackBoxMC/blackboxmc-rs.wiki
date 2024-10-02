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

A list of Spigot's events can be found [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/package-summary.html)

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

# Class Extensions

**This is horrifically unsafe to do and chances are you should wait until the appropriate macros are setup to handle this for you.**

The BlackboxMC plugin has a select few "extendable" versions of Spigot classes that you can overload using specially crafted functions. 

Said functions uses the format `__extends__[EXTENDED_CLASS_NAME]__[CLASS_NAME]__[METHOD_NAME]`.

* EXTENDED_CLASS_NAME = The class being extended.
* CLASS_NAME = User-given "class name" that is used when telling the plugin to instantiate a new extended class.
* METHOD_NAME = The method being overridden.

Each extended class has their own set of required methods that you MUST override. If you do not, the plugin will throw an error when it tries to instantiate the relevant class. The required methods to override are listed below.

When you create the actual method, it's expected to take, in order,

* JNIEnv
* Memory Address (explained below)
* Plugin
* List of objects that corresponds to the arguments given.

The function should look something like this:

```rust
#[no_mangle]
pub extern "system" fn __extends__BukkitRunnable__HungerThread__run<'mc>(
    mut env: JNIEnv<'mc>,
    address: jint,
    plugin: JObject<'mc>,
    objs: JObjectArray<'mc>,
) {
    let e = SharedJNIEnv::new(env);
    let mut plug = Plugin::from_raw(&e, plugin).unwrap();
    # ...
}
```

For alot of classes, it's not unreasonable to want to instantiate the extended versions of them multiple times. This is where the address integer comes into play. This is actually something you give to the plugin below, and you can use this to do your own memory management and work with/return different values.

The extendable classes, and their methods, are below. Note that the function syntax is based on what the plugin gives (in the object array) and expects back, but when creating the actual functions, anything that isn't a primitive is given to you as a JObject or JObjectArray, and you must return a JObject if applicable.

| Extendable Class | Required Methods |
| ------------- | ------------- |
| BiomeProvider | <ul><li>get_biome(Plugin, WorldInfo, i32, i32, i32) -> Biome</li><li>get_biomes(Plugin, WorldInfo) -> Vec<Biome></li></ul> | 
 | CommandExecutor | <ul><li>on_command(Plugin, CommandSender, Command, String, &[String]) -> bool</li></ul> | 
 | ConversationCanceller | <ul><li>cancel_based_on_input(Plugin, ConversationContext, String) -> bool</li><li>clone(Plugin) -> ConversationCanceller</li><li>set_conversation(Plugin, Conversation) -> ()</li></ul> | 
 | ConversationPrefix | <ul><li>get_prefix(Plugin, ConvesrationContext) -> String</li></ul> | 
 | HelpTopic | <ul><li>can_see(Plugin, CommandSender) -> bool</li></ul> | 
 | MapRenderer | <ul><li>render(Plugin, MapView, MapCanvas, Player) -> ()</li></ul> | 
 | MetadataValue | <ul><li>as_boolean(Plugin) -> boolean</li><li>as_byte(Plugin) -> i8</li><li>as_double(Plugin) -> f64</li><li>as_float(Plugin) -> f32</li><li>as_int(Plugin) -> i32</li><li>as_long(Plugin) -> i64</li><li>as_short(Plugin) -> i16</li><li>as_string(Plugin) -> String</li><li>get_owning_plugin(Plugin) -> Plugin</li><li>invalidate(Plugin) -> ()</li><li>value(Plugin) -> jni::objects::Object</li></ul> | 
 | NoiseGenerator | <ul><li>noise(Plugin, f64, f64, f64) -> f64</li></ul> | 
 | Plugin | <ul><li>get_config(Plugin) -> FileConfiguration</li><li>get_data_folder(Plugin) -> File</li><li>get_default_biome_provider(Plugin, String, String) -> BiomeProvider</li><li>get_default_world_generator(Plugin, String, String) -> ChunkGenerator</li><li>get_description(Plugin) -> PluginDescriptionFile</li><li>get_logger(Plugin) -> Logger</li><li>get_name(Plugin) -> String</li><li>get_plugin_loader(Plugin) -> PluginLoader</li><li>get_resource(Plugin, String) -> InputStream</li><li>get_server(Plugin) -> Server</li><li>is_enabled(Plugin) -> bool</li><li>is_naggable(Plugin) -> bool</li><li>on_disable(Plugin) -> ()</li><li>on_enable(Plugin) -> ()</li><li>on_load(Plugin) -> ()</li><li>reload_config(Plugin) -> ()</li><li>save_config(Plugin) -> ()</li><li>save_default_config(Plugin) -> ()</li><li>save_resource(Plugin, String, bool) -> ()</li><li>set_naggable(Plugin, bool) -> prompt</li></ul> | 
 | Prompt | <ul><li>accept_input(Plugin, ConversationContext, String) -> Prompt</li><li>blocks_for_input(Plugin, ConversationContext) -> bool</li><li>get_prompt_text(Plugin, ConversationContext) -> String</li></ul> | 
 | BukkitRunnable | <ul><li>run(Plugin) -> ()</li></ul> | 
 | TabCompleter | <ul><li>on_tab_complete(Plugin, CommandSender, Command, String, String) -> Vec<String></li></ul> | 
 | TabExecutor |                 |
| TabCompleter |                 |
| BlockPopulator |                 |
| ChunkGenerator |                 |
| PersistentDataType |                 |
| PluginBase |

Lastly, each of the appropriate structs has a `from_extendable` method through which you can pass the user given class name.
```rust
        BukkitRunnable::from_extendable(
            env,                                               // &SharedJNIEnv
            plugin,                                            // Plugin
            0,                                                 // Memory address
            format!("lib{}", std::env!("CARGO_CRATE_NAME")),   // The name of your library. Must match the filename.
            "HungerThread".to_string(),                        // The name of your instantiated class.
        )
```

~~If you have not decided to wait for the macro to be made then god bless your soul.~~