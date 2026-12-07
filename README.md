# Impervious Mapper (QGIS)

Maps impervious and pervious area for any area in the US from NAIP aerial imagery, inside QGIS.

Classes: streets/sidewalks/hardscape, buildings, parking lots, pervious, water. Output is a land cover layer, an impervious/pervious layer and summary tables (acres and percent) placed next to your area.

## Install (once, no admin rights)

1. Download **impervious_mapper.py** from the [latest release](https://github.com/JRConnect1/impervious-mapper/releases/latest).
2. In QGIS open the Processing Toolbox, click the Python icon at the top of the toolbox and choose **Add Script to Toolbox...**, then pick the file.
3. The tool appears under **Scripts > Impervious mapping > Map impervious / pervious area (NAIP)**.

The first run downloads the code, the model (about 100 MB) and any missing Python packages into your own app folder (%LOCALAPPDATA%\ImperviousMapper). Later runs start right away, and the tool updates itself when a new release is published.

Needs QGIS 3.34 or newer on Windows and internet access to github.com, planetarycomputer.microsoft.com and the public map servers listed below.

## Use

Pick a polygon layer for the area (or draw one in a scratch layer), or type an address or GPS coordinates with a radius. Leave "Use published building / street / parking layers" checked for the best result.

## How it works

1. A trained deep learning model classifies the latest NAIP aerial (0.6 m, colour + infrared). Tree canopy counts as the surface underneath.
2. Published layers are stacked on top (top wins): building outlines lined up with the roofs, then street pavement, then parking lots.
3. Areas smaller than 25 sq ft are merged into their neighbours, and everything is clipped to your area.

## Data sources (all public)

- USDA NAIP imagery via Microsoft Planetary Computer
- San Diego: City of San Diego / SanGIS building outlines and paving widths, SANDAG right-of-way and land use
- LA County: LARIAC building outlines and 2023 land cover
- Elsewhere: Overture Maps buildings and parking (includes OpenStreetMap data, ODbL)

Results are planning-level estimates. Check them against the imagery before using them for design or compliance.
