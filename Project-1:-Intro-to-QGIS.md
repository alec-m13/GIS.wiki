The CDC tutorial is written very specifically for ArcGIS Desktop, but I want to use open source software so I am using QGIS. This means I have to first learn how QGIS works so I can adapt the CDC tutorial. Luckily QGIS has its own tutorials to follow, so I will start with the [user manual](https://docs.qgis.org/3.10/en/docs/user_manual/index.html) and more specifically the [getting started](https://docs.qgis.org/3.10/en/docs/user_manual/introduction/getting_started.html) section.

# First Steps

The first step is to install and organize. I installed QGIS and see that there is a `project` feature. This may come in handy later so I'm creating a new project called `project_headquarters` and saving it in the repository.

The tutorial starts with sample data from a folder called [QGIS-Sample-Data-master](https://github.com/qgis/QGIS-Sample-Data/archive/master.zip), so I'm saving that to the repository. But I don't want to include the actual GIS data in my repository, so I set up a .gitignore to ignore the GIS data itself. I added a link to the source in the folder which will remain unignored. It may be overkill to describe this step in such detail but this is my first `.gitignore` so I thought it was worth mentioning.

# Sample Session: Loading raster and vector layers

This tutorial module is to open and visualize vector and raster layers from a sample data file. It involves a raster image of Alaska and vector data of some lakes. The tutorial then has us add name labels to the lakes and make them easier to read, then export the map. I stopped before the export because I've probably seen enough for the first CDC module, which was just to open some data.

# CDC 1

This tutorial is on a different data set, so I start by removing the Alaska layers. The tutorial starts by opening ArcCatalog and looking at the files. It looks like the Browser panel is the equivalent here to ArcCatalog. The information does not show up as fewer files like the CDC tutorial says it would, but there is a way to filter what is shown so there is probably a way to get it to show the fewer files like in the tutorial. Entering specific file extensions seems to work, and that's probably what the CDC tutorial is talking about. Just playing around for a minute I can get it to look mostly the same by filtering with `.gdb|.shp|.dbf|.xls`. One step is to add `.zip` filetype, I can add that to the filter and it seems to do the same thing.

The section about viewing data attributes of the shape file `MN_tract10_prj_carto.shp` is pretty simple to do in QGIS, so I did that. I don't see a way of viewing `contents` from here but `preview` showed a picture of Minnesota and the attributes are visible under the `attributes` tab. The `metadata` tab has metadata information in it so that looks like it works.

Now for the exciting part: creating a new folder. I can make a new folder by right clicking on the parent folder. Drag and drop seems to be (as per [issue tracker](https://trac.qgis.org/issues/14768)) not designed for copying/moving files, so that's weird. Oh well, I can move them outside of QGIS. There are more files involving Minnesota than the 4 listed; I'll move all the Minnesota files.

Now I'm stuck since I can't open a `.gdb` file. The tutorial goes into looking at `Minnesota_env.gdb`. After 3 hours of following various tutorials for how to open `.gdb` in QGIS to no avial, I decided to convert `Minnesota_env.gdb` to a different format to see if that works. So I redownloaded the CDC data, tarred `Minnesoate_env.gdb`, and uploaded it to a converter on [mygeodata.cloud](https://mygeodata.cloud/converter/gdb-to-xlsx) for conversion. This failed to convert the file, so I uploaded the entire dataset and tried again. It did not recognize the `Minnesota_env.gdb` component, so I'm calling it a loss and moving onto the next part of the tutorial.

The last part of this tutorial is to open `cb2013_us_county_5m.kmz` in the native file explorer. On Linux this extracts the contents, which did not seem to be the right thing to do. Instead I opened it in QGIS and saw the data, the counties of the USA.

### Conclusion

CDC 1 was supposed to take 15 minutes just opening some files. I was able to easily open most of the files, but the one `.gdb` file I was unable to open. I was also unable to convert it to any other format, so I'm not sure what's going on there. If this problem persists with other files then it will be a major issue worth figuring out, and it may end up that ultimately the file format just won't open without Esri branded software, but that seems unlikely since Esri makes (and I have installed) free read-only tools for these files so I'm not sure what's going on here. Hopefully the rest of the tutorial will still work out.