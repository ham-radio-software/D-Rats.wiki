D-RATS Maps are based on open streetmap tiles.
Each zoom level has a different set of tiles. 
Map tiles are downloaded locally when the map is pointed to a certain location, 
and then retained both for performance and offline use 
until a configurable threshold has not reached.

This allows to use D-Rats maps without internet connection. 
Important is to browse in advance the location of interest or bulk download the map tiles of a certain area.


more infos:
http://wiki.openstreetmap.org/wiki/Tiles

In the preferences it is now possible to indicate a different map server where to get the map tiles:

    Openstreetmap:    (standard)
    http://tile.openstreetmap.org

-    Mapquest:
    http://otile1.mqcdn.com/tiles/1.0.0/osm/
    http://otile2.mqcdn.com/tiles/1.0.0/osm/
    http://otile3.mqcdn.com/tiles/1.0.0/osm/
    http://otile4.mqcdn.com/tiles/1.0.0/osm/
           
    CycleMap
    http://a.tile.thunderforest.com/cycle

NOTE: The D-Rats Mapdownloader application has been discontinued -- please use one of
the exisitng opensource tools to download the maps tiles to use offline in D-Rats .

You can use JTileDownloader (also discontinued, but could still be used to download maps from mapservers which have no autentication)
http://wiki.openstreetmap.org/index.php/JTileDownloader

The map site URL are:

         Base map:     Openstreetmap
         cycle map:    OpenCycleMap

When downloaded just move the tile folders under the right map folder in D.Rats, e.g:

         Base map:     C:\Users\<username>\AppData\Roaming\D-RATS\maps\base
         Cycle map:    C:\Users\<username>\AppData\Roaming\D-RATS\maps\cycle
