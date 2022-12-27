# Custom Block

Registering custom block in BHAPI is a bit different from vanilla. In vanilla game all block
have internal **block ID** and are stored in array with fixed size (256 blocks limit).

BHAPI use **Registry** system to store blocks and items, which means two things:
- There is <u>no id limit</u> for blocks and items;
- Blocks and items will be created outside of registries, which means that you need to register them.

### Contents:
- [Block Instance](#block-instance)
- [Block Registration](#block-registration)
- [Blockstates and Metadata](#blockstates-and-metadata)

---

### Block Instance

Block registration and block construction are separated in BHAPI, which means that you can
create a class for your block and put all your blocks into it as a final static fields.

Or you can dynamically create your blocks during mod loading process. It's up to you.

Blocks in BHAPI don't use block ID field, they use **Identifier** to store unique block instances
inside block registry (CommonRegistries.BLOCK_REGISTRY).

What happened to block ID? It was replaced for modded blocks into internal constant stored in BlockUtil.
This means that you can use it to check if block is modded or not:

```java
if (block.id == BlockUtil.MOD_BLOCK_ID) {
	System.out.println("Block " + block.getTranslatedName() + " is mod block!");
}
```

<br>

What you should put as a block ID value into block constructor? Any value that you want, basically you can
just put same constant (to make a code clear):

```java
public static final BaseBlock MY_BLOCK = new BaseBlock(BlockUtil.MOD_BLOCK_ID, Material.STONE);
```

To simplify block registration there is a template block class for simple block and for air block
that extends vanilla class with pre-defined first constructor argument:

```java
public static final BaseBlock MY_BLOCK = new BHBaseBlock(Material.STONE);
```

There are plans to add more templates in the future, so it will be better to extends block from template
instead of vanilla class.

---

### Block Registration

To register your block you need to make [event listener](StartupEvents#how-to-register-events) for
*BlockRegistryEvent*:

```java
@EventListener
public void registerBlocks(BlockRegistryEvent event) {
	event.register(Identifier.make("mymod", "myblock"), MY_BLOCK);
}
```

After registering your event your block will be added into the game under ID that you specified.

---

### Blockstates and Metadata

BHAPI use blockstates system for blocks which is similar to modern Minecraft
instead of legacy metadata system.

Advantages of this system is very huge amount of states for any block and the ability to use primitives and
enums as states data instead of converting numeric meta values into them.

What happened to old meta? It was converted into special integer property called "meta", which was added
to some vanilla blocks that require it. All legacy code that request meta or set meta in world is
wrapped to get this blockstate property. **If blockstate don't have that property setting it will be
ignored and returned value for getter will be zero.**

Block properties can be added into block if it implements *BlockStateContainer* interface.
BHAPI template blocks implements it by default. Properties should be added in appendProperties method:

```java
public void appendProperties(List<StateProperty<?>> properties) {
	// Add custom properties here
}
```

Blockstate in the world is used as an argument for different block properties getters. This means that
same block can have completely different properties for its states, for example emission:

```java
private class TestBlock extends BHBaseBlock {
	public static final BooleanProperty LIT = new BooleanProperty("lit");
	
	public TestBlock() {
		super(Material.STONE);
	}
	
	// Add property into block properties list
	public void appendProperties(List<StateProperty<?>> properties) {
		properties.add(LIT);
	}
	
	@Override
	// Get light based on blockstate
	public int getEmittance(BlockState state) {
		return state.getValue(LIT) ? 15 : 0;
	}
}
```

There are a lot of methods that use blockstates to change how block behave in the world.
Many of them replaces vanilla methods. You can see full list of them with javadocs inside
BlockStateContainer interface. If you want to chage your block behaviour it is
**prefered to override one of the interface methods** (if it exists) instead of vanilla method.