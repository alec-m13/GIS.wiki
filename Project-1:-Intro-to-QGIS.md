The CDC tutorial is written very specifically for ArcGIS Desktop, but I want to use open source software so I am using QGIS. This means I have to first learn how QGIS works so I can adapt the CDC tutorial. Luckily QGIS has its own tutorials to follow, so I will start with the [user manual](https://docs.qgis.org/3.10/en/docs/user_manual/index.html) and more specifically the [getting started](https://docs.qgis.org/3.10/en/docs/user_manual/introduction/getting_started.html) section.

# First Steps

The first step is to install and organize. I installed QGIS and see that there is a `project` feature. This may come in handy later so I'm creating a new project called `project_headquarters` and saving it in the repository.

The tutorial starts with sample data from a folder called [QGIS-Sample-Data-master](https://github.com/qgis/QGIS-Sample-Data/archive/master.zip), so I'm saving that to the repository. But I don't want to include the actual GIS data in my repository, so I set up a .gitignore to ignore the GIS data itself. I added a link to the source in the folder which will remain unignored. It may be overkill to describe this step in such detail but this is my first `.gitignore` so I thought it was worth mentioning.

# Sample Session: Loading raster and vector layers

This tutorial module is to open and visualize vector and raster layers from a sample data file. I'll do that next.