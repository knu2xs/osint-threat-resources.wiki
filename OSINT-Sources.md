# Open Source Intelligence Threat Assessment Resources

* [RSS to GeoRSS converter using GeoNames](http://www.geonames.org/rss-to-georss-converter.html)

## ArcGIS Online - Low Hanging Fruit
* [US Weather Warnings](http://www.arcgis.com/home/item.html?id=853ea885657d47b2b9276bc9f88ca117)
* [Federal User Community](http://www.arcgis.com/home/search.html?q=owner:Federal_User_Community)
* 

## United States Federal and State
* US State Department
  * [Department of State Developer Community](http://www.state.gov/developer/)
  * RSS Feeds
    * [Current travel alerts issued by Department of State](http://travel.state.gov/_res/rss/TWs.xml)
    * [Current travel warnings issued by Department of State](http://travel.state.gov/_res/rss/TAs.xml)
    * [Current worldwide caution issued by Department of State](http://travel.state.gov/_res/rss/RSS_4787.xml)
  All of these feeds would need to be scripted to get located before being usable. Still, country names are part of the feed, so looking up using GeoNames or a crosstabs lookup against a country feature service might be possible.
* Department of Homeland Security - National Terrorism Advisory System
  * [NTAS API](https://www.dhs.gov/ntas-api-documentation)
    * [Discrete XML file](https://www.dhs.gov/ntas/1.1/alerts.xml)
    * [Consolidated XML file](https://www.dhs.gov/ntas/1.1/feed.xml)
  These feeds did not have much to look at, and the documentation is a little vague. While there is a location field, I have no clue what it actually contains when something is in there.
* UK MI5
  * [Threat Level RSS](https://www.mi5.gov.uk/UKThreatLevel/UKThreatLevel.xml)
    Pretty useless, really. There is a little bit of stuff in there, but it is unstructured text.
* Red Cross
  * [Red Cross ArcGIS Server](http://maps.redcross.org/ArcGIS/rest/services)
    I'm not sure what this is doing. There is a lot of administrative boundary data and some on Chollera in Haiti.
  * [Red Cross GeoForce Project on GitHub](https://github.com/AmericanRedCross/GeoForce)
    Weird, a really good open source solution, but it does not appear the data is public.
* USGS
  * [Automated Real Time Water Data via REST](http://help.waterdata.usgs.gov/faq/automated-retrievals)
    Raw, but very rich API with a lot of data accessible.
  * [USDOI USGS Stream Gauges and Weather Stations on ArcGIS Online](https://www.arcgis.com/home/item.html?id=ede6b2f850b74d7bb1181befeadfecb9)
    Treasure trove.
  * [USGS Hazard Server](http://rmgsc.cr.usgs.gov/ArcGIS/rest/services/)
    This thing is paydirt. I have not yet had a chance to dig through it, but there is all kinds of stuff in there.
* FEMA
  * [FEMA's National Flood Hazard Layer (Official)](http://www.arcgis.com/home/item.html?id=cbe088e7c8704464aa0fc34eb99e7f30)
    Good stuff ready to go.
  * [FEMA Published Items on ArcGIS Online](http://www.arcgis.com/home/search.html?q=owner:SMcAfee_FEMA)
    Kind of hit and miss, but there is some good stuff in there.
* WildlandFire.com
  * [WildlandFire.com Current U.S. Wildland Fires on ArcGIS Online](http://www.arcgis.com/home/item.html?id=11487c248b3a407cb6fd446ce8ef73d8)
    It is a layer in ArcGIS Online; what else could you possibly ask for?
* FAA Airport Status
  * [Airport Service via REST](http://services.faa.gov/docs/services/airport/)
    This one would take building a crawler and aggregator to get usable.
* InciWeb
  * [Incidents GeoRSS Feed](http://inciweb.nwcg.gov/feeds/rss/incidents/)
    It is already formatted...very easy to work with.

## Social Media
* [Twitter Geo Search](https://dev.twitter.com/rest/reference/get/geo/search)
* [Geofeedia](https://geofeedia.com/products/how-it-works/)

## Protection Vendors
* EXECUTIVE DIGEST
* [NC4 - Travel Risk Management](http://nc4.com/Pages/travel-risk-management.aspx)
* [G4S](https://gis.g4s.com/)