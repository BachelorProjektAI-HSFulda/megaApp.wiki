Hier wird beschrieben wie das Projekt aufgebaut ist und wo man anfassen muss um etwas zu ändern.

Der src-Ordner ist folgendermaßen strukturiert:

* app - Ionic, hier liegen die Ionic-Kern module
* assets - Hier kommen alle Bilder und Icons rein
* core - Hier schreiben wir hauptsächlich den wiederverwendbaren Code
* desktop - Hier schreiben wir Desktop-spezifischen Code und Views. Electron-API
* pages - Ionic, hier liegen die Ionic-Seiten/Views.
* theme - Ionic, hier kann das von Ionic genutzte Theme verändert/überschrieben werden

Dateien wie die index.html im src-Ordner nutzt Cordova und müssen vermutlich nicht oft angefasst werden

## Schreiben eines neuen Services

Im 'app' Ordner in der 'app.module.ts' müssen alle Dienste aus 'core' importiert und im Array 'providers' eingetragen werden. Dieses Modul ist für Ionic die höchste Instanz und hierüber erhält der Injector alle Objekte/Services um sie allen weiteren Klassen/Views bekannt zu machen.

Nach dem eintragen in app.module.ts kann ein Service über den Constructor der Klasse aufgerufen werden. Dazu schreibt man (meinService: DerEigentlicheService) in den Constructor und erhält dadurch das Service-Singleton.

**Wichtig:** Ein Service ist immer ein Singleton. Sollte man also Daten in den Service selbst ablegen können alle Klassen darauf zugreifen. Ein Service sollte daher in den meisten Fällen Zustandslos sein. Sollte es einmal nötig sein, dass eine Klasse eine eigene Instanz des Services erhält kann der übergebene Singleton-Service in app.module.ts auch als Factory implementiert werden. Dadurch gibt er dann Instanzen eines bestimmten Typs zurück. Das ist vor allem Nützlich wenn man zum Nutzen des Services einen von der aufrufenden Klasse abhängigen Zustand zu dem Services erwartet/speichert.

