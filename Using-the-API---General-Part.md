SimElectricity provides a set of powerful APIs. Most of them are located in the package `simelectricity.api`.

# SEAPI
Expose the API functions that you can call. `isSELoaded` indicates the existence of SimElectricity EnergyNet, it becomes true after the initialization phase, if SimElectricity is installed. `energyNetAgent` provides access to the EnergyNet, e.g. change connection and parameters of machines and cables, retrieve simulation results, these will be covered in a separated concept. `SETab` points to the SimElectricity CreativeTab, `managementToolItem` points to the Item "EnergyNet Management Tool" (the one with a frog icon). `configManager` allows you to add custom settings to the SimElectricity configuration page, custom configuration handler should implement interface `ISEConfigHandler` and should be register in the pre-init phase, See [this](https://github.com/RoyalAliceAcademyOfSciences/SimElectricity/blob/master/src/main/java/simelectricity/essential/ConfigProvider.java) for an example.

Note: Before uisng the SEAPI, you should add `dependencies = "required-after:simelectricity"` to your `@Mod` annotation (Usually in the main file of your mod), so that SimElectricity will always be loaded when you need to call the API.

