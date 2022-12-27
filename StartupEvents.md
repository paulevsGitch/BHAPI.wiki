# Startup Events

BHAPI use startup events system, which means that all built-in events will be
executed only on game startup. There are no runtime events due to perfomance reasons, the
only one exception at this moment is TexturesReloadEvent which is called when resourcepack is reloaded.

The main purpose of this even system is to <u>load content from mods in specific order</u>.
This should guarantie that all mod blocks will be registered before items, both before textures and so on.
This is usefulf when you need content of other mods during loading process, for example assets from other mods to construct your own procedural textures.

### Contents:
- [Events Order](#events-order)
- [Event Types](#event-types)
- [How to Register Events](#how-to-register-events)
- [Custom Events](#custom-events)
- [Default Events](#default-events)

---

### Events Order

Events have priority, which is 0 by default. Events with low priority index will be loaded before events with
hight priority index (sorting from minimum to maximum).

For example if we have two events:
```
public void registerBlocks(BlockRegistryEvent event) {}
public void registerItems(ItemRegistryEvent event) {}
```
`ItemRegistryEvent` will be called *after* `BlockRegistryEvent` as it have larger priority index.

<br>

Event listeners also have their own priorities, and will be called in specific order inside event.
So, for example if we have two event listeners:

```java
@EventListener(priority = 5)
public void registerBlocks1(BlockRegistryEvent event) {
	System.out.println("Event 1");
}

@EventListener(priority = 2)
public void registerBlocks2(BlockRegistryEvent event) {
	System.out.println("Event 2");
}
```

You will get output like this:
```
Event 2
Event 1
```
As `registerBlocks2` have lower priority index than `registerBlocks1`.

---

### Event Types

There are 3 types of events in BHAPI: **common**, **client** and **server**. Event time determs in which
environment it will be called.

**1. Common** events are called in all environments, most of events have
this type and are executed on both server and client. This is also a default event type.

**2. Client** events will be called <u>only</u> on client and will be skipped on server.
These events are used to load some client-related things, like textures or block models.

**3. Server** events will be called <u>only</u> on server and will be skipped on client.
These events are used to make some server-related things, for example custom commands registration.

---

### How to Register Events

All events are stored in special event [registries](Registries). Each event type has its own registry, so
when you register your events you should place listeners methods into classes according to their type.
Mixin events with different types in single class <u>will result with game crash</u>
in specific environment.

So, how to register events?
1. First of all **you need a class where you will put your listeners**:

```java
package net.test.event;

public class TestEvent {
	// Place Listeners Here
}
```

In this class you can add methods that will be your event listeners, each method will be called
<u>once</u> when event is called during game start. Listeners will be callued according to
[events order and listeners order](#events-order).

2. When you have a class you need  to **add methods into it that will be used as listeners**:

```java
package net.test.event;

public class TestEvent {
	@EventListener
	public void registerBlocks2(BlockRegistryEvent event) {
		// Register blocks here
	}
}
```

If you need you can chose specific priority for your listener.
For example you need to load your blocks after "Mod X" will load its blocks. And you know that
"Mod X" have priority 5, then you can do this:

```java
package net.test.event;

public class TestEvent {
	@EventListener(priority = 6) // Specify event priority
	public void registerBlocks2(BlockRegistryEvent event) {
		// Register blocks here
	}
}
```

Inside listener methods you can call your even code, in our example - [block registration](CustomBlock).

3. When you have class with listeners inside you need to **register it in your fabric.mod.json**
- Find "entrypoints" tag in your fabric.mod.json (or create it)
- Add your class path depending on its event type

Example for common events:
```json
"entrypoints": {
	"bhapi:common_events": [
		"net.bhapi.event.TestEvent"
	]
}
```

Example for client events:
```json
"entrypoints": {
	"bhapi:client_events": [
		"net.bhapi.event.TestClientEvent"
	]
}
```

Example for server events:
```json
"entrypoints": {
	"bhapi:client_events": [
		"net.bhapi.event.TestServerEvent"
	]
}
```

Example with many different types:
```json
"entrypoints": {
	"bhapi:common_events": [
		"net.bhapi.event.TestEvent"
	],
	"bhapi:client_events": [
		"net.bhapi.event.TestServerEvent"
	],
	"bhapi:client_events": [
		"net.bhapi.event.TestServerEvent"
	]
}
```

**That's all**, now you have your event! It will be called according to specified priority on game
startup and will execute body of your listener methods.

---

### Custom Events

All events are stored in special event [registries](Registries). Each event [type](#event-types)
has its own registry, so when you need to make a custom event you should chouse its type.

Example of custom events you can see in [BHCreative](https://github.com/paulevsGitch/BHCreative) mod

1. Create a class for your event that will implement BHEvent interface or will extend another event
class, for example RegistryEvent:

```java
public class TabRegistryEvent extends RegistryEvent<Identifier, CreativeTab> {
	public TabRegistryEvent(BiConsumer<Identifier, CreativeTab> register) {
		super(register);
	}
	
	@Override
	public int getPriority() { // Call event after all blocks and items are initialised
		return EventPriorities.AFTER_BLOCK_AND_ITEMS + 1;
	}
	
	public void register(CreativeTab tab) {
		this.register(tab.getID(), tab);
	}
}
```

2. Now you need to register it, here is one possible way to do it:

```java
public class InitListener {
	@EventListener
	public void afterInit(EventRegistrationEvent event) {
		// Register our event
		CommonRegistries.EVENT_REGISTRY.put(
			TabRegistryEvent.class, () -> new TabRegistryEvent(TabRegistry.INSTANCE::register)
		);
	}
	
	@EventListener
	public static void afterInit2(AfterBlockAndItemsEvent event) {
		// Call our event
		Creative.LOGGER.info("Registering creative tabs");
		// Custom entry point
		BHAPI.processEntryPoints("bhcreative:events", CommonRegistries.EVENT_REGISTRY);
	}
}
```

In this example our event is registered into common event registry, and it is called after
`AfterBlockAndItemsEvent` event.

That code also uses custom entry point, so events using that entry point will not cause errors
even if mod which adds this point is missing. This is a good thing for API mods (which BHCreative is)
as it allows to use soft mod dependencies.

Now if we need to call that event we can use methods described in [chapter above](#how-to-register-events),
the only difference is that we need to use custom entry point name instead of BHAPI names:

```java
@EventListener
public void registerVanillaTabs(TabRegistryEvent event) {
	Creative.LOGGER.info("Registering vanilla tabs");
	initFullBlocks(event);
	initNotFullBlocks(event);
	initTools(event);
	initWeapons(event);
	initResources(event);
	initFood(event);
	initItems(event);
}
```

Usage of custom entry point:

```json
"entrypoints": {
	"bhcreative:events": [
		"paulevs.bhcreative.listeners.VanillaTabListener"
	]
},
```

### Default Events

List of default BHAPI events by categories.

**Common:**
- StartupEvent - event called on game start, called before mods load content;
- RecipeRegistryEvent - event for recipe registration;
- AfterBlockAndItemsEvent - event that is called after all block and items are created;
- BlockRegistryEvent - event to register blocks;
- ItemRegistryEvent - event to register items;
- EventRegistrationEvent - event to register other events, will be called before all other events.

**Client:**
- AfterTextureLoadedEvent - called after all textures are loaded;
- TextureLoadingEvent - called during texture loading process, used to add custom textures to atlas;
- TexturesReloadEvent - called on texturepack change.

**Server:**
- CommandRegistryEvent - called on server startup, used to register commands.