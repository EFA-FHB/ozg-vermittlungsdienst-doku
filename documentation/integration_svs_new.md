---
title: SVS Integration
---

[Inhaltsverzeichnis](/documentation/documentation.md)
<br>

# Service Vergabestatistik Integration

Der Service Vergabestatistik (SVS) ist eine Komponente des Datenservice Öffentlicher Einkauf (DÖE). Mittels des SVS können Statistikmeldungen seit Mitte 2026 basierend auf eForms-Vergabebekanntmachungen automatisch erstellt und über den DÖE an das Statistische Bundesamt übertragen werden.

![svs-integration](/documentation/images/svs_integration.png)

Die Nutzung des Services ist freiwillig. Alternativ zum SVS können Sie weiterhin die bisherigen Meldewege nutzen.

Voraussetzung für die Nutzung des Services ist die Einlieferung von Bekanntmachungen gemäß dem gültigen Regelwerk zu SDK 1.14 (oder neuer).

Der Service wird automatisch genutzt, wenn die an den Vermittlungsdienst des DÖE übermittelte Vergabebekanntmachung (CAN) im Feld `BT-001-DEX-NoticeResult` eine gültige Berichtseinheits-ID enthält. Das Regelwerk des SDKs stellt dann sicher, dass alle fachlichen Informationen zur Erfüllung der Meldepflicht in der Bekanntmachung enthalten sind. 

Nach der erfolgreichen Einlieferung der Bekanntmachung an den Vermittlungsdienst wird automatisch eine Vergabestatistikmeldung erzeugt und zum Ende der Meldefrist an das Statistische Bundesamt übermittelt.

## Welchen Mehrwert bietet der Service Vergabestatistik (SVS)?
#### Fachliche Entlastung und Compliance
* Vorgefertigte Transformations‑Logik und Algorithmen, abgestimmt mit dem Statistischen Bundesamt (StBA)  
* Fachliche Änderungen werden vollständig innerhalb der Verwaltung geklärt und im Service umgesetzt  
* Minimiertes Risiko fachlicher Fehlinterpretationen und veralteter Regelstände

#### Technische und wirtschaftliche Vorteile 
* Der Datenservice liefert die Umsetzung der VergStatVO als Service.
* Schnellere Time‑to‑Market für Änderungen in der Rechtsgrundlage.
* Keine zusätzlichen Entwicklungskosten bei Updates. Rechtliche Änderungen werden im Service Vergabestatistik abgebildet.
* Automatisierte Meldungen an das StBA sowie Statusmeldungen und Vorschaufunktion  
* Die Bedienung des Service Vergabestatistik erfolgt simpel mit den bestehenden eForms-Strukturen.
* Optional nutzbare API stehen zur Integration in bestehende Plattformen zur Verfügung.


## Grundsätzliches
* eForms-Contract Award Notices (CAN) (Vergabebekanntmachungen) enthalten alle fachlichen Informationen zur Erfüllung der Meldepflicht. 
* Notwendige Erweiterungen in der eForms-Struktur (um zwei nationale Felder) sind im SDK-DE ab Version 1.14 als UBL-Extension realisiert. 
* Der Service Vergabestatistik ist ein eigenständiger Service im Kontext des Datenservice Öffentlicher Einkauf. 
* Die Statistikmeldung wird aus der CAN des Verfahrens automatisch erzeugt und an das StBA übermittelt, wenn `BT-001-DEX` mit einer gültigen Berichtseinheits-ID gefüllt ist. 
* Das fachliche Regelwerk der VergStatVO  wird vollständig angewendet. 
* Korrekturmeldungen und gesetzliche Meldefristen werden berücksichtigt. 
* Es wird sichergestellt, dass je Vergabeverfahren nur eine Meldung erfolgt.
* Optionale API über https://svs.datenservice-oeffentlicher-einkauf.de nutzbar.

## Was ist beim Prozess zu berücksichtigen?
* Beim Service Vergabestatistik handelt es sich um ein zusätzliches, optionales Angebot.
* Er bietet einen automatisierten Meldeweg über den Datenservice Öffentlicher Einkauf. Die bisherigen Meldewege bleiben unberührt.
* Ist keine Berichtseinheits-ID (`BT-001-DEX`) angegeben, erfolgt keine Statistikmeldung.
* Ist eine Berichtseinheits-ID angegeben, so wird die CAN an den Service Vergabestatistik weitergeleitet.
* Wichtig: Ist die angegebene Berichtseinheits-ID ungültig, so wird die CAN bei der Einlieferung vom Datenservice Öffentlicher Einkauf abgelehnt.
* Die Übertragung an das StBA erfolgt gemäß §1 VergStatVO.
* Der Service bewertet anhand der Daten, ob das Vergabeverfahren für die VergStatVO relevant ist und stellt sicher, dass Fristen eingehalten werden. 


## Welche Darstellungen und Schnittstellen werden angeboten?
* Visuelle Darstellung des Status im Self-Service-Portal des Datenservice Öffentlicher Einkauf für registrierte Nutzer (üblicherweise Support der Vergabeplattformbetreiber).
* Erweiterung der Status-API des Vermittlungsdienstes um die Status-Informationen bzgl. Vergabestatistik
    * Diese Status-Information enthält `svsStatus` (Prozess Status), `svsStatusDetail` (Fachliche Beschreibung), `svsStatusUpdate` (Zeitpunkt) sowie einen codierten Link (svsReportLink).
   * Der Link dient der html-Anzeige der Statistik-Meldung inkl. der Rückmeldung/Prüfprotokoll.
   * Dieser Link wird nur bei Status `PROCESSED` und `DELIVERED` zurückgeliefert.
   * Dokumentation siehe Swagger UI
        * https://ozg-vermittlungsdienst.de
        * Endpunkt `/v1/notices/status`
* Mehr Informationen zu den möglichen Statuses sind unter [Status- und Transferinformationen](documentation\Status_information.md) zu finden.

## Welche Schnittstellen bietet der Service Vergabestatistik selbst?
#### Standardisierte API-Schnittstelle für Vergabemanagementsysteme
* API-Bereitstellung auf Basis der OpenAPI Specification 
* Transparente und einheitliche Beschreibung aller Schnittstellenfunktionen 
* Browserbasierte Dokumentation und Testmöglichkeit über Swagger UI ab Produktivstart
    * https://svs.datenservice-oeffentlicher-einkauf.de
#### Autorisierung und Authentifizierung
* Der Zugriff auf die API ist mittels Single-Sign-On im Datenservice Öffentlicher Einkauf realisiert. 
* Hierzu muss ein Token vom Vermittlungsdienst geholt werden.
* Dokumentation und Testmöglichkeit über Swagger UI
    * https://ozg-vermittlungsdienst.de
    * Endpunkt `/api/token`
#### Der Endpunkt `/preview` bietet eine Vorschaufunktion
* Die Schnittstelle erwartet eine CAN
* Die CAN wird weder geprüft noch ist sie für die Verarbeitung vorgesehen.
* Die CAN wird in das Einlieferformat der .Core eStatistik-Schnittstelle  transformiert und inhaltlich dem Anwender als HTML dargestellt. 
#### Der Endpunkt `/notice/view/{token}` bietet eine Detail-Übersicht zur Statistikmeldung zu einer verarbeiteten CAN
* Der codierte Link (`svsReportLink`)  aus der Statusabfrage identifiziert die CAN und die dazugehörige Statistik-Meldung.
* Der Anwender erhält eine HTML-Ansicht mit den Inhalten, die an das StBA über die .Core-Schnittstelle gemeldet wurden. 
* Auch der Inhalt des Prüfprotokolls der .Core-Schnittstelle wird als HTML-Darstellung mitgeliefert.
* Aus Sicherheitsgründen ist diese Schnittstelle nur über den codierten Link (`svsReportLink`) aufrufbar. 


![swagger-svs](/documentation/images/swagger-svs.png)

#### Der Endpunkt `/notice/validate` ermöglicht die Validierung von CANs hinsichtlich gewünschter Statistikmeldungen
* Für Validierungsworkflows im Backend von Vergabeplattformen vorgesehen.
* Prüft, ob die Erstellung einer Statistikmeldung mit einer eingelieferten CAN möglich ist und ob DESTATIS den erstellten Bericht akzeptieren würde. Hierbei werden zusätzlich zu den im SDK enthaltenen Validierungsregeln geprüft, ob die Meldung noch innerhalb der Frist liegt und ob bereits eine Meldung mit dieser ID eingegangen ist.
* Liefert eine detailierte Liste mit Fehlern und Warnungen.