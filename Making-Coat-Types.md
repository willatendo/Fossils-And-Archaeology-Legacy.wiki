# Overview:
In 1.4.0, Coat Types were added. This is a data-driven function that allows the creation of new cosmetics for dinosaurs. These cosmetics can be new textures, new models, and allows for the modification of growth size and bounding box sizes.

# Creation:
Adding a new coat type involves creating a `data/<namespace>/fossilslegacy/coat_types` directory. This is the standard data-pack convention, the only difference being modded data-driven directories getting the mod id in the path.

# JSON Format:
* "age_scale": positive float
* "baby_texture": (optional) resource location
* "base_scale_height": positive float
* "base_scale_width": positive float
* "bounding_box_growth": positive float
* "bounding_box_height": positive float
* "bounding_box_width": positive float
* "color": positive integer
* "models": resource locations
* "name": component
* "pattern": component
* "textures": resource locations

# Values:
When growing, the size in which the creature visually grows follows the following formula: `"base_scale" + ("age_scale" * growth_stage)`
* "age_scale" is a positive float that the creature grows, times the growth stage, plus the base scale of the dimension it is growing.
* "base_scale_height" is a positive float that is the height of the creature visually is at its smallest growth stage.
* "base_scale_width" is a positive float that is the width of the creature visually is at its smallest growth stage.
* "bounding_box_growth" is a positive float that is the growth of the bounding box.
* "bounding_box_height" is a positive float that is the base width of the bounding box at its smallest growth stage.
* "bounding_box_width" is a positive float that is the base height of the bounding box at its smallest growth stage.
* "color" is the colour that the "gene" will be when looking at the Gene Modification Table. It may be a hexadecimal starting with 0x. However, this may cause an error if using any IDE if making a mod, and as such should be in decimal format. Since decimal colour pickers are rare, [this conversion tool may be used](https://www.rapidtables.com/convert/number/decimal-to-hex.html). 
* "models" is a new block of resource locations that identifies the model to be used. As of 1.4.0, there are 24 models built-in. [More may be added via a mod.](https://github.com/willatendo/Fossils-And-Archaeology-Legacy/wiki/Model-Identifiers) It must include "model" and can optionally take in a "knocked_out_model" field (only used for Tyrannosaurus), a "flying_model" field (only used by Pteranodon), or a "landing_model" field (only used by Pteranodon) that will otherwise be the default "model" field.
* "name" is a component that will appear whenever the Coat Type is referenced in-game.
* "pattern" is a component that will show in the Gene Modification Table when hovering over the "gene."
* "textures" is a new block of resource locations for textures. It must include a "texture" and can optionally take in a "knocked_out_texture" field (only used for Tyrannosaurus), an "aggressive_texture" field (used for Dilophosaurus and Tyrannosaurus), a "baby_texture " field, or a "aggressive_baby_texture" field (only used for Dilophosaurus) that will otherwise be the default "texture" field.