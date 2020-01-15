# Funktionierendes Beispiel


Alle nötigen Dateien sind unter [[examples/filter|https://github.com/Carbon4PUR/mapping-dev/tree/master/examples/filter]] zu finden.


Das Ergebnis kann direkt online aufgerufen werden: https://Carbon4PUR.github.io/mapping-dev/examples/filter/index.html


# Filtern
Häufig ist es interessant, dem Nutzer interaktive Möglichkeiten zu geben, die angezeigten Daten anzupassen. In der Hauptdatei sind hier jede Menge Möglichkeiten gezeigt, z.B. Punkte nach Abstand zu gruppieren, aggregierte Ergebnisse zu berechnen, nur Teile der Punkte anzuzeigen etc.

In den vorangegangenen Beispielen ist schon eine Funktion enthalten, geojson-Daten zu filtern:

```js
L.GeoJSON.include({
        setFilter: function (originalData, _) {
            this.options.filter = _
            this.clearLayers()
            this.addData(originalData)
            return this
        }
    })
```

Diese wird in diesem Beispiel benutzt, um eine allgemeine Filterfunktion zu erstellen, die alle Punkte auf eine Bedingung prüft und nur dann anzeigt:
```js
filter : function(layer){
            map.geoJSONlayer.setFilter(map.data, function (feature) {
                let isVisible = true
                for (condition in map.filters.filterConditions){
                    isVisible = isVisible && map.filters.filterConditions[condition](feature)
                }
                return isVisible
            })
        }
```

Im Beispiel sind zwei einfache Filter vorgegeben, diese können beliebig erweitert werden (Mindestabstand zwischen Punkten, beliebige Parameter, ...)