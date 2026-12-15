---
title: SVS Integration
---

[Inhaltsverzeichnis](/documentation/documentation.md)
<br>

# Service for Procurement Statistics Integration

The Service for Procurement Statistics (SVS) is a component of the Data Service for Public Procurement (DÖE). Since mid-2026, statistical reports can be generated automatically using the SVS based on eForms contract award notices and transmitted to the Federal Statistical Office via DÖE.

![svs-integration](/documentation/images/svs_integration.png)

Use of the service is voluntary. As an alternative to the SVS, the existing reporting channels can still be used to meet procurement statistics reporting obligations.

A prerequisite for using the service is the submission of notices in accordance with the applicable rules of SDK version 1.14 or later.

The service is used automatically if the contract award notice (CAN) transmitted to DÖE's Vermittlungsdienst contains a valid reporting unit ID in field `BT-001-DEX-NoticeResult`. In this case, the validation rules of the SDK check that all business information required to fulfill the reporting obligation is included in the notice. If the check is successful, a procurement statistics report is automatically generated upon submission and transmitted to the Federal Statistical Office at the end of the reporting deadline.

## What added value does the Service for Procurement Statistics (SVS) offer?
#### Business Relief and Compliance
* Pre-built transformation logic and algorithms, aligned with the Federal Statistical Office (StBA).
* Business changes are fully resolved within the administration and implemented in the service.
* Minimized risk of functional misinterpretations and outdated regulatory standards.

#### Technical and Economic Advantages 
* The data service delivers implementation of the VergStatVO as a service.
* Faster time-to-market for changes to the legal basis.
* No additional development costs for updates. Legal changes are reflected in the Service for Procurement Statistics.
* Automated reports to the StBA, as well as status updates and a preview function  
* The Service for Procurement Statistics is used via the existing eForms structures.
* Optional APIs are available for integration into existing platforms.


## General Information
* eForms Contract Award Notices (CAN) (contract award notices) contain all substantive information required to fulfill the reporting obligation. 
* Necessary extensions in the eForms structure (for two national fields) are implemented as UBL extensions in SDK-DE as of version 1.14. 
* The Service for Procurement Statistics is a standalone service within the context of the Data Service for Public Procurement. 
* The statistical report is automatically generated from the procedure's CAN and transmitted to the StBA if `BT-001-DEX` is populated with a valid reporting unit ID. 
* The substantive regulatory framework of the VergStatVO is fully applied. 
* Correction reports and statutory reporting deadlines are taken into account. 
* It is ensured that only one report is submitted per procurement procedure.
* An optional API is available via https://svs.datenservice-oeffentlicher-einkauf.de.

## What needs to be considered in the process?
* The Service for Procurement Statistics is an additional, optional offering.
* It offers an automated reporting channel via the Data Service for Public Procurement. The previous reporting channels remain unaffected.
* If no reporting unit ID (`BT-001-DEX`) is specified, no statistical report is generated.
* If a reporting unit ID is specified, the CAN is forwarded to the Service for Procurement Statistics.
* If the specified reporting unit ID is invalid, the CAN will be rejected by the Data Service for Public Procurement upon submission.
* Transmission to the Federal Statistical Office takes place in accordance with §1 of the VergStatVO.
* The service evaluates, based on the data, whether the procurement procedure is relevant under the VergStatVO and ensures that deadlines are observed. 

## What representations and interfaces are offered?
* Visual representation of status in the Self-Service Portal of the Data Service for Public Procurement for registered users (usually support staff at procurement platform operators).
* Status API of the Vermittlungsdienst, extended with status information regarding procurement statistics
    * This status information contains `svsStatus` (process status), `svsStatusDetail` (business description), `svsStatusUpdate` (timestamp), as well as an encoded link (svsReportLink).
    * The link is used for HTML display of the statistics report, including the feedback/audit log.
    * This link is returned only for status `PROCESSED` and `DELIVERED`.
    * For documentation, see Swagger UI
        * https://ozg-vermittlungsdienst.de
        * Endpoint `/v1/notices/status`
* More information on possible statuses can be found under [Status and Transfer Information](/documentation/Status_information.md).

## What interfaces does the Vergabestatistik service itself offer?
#### Standardized API interface for procurement management systems
* API provision based on the OpenAPI Specification
* Transparent and uniform description of all interface functions
* Browser-based documentation and testing via Swagger UI
    * https://svs.datenservice-oeffentlicher-einkauf.de
#### Authorization and authentication
* Access to the API is implemented via Single Sign-On in the Data Service for Public Procurement.
* For this, a token must be obtained from the Vermittlungsdienst.
* Documentation and testing via Swagger UI
    * https://ozg-vermittlungsdienst.de
    * Endpoint `/api/token`
#### The endpoint `/preview` offers a preview function
* The interface expects a CAN
* The CAN is neither checked nor intended for processing.
* The CAN is transformed into the submission format of the .Core eStatistik interface and displayed to the user in HTML.
#### The endpoint `/notice/view/{token}` offers a detailed overview of the statistics report for a processed CAN
* The encoded link (`svsReportLink`) from the status query identifies the CAN and the associated statistics report.
* The user receives an HTML view containing the contents that were reported to the StBA via the .Core interface.
* The content of the audit log from the .Core interface is also provided as an HTML representation.
* For security reasons, this interface can only be accessed via the encoded link (`svsReportLink`).
#### The endpoint `/notice/validate` enables validation of CANs with respect to desired statistics reports
* Intended for validation workflows in the backend of procurement platforms.
* Checks whether it is possible to create a statistics report from a submitted CAN and whether DESTATIS would accept the generated report. In addition to the validation rules included in the SDK, it checks whether the report is still within the deadline and whether a report with this ID has already been received.
* Provides a detailed list of errors and warnings.

![swagger-svs](/documentation/images/swagger-svs.png)

## Summary

### What must a procurement platform support in order to benefit from automated reports to the StBA under VergStatVO via the Vergabestatistik service?
* In eForms contract award notices (CAN), in BT-001-DEX (reporting unit ID), in addition to the information already required, a valid report unit ID issued by the StBA must be provided. This could be supplied automatically by the system or, depending on the use case, entered by the user.
* The information required for procurement statistics under BT-002-DEX (points in the procedure where sustainability criteria apply) must be provided in eForms contract award notices (CAN), in addition to the information already required.

### How can support staff view the processing status of a statistics report that is to be automatically forwarded via the Data Service for Public Procurement?
* In the Self-Service Portal of the Data Service for Public Procurement (https://self-service.datenservice-oeffentlicher-einkauf.de), registered users (usually support staff at procurement platform operators) can view, in addition to the processing status for publication on TED and the Bekanntmachungsservice, the processing status regarding the statistics report to the StBA.

### How can the processing status of a statistics report that is to be automatically forwarded via the Data Service for Public Procurement be queried system-side?
* The API for querying the processing status of a notice can be used for this in its extended form.
    * Documentation and base URL via Swagger UI
    * Base URL: https://ozg-vermittlungsdienst.de
    * Endpoint: /v1/notices/status

### Which service can be offered to users of a procurement platform with respect to the statistics report that is to be automatically forwarded via the Data Service for Public Procurement?
a. For a contract award notice (CAN) available in eForms format, the resulting statistics report can be displayed (without it being forwarded).

* Base URL: https://svs.datenservice-oeffentlicher-einkauf.de
* Endpoint: /preview

b. For a contract award notice (CAN) that has already been transmitted to the Data Service for Public Procurement, the associated statistics report that has specifically been transmitted to the StBA can be displayed.

* This is done via the ReportLink returned in a status query to the Vermittlungsdienst (/v1/notices/status). This uses the following endpoint with an encoded token.
    * Base URL: https://svs.datenservice-oeffentlicher-einkauf.de
    * Endpoint: /notice/view/{token}