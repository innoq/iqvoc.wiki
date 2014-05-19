Es geht um zwei Themen:
1. Entfernen der Tabs in der Einzelansicht und kompaktere Darstellung der Attribute
2. Arbeiten mit der Hierarchie

Zu (1) hier ein grobes Muster: [Kompakte Einzelansicht](https://github.com/innoq/iqvoc/wiki/Kompakte-Einzelansicht)(die Zeilenabstände sind hier noch zu groß)

Zu 2:
Die Hierarchie-Darstellung der Einzelansicht wird aus Allgemeinere und Spezifische Begriffe in eine einzige Graphik zusammengezogen. Diese zeigt das aktuelle Konzept in der Mitte, nach rechts die spezifischeren und nach links die allgemeineren. Es muss in Hinblick auf Performanz untersucht werden, wie viele Ebenen von vorn herein ausgeklappt dargestellt werden.

Editoren können Konzepte (Teilbäume) mit Drag & Drop zu einem neuen Parent verschieben. Zunächst prüfen, ob das Konzept durch einen anderen User ausgecheckt ist - dann geht es nicht. Sonst auschecken und den Parentverweis entsprechend ändern. Tree neu zeichnen.

Manchmal ist das gewünschte Ziel in der selektiven Sicht der Einzeldarstellung nicht vorhanden. Dann schiebe ich das Konzept zunächst in ein ClipBoard, suche mein Zielobjekt, und schiebe es dann aus dem ClipBoard in des neue Zielobjekt. Das ClipBoard ist nichts anderes als ein TopTerm, das nie veröffentlicht wird.


