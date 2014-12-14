# Agenda 16.12.2014
* Tests
  * Was wollen wir testen
  * Issues erstellen
* Attribute mit this accessen

#Agenda 12.12.2014
* GUI Mockups
* Zukunft von JSF
  * JSF hat keine Zukunft --> Servlets
* REST Handling
  * REST wird immer einen internen Milestone nach der GUI umgesetzt

# Agenda 09.12.2014
* Tests (Technologie, Abdeckung, ...)
  * JUnit
  * EclEmma
* Workflow: Wie Pull-Requests markieren, die man mergen kann/darf/soll?
  * Pull Request auf "assigned" setzen wenn dieser gereviewed wird und auf "fixed" wenn dieser Pull Request gefixt ist
* einheitliche Commit Kommentare
  * Keyword "refs" mit dem Verweis auf das Ticket wenn committed wird
  * Keyword "fixes" mit dem Verweis auf das Ticket wenn der Pull Request gemerged wird
  * Genauere Beschreibung des Pull Requests im Kommentarfeld
* Konsistentes Exception Handling
  * Eigene PersistenceException definieren die sofort behandelt werden kann falls auf unterster Ebene eine erscheint
  * Aus dem AbstractService soll getResult() abgeleitet werden
  * Log einbauen

* Soll eine Updatefunktion fuer CSARs implementiert werden?
  * Nein, eine neue Version ist voellig ausreichend
* Wie sollen Informationen geloggt werden?
  * Wenn eine Exception erscheint: Errors, die auf unterster Ebene geloggt werden sollen
  * Debug: Informationen fuer den Entwickler
  * Info: Informationen die in der Produktion gebraucht werden
  * GetResult() soll Fehler in die Log schreiben

## Erste Implementierung
* Upload / Download CSAR - REST
* Upload / Download CSAR - GUI

# Agenda 02.12.2014

## Architektur
* Frage der User Verwaltung
* relationale Datenbank und Filesystem

## Datenmodell
* ER-Diagramm?
* Kardinalitäten

## Protokoll
* Entschieden Log4j und Hibernate zu nutzen
* GUI Prototyp gehört nicht in Angebot
* 