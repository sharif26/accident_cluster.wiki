Welcome to the accident_cluster wiki!
This GIS page shows accidents from 2015 to present using ARCGIS javascript API.
This is a clustered representation of the data, so when you zoom it shows the cluster of visible viewport.
Color indicates the cluster size: red(high), purple(medium), green(small), yellow(single).
Here is the URL to access the page:
[Accident Cluster](http://mapping.chesterfield.mo.us/apps/CityGis1/accident.html)

It is also possible to filter the clustered map with some input filter.
[Accident Cluster Filter](http://mapping.chesterfield.mo.us/apps/CityGis1/accident_filter.html)

Another similar cluster is made for Work Orders system:
[Work Order](http://mapping.chesterfield.mo.us/apps/CityGis1/wo.html)

Another similar cluster is made for Crime Log system:
[Crime Log](http://mapping.chesterfield.mo.us/apps/CityGis1/crime.html)

The main challenge of the last two system is to convert the State Coordinate system (SpatialReference=102696) to Web Mercator (SpatialReference=4326), then to Lat/Long format. project function of GeometryService is utilized for that.

The screenshot of the page in case the link doesn't work for you:
![promisechains](https://cloud.githubusercontent.com/assets/5523584/15835306/f6b3ed3c-2bf4-11e6-8ca5-6ccecb00735e.png)

Hope this will help to other City, State or similar data.