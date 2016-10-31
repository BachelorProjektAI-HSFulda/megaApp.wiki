Worauf basiert das System und wie genau ist es aufgebaut? Schnittstellen und andere Systemdaten sind hier organisiert.

## Bestandteile

### Dynamisch

Dynamisches Verhalten ergibt sich durch die Organisationen und deren interne Struktur. Sie wird vor allem erwartet bei:

- Meta-Daten
- Liste der Organisationen

### Statisch 

Die statischen Bestandteile ergeben sich aus der existenten Struktur beschrieben durch die Liste der Anforderungen.

- Benutzer (vorerst Dummi-Struktur mit ACCESS-TOKEN)
- Swagger-Schnittstelle (REST-API)
- Container-Document-Struktur (Referenz: Filesystem)
- Aktenplan (Baum-Struktur, fix mit Tiefe 4)
- Organisationsplan (Baum-Struktur)

## Datenstrukturen

In der Anwendung werden verschiedene Datenstrukturen realisiert, die hier grob dokumentiert werden.

### User

**Felder**

- Access-Token
- Einstellungen
  + Standard Organisation
  + Favoriten
  + Zuletzt besuchte Dokumente