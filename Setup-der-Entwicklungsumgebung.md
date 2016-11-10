# Idee

Das zu entwickelnde Frontend für Synacta soll als App für Desktops und Handhelds entwickelt werden. Dafür werden als Framework Electron (Desktop) und Cordova (Mobile) verwendet, die beide als Npm-Package (Node.js) zur Verfügung gestellt werden. Zusätzlich kann TypeScript (ebenfalls ein Npm-Package) als JavaScript Präprozessor benutzt werden.

## Vorgehen

* Node.js installieren
* "Node.js command prompt" starten und commands für Installationen eingeben:
1.  Cordova npm installieren ("npm install -g cordova")
2.  Electron npm installieren ("npm install -g electron")
3.  Typescript npm installieren ("npm install -g typescript")
* Git-Repository clonen
* Fertig

## Struktur


megaApp/

├── megaDesktopApp (Electron)

├── megaMobileApp  (Cordova)

└── core           (gemeinsames JS)


# Building Pipeline

...to be continued

# Referenzen

[Node JS Download](https://nodejs.org/en/)

[Cordova Installation](https://cordova.apache.org/docs/en/latest/guide/cli/)

[Electron Installation](https://www.npmjs.com/package/electron)

[Electron Guide](http://electron.atom.io/docs/tutorial/quick-start/)

[TypeScript Installation](https://www.typescriptlang.org/docs/tutorial.html)