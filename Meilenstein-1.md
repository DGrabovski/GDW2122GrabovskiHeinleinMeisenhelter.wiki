# Projektidee

Ausgangsszenario<br>
Die deutsche Esskultur hat sich in Folge der Industrialisierung der Lebensmittelproduktion des letzten Jahrhunderts stark verändert. Durch die Globalisierung haben exotischere Waren Einzug in deutsche Supermärkte gefunden und sind zur Normalität geworden. Gleichzeitig ist die Auswahl der möglichen Kochrezepte, die sich aus der gesteigerten Auswahl der Zutaten ergibt, deutlich angestiegen. Auch der Trend zu bewussterer Ernährung ist in den letzten Jahren immer deutlicher geworden. Inhaltsstoffe und Zusätze bei Lebensmitteln spielen für viele Verbraucher eine immer deutlichere Rolle im Einkaufsverhalten bei der Auswahl der richtigen Lebensmittel. Allergien gegen bestimmte Lebensmittel oder Zusätze sind heutzutage ebenfalls keine Seltenheit mehr und stellen die betroffenen Angesichts der häufigen Vermischung von verschiedensten Bestandteilen in Lebensmitteln vor große Herausforderungen.

Erste Projektidee<br>
Zu Entwickeln ist eine Anwendung in Node.js. Die Anwendung bekommt als Input einen Barcode ( hier in EAN/UPC Dezimaldarstellung ), sowie Individuell angepasste Profile mit Vorlieben und Unverträglichkeiten von zum Beispiel im selben Haushalt lebenden Personen und sucht Anhand dieser Filteroptionen, die Inhaltstoffe oder bestimmte Lebensmittel ausschließen, passende Rezeptvorschläge. Einzelne Profile können zu feste Gruppen von mehreren Personen zusammengefasst werden, die in der Filteroption dauerhaft berücksichtigt werden. Die Liste von Inhaltstoffen, sowie die Rezeptauswahl, wird über eine REST-Schnittstelle in die Anwendung eingebunden.



# Domänenmodell

![Domänenmodell](https://github.com/DGrabovski/GDW2122GrabovskiHeinleinMeisenhelter/blob/main/documentation/images/Dom%C3%A4nenmodell%20V4.jpg)