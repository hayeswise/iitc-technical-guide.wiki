# Objects
## drawTools.drawnItems
This is a Leaflet [FeatureGroup](http://leafletjs.com/reference-1.0.2.html#featuregroup).

```626:  window.plugin.drawTools.drawnItems = new L.FeatureGroup();```

FeatureGroup extends [LayerGroup](http://leafletjs.com/reference-1.0.2.html#layergroup) which provides methods for iteration, adding, and removing layers, among others.

# Controls

# drawTools Methods
There are various drawTools methods.  This sections describes some of them.
## drawTools.import
`import` takes an array of data items as input, creates the appropriate map layer object for each item and adds the layer object to the `drawnItems` FeatureGroup. Each item object contains the data to create either a polyline, polygon, circle, or a marker.
```item = {
   type: // 'polyline', 'polygon', 'circle', 'marker'
   color: // optional color
   latLng:
   latLngs:
}```
