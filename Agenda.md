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
  * Eventuell eigene Exception definieren die sofort behandelt werden kann (PersistenceException?) falls auf unterster Ebene eine erscheint
  * Aus dem AbstractService soll getResult() abgeleitet werden
  * Log einbauen

* are CsarFiles final = not updateable, only delete possible? 
* where to log errors via logger? (on which level?)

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