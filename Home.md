# Renderers

| Name | Code | Wiki | Blog | Display | Written in | Dependencies | License | Last updated | Popularity |
| :--: | ---- | ---- | ---- | ------- | ---------- | ------------ | ------- | ------------ | ---------- |
| **Memphis** | [GitHub](https://github.com/jiuka/memphis) | [OSM](https://wiki.openstreetmap.org/wiki/Memphis_%28Renderer%29) | | tile | C | eXpat, ​Cairo, ​GLib | LGPL | Mar 2011 | ★ |
| [**OsmAnd**](http://osmand.net/)  | [GitHub](https://github.com/osmandapp/) | [OSM](https://wiki.openstreetmap.org/wiki/OsmAnd) | [Blog](http://osmand.net/blog) | vector | C++, Java | ? | [GPL mostly, publish to app stores under explicit permission](https://github.com/osmandapp/Osmand/blob/master/LICENSE) | Sep 2015 | ★★★ |
| [**Mapnik**](http://mapnik.org/) | [GitHub](https://github.com/mapnik/mapnik) | [OSM](https://wiki.openstreetmap.org/wiki/Mapnik) | [News](http://mapnik.org/news/) | tile | C++ | ? | LGPL | Sep 2015 | ★★★ |
| [**MapServer**](http://www.mapserver.org/) | [GitHub](https://github.com/mapserver/mapserver) | [OSM](https://wiki.openstreetmap.org/wiki/Mapserver) | [News](http://www.mapserver.org/announcements_all.html) | [tile, SVG, …](http://mapserver.org/output/index.html) | C++ | ? | MIT | Sep 2015 | ★★ |
| [**Libosmscout**](http://libosmscout.sourceforge.net/) | [SourceForge](http://sourceforge.net/p/libosmscout/code/ci/master/tree/) [GitHub](https://github.com/Framstag/libosmscout) | [OSM](https://wiki.openstreetmap.org/wiki/Libosmscout) | [Blog](https://framstag.wordpress.com/tag/libosmscout/) | vector, tile | C++ | ? | [LGPL with some excpetions](http://sourceforge.net/p/libosmscout/code/ci/master/tree/LICENSE) | Sep 2015 | ★ |
| [**Mapbox Studio**](https://www.mapbox.com/mapbox-studio/) | [GitHub](https://github.com/mapbox/mapbox-studio) | [OSM](https://wiki.openstreetmap.org/wiki/Mapbox) | [Blog](https://www.mapbox.com/blog/) | tile | JavaScript | ? | BSD | Sep 2015 | ★★★ |
| [**OsmSharp**](http://www.osmsharp.com/) | [GitHub](https://github.com/OsmSharp) | [OSM](https://wiki.openstreetmap.org/wiki/OsmSharp) | | vector | C# | ? | GPL | Sep 2015 | ★★ |
| **mapsforge** | [GitHub](https://github.com/mapsforge/mapsforge) | [OSM](https://wiki.openstreetmap.org/wiki/Mapsforge) | | vector | Java | ? | LGPL | Sep 2015 | ★★ |

# Tasks
- [ ] Create a template Qt HTTP server easily reusable with each renderer
- [ ] Add a table showing time needed to render one tile for each Renderer/Input format couple
- [ ] Add an input formats (Shapefile, OSM XML, OSM XML Protobug, Spatialite, …) column to renderers table
- [ ] Tests Android performances and app size

# Useful links
* [OSM Wiki - Frameworks](https://wiki.openstreetmap.org/wiki/Frameworks)
* [OSM Wiki - Rendering](https://wiki.openstreetmap.org/wiki/Rendering)
* [MapServer C tile server](https://github.com/mapserver/mapserver/blob/rel-7-0-0/mapserv.c) - Make a basic QProcess before calling directly C functions
* [MapServer styles](https://github.com/mapserver/mapserver/wiki/Rendering-OSM-data-on-Ubuntu-12.04#using-the-official-release-from-github)
* [Mapnik C++ tile server](http://forum.openstreetmap.org/viewtopic.php?id=26573)
* [Google Maps implemented in Qt Location](https://codereview.qt-project.org/#/c/82519/) - ⚠ This code can't be used because violating [Google Maps Terms of Service](https://developers.google.com/maps/terms)