This is a list of the rendered maps I have made throughout this process. They all link to their location in the repository (which is a pdf with more detail than the svg image below), and the story behind their generation can be found in the corresponding blog entry in the wiki which is linked as the module title.

# [1.2](https://github.com/alec-m13/GIS/wiki/Project-1:-Intro-to-QGIS#module-12)

My very first map. Actually in color.
<figure><a href="https://github.com/alec-m13/GIS/blob/main/Module_1/Module_1_2/rendered/MN_hospitals_and_nursing_homes.pdf"><img src="https://raw.githubusercontent.com/alec-m13/GIS/main/Module_1/Module_1_2/rendered/MN_hospitals_and_nursing_homes.svg" height="350"></a><caption>Hospitals and Nursing Homes in Minnesota</caption></figure>

_______________________
Figured out how to properly display a map complete with scale and north pointer.

<figure><a href="https://github.com/alec-m13/GIS/blob/main/Module_1/Module_1_2/rendered/MN_Heart_Disease_Mortality_and_Facilities_Locations.pdf"><img src="https://github.com/alec-m13/GIS/blob/2539a31bb39ca131ccb149fc8ceb19fadbf9ffd6/Module_1/Module_1_2/rendered/MN_Heart_Disease_Mortality_and_Facilities_Locations.svg" height="350"></a><caption>Minnesota Heart Disease Mortality and Facilities Locations</caption></figure>

# [1.3](https://github.com/alec-m13/GIS/wiki/Project-1:-Intro-to-QGIS#module-13)

Practiced with coordinates using some health care facilities in Maryland. Here is the map in global `(WGS_84)` coordinates:
<figure><a href="https://github.com/alec-m13/GIS/blob/main/Module_1/Module_1_3/rendered/MD_Global.pdf"><img src="https://github.com/alec-m13/GIS/blob/a406bd94f50578af6c273c6d054952d59c50f461/Module_1/Module_1_3/rendered/MD_Global.svg" height="350"></a></figure>

And here is the same map in local Maryland `(NAD_1983_2011_StatePlane_Maryland_FIPS_1900)` coordinates:
<figure><a href="https://github.com/alec-m13/GIS/blob/main/Module_1/Module_1_3/rendered/MD_MD.pdf"><img src="https://github.com/alec-m13/GIS/blob/a406bd94f50578af6c273c6d054952d59c50f461/Module_1/Module_1_3/rendered/MD_MD.svg" height="350"></a></figure>

They are zoomed the same. The comparison shows clear stretching of the state in global coordinates compared to the more appropriate local ones.

# [1.4](https://github.com/alec-m13/GIS/wiki/Project-1:-Intro-to-QGIS#module-14)

Learned how to join data tables and select vector layers from attribute value.
<figure><a href="https://github.com/alec-m13/GIS/blob/737c9a3eccda1c363c5c68a737c5945e30d86d8d/Module_1/Module_1_4/rendered/unemp_gt50.pdf"><img src="https://github.com/alec-m13/GIS/blob/737c9a3eccda1c363c5c68a737c5945e30d86d8d/Module_1/Module_1_4/rendered/unemp_gt50.svg" height="350"></a><caption>NY State Census Tracts with Unemployment At Least 50%</caption></figure>

It's hard to see because the tracts are so small and there are so few with such high unemployment, but there are a few in NYC and a few on the Western edge of the state.

# [2.1](https://github.com/alec-m13/GIS/wiki/Project-1:-Intro-to-QGIS#module-21)

Learned how to utilize the spacial aspect of data. Appended the count of McDonald's restaurants to Minnesota census tracts and made a map to show it.
<figure><a href="https://github.com/alec-m13/GIS/blob/78dcfbef9fd0b74e8ebecd2dc80ea6f9d37e848d/Module_2/Module_2_1/rendered/MN_cns_trct_MD_ct.pdf"><img src="https://github.com/alec-m13/GIS/blob/78dcfbef9fd0b74e8ebecd2dc80ea6f9d37e848d/Module_2/Module_2_1/rendered/MN_cns_trct_MD_ct.svg" height="350"></a><caption>McDonald's restaurant locations per Minnesota census tract</caption></figure>

I could have chosen different colors to make the locations stand out more, but I couldn't resist the temptation to use the classic yellow and red. Also this is my first overlay.

# [2.2](https://github.com/alec-m13/GIS/wiki/Project-1:-Intro-to-QGIS#module-22)

Learned how to use the field calculator. Took some census data from NY which had population counts and computed the area and a population percentage in each tract.

<figure><a href="https://github.com/alec-m13/GIS/blob/161ce07e330df674cfaef7993bd0033128387b0f/Module_2/Module_2_2/rendered/tracts_area.pdf"><img src="https://github.com/alec-m13/GIS/blob/161ce07e330df674cfaef7993bd0033128387b0f/Module_2/Module_2_2/rendered/tracts_area.svg" height="350"></a><caption>Census tracts in NY by area</caption></figure>

<figure> <a href="https://github.com/alec-m13/GIS/blob/161ce07e330df674cfaef7993bd0033128387b0f/Module_2/Module_2_2/rendered/pct_65p.pdf"><img src="https://github.com/alec-m13/GIS/blob/161ce07e330df674cfaef7993bd0033128387b0f/Module_2/Module_2_2/rendered/pct_65p.svg" height="350"></a><caption>Census tracts in NY by percentage of population over 65</caption></figure>

# [2.4](https://github.com/alec-m13/GIS/wiki/Project-1:-Intro-to-QGIS#module-24)

Practiced with some geoprocessing tools. Dissolved NY counties into EMS regions. Combined urban, rural, and unknown FQHCs statewide into a statewide list of health centers, clipped that to just Central NY EMS region, and found which parts of Central NY are within 10 miles of a Central NY health center.

<figure><a href="https://github.com/alec-m13/GIS/blob/39ac46619a0a50d94c4b4fe4b24a782e4c41186a/Module_2/Module_2_4/rendered/Central_NY_FQHC_10mi.pdf"><img src="https://github.com/alec-m13/GIS/blob/39ac46619a0a50d94c4b4fe4b24a782e4c41186a/Module_2/Module_2_4/rendered/Central_NY_FQHC_10mi.svg" height="350"></a><caption>Central NY within 10 miles of a Central NY FQHC</caption></figure>

# [2.5](https://github.com/alec-m13/GIS/wiki/Project-1:-Intro-to-QGIS#module-25)

Geocoded a list of particular retailers, getting their locations from their addresses.

<figure><a href="https://github.com/alec-m13/GIS/blob/94299615ea153710f1300f2e7cc9115eb47c45a0/Module_2/Module_2_5/rendered/snap.pdf"><img src="https://github.com/alec-m13/GIS/blob/94299615ea153710f1300f2e7cc9115eb47c45a0/Module_2/Module_2_5/rendered/snap.svg" height="350"></a><caption>Maryland Retailers which Accepted SNAP Benefits, 2016</caption></figure>

# [3.1](https://github.com/alec-m13/GIS/wiki/Project-1:-Intro-to-QGIS#module-31)

This one was fun because my computer couldn't handle the calculation required, to find all census tracts in NY state whose centroids lie within a 15 minute drive from a Rite Aid pharmacy. I had to come up with ways to simplify the process. First I localized by clipping everything to one county, Cattaraugus county, chosen because it has lots of space, a few Rite Aids, several census tracts, and not too many roads. Here is the result of that:
<figure><a href="https://github.com/alec-m13/GIS/blob/de70ecae86d7a2e9787a197b44242755d766a440/Module_3/Module_3_1/rendered/Cattaraugus.pdf"><img src="https://github.com/alec-m13/GIS/blob/de70ecae86d7a2e9787a197b44242755d766a440/Module_3/Module_3_1/rendered/Cattaraugus.png" height="350"></a><caption>Parts of Cattaraugus County Within 15 Minutes of a Rite Aid Pharmacy</figure>

Then I found a simpler version of street data and was able to compute the service area from it. I couldn't process that layer in any way since my computer kept crashing but at least I got the layer.
<figure><a href="https://github.com/alec-m13/GIS/blob/6d90c3f7a4c3d36a7a7f27d5fcaeac77ad029ec9/Module_3/Module_3_1/rendered/riteaid_15min_network.png"><img src="https://github.com/alec-m13/GIS/blob/6d90c3f7a4c3d36a7a7f27d5fcaeac77ad029ec9/Module_3/Module_3_1/rendered/riteaid_15min_network.png" height="350"></a><caption>Parts of NY Within 15 Minutes of a Rite Aid</caption></figure>

# [3.2](https://github.com/alec-m13/GIS/wiki/Project-1:-Intro-to-QGIS#module-32)

This module involved computing spatial analysis/raster data from the liquor stores in Louisiana.
<figure><a href="https://github.com/alec-m13/GIS/blob/a46769f1ad149e0ec6d466a876edca5bda4af955/Module_3/Module_3_2/rendered/liquor_heatmap.pdf"><img src="https://github.com/alec-m13/GIS/blob/a46769f1ad149e0ec6d466a876edca5bda4af955/Module_3/Module_3_2/rendered/liquor_heatmap.svg" height="350"></a><caption>Heatmap of Liquor Stores in Louisiana</caption></figure>
<figure><a href="https://github.com/alec-m13/GIS/blob/a46769f1ad149e0ec6d466a876edca5bda4af955/Module_3/Module_3_2/rendered/liquor_heatmap_with_stores.pdf"><img src="https://github.com/alec-m13/GIS/blob/a46769f1ad149e0ec6d466a876edca5bda4af955/Module_3/Module_3_2/rendered/liquor_heatmap_with_stores.svg" height="350"></a><caption>Heatmap of Liquor Stores in Louisiana with Locations</caption></figure>
<figure><a href="https://github.com/alec-m13/GIS/blob/a46769f1ad149e0ec6d466a876edca5bda4af955/Module_3/Module_3_2/rendered/liquor_store_mean.pdf"><img src="https://github.com/alec-m13/GIS/blob/a46769f1ad149e0ec6d466a876edca5bda4af955/Module_3/Module_3_2/rendered/liquor_store_mean.svg" height="350"></a><caption>Density of Liquor Stores in Louisiana</caption></figure>

# [3.3](https://github.com/alec-m13/GIS/wiki/Project-1:-Intro-to-QGIS#module-33)

## Part 1

This calculation is to find all below-poverty-level Twin Cities residents who live within half a mile (by road) of a FQHC. Depending on convexity parameter I calculated anywhere from 24,500 to 51,800. The lower end estimate from concave polygons should be more accurate.

<figure><a href="https://github.com/alec-m13/GIS/blob/8031a7d2e4c0e05b3b8de5f11ebdd71544ea790d/Module_3/Module_3_3/rendered/half_mile_polygons.pdf"><img src="https://github.com/alec-m13/GIS/blob/8031a7d2e4c0e05b3b8de5f11ebdd71544ea790d/Module_3/Module_3_3/rendered/half_mile_polygons.png" height="350"></a><caption>Twin Cities Residents Within 1/2 Mile of a FQHC, Concave</caption></figure>

<figure><a href="https://github.com/alec-m13/GIS/blob/002be7c18eeff6c64813a737fb1c644acab3b528/Module_3/Module_3_3/rendered/half_mile_convex.pdf"><img src="https://github.com/alec-m13/GIS/blob/002be7c18eeff6c64813a737fb1c644acab3b528/Module_3/Module_3_3/rendered/half_mile_convex.png" height="350"></a><caption>Twin Cities Residents Within 1/2 Mile of a FQHC, Convex</caption></figure>

## Part 2

Here I am computing the average distance to the nearest pharmacy in Minnesota, starting by population-weighted census tract centroids and averaging over the nearest 5 pharmacies. The computation is repeated for Euclidean distance and road network distance.

I had difficulty with the network analysis, the same memory issues as in module 3.1. Here is one example of a broken calculation.

<figure><a href="https://github.com/alec-m13/GIS/blob/002be7c18eeff6c64813a737fb1c644acab3b528/Module_3/Module_3_3/rendered/broken_graph.pdf"><img src="https://github.com/alec-m13/GIS/blob/002be7c18eeff6c64813a737fb1c644acab3b528/Module_3/Module_3_3/rendered/broken_graph.png" height="350"></a><caption>Census Tracts Connected To 5 Nearest Pharmacies in Minnesota</caption></figure>