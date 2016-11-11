## Entwurf 1:

- werden Adhoc benötigt
- trennen nach Container und Document
- ein gutes Mittelmaß zwischen
- Referenz auf das Elternelement
- Ein Hinweis darüber, das ein Filter gesetzt ist

- Soll es globale Filter geben?

### Gut:

- Menü bietet sich an wenn man viele Menü-Punkte habe?

### Schlecht:

- Navigation ist gewöhnungsbedürftig
- 

## Entwurf 2:

- Schnellfilter? => über Buttons
- Genauere Darstellung => 

### Gut:

- Daumenfreundlichere Navigation

### Schlecht:

- Es fällt schwer sich intuitiv zurecht zu finden => Kontext-Probleme in der UI
- Die Buttons stehen nicht in direktem Kontext-Bezug zu den Listen-Elementen => verwirrend
- Auf- und Zuklappen eher nicht (zu anstrengend bei vielen Elementen)

## Entwurf 3:

### Gut:

- UX schnell selbstverständlich
- Interessantes Element

### Schlecht:

- 

### Idee:

- 

## Zusätzliches:

- Man könnte horizontal einfach Container und Dokumente nebeneinander anzeigen

## Unsere Fragen

- Container sind soft-lock geschützt (meckert erst beim Schreiben, wenn die Daten sich mittlerweile geändert haben)
- Dokumente schreiben brauchen wir nicht
- Meta-Daten

- Bei wenig Platz reicht Betreff und Aktenplanzeichen

- "Es wäre natürlich geil wenn sie sich anpasst, aber es wäre auch geil wenn sie immer wieder gleich aussieht."
- => seeeeehr niedrige Priorität. Ist ansich uns überlassen.

### Aktenplanzeichen

- Wird immer unterschiedlich zusammengesetzt
- Es gibt intern Bildungsregeln
- Es gibt Akten(container) ohne Betreff direkt am Baum
- Es gibt Akten mit Betreff (Aktenplanzeichen)
- Aktenplanzeichen bildet sich von Links nach rechts
- Ist read-only
