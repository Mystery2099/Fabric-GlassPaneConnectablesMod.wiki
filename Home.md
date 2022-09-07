This mod is very simple, it uses a Mixin to check if a block is in the "glass_pane_connectables" tag and if it is, the glass pane the "connectsTo" method in the PaneBlock class will return true, making glass panes connect to the block in the tag. 

This mod is useless on its own and is only useful if another mod installed or a datapack installed adds any blocks to the tag.

The path to for the tag in a mod or a datapack is "data/c/tags/blocks/glass_pane_connectables.json".