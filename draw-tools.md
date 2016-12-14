# Objects
## drawTools.drawnItems
This is a Leaflet [FeatureGroup](http://leafletjs.com/reference-1.0.2.html#featuregroup).

```626:  window.plugin.drawTools.drawnItems = new L.FeatureGroup();```

FeatureGroup extends [LayerGroup](http://leafletjs.com/reference-1.0.2.html#layergroup) which provides methods for iteration, adding, and removing layers, among others.

## window.localStorage['plugin-draw-tools-layer']
The browser's `window.`[localStorage](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage) object is used to store a JSON representation of the various draw-tool layers/items put on the map (e.g, markers, lines, etc).  `localStorage` allows the layers (e.g., portal markers), to be saved between browser sessions. See `drawTools.load` and `drawTools.save`.

# Controls

# drawTools Methods
There are various drawTools methods.  This sections describes some of them.
## drawTools.import
`import` takes an array of data items as input, creates the appropriate map layer object for each item and adds the layer object to the `drawnItems` FeatureGroup. Each item object contains the data to create either a polyline, polygon, circle, or a marker.  The code for this method is about 38 lines long and is a quick read.

    item = {
        type: 'marker', //or  'polyline', 'polygon', 'circle', 'marker'
        color: '#868686, // optional color
        latLng: [<latitude>, <longitude>] // or {lat: <latitude>, lng: <longitude>}
        latLngs: [[<latitude>, <longitude>], ...] // or [{lat: <latitude>, lng: <longitude>}, ...]
    }
A layer is added using

    window.plugin.drawTools.drawnItems.addLayer(layer);

And at the end, run any installed hooks:

    runHooks('pluginDrawTools', {event: 'import'});

This is typically followed by a call to the `save` method.

## drawTools.load
_This code to this method is really short and it will take as many lines to describe it._

`load` gets the layer data from the last save to `window.localStorage` and calls `import` to load into `drawnItems` (a Leaflet [FeatureGroup](http://leafletjs.com/reference-1.0.2.html#featuregroup)) so that the items show up on the displayed map.

If there was no error checking, the method could be done in a single line:

    window.plugin.drawTools.import(JSON.parse(localStorage['plugin-draw-tools-layer'];

The `draw-tools` solution simply claims the `'plugin-draw-tools-layer'` property in `window.localStorage` as its own.

## drawTools.save
_This code to this method is fairly short and it will take as many lines to describe it._

`save` takes no inputs.  It iterates over each later in `drawnItems` (a Leaflet [FeatureGroup](http://leafletjs.com/reference-1.0.2.html#featuregroup)) and creates an essential data representation of the layers.  The data representation is an array of item objects (see the `drawTools.import description, above).  The data is the converted to a JSON string and then saved to the browser's window.[localStorage](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage).

      localStorage['plugin-draw-tools-layer'] = JSON.stringify(data);

`localStorage` allows the layers (e.g., portal markers), to be saved between browser sessions. See `drawTools.load`.