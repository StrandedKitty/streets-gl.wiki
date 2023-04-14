This page addresses some issues regarding the data sources and suggests some ways to improve the current situation.

## Map data

Utilising Overpass API for querying individual tiles is very inefficient, slow, and puts public API instances under lots of stress. Also it has several limitations.

Firstly, when querying features in a certain bounding box there is no way to access areas that fully cover this bounding box, but don't intersect it. This problem is mostly pronounced with area features that tend to cover very large areas of the map, e.g. landuse=*. 

Secondly, it doesn't provide a way to access the global polygon formed by coastlines. 

The solution here is to use pre-sliced tiles. There are some services such as Mapbox that provide vector tiles, but the amount of data that such tiles contain is very limited. For instance, Mapbox simplifies the geometry store in their vector tiles and lefts out a lot of tags from the original OSM data.

Ideally, we need a custom generator that can build vector tiles preserving detailed geometry and storing custom per-feature metadata. Personally, I've never dealt with solutions for generating tiles, and I have yet to look into this topic. This problem needs to be addressed as soon as possible. However, I need to know if it's worth the effort since it would likely be a significant time sink for me.

## Elevation data

To render terrain elevation Streets GL relies on elevation tiles provided by Mapbox. Unfortunately, the quality of this tileset is not perfect in a lot of places: sometimes it's poorly interpolated and has “blocky” appearance or the data is outdated.

Furthermore, Mapbox says that this tileset is not going to be updated, and instead they are going to focus on a new optimized tileset which has far inferior precision which renders it unusable for this application.

Ideally, we need to either move to a different provider of elevation data sliced into tiles (if such exists), or build a custom solution using publicly available elevation data. For now, this is not a priority as there are more important aspects to focus on.