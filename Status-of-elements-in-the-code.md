#What?
This page defines the status of particular elements. Whether they're deprecated, slated to be deprecated or now removed from the code. Whether retaining code using this element in your mod will in any way, shape or form break the functionality of your mod.

**From existing to removed:**  
* An element will be listed as to be deprecated.
* Next release, this element is now deprecated.
* Next release, this element is now removed.

##To be deprecated
Elements listed as to be deprecated are slated for deprecation, but no modifications have been made yet, and as such no alternative to this element exists in the code yet.  
  

##Deprecated
Elements listed as deprecated still exist, so that your code will not break, but have a preferred and alternative way to accomplish the same thing instead.
  

##Removed
Elements listed as removed have been removed from the code, and mods utilizing this code will break.

**l1mobs, l2mobs, and l3mobs lists**  
These lists contained all enemies that are encounterable for a given player level, but have been removed. Instead simply define the level of the enemy during initiation of it (`enemies['enemy'] = Enemy(...)`)