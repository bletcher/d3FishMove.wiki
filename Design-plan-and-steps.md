
##Sample data
**df columns**
  -sample date id species river section len sex family year season

###Things to add

Stream shapefile 
Add stream width to look at packing/density by section. 
Circles attr // species,length,family,recipient/donor section states (e.g. biomass)  
Birth pool  
Death pool? color by sample last seen

Summary on the bottom of #, % moving up/staying/moving down

Hierarchical up-aggregating - for #/section and movement kernel and other potential metrics allow picking level of aggregation: all, spp*season+river (all combos). Ability to pick different levels and to get details on demand from the desired level.

Add tributaries - need to figure out best way. Three panels to left of primary graph?

###moving the dots
.force?
  -collisions
path
  -separate lanes for moving up/staying/moving down? or order by size?
  - or fish going upstream go on an arc to the left and 'get off' at the correct section - likewise for downstream fish on the right.
  - intensity = distance moved
  -jiggle fish before they stay, or color-code fish before/after moving

##Antenna data
**df columns**
  -sample date id species antenna river? section? sex family

# Big Picture Things to Add
Consider a heat map of p(moving to each section) on the network, based on selecting any one section in the network. Based on model results, not raw data.

Consider an alluvial map like [http://nickrabinowitz.com/projects/d3/alluvial/alluvial-dynamic.html] to show flows of fish over time from section to section. Could line up whole network and rank by section # or by count/biomass. Could select a section (or maybe a fish within a section) and trace future sections.


#Done
-[x ] Scales for all points and lines
Histogram on the side for count

As an option or second panel, center locations on current section - show up/down movement. add sideways histogram this naturally shows movement kernel. good way way to evaluate model of kernel. show overall kernel, and compare to current year.
  - put this next to the 'state' graph of locations

[done] Select-a-fish, and add a trace for the selected fish
[done, first one only] Select-a-group of fish - single section by clicking on bar (fish move from), single section by cntl-clicking on bar (fish move to), single section by double clicking on bar (fish ever move to or from)
[done] Color by enc? grey for enc=0 