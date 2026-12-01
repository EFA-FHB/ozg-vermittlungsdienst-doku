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

## Was muss die Vergabeplattform umsetzen?
Für die Nutzung des Service Vergabestatistik ist auf Seiten der Vergabeplattform keine zusätzliche Implementierung zwingend erforderlich.

Um von den automatisierten Meldungen an das StBA gemäß VergStatVO zu profitieren, müssen in den eForms-Vergabebekanntmachungen (CAN) zusätzlich zu den bisherigen Angaben folgende Felder mitgeliefert werden:
* `BT-001-DEX` (Berichtseinheits-ID): eine gültige, vom StBA herausgegebene Berichtseinheits-ID. Je nach Anwendungsszenario kann sie systemseitig vorbelegt oder vom Anwender erfasst werden.
* `BT-002-DEX` (Stellen der Nachhaltigkeitskriterien): die für die Vergabestatistik notwendige Angabe. Sie wird voraussichtlich vom Anwender erfasst.

#### Wozu dient die Berichtseinheits-ID?
Unabhängig vom gewählten Meldeweg prüft das StBA Meldungen an die Vergabestatistik nachträglich. Über die Berichtseinheits-ID wird die Organisation identifiziert, die bei Nachfragen vom StBA kontaktiert werden kann.

## Funktionsweise
Der Service Vergabestatistik ist ein eigenständiger Service im Kontext des Datenservice Öffentlicher Einkauf. Eine eForms-Vergabebekanntmachung (CAN) enthält alle fachlichen Informationen zur Erfüllung der Meldepflicht. Die dafür notwendigen nationalen Erweiterungen (zwei Felder) sind im SDK-DE ab Version 1.14 als UBL-Extension realisiert.

Ob aus einer eingelieferten Bekanntmachung eine Statistikmeldung entsteht, hängt von `BT-001-DEX` (Berichtseinheits-ID) ab:

| Bekanntmachung | Ergebnis |
|---|---|
| CAN ohne Berichtseinheits-ID | Keine Statistikmeldung. Status „Keine Meldung“. |
| CAN mit gültiger Berichtseinheits-ID | Die CAN wird an den Service Vergabestatistik weitergeleitet. Die Statistikmeldung wird automatisch erzeugt und gemäß §1 VergStatVO zum Ende der Meldefrist an das StBA übermittelt. |
| CAN mit ungültiger Berichtseinheits-ID | Die CAN wird bei der Einlieferung vom Datenservice Öffentlicher Einkauf abgelehnt. |
| PIN oder CN | Nicht relevant für die Vergabestatistik. Status „Nicht für SVS vorgesehen“. |

Dabei gilt:
* Das fachliche Regelwerk der VergStatVO wird vollständig angewendet. Der Service bewertet anhand der Daten, ob das Vergabeverfahren relevant ist.
* Korrekturmeldungen und gesetzliche Meldefristen werden berücksichtigt.
* Je Vergabeverfahren erfolgt nur eine Meldung.
* Der Service ist ein optionales Angebot. Die bisherigen Meldewege bleiben unberührt. 


## Welche Darstellungen und Schnittstellen werden angeboten?
* Visuelle Darstellung des Status im Self-Service-Portal des Datenservice Öffentlicher Einkauf (https://self-service.datenservice-oeffentlicher-einkauf.de) für registrierte Nutzer (üblicherweise Support der Vergabeplattformbetreiber).
    * Neben dem Bearbeitungsstatus zur Publikation auf TED und im Bekanntmachungsservice wird dort auch der Bearbeitungsstatus der Statistikmeldung an das StBA angezeigt.
* Erweiterung der Status-API des Vermittlungsdienstes um die Status-Informationen bzgl. Vergabestatistik
    * Diese Status-Information enthält `svsStatus` (Prozess Status), `svsStatusDetail` (Fachliche Beschreibung), `svsStatusUpdate` (Zeitpunkt) sowie einen codierten Link (svsReportLink).
    * Auch für Bekanntmachungen, die nicht für den Service Vergabestatistik relevant sind, wird ein Status zurückgeliefert (API und Notice-Tabelle im Self-Service-Portal):
        * Vorinformationen (PIN) und Auftragsbekanntmachungen (CN): „Nicht für SVS vorgesehen“, da es sich nicht um eine Bekanntmachung vergebener Aufträge handelt.
        * Vergabebekanntmachungen (CAN) ohne Berichtseinheits-ID (`BT-001-DEX`): „Keine Meldung“, da keine Statistikmeldung erstellt wird.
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
* Die CAN wird in das Einlieferformat der .Core eStatistik-Schnittstelle  transformiert und inhaltlich dem Anwender als HTML dargestellt. Die resultierende Statistikmeldung wird dabei nur angezeigt, nicht weitergeleitet.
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

## Support und Testumgebung
Bei Fragen steht der gewohnte Support-Weg zur Verfügung: https://oeffentlichevergabe.de/ui/de/contact. <br><br>
Als Testsystem wird die Staging-Umgebung des Datenservice empfohlen:
* Vermittlungsdienst: https://staging-ozg-vermittlungsdienst.de
* Service Vergabestatistik: https://svs.staging.datenservice-oeffentlicher-einkauf.de/