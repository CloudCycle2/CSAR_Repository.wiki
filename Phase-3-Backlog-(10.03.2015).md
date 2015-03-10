* Phase 3: Migration eines content management systems (CMS) in die Cloud
* Aufgabe: Bauen einer CSAR die das CMS deployed

* Topologie
** VM Starten
# Websphere installieren
# DB2 installieren
# Websphere (JDBC) konfigurieren
* Plans
# Build plan
# Termination plan (nur VM loeschen)
# Management plan zum deployen einer neuen WAR
* Anforderungen
# Relevante properties sollen aus der Topologie gelesen werden
# Passwort generator aus Policy Framework verwenden
# Neue properties in Topologie schreiben
# Topologie soll in YAML vorliegen und transformierbar sein
# Fehlende nodes nicht deployen

* Das OpenStack IA kriegen wir, den Plan bekommen wir noch von Tim
* Websphere Nodetype nicht noetig, das sollen wir ueber den Ubuntu Nodetype holen
* Evt. duplikatserkennung wieder killen