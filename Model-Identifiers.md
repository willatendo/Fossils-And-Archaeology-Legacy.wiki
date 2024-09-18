# Overview:
Model Identifiers are used by [Coat Types](https://github.com/willatendo/Fossils-And-Archaeology-Legacy/wiki/Making-Coat-Types) when making a new cosmetic. They allow for the simultaneous use of legacy models made by the original team, as well as the modern models made to be easier to use and look more inline with modern Minecraft standards.

# Built-In Models:
As of 1.4.0, there are 24 built-in models in the mod by default. Models can be added via mods, however there is currently no way to add them via data-packs. They are the following list.
* Brachiosaurus ("brachiosaurus")
* Legacy Brachiosaurus ("legacy_brachiosaurus")
* Carnotaurus ("carnotaurus")
* Compsognathus ("compsognathus")
* Cryolophosaurus ("cryolophosaurus")
* Dilophosaurus ("dilophosaurus")
* Dodo ("dodo")
* Futabasaurus ("futabasaurus")
* Mammoth ("mammoth")
* Mosasaurus ("mosasaurus")
* Pachycephalosaurus ("pachycephalosaurus")
* Pteranodon ("pteranodon")
* Flying Pteranodon ("flying_pteranodon")
* Landing Pteranodon ("landing_pteranodon")
* Legacy Futabasaurus ("legacy_futabasaurus")
* Smilodon ("smilodon")
* Stegosaurus ("stegosaurus")
* Therizinosaurus ("therizinosaurus")
* Triceratops ("triceratops")
* Legacy Triceratops ("legacy_triceratops")
* Tyrannosaurus ("tyrannosaurus")
* Knocked Out Tyrannosaurus ("knocked_out_tyrannosaurus")
* Velociraptor ("velociraptor")
* Legacy Velociraptor ("legacy_velociraptor")

# Through Modding:
New Model Identifiers can be added via data packs or a mod can be used to add new ones. When modding, They can be added via `willatendo.fossilslegacy.api.ModelIdentifierRegistry.register(ResourceLocation id, ModelProvider modelProvider, ModelLayerLocation modelLayerLocation)` This function takes in id which is a resource location that will be its id that can be used in the [Coat Types](https://github.com/willatendo/Fossils-And-Archaeology-Legacy/wiki/Making-Coat-Types). The modelProvider field takes in a model with a constructor with ModelPart. Finally, it takes in a modelLayerLocation which will be the ModelLayerLocation that is registered to the model. In Fabric, this can be done anywhere, so long as it is done on the Client-Side such as the onInitializeClient() method in a class implementing ClientModInitializer. On Forge and NeoForge, it is recommended to add new Model Identifiers when the renderers are being bound to the EntityTypes during the EntityRenderersEvent.RegisterRenderers event.

# Through Data Packs:
Data-driven Model Identifiers are automatically added through adding new models in the `assets/<namespace>/fossilslegacy/models`. More info can be found here.

# Warning:
Some models have entity-specific animations. As such, should you use an entity that is not the model's "natural" entity, it may not have animations. This can be resolved by adding a new model via modding.