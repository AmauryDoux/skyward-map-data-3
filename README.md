# Skyward Dispatch map data, part 3 (terrain)

Terrain the game's 3D flight view loads around every game airport (SD-743).

| Folder | What | Cell | Resolution |
|---|---|---|---|
| `h/` | Ground height, one 1 x 1 degree cell for each cell that holds a game airport (5,860 cells), 3 x 3 cells per bundle | 1 degree | 600 px a side (about 180 m east-west at the equator, from 90 m source data averaged) |

Format: bundle = `SKYI` + u32 header length + JSON header `{"cells":[{la,lo,px,t:[[offset,length]]}]}` + lossless WebP
images. Height in metres = (R << 8 | G) - 500, rows from the north edge. `h/h.json` maps "lat,lon" to [bundle, px].

Source: Copernicus DEM GLO-90. Licence: free of charge, worldwide, for any lawful use including commercial, with this
attribution: "Copernicus DEM - produced using Copernicus WorldDEM-30 (c) DLR e.V. 2010-2014 and (c) Airbus Defence
and Space GmbH 2014-2018 provided under COPERNICUS by the European Union and ESA; all rights reserved". See LICENSE.
