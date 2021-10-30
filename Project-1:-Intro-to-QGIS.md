# Module 1.1

The CDC tutorial is written very specifically for ArcGIS Desktop, but I want to use open source software so I am using QGIS. This means I have to first learn how QGIS works so I can adapt the CDC tutorial. Luckily QGIS has its own tutorials to follow, so I will start with the [user manual](https://docs.qgis.org/3.10/en/docs/user_manual/index.html) and more specifically the [getting started](https://docs.qgis.org/3.10/en/docs/user_manual/introduction/getting_started.html) section.

## First Steps

The first step is to install and organize. I installed QGIS and see that there is a `project` feature. This may come in handy later so I'm creating a new project called `project_headquarters` and saving it in the repository.

The tutorial starts with sample data from a folder called [QGIS-Sample-Data-master](https://github.com/qgis/QGIS-Sample-Data/archive/master.zip), so I'm saving that to the repository. But I don't want to include the actual GIS data in my repository, so I set up a .gitignore to ignore the GIS data itself. I added a link to the source in the folder which will remain unignored. It may be overkill to describe this step in such detail but this is my first `.gitignore` so I thought it was worth mentioning.

## Sample Session: Loading raster and vector layers

This tutorial module is to open and visualize vector and raster layers from a sample data file. It involves a raster image of Alaska and vector data of some lakes. The tutorial then has us add name labels to the lakes and make them easier to read, then export the map. I stopped before the export because I've probably seen enough for the first CDC module, which was just to open some data.

## CDC 1.1

This tutorial is on a different data set, so I start by removing the Alaska layers. The tutorial starts by opening ArcCatalog and looking at the files. It looks like the Browser panel is the equivalent here to ArcCatalog. The information does not show up as fewer files like the CDC tutorial says it would, but there is a way to filter what is shown so there is probably a way to get it to show the fewer files like in the tutorial. Entering specific file extensions seems to work, and that's probably what the CDC tutorial is talking about. Just playing around for a minute I can get it to look mostly the same by filtering with `.gdb|.shp|.dbf|.xls`. One step is to add `.zip` filetype, I can add that to the filter and it seems to do the same thing.

The section about viewing data attributes of the shape file `MN_tract10_prj_carto.shp` is pretty simple to do in QGIS, so I did that. I don't see a way of viewing `contents` from here but `preview` showed a picture of Minnesota and the attributes are visible under the `attributes` tab. The `metadata` tab has metadata information in it so that looks like it works.

Now for the exciting part: creating a new folder. I can make a new folder by right clicking on the parent folder. Drag and drop seems to be (as per [issue tracker](https://trac.qgis.org/issues/14768)) not designed for copying/moving files, so that's weird. Oh well, I can move them outside of QGIS. There are more files involving Minnesota than the 4 listed; I'll move all the Minnesota files.

Now I'm stuck since I can't open a `.gdb` file. The tutorial goes into looking at `Minnesota_env.gdb`. After 3 hours of following various tutorials for how to open `.gdb` in QGIS to no avial, I decided to convert `Minnesota_env.gdb` to a different format to see if that works. So I redownloaded the CDC data, tarred `Minnesoate_env.gdb`, and uploaded it to a converter on [mygeodata.cloud](https://mygeodata.cloud/converter/gdb-to-xlsx) for conversion. This failed to convert the file, so I uploaded the entire dataset and tried again. It did not recognize the `Minnesota_env.gdb` component, so I'm calling it a loss and moving onto the next part of the tutorial.

The last part of this tutorial is to open `cb2013_us_county_5m.kmz` in the native file explorer. On Linux this extracts the contents, which did not seem to be the right thing to do. Instead I opened it in QGIS and saw the data, the counties of the USA.

## Conclusion

CDC 1.1 was supposed to take 15 minutes just opening some files. I was able to easily open most of the files, but the one `.gdb` file I was unable to open. Over the course of an entire afternoon I remained unable to open it. I was also unable to convert it to any other format, so I'm not sure what's going on there. If this problem persists with other files then it will be a major issue worth figuring out, and it may end up that ultimately the file format just won't open without Esri-branded software, but that seems unlikely since Esri makes (and I have installed) free read-only tools for these files so I'm not sure what's going on here. Hopefully the rest of the tutorial will still work out.

# Module 1.2

CDC 1.2 looks to be about layers. What layers are, how they work, how to use them, etc. The files involved are `.shp` files so they should open just fine.

## CDC 1.2

The tutorial starts off with creating a new map. There is a map view tool in QGIS which may or may not be an equivalent, so I'll open it and see where it comes in later. I am supposed to save the map as a `.gdb` but that format was causing issues before, so I'll try a different format if I find myself in that stage. There's also a step about linking a folder, but I believe that is already done with the browser panel.

Ok time for data import. I import the `MN_Counties_HeartMrt_over65_1214.shp` file. I had to change coordinate system but was able to find the right one from the metadata. This file shows the counties of Minnesota, as suggested by the name, so that's good. Now to import the other file, `MN_CMSApprovedFacilities_2015.shp`. It has a different coordinate system but they seem to be playing together nicely.

We are diving into the data contained in the facilities map. There's name, phone number, address, city, and counts of staff and beds and such. Also there's facility type. I am supposed to recognize that facility type is qualitative. Done. I believe up next is to add a layer to display the facility type on the map, since it's qualitative.

The technical process for adding symbolization is different since it's a different program but the QGIS tutorial I did earlier showed how to add labels and that looks like what we are doing now, so I'll go to that menu. There's a symbology tab so that has to be the right one. We are only supposed to show nursing facilities and hospitals, so I can see where that choice is made and I can make that choice. I can even group up the various types of nursing facilities like it asks.

I changed the color so now hospitals and nursing facilities appear distinct. I could change the shape of the markers but the circle is sufficient. I'll try to export this map now since the next stage involves more data. It's saved as `MN_hospitals_and_nursing_homes.pdf` in the `rendered` folder of module 1.2. There is no legend, but that will probably be covered later so I'll leave it for now.

The next step is to add a new data frame. I don't see a direct equivalent of this, but I can group up the two layers used so far and call the group `hospitals_and_nursing_homes`, then toggle it all at once, so I'll do that. Then I'll create another group which will serve as the second map. But it says name the layers `Heart Disease Mortality` and `CMS Approved Facilities`, so I'll use those names instead.

We are going to show something called `HrtMrt_65p` which is heart rate mortality in those over 65, though I don't know the units. The tutorial claims it is percent but the values are 600-1100, maybe it's per hundred thousand? I am supposed to set a quantile scale for this, so I do that ranging from light to dark yellow.

This may not be the best place organizationally to mention it but the legend is added in print layout. It looks like print layout is where maps are constructed for final display. I feel like I am getting the hang of this module, I'm going to mess around with layers, map themes, and print view and see if I can replicate the desired final product. The user manual is very well written for these things.

## Conclusion

Module 1.2 was great! I was able to open some data and display it as some maps. I was even able to get two maps and some other items (scale, north arrow) on one page. There's still a lot to do but it already is starting to feel like I'm understanding enough that the QGIS/ArcGIS split is not as important as it was in the previous module. The only hangups for 1.2 were easy enough to figure out using the QGIS manual and that is a good feeling, as opposed to the hangups from 1.1 (file format issues) which may or may not ever get resolved.

# Module 1.3

Module 1.3 is about coordinate systems. I know the mathematician's version of [coordinate systems](https://en.wikipedia.org/wiki/Atlas_(topology)) which is basically a direct generalization of this, so I feel pretty confident in my understanding of the theory relevant for today. I have yet to see how much that actually helps in practice, though.

After a little global cleanup (file_name_consistency and some readme cleanup) I'm ready to start the module. This one is called `learning_coordinates.qgz`, I sure hope that name turns out to be accurate. Here we go.

## CDC 1.3

Start with a new map and add the data from `MD_FQHCs.dbf`. I believe I have done the equivalent of this with the new project `learning_coordinates.qgz`. Already I have an unforseen issue: the project is saved too locally to find the data for the module. But I fixed that by setting the home folder to module 1.3 instead of Layer_Defs so it's all good. `MD_FQHCs.dbf` added.

This file has health care facilities and their geographic locations. The file itself does not say what coordinate system is being used, but the module claims that the source states it is WGS 1984. I'm using the module as the source (still have to figure out how to properly cite these GIS sources) so that is correct. Getting the xy data wasn't super obvious but [stack exchange](https://gis.stackexchange.com/a/280227) to the rescue! Now it's easy. There's something about setting the coordinate system to WGS 1984 but it looks like the project's coordinate system is already WGS 84 so that looks correct. That created a temporary layer so I saved it. Since this is a layer I saved it in `Layer_Defs` as `MD_FQHCs_xy`.

Now to add the counties from `MD_Counties`. The tutorial says to expect unknown spatial reference so that should be fun to figure out. According to the CDC module, according to the data provider the coordinates are (NAD) 1983 (2011) (Meters). I'll refrain from wondering about the two different years in this format (there's probably a good explanation already on stack exchange) and try to set the layer to use those coordinates. I successfully set the CRS to `NAD_1983_2011_StatePlane_Maryland_FIPS_1900` and even changed it to the same but in feet to watch it fail, because you have to see something fail to learn it better. Then back to meters to unfail.

There was a detailed process to change the project's coordinates to Maryland 1983/2011, but I was able to do it with one click by right clicking the county layer and there's an option for "Set Project CRS from Layer." I believe that did what the tutorial requested, and it did warp the map presumably because now we are using different coordinates.

Ah I see. I did the next step instead of the one I should have. The tutorial wants the facilities layer to transform to Maryland's coordinates. Ok I'll try to do that.

I messed up some stuff so I'm starting over. Add the facilities and reset all coordinates to `WGS 84`. Add the counties and set their coordinates to Maryland special. Now it looks right but we're still in non-Maryland coordinates since it's all warped. Trying to project the facilities to Maryland coordinates... It turns out the problem was I was using *Assign projection* instead of *Reproject layer*. Whatever, it works now. Also I changed the project's coordinates to Maryland and it all looks good. Also I changed the project coordinates back to MD, easy peasy.

## Conclusion

Module 1.3 was a simple exercise in assigning coordinates. It took longer than the module claimed it would (as expected) because QGIS has a different way of doing things, but it ended up being totally equivalent and nothing was unnecessarily difficult to adapt. I was able to use XY data from a table (that took the longest to figure out) and do some coordinate assignments so that the layers are consistently coordinated and everything looks correct. The Maryland coordinates at first looked off but very quickly began to look like a better choice than global coordinates, which makes sense. I exported before and after the final transformation to show the difference.

# Module 1.4

Module 1.4 looks like we will be going into data files and looking at/manipulating the data directly using the GIS program. It's always good to know what the data actually looks like so this module seems like a good step for that reason. For some reason (probably some kind of backwards compatibility) the `.dbf` file cannot exceed 2 GB, so that's good to know. There's some restriction on column names too, like they can't be longer than 10 characters.

In terms of table data formats it says `.csv` is the best of the Excel formats, which makes sense since `.csv` isn't excel at all but pure text. And it says to convert to `.dbf` whenever possible. I can probably find a table converter for free online so that's good, and my office software (LibreOffice) can read/write `.dbf`, so all good there. There's some talk about selections, choosing particular subsets of the data by querying and working on it. This will no doubt be different in QGIS than ArcGIS but this type of stuff will be well-documented and shouldn't be too hard to adapt. It's hard to say for sure but this looks like it should be a fairly smooth module, maybe a little challenge adapting to QGIS but it shouldn't be too bad.

## CDC 1.4

Module 1.4 is to add some NY census data to data from 2012 American Community Survey (ACS) and display the result. Sounds good. There's a lot that this module will teach so that's exciting.

I start by setting up the project. This is different in QGIS but I'm getting a new project structure format down so I do that. It's saved as a QGIS project in the Layer_Defs folder. Maybe in the future it should be saved somewhere else but this still seems good enough for now. Import the `NY_Tract_2012_prj.shp` and `NY_Trt_ACS2012.dbf` files, done.

We will be adding data to the `NY_Tract_2012_prj.shp` attribute table, so we start by checking out that table. We will be performing the join based on the GEOID value, which appears to be a valid ID system with unique identification for each row so that's good. If I needed to test uniqueness I could figure out a way to do that with the computer's help, but for now I just sorted by it and scrolled around a bit and saw no repeats. I can even find the data type in the properties dialog the same way as it says. GEOID is a string.

Now to find and execute the join algorithm. It is not in the same place as the tutorial said (QGIS vd ArcGIS), it is in the processing toolbox under vector general processes. But I found it so let's try executing it. The dialog was clear, I chose the two layers and the corresponding attributes `(GEOID)`. Now I have a layer which is the result of the join. It has more data now, the combined data of both files.

We are going to clean up the joined layer by removing most of the data and then save it as a `.shp` with only 5 fields, presumably these fields pull from both sources for the join (otherwise the join would not have been necessary). Showing/hiding the fields is done differently in QGIS, it's possible directly from the attribute table now. I just right-clicked and selected "organize columns" which had a good dialog for this. Now to export as a shapefile.

Exporting as an Esri shapefile is easy to find how to do. I set its name to the requested name `NY_Tract_2012_ACS_prj.shp` and export. I couldn't find the equivalent of "All features" which would recognize the attribute column selection from before, so I reselected the relevant attributes here. There should be a way to do this the intended way but if it comes up later I'll look more into it, otherwise for now I'm happy moving on.

Now for the selection portion of the tutorial. There is a "Vecor selection" tab in the processing toolbox which looks like the QGIS version of this material. I am supposed to select by attribute `pct_Unemp` with values at least 50. There are a few, but very few, census tracts with unemployment at least 50%. ArcGIS has an integrated statistics feature, but all I can find in QGIS is a statistics process which you have to run and then open the results in a browser. It was easy to do, but it isn't quite as integrated. It does print the log directly in QGIS and that has the info in it, so the browser isn't strictly necessary. And there are doubtlessly more powerful statistical analyses that QGIS can do too, this is just the basic one.

At this point I am supposed to invert the selection to select unemployment by <50%. I don't see a direct analogue in QGIS, but I can just make another layer and set the selector to <50 unemployment. That's the end of this module, so I will export my map with the unemployment selected and see how that looks. The tracts get pretty small so I will make the boundaries less visible, helping the tiny tracts in the cities not get covered by their boundaries.

## Conclusion

Joining tables was pretty straightforward, especially since the data was primed for joining. Selecting is different in QGIS than in ArcGIS, but the fundamental feature of this module had a direct equivalent so I was able to do that. I made a map of NY state which highlights census tracts with over 50% unemployment. These are very few and very small so the map is hard to read, it would be better to split into zoomed in portions and show those, but that seems beyond the current module so I won't do it.

# Module 2.1

It looks like this module will have us join point data to polygon data. Also more fundamentally we will be learning how to use the spatial aspect of GIS data, so answering questions like how many hospitals are in a region or finding the closest thing. The module talks about topology, and I know the mathematician's version of [topology](https://en.wikipedia.org/wiki/Topology), so that's exciting. Since the data is polygonal it probably helps that I know [cell structures](https://en.wikipedia.org/wiki/CW_complex) too. There's also talk of [cardinality](https://en.wikipedia.org/wiki/Cardinality) which I am very familiar with. This seems like a fun module learning how to utilize spatial information.

## CDC 2.1

We are going to add information about businesses of interest to census tracts. We start by adding the Minnesota tracts, `MN_Tracts_2010.shp`. This file has a lot of data about the tracts like population, education, family, etc. Then we add `MD_USA_CANADA.shp` which is all McDonald's locations in the US and Canada. No surprise there are a lot of them. I don't see any information about them though, just their locations.

We don't start by converting the coordinates of the McDonald's locations to Minnesota coordinates, maybe we will do this after removing the non-Minnesotan locations. Instead we start by selecting all locations which are within 2 miles of Minnesota. I don't see a one-step analogue in QGIS, but I can create a buffer of Minnesota + 2 miles and then intersect the restaurant locations with that, so I do that. That brought it down to 238 locations, much more manageable than the 15k+ previously. Now we export the locations as a file and set the coordinates to MN local.

Up next is to select census tracts which contain a McDonald's restaurant. I did it and at first thought it didn't work, but the tracts which contain McDonald's also happen to be the smallest tracts and I just didn't see them highlighted. That totally makes sense since the small tracts are where lots of people live.

The module posed a question which I will try to answer here. The question is what is the median income of tracts which contain a McDonald's vs those which do not. The answer is $56,235.47 for those which do and $60,786.89 for those which don't. I had to change a setting about invalid geometry to run the difference algorithm to get the tracts which do not contain a McDonald's. That seems alarming but I'll just come back to it if it causes issues later since I don't really know what to do to not get that error right now.

Now to add an attribute to the tracts so that they have a count of McDonald's restaurants which they contain. This seems to be through the "Join attributes by location (summary)" process. That added a column called `FID_count` with the count of McDonald's restaurants in tracts which contain restaurants, but with `NULL` in those which do not. I don't know how to fix that with the table join but I can use the attribute field calculator to create a new column and fix it that way. I use the expression `if("FID_count" IS NULL, 0, "FID_count")` to change null to 0 and keep the numbers. This I save to a new attribute called `MD_ct` and then I delete the `FID_count` column.

That's the end of this module, so I will make a map out of it. I will color the census tracts by how many McDonald's restaurants they contain. I even added an overlay for the St. Paul region.

## Conclusion

I learned how to interact with the spacial aspect of the data. I ran into some issues with shapes being not properly defined, but I will probably be able to figure out how to deal with that with practice. For now I was able to successfully append the count of McDonald's restaurants to a Minnesota census tract map and I am happy with that.

# Module 2.2

This module is about working with the attributes table, adding new fields and populating their data with the field calculator. I had to do some of that in the previous module so I'm expecting this to be not so unfamiliar. I'm excited to see how the field calculator works in more detail.

There's a mention of schema.ini which seems to be a direct tabular editor outside of the GIS program. That seems interesting, I'll keep my eye out for it in the tutorial. ne mentioned application is changing the field type without repopulating the data. That seems like something QGIS should be able to do but I won't know until I try.

## CDC 2.2

We start with NY census tracts from 2010. The data includes population counts total and ranged 0-4, 5-17, etc. We are going to add a data field for area, the area of the tract. Whereas there seems to be a way to populate an existing field with this information in ArcGIS, in QGIS it is done in the field calculator. The calculation expression is just `$area`. I had to set the project units to miles and square miles manually outside the field calculator. I want a map where the larger tracts are darker and the smaller tracts are lighter, just to show that area is properly calculated, so I do that.

Up next we will calculate what percentage of the total population is over 65. First we select only populated tracts.

I tried the vector selection vs extraction and saw the difference. Extraction creates a new layer, selection only selects parts of the current layer. That is good to know, maybe this solves some of the issues I was facing before.

I was able to make a field for percentage of population over 65. I can export that as a map too.

Up next we will correct some misspelled county names. One of the analysis tools is to list all unique values so I can do that to see if any look misspelled. I am not familiar with NY counties (being a lifelong Californian) but the ones we are looking for are "Eri4" and "Esex." I don't see a count of these (the report is saved in the `reports` folder) but "Esex" has only one occurrence so I change it manually to "Essex." I don't think QGIS has a find and replace feature, but I can write a simple expression `if("NAMELSAD10" is 'Eri4 County', 'Erie County', "NAMELSAD10")` for the field calculator to fix the other one. I learned here that double quotes means field value and single quotes means string literal, good to know.

The field calculator runs Python. I still haven't bothered learning Python but I've heard over and over again that it's super easy to learn, so I expect it to be super easy to learn. For now that's the end of the module.

## Conclusion

I got some practice with the field calculator. I made a map showing tract area in NY and then showing tracts by population percent over 65 years old. The field calculator is definitely powerful and I'm sure I will be able to use it for lots of stuff. I've known how to do fancy calculations in excel for as long as I can remember and this feels a lot like that so I know how powerful the field calculator can be.

# Module 2.3

This module is about metadata. There probably won't be much map making.

## CDC 2.3

We start by adding `HC_combo.shp`. It's a bunch of points which fill up the USA including Alaska and Hawaii, and the attribute table has the names of health facilities, sales volume, and employees, along with a few identifiers. There are a lot of points, 260,884 entries. I even found the hospital next to my elementary school. I'm supposed to see some metadata like a summary and a license but I can't see that in QGIS. That's annoying. It might undermine this module. I only see metadata about coordinates and units. My guess is this is another case of file format issues.

## QGIS

I've been looking around and the metadata tools are not very clear what they are. There's a built in tool but it doesn't seem to be doing anything... here's a lot of 404 not found errors when I try updating the metadata stuff through the web button. I don't know what's going on so I'm just moving on.

# Module 2.4

This module looks to be about generic geoprocessing tools. We will get to start forming our own data layers by intersecting, dissolving, buffering, etc.

## CDC 2.4

I start by setting the project's coordinates to NY, specifically `NAD_1983_UTM_Zone_18N`. My only option is `NAD_1983_2011_UTM_Zone_18N` so I choose that. Then I add the three data sources `NY_FQHCs_Rural.shp`, `NY_FQHCs_Unknown.shp`, and `NY_FQHCs_Urban.shp`. I was able to merge the three into one layer and save it as one shapefile.

Now I load the last data, `NY_Counties.shp`, and check that the coordinates all agree. The merged dataset is in global coordinates so I project it to NY coordinates.

Up next will be dissolving county lines and leaving just the boundaries of EMS regions. Dissolution was straightforward and now I see 18 regions. I select Central NY zone by selecting by attribute `EMS_region` with a value of `Central New York`. I export the selection as a shapefile, now I have just the one EMS region.

I need to clip the health centers to just the region selected above. I have done this before so it is familiar and simple to do. Now I have just the one region with just the health centers in that region.

Up next is to find areas which are more than ten miles away from a health center. This concludes the module.

## Conclusion

The geoprocessing tools are powerful and easy to use, which is great. The final map is a little misleading because it is areas of central NY which are within ten miles of a *central NY* FQHC, not just any FQHC, but that was just how the module order went because the goal is to practice with the tools. I could just as easily have included health centers in NY but not in central NY, but which happen to be within ten miles of central NY.

# Module 2.5

This module is about geocoding. I should, after it, know how to convert addresses to geospatial coordinates. I expect the tool to be different in QGIS than ArcGIS but this is a pretty fundamental feature so hopefully my version has full functionality.

## CDC 2.5

I start by opening a file with all 3,999 retailer locations in Maryland in 2016 which accepted SNAP. They are saved with addresses but no coordinate locations so I have to assign those. I installed the plugin `MMQGIS` and assigned the locations that way. I can't get QGIS to recognize the street file so I had to use the online address matching tool. This took a long time and it mismatched some points but most of them look ok. A lot of the tutorial involves specific geocoding tools which it looks like QGIS simply doesn't have, or at least which I can't find in QGIS, so I have to skip the sections about matching by hand.

I am also tasked with assigning metadata, specifically a summary of the shapefile. I do that and am now finished with the module.

## Conclusion

I did some geocoding in this module. I couldn't open the intended street file so I had to use a generic online tool, and that seems to have skipped a major part of the process, but reading about it I would have imported the file as a layer and used it for the MMQGIS tool. If I could open the file in QGIS I would have done so but I couldn't. Anyway I got the coordinates of (most of) the retailers in Maryland in 2016 which accepted SNAP benefits.

# Module 3.1

This module is about network analysis. Network here essentially means [graph](https://en.wikipedia.org/wiki/Graph_(discrete_mathematics)) but with geospatial information attached to the nodes and edges. I am excited to do network analysis since it is right up my alley as a mathematician. The tools will probably be fairly different but QGIS has a network analysis tab build into the toolbox so it should be capable of the tasks in this module.

## CDC 3.1

The overall goal here is to find what percentage of the NY population lives within a 15 minute drive to a Rite-Aid pharmacy. That is an impressive calculation and I'm excited to pull it off.

I start by setting the right coordinates. This is pretty familiar so that's good. Then I add NY state and pharmacies in NY. The state works perfectly but the locations aren't showing up. I have to set the XY from the table like before in module 1.3. I did that and see the businesses, but they don't line up quite right. It's close but definitely not perfect. Ah, I checked the attribute table and some businesses are not actually in New York state. The data includes surrounding states too, so that explains why there are points outside the boundaries. Ok sounds convincing enough, moving on. I saved the data as a shapefile in NY coordinates.

One of the fields of the business data is called `CONAME` which is company name, and one option is `RITE AID`. I select just those and export to a new shapefile. It looks like the module wanted me to do the selection before the XY, but I did XY first. I can't go back and do the table because now QGIS only offers to open the full shapefile, but that's fine. Now I have a shapefile of Rite Aid locations in and near NY state.

It's time to do some network analysis. I'm skipping the network analysis toolbar setup because it is built directly into QGIS. It didn't start off well, though, because the given street data is not working with QGIS. I'm going to give up on trying to open it and instead try to find another source. All I want is streets of NY state so I should be able to find that easily enough... I found a source. The New York state government has a creative commons-accessible [page](http://gis.ny.gov/gisdata/inventories/details.cfm?DSID=932) with streets in the state. I'm going to try using that instead. I got it! I downloaded the geodatabase and opened it in QGIS and now I see all the streets of NY state. Awesome!

Now to do a service area. There is a tool in QGIS for this so I'll use that. Some of the parameters are different but the important ones are the same. I had it compute a service area with time, 900 seconds (15 minutes), in the forwards direction. This took a very long time and ultimately froze my computer but I tried it again. It definitely isn't working right. Many places look correct but there are a lot of dead ends which should not be dead ended. It looks like it is ignoring very many roads, and even the same road but in different directions, missing most accessible streets. Oh well, I have some data and I can figure out what went wrong later.

One of the available files is population weighted census tract centroids. We will use these to count people. I select all centroids which intersect the Rite Aid layer. That didn't select anything and then QGIS crashed again. This process is just too much for my computer I guess. I think I'll try it again but on a single county instead.

## Customizing the Task

I want to try this same task with just one county so that my computer stops crashing. I start by adding labels to the county layer so I can see the county names then scroll around for one with a lot of distance and a few Rite Aid locations and census tracts. Cattaraugus county looks good. I am going to clip all the layers (county, streets, Rite Aids, and census tract centroids) to just Cattaraugus county and then try again.

First I select the county layer by attribute to select Cattaraugus county. Then I clip the layers with the selection to get a new set of layers: Cattaraugus county, the streets of Cattaraugus county, the census centroids in Cattaraugus county, and the Rite Aids in Cattaraugus county. Later I will probably want to buffer the county so as to allow residents to go to a Rite Aid in a different county, but for now it's all just clipped to within county limits.

I run the network analysis. It took mere seconds and looks correct! That's a great sign. I'll export this map since it is the first successful network analysis I was able to do.

I took the service area, split it into components, and then took the convex hull of the components to get the shaded areas. Then I vector selected the census tracts which lie inside the shaded service areas and calculated the total population there. I also calculated the total population of the county. There are 80,317 people in the whole county and 41,399 people in those census tracts whose centroids lie within the Rite Aid zones. Therefore this calculation shows just over half the population of Cattaraugus county lives within 15 minutes of a Rite Aid pharmacy.

I moved on to try doing the same statewide. Boy oh boy has my computer been struggling. New York state has too many streets for my computer, I have to get tricky to work with it. I've never crashed my computer so many times trying to calculate something. The first thing I got to work was to use the simplified street data provided by the state website instead of the full street data. With that I successfully computed the 15 minute service areas statewide. This only works as a line layer, though, so I tried converting that to a polygon layer.

The way I did it previously, by computing components and then taking hulls, won't work because the components algorithm can't handle it. Neither did any of the graph simplification tools like the Douglas-Peuker algorithm, the program just kept crashing. So I tried splitting the service area layer by county, clipping with each county. I learned how batch processes work to do this. First I clipped the county layer with itself using the option to iterate over all shape components. That gave me 62 files, one for each county. Then I tried batch clipping the 15 minute service area layer with the 62 county files. It made it through 19 of them before crashing. Then I tried again, picking up where it left off, and I got 5 or 6 more. When I reached Nassau county I couldn't even clip the results layer with the county directly, it just kept crashing. So that idea didn't quite work. I could probably continue with by splitting Nassau county into even smaller components, maybe by census tract next, but I want to move on for now so I won't do that.

My next idea was to not actually compute a polygon layer. It might count as cheating but I just set the line thickness to pretty thick on the service area layer. The rendered lines overlap into nice polygons, so I rendered that and exported it. There's no way this will work as an svg or a pdf, there's millions of street segments and it would try to include every part. I just exported to png only. This took about an hour but it's done now.

I don't know why the service area is so slow to load. Even drawing it in QGIS takes a long time. The street layer it came from is so much faster, I'm not sure what's wrong with the service layer. I would think the service layer has less geometry so should be faster, but it also has more attributes so maybe that makes it slower somehow? Either way I think my time is better spent moving on and then trying to complete this task after I get a little more experience.

## Conclusion

This was supposed to be a simple network analysis. Find the census tract centroids which are within 15 minutes of a Rite Aid in NY state. It turns out my computer can't handle all that data at once, so I restricted to one county (Cattaraugus county) and did the computation successfully there. Then I tried a few things at the statewide level but couldn't actually finish the task. Finishing this task has made it onto my list of projects to work on after I finish the CDC tutorial.

# Module 3.2

This module is about spatial analysis. There are some tools specialized for raster data so that's interesting. So far we have only used vectors. There are several density tools, kernel density looks especially interesting. There's also interpolation and zonal specifics. Zonal specifics looks like a blend of raster and vector. This module should teach me quite a few analysis tools.

## CDC 3.2

I start by loading the counties of Louisiana. These are in a particular coordinate choice `NAD83/UTM zone 15N` which covers Louisiana so I choose these. Then I load a `.dbf` containing the liquor stores of Louisiana and add a points layer from it, reprojecting it to the LA coordinates. I save it as a shapefile.

The first task is to create a point density raster layer from the liquor stores. I can't find a raster version of this in QGIS, but there is a group by density function here. That's a neat tool but it's not raster so I won't use it. Instead I'll move on to the kernel heatmap and try getting that to work.

I got it to work. It is weighted by sales volume. I'll export the heat map set against the state.

Up next is zonal statistics. I choose the heatmap as the raster layer, the counties as the zone, and calculate count, sum, and mean.

## Conclusion

This one was pretty simple. I couldn't find an analogue of the plain point density, but I was able o do a heatmap and zonal statistics. These worked well. I'm still not confident in working with raster data, but I have a feeling I will always prefer vector just because of how I think about shapes.

# Module 3.3

This module is about proximity relationships and geographic accessibility. I am very excited for this one. The tools look like what I was using trying to do module 3.1 but on a smaller scale so hopefully they will work this time.

All of this theory about distances and topology is very familiar to me from my mathematical background. The concept of a [metric](https://en.wikipedia.org/wiki/Metric_space) is exactly the math version of this.

## CDC 3.3

The goal for part 1 is clear: of the population of Twin Cities MN which is below the poverty level, I will compute the percentage which lives within half a mile by road of a federally qualified health center.

I start by adding the census tracts for Twin Cities and setting appropriate coordinates. Then I add population weighted tract centroids and FQHCs.

The first processing step is to take a Euclidean half mile buffer around the health centers. I dissolved this all because I am using it as a cutter shape for later analysis, I don't care to distinguish which health center is in which part of the buffer. Also presumably the dissolved shapefile is simpler and a smaller file since it carries less information than a nondissolved buffer.

To do the network analysis I have to find and load a streets layer. I found a source from the [Minneapolis city government](https://gisdata.mn.gov/dataset/us-mn-state-metrogis-trans-road-centerlines-gac) which looks perfect for this task. I clipped it to the city layer and now have the streets of Twin Cities as a shapefile.

Now to compute the half mile service area according to streets. I changed the project units to miles and acres so as to compute this. The plugin for computing isoareas is still not working, but I remember reading that it hasn't been updated for a while and doesn't work with QGIS anymore. So I'll try the service area line layer and take my own concave hull of the result.

Changing project units didn't work, so I swapped them back to meters and did the analysis with the meter value instead. That's `804.672` meters. This gave me a nice network. I even preclipped the roads to the half mile buffer to make the algorithm quicker and it was very fast. Now to split into components and take hulls. There are 23 components, interesting to compare with the 56 FQHCs. I ran a nearest-neighbor algorithm with a parameter of 3, so 3 nearest neighbors, and split by component. This was not particularly quick but was done in 5 minutes and looks pretty good. I'll export this picture since it is what I was trying to do with NY state earlier in module 3.1.

There's a lot about the network analyst setup which doesn't apply to me since I am using QGIS. I have to skip that and I'm starting to calculate the populations. First I do the Euclidean buffer, selecting tracts with centroids in that region. I choose to retain only the relevant fields `TotBelow` and `TotPop16`. Taking the sum of `TotBelow`, the population below poverty level, gives 68,484. That's how many people in Twin Cities who live within half a mile Euclidean of a FQHC, modulo their address being equivalent to their tract centroid.

I can sum the total over the whole Twin Cities and that is 157,145 below poverty level. Therefore this calculation gives an answer of %44. Repeating with the network half mile areas instead gives 24,493 or 9%. This is significantly lower than what the module expected, but that's not surprising since I have a different way of generating the polygons. Mine is a lower end estimate, and if I took the convex hull that would be an upper estimate. I did the convex version and got a count of 51,763 or 33%, which agrees with my expectation.

### CDC 3.3 Part 2

Part 2 is about geographic access to pharmacies and pharmacists. I will be computing statewide average distance to the nearest 5 pharmacies, both Euclidean and road-based.

I start by adding the state counties, census tract population-weighted centroids, and pharmacies from the Centers for Medicare and Medicaid Services National Plan and Provider Enumeration System.

I will have to look around for an analogue to the Generate Near Table tool. I found a distance to nearest hub, which seems related but only finds the nearest feature and doesn't allow for network analysis. The distance matrix tool seems correct and with it I created a table of data, each containing a link from one census tract to one pharmacy and the distance (in meters, Euclidean) between them. I can convert them to miles. Taking a straight average of these distances gives a value just under 3, so the average Euclidean distance from each census tract population centroid to the nearest 5 pharmacies is just under 3 miles. The tutorial says the number is just over 3 miles, so those agree very well (2.97 to 3.01).

Now to try again using the street network distance instead of Euclidean distance. First I have to find the streets of Minnesota. I found a file from [Minnesota geospatial commons](https://gisdata.mn.gov/dataset/trans-roads-centerlines) with all the public and some private roads in the state, this looks like what I want. It looks much smaller than the New York equivalent which makes sense since there are fewer people and should mean my computer should be able to handle it. One of the files is called `Primary_Routes_in_Minnesota` and it looks like exactly that, so that's good. I still can't see the metadata about this file which is s a little alarming but I don't need it so it's ok for now.

Now to make a cost matrix. The QNEAT3 plugin has features for this so hopefully those will work. None of them seem to have an option for setting how many matches, so that might cause issues. First I'll run it and see if I can even get the once-through to work. I'm fully expecting it to either crash or take a very long time, but here goes.

After about an hour of processing I now have a table with over 5 million entries. I have a feeling this computed the shortest route from every census tract centroid to every pharmacy in Minnesota. I had the option to do just the table or the shapefile and I chose just the table in case it got too big. I'm glad I did that.

### Extra Steps

I'm going to take the opportunity to do some table manipulations. This file is over 3GB and most of the information is not worth keeping. I want to select the smallest 5 links from every centroid and toss the rest, then I want to join them to the shapefile with population centroids. That way I can recover most of the memory space taken by the result of this calculation while still retaining the information I want from it.

The first thing I want to do is cut out the columns I don't need. There are 6 fields but I only need 3: tract id, pharmacy id, and total cost. So I do this. I can do it straight from the properties dialog and save the change. This cut down the file size to 2.9GB, not much of a decrease but still a little better. Now the only fields are `origin_id`, `destinatio` (sic), and `total_cost`.

I looked around for other people who have had this task and it looks like I should be using SQL to process this giant table. I don't currently know SQL but I actually want SQL to be my next learning language (after this one, GIS, which is my first in the series). So why not try using it for this task?

The thing I found was [this](https://gis.stackexchange.com/questions/404876/the-distance-between-the-points-of-two-layers), a stack exchange question about a similar goal. At one point they run the database SQL query

```
select origin_id, destination_id, min(total_cost) as minimum_travel_cost, geometry
from input1
group by origin_id
```

I read a little bit of an intro to SQL tutorial and I can understand what this code does. The first row sets up the output table structure and slyly calculates the minimum total cost at the same time, the second line is the data source, and the third is how to group together by origin. My task is very similar but instead of the single min I would need the 5 minima. I found some tools which would allow that, the structure will be a little different but I'm sure I can figure it out.

After trying a few of the suggested SQL commands to do this, each one froze my computer. I believe this file is just too big for me to try one-shotting in QGIS SQL. So I'll try a different approach: keep the minima, remove them from the big table, and run the minimum extraction code again to get the second-smallest routes, then repeat until I have 5 sets of minima. It's certainly not the most elegant solution but with the data I already have, and the limitations I keep finding trying to do anything but the most basic processing of the file, it seems to be my easiest option.

To get the first minima I run
```
select origin_id, destinatio, min(total_cost) as total_cost
from input1
group by origin_id
```

This gives me one table with 1334 features, the closest pharmacy to each tract centroid. I save it as a table `min1`. Then I run
```
select origin_id, destinatio, total_cost
from input1
except
select origin_id, destinatio, total_cost
from input2
```
to remove them from the OD matrix. It worked! I removed 1334 from the original matrix. I save this new matrix and repeat. Once I have all 5 levels of shortest paths I will be able to delete the large matrix files and then join the data how I want it and process it to get the answer I am looking for.

Obviously this is not the most efficient algorithm. My idea for doing it right would be to sort the original cost matrix, all 5M+ entries, by origin id first and total cost second. Then all I would have to do is extract the first 5 rows for each group by origin id. But from my limited knowledge of SQL (none before today) this seems too advanced for how much of SQL I want to learn at the moment. I'll be learning SQL soon and then maybe I could come up with a better way, but if my method works I'm happy with it.

For the processing, first I union the five minima tables with SQL and order them by origin id then total cost. I couldn't get the ordering to work with
```
select origin_id, destinatio, total_cost
from input1
order by origin_id asc, total_cost desc
```
so I'll just not order it.

Now to add some geometry. I really want to draw the lines from each centroid to each pharmacy contained in mins. Then I can scroll around and see if it looks right. There's a hub-spoke tool which looks useful here. This looks like I can get it to work if I give some geometry to the table. I can think of one way to do this, by joining the geometry according to a one-to-many join from an existing points layer. This didn't join geometry, but I can join the lat/long and create points from that so I try that. It didn't work but I was able to create a layer from the census centroids with x and y coordinates in project CRS (localized to MN), join those coordinates to the mins layer, then create points from that. So now the mins has point data too. Sweet!

I got this to work, but bad news. The OD cost matrix, the giant table I've been working with all day, is not correct. Some of the lines look great but many are clearly incorrect. My guess is the network analysis just didn't work right, big bummer. I'll export the hub-spoke image though to show what happened.

I have some ideas to fix this but it's going to be pretty involved. I plan to break the task up into smaller components. Maybe I can sectionalize the state roads into smaller sections and work with that. Maybe I can use the Euclidean information to help with this. Either way, I'll come back tomorrow with a new approach.

Ok so here's my new idea. I will split the census centroids into individual layers, all 1334 of them, and save them in a folder. Then I'll do batch processes on them to get the calculations, then union the results at the end. First I'll take the nearest 10 pharmacies to each PWC according to Euclidean distance. This is making the assumption that the nearest 5 by network lie within the circle which contains the nearest 10 by Euclidean. Then I'll buffer each centroid by a radius which includes the nearest 10 pharmacies plus a little extra buffer space, so I will have 1334 disks cut out of Minnesota. From this I'll intersect each with the streets network, giving 1334 small pieces of the statewide street network which are all centered at the centroids. Then I'll do the network analysis on each, find the closest 5 pharmacies by network distance for each, and get the answer that way.

First I want to do a test run on one item to see the process. I start by extracting a single point from the centroids layer, extracting by attribute `geoId=27001770100`. This gives one point, great. Next I find the nearest 10 (Euclidean) pharmacies. This gave a multipoint feature with 6 points. Presumably there are some pharmacies in the file which share an address. I don't want to sort that out because whatever the situation is it is the same as the previous purely Euclidean calculation.

Now to do the buffer. I want to take the maximal distance, add a kilometer to it, and then multiply by 1.5 to make it bigger. This should more than cover the roads needed to reach the nearest 5 pharmacies. I will add an attribute to the centroid (single) point layer which is the value just described, but that information comes from the multipoint distance matrix layer so I have to figure out how to do that. First I can take the field calculator to the nearest 10 layer and calculate
```
1.5*(1000+maximum("Distance"))
```
and save it as the field `radius`. Now each row in the attribute table for the multipoint nearest 10 layer has the radius saved. Now to join that to the single point, for which I do a one-to-one join by attribute over the geoId of the centroid. Sweet it worked! Now to see if I can use that value as a buffer radius.

I can! This is working great. Now to clip the streets layer to the disk. Next up is to calculate the cost matrix. This is unnecessarily slow because it is trying all pharmacies, so I should clip the pharmacies first then run a purely clipped calculation. Clipping didn't work because it gave a multipoint instead of a point layer, but I can extract by location which does the same thing but gives a point layer so I did that. Now I have a single centroid, a disk around it, the streets restricted to the disk and the pharmacies restricted to the disk. Time to run the cost matrix algorithm. Much, much faster. Excellent.

I now have to find the average over the shortest five distances. There was a problem with duplicate entries but I redid the process so far and there are no duplicates this time. That was weird but oh well it's fine now. I have the OD cost matrix for the centroid and all pharmacies in the buffer. Now to extract the 5 with the shortest distances. I believe I can use SQL for this, running
```
select origin_id, destination_id, total_cost
from input1
order by total_cost asc
limit 5
```

It worked! From here I can use the field calculator to find the average and vector join to join that value to the centroid. Then I will have to figure out how to union the centroids but that should be easy enough. Time to do it on the whole dataset of all centroids instead of just one. Definitely using batch process execution for this.

I start by extracting the single centroids. I do this by extracting by attribute `geoId is not null` and iterating this process over the features in the census tract centroids layer (this iteration is an option in QGIS). I save all these files in a folder named `centroids`.

Now I have 1334 files (actually more since it's a multifile format) each of which contains a single PWC. I want to strip the data which I don't need, leaving only the geoId, total population, and population below poverty level. I should use a batch SQL execution to do this both because it suffices and as practice for batch SQL execution.

Well I'm glad I did that. There's a glitch in the gui for batch SQL execution and I can't do that. I'll have to restructure this process to not use batch SQL. So new plan: strip the PWCs layer down to just geoId, population, and population below poverty, then split it into individual files and do the same buffer process as before. But after computing the OD matrices on each disk, instead of using SQL to grab just the closest 5 pharmacies I will simply glue it all together back into one file. There will be on the order of 10-100 features (pharmacy network costs) per PWC and there are on the order of a thousand of those, so the resulting shape will have at most 100,000 features. My computer can handle that and I can deal with it from there as one file. So here goes.

I can tell this gui isn't designed to run batch commands over a thousand files. It's very slow to set up the gui, and QGIS crashed during the distance matrix batch process. The right way to do this would be learning some command line tools and cut the gui out altogether. I was really hoping to find a gui way to do this calculation but it isn't working so I guess I'll learn the command line stuff on top of this. There has to be a way to get this to work and I will find it. An aside -- these issues aren't mentioned in the CDC tutorial because they use ArcGIS which has more options in the tools needed. My suite of network analysis tools is not very optimizable, at least not from what I can see. I can't specify to only find the closest 5 matches in the OD cost matrix, which is the main culprit for this issue I'm facing in 3.3, but I also can't specify any heuristic optimization techniques in network analysis. The tutorial says to use heuristics (favoring highways over side streets, etc) to make the calculation faster but I don't have that option so all my calculations are full-force. That's another reason the program keeps crashing on these calculations. But I know I can figure it out so I'll try again.

### Extra Steps Revisited

This post is getting very long so I'll reorganize it when I'm done. Unrelated to this project, my computer died and I got a replacement. Now my new computer is more powerful but still not powerful enough to do this calculation in one go, so I'm following the same steps I wanted to before.

I first tried a QGIS command from the command shell. It was super easy, I just had to navigate to the data folder and run something like
```
qgis_process run qgis:intersection -- INPUT=../Part2/2014_npi_pharm_taxon.shp OVERLAY=buffered/pwc_0.shp OUTPUT=nearest10/pwc_0.shp
```

I did the splitting of the PWCs into separate files with their calculated radii same as before in QGIS, so this section starts with a folder called `buffered` where each file looks like `pwc_n` and is a buffer around the nth PWC where the radius was calculated as before, 2(x+1km) where x is the maximum Euclidean distance to the nearest 10 pharmacies. The first bash command I will do is intersect the pharmacies with these buffers to get the nearest 10 pharmacies per PWC, organized as `nearest10/pwc_n.shp` in the nearest10 folder.

I have (barely) some experience writing bash commands from trying to set up a fancy custom TeX editor (that project was abandoned but this one won't be). After looking around a little I came up with the following .sh file:
```
#!/bin/bash
for filename in buffered/*.shp; do
	qgis_process run qgis:intersection -- INPUT=../Part2/2014_npi_pharm_taxon.shp OVERLAY="$filename" OUTPUT=nearest10/$(basename "$filename" .shp).shp
done
```

The idea here is to loop over all shapefiles in the buffered folder and intersect the pharmacy layer with them, saving the outputs in the nearest10 folder. I did the whole `chmod +X` thing to make this executable then executed it. It's not the fastest loop in the world -- there seems to be a 1 second or so cooldown between each loop iteration -- but that's fine. For all I know the cooldown is not actually a cooldown but is spent loading and unloading the QGIS function. Either way at least I'm not doing this manually. Also I can open the calculated results and they look pretty good so far. One caveat is that the loop is in filename string order, not n order in pwc_n (makes sense), so that's worth keeping in mind while I watch it finish up.

It finished and it looks good! Next up is to intersect the roads with the buffers to get small segments of the road network. It will be the same process just with a different input layer so I don't have to rewrite the command here. Executing it seems to be working but it is (as expected) much slower. It is quite a beautiful thing to see the roads intersected properly with the buffers around the PWCs. It's nice to see it working after all the failed attempts.