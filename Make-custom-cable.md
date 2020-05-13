One of SimElectricity's greatest feature is cover panel (led, voltage sensor, façades), they offer different functions and have different appearance. Their function (Redstone, ability to give off light) relies on their host block and tileEntity (Usually cable). Cable blocks are not ordinary blocks, in most case they require advanced rendering and collision box implementation.

All of these demand extremely complicated and boring coding. The good news is, if you just want to create your own cable(similar to the one in package essential) with custom thickness, resistivity and texture, actually you don't need much coding. To do this, follow the steps below:

# Define your Cable Types
You should create an enum which implements the ISECableMeta interface. Here you should state the resistivity and thickness of each cable type. Resistivity is handled on server only and thickness is used in client-side rendering only.
```
public static enum CableTypes implements ISECableMeta {
	copper(0.22F, 0.05F),
	silver(0.22F, 0.04F),
	gold(0.22F, 0.02F);

	private final float thickness;
    	private final float resistivity;
    	CableTypes(float thickness, float resistivity) {
    		this.thickness = thickness;
    		this.resistivity = resistivity;
    	}
    	
    	public float thickness() {
    		return this.thickness;
    	}
    	
    	public float resistivity() {
    		return this.resistivity;
    	}
}
```

# Block
Create your own Block class, your class should extend `simelectricity.essential.cable.BlockCable` in the essential package:
```
public class BlockMyCable extends BlockCable implements {
	private BlockCable(ISECableMeta cableData) {
        this("cable_name", 
        		cableData, 
        		Block.Properties.create(Material.GLASS).hardnessAndResistance(0.2F, 10.0F).sound(SoundType.METAL).notSolid()
        		, ItemBlockBase.class,
        		(new Item.Properties()).group(SEAPI.SETab),
                TileCable.class);
	}

	public static BlockCable[] create() {
		BlockCable[] ret = new BlockCable[CableTypes.values().length];
		for (ISECableMeta cableData: CableTypes.values()) {
    			ret[cableData.ordinal()] = new BlockCable(cableData);
		}
		return ret;
	}
......
```
1. In Block Registration Event, first instantiate all cable types: `BlockCable[] blockCable = BlockCable.create();`, then register all of them: `registry.registerAll(blockCable )`
1. In Item Registration Event, register ItemBlocks for them:
```
for (BlockBase block: blocks)
	registry.register(block.itemBlock);
```
# TileEntity
You can either create your own TileEntity Class that extends TileCable or just simply use TileCable. Don't forget to register the TileEntity for all of your cable types!

# Rendering
You need to have a json model file in `assets/MODID/models/item` to provide the inventory item model, the file name is like: `cable_name_copper.json`. The rule is that the cable name joined with the type name, seperated by `_`, then followed by `.json`.
In your client proxy (Methods in ClientProxy only gets called on the client side not server side, things like renders are registered here. If you don't know this, google it, almost every Minecraft Forge Mod should have one):
```
@Override
public void registerRenders() {
	RenderBlockCable.bakeCableModel(MyMod.myCable);
}
```
In your common proxy, add a stub(skip this if you already have one):
```
public void registerRenders() {}
```
Note: 
1. Don't forget to call proxy.registerRenders(), it's a common mistake 23333333333333333333333333333333333333333333
2. proxy is defined by a @SidedProxy
3. Texture files should locate in src\main\resources\assets\sime_essential\textures\blocks\cable, a valid texture name looks like: essential_cable_aluminum_thin_inventory.png, essential_cable_copper_medium_copper.png, essential_cable_copper_medium_insulator.png, corresponding to inventory texture (the item on players hand), conductor(copper) and insulator(rubber)

Note: You can have your own cable implementation, cover panel supporting is not compulsory.