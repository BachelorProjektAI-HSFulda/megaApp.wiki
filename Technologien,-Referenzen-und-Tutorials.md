Der aktuelle Technologie-Stack verwendet die beiden SDKs:

- Ionic 2 (Mobile)
- Electron (Desktop)

Sowie die Sprachen/Skripte:

- CSS
- TypeScript

Dazu kommen grundlegende Technologien wie:

- Angular2
- WebPack
- Cordova
- Git
- NodeJS
- NPM
- Sass
- Gulp
- Bower
- Jasmine

**Sehr zu empfehlen sind die Tutorials auf video2brain!** Dauer eines Tutorials etwa 4 Stunden. Nach etwa 2 Stunden hat man aber bereits die Basics drauf und den groben Überblick.

## Sprachen

### TypeScript

TypeScript ist eine Erweiterung von JavaScript, welche die unkomplizierte Typisierung (also Klassen, Interfaces, Moduls, Vererbung et cetera) innerhalb von der gewohnten JavaScript-Syntax erlaubt und fördert.
TypeScript harmoniert stark mit dem von uns gewählten Task-Runner Grunt, kompiliert den geschriebenen Code in das von Browsern gleichermaßen wie bei JavaScript-Komplierungen interpretierbare ECMA Script und arbeitet mit allen Technologien, die wir nutzen wollen, zusammen.
Da sowohl TypeScript als auch Visual Studio ursprünglich von Microsoft stammen, sind auch diese beiden Komponenten aufeinander abgestimmt.

**Material**

- [Guide to JSON-Deserializer](http://cloudmark.github.io/Json-Mapping/)
- [Guide to Type-Assertion and Casting](https://basarat.gitbooks.io/typescript/content/docs/types/type-assertion.html)

### CSS (Cascading Style Sheets)

CSS ist eine Sprache, die zur Konfiguration und Ausarbeitung der Darstellung von Anwendungen eingesetzt wird.

## Mobile

### Ionic

Ionic 2 als SDK bringt in seiner Welt bereits die Technologien Angular, Cordova, Gulp, NodeJS, Bower und Sass unter. Ionic stellt fertige Frontend-Module mittels Angular2 und SCSS zur Verfügung. Ionic liefert darüber hinaus die Native-API von durch Cordova, mit welcher der Zugriff auf Mobil-Geräte spezifische Funktionen möglich ist.

**Material**

- [Ionic Docs](http://ionicframework.com/docs/v2/)
- [Get it working in Visual Studio](https://taco.visualstudio.com/en-us/docs/tutorial-ionic/)
- [Build a Todo App](http://www.joshmorony.com/build-a-todo-app-from-scratch-with-ionic-2-video-tutorial/)
- [Angular and Ionic Concepts](http://www.joshmorony.com/ionic-2-first-look-series-new-angular-2-concepts-syntax/)
- [Video2Brain: Ionic Grundlagen](https://www.video2brain.com/de/videotraining/ionic-grundlagen)
- [Ionic Creator: Create UI with a UI](http://ionic.io/products/creator)
- [video2brain Kurs zu Cordova, Ionic, Angular und Typescript](https://www.video2brain.com/de/videotraining/cross-plattform-apps-mit-cordova-ionic-typescript-und-visual-studio)

## Desktop

### Electron

Electron bietet nativen Zugriff auf Desktop-Systeme. Electron selbst instantiiert die durch Angular2 gebaute Webanwendung als System-Prozess und stellt ein auf Chromium basiertes Fenster für die Ausführung zur Verfügung.

- [Electron Docs](http://electron.atom.io/docs/)
- [How Angular and Electron work together](http://onehungrymind.com/electron-angular-2-things/)
- [Electrogram example app](https://github.com/onehungrymind/electrogram/blob/master/src/app/app.ts)
- [Electron Boilerplate](https://github.com/szwacz/electron-boilerplate)

### Integration

Um beide Welten zu verbinden muss der Code gegliedert werden in einen Core Part und den Device-spezifischen Part. Der Core enthält dabei Services, die die API ansprechen. Die spezifischen Views dagegen werden in der entsprechenden Welt gebaut. Also hier Electron oder Ionic. Das ist nötig, damit je nachdem auch in der View auf die speziellen Gegebenheiten der Welt eingegangen werden kann. Platform-spezifische native Dienste und die UX.

Alternativ zu diesem Weg kann auch für alle Plattformen die gleiche View verwendet werden. Dadurch wird es aber schwieriger auf native Funktionen zuzugreifen. Außerdem macht es sicherlich Sinn, eine View auf mobilen Geräten anders aufzubauen als auf Desktop-Geräten. Hier besteht aber noch Diskussionspotential.

Bisher konnte keine sinnige Integration zwischen Ionic und Electron gefunden werden, weshalb der Projektaufbau für dieses Projekt erst erstellt/konzipiert werden muss.

**Material**

- [Ionic and Electron starter app](https://github.com/eristoddle/Ionic2-electron-starter)
- [Streamlining Desktop and Mobile Development](http://alexbergin.com/2015/streamlining-desktop-and-mobile-app-development)

## Übergreifend / Core

### Angular2 und WebPack

Angular2 ist ein Framework welches JavaScript (bzw. TypeScript) mit einigen etablierten Konzepten aus der Objekt-Orientierung ausstattet. Damit ergibt sich bereits ein bestimmtes Vorgehen. Darüber hinaus 

WebPack baut aus dem Angular2-Code eine valide HTML/CSS/JS Webseite.

**Material**

- [Angular Docs](https://angular.io/docs/ts/latest/)
- [NgConf: Basic Concepts of Angular 2](https://youtu.be/WAPQF_GA7Qg)
- [Video2Brain: Angular 2 Grundlagen](https://www.video2brain.com/de/videotraining/angular-2-grundlagen)
- [Angular Quickstart Project](https://angular.io/docs/ts/latest/quickstart.html)
- [Angular Architecture Overview](https://angular.io/docs/ts/latest/guide/architecture.html)
- [How the HttpModule works](https://medium.com/google-developer-experts/angular-2-introduction-to-new-http-module-1278499db2a0#.8si9ap7ad)
- [Guide to Dependency Injection](http://blog.thoughtram.io/angular/2015/05/18/dependency-injection-in-angular-2.html)

### Cordova

Cordova ist ein Framework, das es ermöglicht Mobile Apps mit CSS, HTML5 und JavaScript zu programmieren ohne extra auf die API's von Smartphones und Tablets zugreifen zu müssen

**Material**

- [Cordova Docs](https://cordova.apache.org/docs/en/latest/)

### NodeJS

NodeJS ist eine Laufzeit-Umgebung (wie etwa die Java-VM) um Platform-Übergreifend JavaScript auszuführen.

### SASS

SASS ist ein CSS-Preprozessor welcher Objekt-orientierte Konzepte in die CSS-Welt bringt. 

SASS wird von Ionic eingesetzt.

## Node-Module

### Genutzt von Angular2

RxJS ist eine Bibliothek um Ereignisse und asynchrone Prozesse zu überwachen. Darüber können die HTTP-Aufrufe von Angular gesteuert werden.

zone.js

reflect-metadata

systemjs: Modul Loader für ES2015 Module

## Tools

### Jasmine (Unit-Tests)

Jasmine ist ein Unit-Test-Framework welches auf der Konsole und in Visual Studio funktioniert.

**Material**

- [Guide to Jasmine in Visual Studio](https://taco.visualstudio.com/en-us/docs/unit-test-03-basic-testing/)
- [Guide to Jasmine in Visual Studio Code and Console](https://blog.tonysneed.com/2016/02/27/visual-studio-code-typescript-part-2/)

### Json2TS

Dieses Tool ermöglicht es aus JSON-Dateien und Modell-Definitionen TypeScript-Interfaces zu generieren.

**Material**

- [Json2TS.com Homepage](http://json2ts.com/)

### Git

Git wird für die Versionsverwaltung des Codes eingesetzt.

## Mehr Recherche nötig

Mithilfe von Gulp werden Build-Scripts geschrieben um einige Entwicklungsprozesse zu automatisieren.

Bower ist ein Package-Manager, über den sämtliche JavaScript-Projekte/Komponenten die es auf Github gibt installieren zu können. Damit ergänzt es NPM.




