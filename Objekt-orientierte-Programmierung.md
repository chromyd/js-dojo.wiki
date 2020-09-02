# Übungen
## Objekt-orientierte Programmierung

* [Canvas Exercise](https://jsitor.com/prLdQabxk)  
🇬🇧 implement classes `Rectangle` and `Circle` by extending `Shape` and with suitable `makePath` method
  - **Rectangle**
    - constructor takes params: (x, y, width, height), where x,y are the coordinates of the top-left corner
    - `makePath` can be implemented with `this.context` and: https://www.w3schools.com/tags/canvas_rect.asp
    - ⚠️ note that `begin/closePath()` on the context is already called in `Shape.draw`
  - **Circle**
    - constructor takes params: (x, y, radius), where x,y are the coordinates of the center
    - `makePath` can be implemented with this.context and: https://www.w3schools.com/tags/canvas_arc.asp 

## Parallele Programmierung

* [IMDb Revisited](https://jsitor.com/dPOAUcFOu)  
In dieser Übung wird eine Abfrage gegen [Open Movie Database API](https://www.omdbapi.com) mit [axios](https://www.npmjs.com/package/axios) gemacht. Deine Aufgabe: ersetze das Promise in der Funktion `imdbQuery` mit `async`/`await`.  
⭐️ **Bonus-Aufgabe:** Für Filme ohne Poster wird im Feld `Poster` der Text "N/A" zurückgeliefert (siehe z.B. das Ergebnis der Suche nach "Shawshank"). In der Karteiansicht sieht es dann nicht gut aus. Nutze das gelernte Handwerk, um für solche Filme ein Fallback-Poster mit der URL https://source.unsplash.com/O3Vn2Dp1YSU/200x300 anzuzeigen.

* [IMDb Reloaded](https://jsitor.com/Ia1f56aG1)  
In dieser Übung wird die Abfrage mit [fetch](https://developer.mozilla.org/de/docs/Web/API/Fetch_API) gemacht. Deine Aufgabe ist gleich geblieben: ersetze die Promises mit `async`/`await`. Da die fetch API im Vergleich zu Axios eine lower-level API ist, ist diese Aufgabe auch etwas schwieriger.

🔑 Sollte der voreingestellte API Key nicht funktionieren, kannst du auch einen den folgenden API Keys verwenden:
* 239ae221
* 8b1c53b0