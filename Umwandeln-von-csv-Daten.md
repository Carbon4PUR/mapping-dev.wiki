# Funktionierendes Beispiel

Alle nötigen Dateien sind unter [[examples/csv|https://github.com/Carbon4PUR/mapping-dev/tree/master/examples/csv]] zu finden.


Das Ergebnis kann direkt online aufgerufen werden: https://Carbon4PUR.github.io/mapping-dev/examples/csv/index.html

# csv2GeoJSON
Im Vergleich zum geojson-Objekt muss nur eine Bibliothek geladen werden, die eine csv-Datei automatisch in GeoJSON umwandeln kann:
```js

function convertCsvsToJSON(csv) {
    return new Promise((resolve) => {
        // only load csv2geojson if needed
        var script = document.createElement('script')
        script.onload = function () {
            csv2geojson.csv2geojson(csv, {
                latfield: 'latitude',   // hier den Namen des csv-Feldes eintragen
                lonfield: 'longitude',   // hier den Namen des csv-Feldes eintragen
                delimiter: ';',
            }, (err, geojson) => {
                if (err) {
                    console.error(err)
                } else {
                    resolve(geojson)
                }
            })
        }
        script.src = 'vendor/csv2geojson.js'
        document.head.appendChild(script)
    })
}
```