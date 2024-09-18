# Overview:
In 1.4.0, Coat Types were added. This is a data-driven function that allows the creation of new cosmetics for dinosaurs. These cosmetics can be new textures, new models, and allows for the modification of growth size and bounding box sizes.

# Creation:
Adding a new coat type involves creating a `data/<namespace>/fossilslegacy/coat_types` directory. This is the standard data-pack convention, the only difference being modded data-driven directories getting the mod id in the path.

# JSON Format:
## "age_scale_info": (mandatory)
 - "age_scale": positive float (mandatory)
 - "base_scale_height": positive float (mandatory)
 - "base_scale_width": positive float (mandatory)
## "bounding_box_info": (mandatory)
 - "bounding_box_growth": positive float (mandatory)
 - "bounding_box_height": positive float (mandatory)
 - "bounding_box_width": positive float (mandatory)
## "display_info": (mandatory)
 - "color": positive integer (mandatory)
 - "name": component (mandatory)
 - "pattern": component (mandatory)
## "models": (mandatory)
 - "model": resource location (mandatory)
 - "flying_model": resource location (optional)
 - "landing_model": resource location (optional)
 - "knocked_out_model": resource location (optional)
## "textures": (mandatory)
 - "texture": resource location (mandatory)
 - "baby_texture": resource location (optional)
 - "aggressive_texture": resource location (optional)
 - "aggressive_baby_texture": resource location (optional)
 - "knocked_out_texture": resource location (optional)

# Values:
When growing, the size in which the creature visually grows follows the following formula: `"base_scale" + ("age_scale" * growth_stage)`
* "age_scale" is a positive float that the creature grows, times the growth stage, plus the base scale of the dimension it is growing.
* "base_scale_height" is a positive float that is the height of the creature visually is at its smallest growth stage.
* "base_scale_width" is a positive float that is the width of the creature visually is at its smallest growth stage.
* "bounding_box_growth" is a positive float that is the growth of the bounding box.
* "bounding_box_height" is a positive float that is the base width of the bounding box at its smallest growth stage.
* "bounding_box_width" is a positive float that is the base height of the bounding box at its smallest growth stage.
* "color" is the colour that the "gene" will be when looking at the Gene Modification Table. It may be a hexadecimal starting with 0x. However, this may cause an error if using any IDE if making a mod, and as such should be in decimal format. Since decimal colour pickers are rare, [this conversion tool may be used](https://www.rapidtables.com/convert/number/decimal-to-hex.html). 
* "models" is a new block of resource locations that identifies the model to be used. As of 1.4.0, there are 24 models built-in. [More may be added via a mod or datapack.](https://github.com/willatendo/Fossils-And-Archaeology-Legacy/wiki/Model-Identifiers) 
* "model" is a resource location that is the default model. 
* "knocked_out_model" is a resource location that is a model only used for Tyrannosaurus.
* "flying_model" is a resource location that is a model only used for Pteranodon. 
* "landing_model" is a resource location that is a model only used for Pteranodon.
* "name" is a component that will appear whenever the Coat Type is referenced in-game.
* "pattern" is a component that will show in the Gene Modification Table when hovering over the "gene."
* "textures" is a new block of resource locations that identifies the textures to be used.
* "texture" is a resource location that is the default texture. 
* "knocked_out_texture" is a resource location that is only used for Tyrannosaurus.
* "aggressive_texture" is a resource location that is used for Dilophosaurus and Tyrannosaurus.
* "baby_texture" is a resource location that is the baby texture. 
* "aggressive_baby_texture" is a resource location that is only used for Dilophosaurus.