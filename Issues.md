Issue specific fields

| Field | Description |
| :-- | :-- |
labels | Issue Labels, defined in ECS <br/>required: No  <br/>type: dictionary  <br/>engagement: Not used  <br/>example: object, key value pairs TBD
tags | Defined in ECS as a base fields (https://www.elastic.co/guide/en/ecs/current/ecs-base.html Base Fields \| Elastic Common Schema (ECS) Reference [8.3] \| Elastic) can be used on a source specific or customer specific way.  <br/>required: No (can be blank)  <br/>type: keyword array  <br/>engagements: Not used  <br/>example: [“Not an Issue”]
vulnerability.is_active | Indicates whether this issue is active as defined by the source system. This is a calculated field defined as an issue being: is_removed = false and is_suppressed = false and is_filtered = false and for PenTest test is “Found” <br/>required: Yes (calculated by the Manger)  <br/>type: boolean  <br/>engagements: Visible, not editable  <br/>example: true
vulnerability.source_severity | Best Practice Indicates the severity of the issue, can be source-specific  <br/>required: No  <br/>type: keyword  <br/>engagements: Visible, same as Severity, Required  <br/>Example: Best Practice
vulnerability.found_date | When the issue was first found in an scan  <br/>type: timestamp  <br/>engagements: Visible, Required  <br/>example: 2020-12-28T22:42:19.165783
vulnerability.id | Identifier used to identify this issue from an external source (not this instance) The identification (ID) is the number portion of a vulnerability entry. It includes a unique identification number for the vulnerability. For example (Common Vulnerabilities and Exposure CVE ID type: keyword engagements: Not visible example: CVE-2019-00001
vulnerability.is_filtered | Whether or not this issue is filtered or hidden  <br/>type: boolean  <br/>engagements: Not visible  <br/>example: false
vulnerability.is_removed | Indicates whether this issues has stopped appearing in scans  <br/>type: boolean  <br/>engagements: Visible, Required  <br/>example: false
vulnerability.is_suppressed | Indicates whether this issue has been suppressed  <br/>type: boolean  <br/>engagements: Visible, Optional  <br/>example: false
vulnerability.location | Location of issue (i.e. URL or file)  <br/>type: keyword  <br/>engagements: Visible, Optional  <br/>example: myfile.js
vulnerability.location_full | Full location with path of issue (i.e. URL or file)  <br/>type: text  <br/>engagements: Visible, Optional  <br/>example: https://www.saltworks.io/myfile.js
vulnerability.removed_date | When the issue stopped appearing in scans  <br/>type: timestamp  <br/>engagements: Visible Optional (default to when an issue is removed if not provided via GUI)  <br/>example: <date field>
vulnerability.report_id | Duplication of saltminer.report_id to make ECS happy Had to duplicate this for ECS and filtering across entities to both work keyword vulnerability.report_id Duplication of saltminer.report_id to make ECS happy Had to duplicate this for ECS and filtering across entities to both work Yes Yes  <br/>keyword
vulnerability.test_status | For Pentest, indicates status of vulnerability testing. Must be one of these: [Tested, Not Tested, Found, Not Found, Out of Scope) <br/>Definition: Tested: Tested the issue but it WAS NOT found   /  Not Tested: Have not looked at it yet  /   Found: Looked for it and found it to be real.  /   Not Found (May not be needed) / Out of Scope <br/>type: keyword  <br/>example: Tested
vulnerability.category | The type of system or architecture that the vulnerability affects. These may be platform-specific (for example, Debian or SUSE) or general (for example, Database or Firewall). For example (Qualys vulnerability categories) This field must be an array.  <br/>type: keyword  <br/>engagement: Not used, hard coded to Application  <br/>Note:     This field should contain an array of value.     Application is the most common value for SaltMiner but some scanners may provide different values.example: [“Application”]
vulnerability.classification | CVSS The classification of the vulnerability scoring system. For example (https://www.first.org/cvss/ ) ECS – this is used at some customers for export to external systems and for SSC comes from a linked rules datasource. May need to be a list instead of a single  <br/>type: keyword  <br/>engagement: not used  <br/>example: CVSS
vulnerability.description | The description of the vulnerability that provides additional context of the vulnerability. For example (Common Vulnerabilities and Exposure CVE description)  <br/>type: keyword (w/.text) Multi-fields:     vulnerability.description.text (type: match_only_text) <br/>example: In macOS before 2.12.6, there is a vulnerability in the RPC… ECS – also includes vulnerability.description which is a keyword field. For SSC, will have to come from linked rules datasource The description of the vulnerability that provides additional context of the vulnerability. For example: CVE description ECS – also includes vulnerability.description which is a keyword field. For SSC, will have to come from linked rules datasource. Often long descriptive text about the specific issue goes here.  <br/>engagement: Visible, Optional  <br/>required: No  <br/>type: keyword
vulnerability.enumeration | The type of identifier used for this vulnerability. For example (https://cve.mitre.org/about/ )  <br/>required: No  <br/>type: keyword  <br/>engagement: Not used  <br/>example: CVE
vulnerability.name | Name or short description of issue  <br/>required: Yes  <br/>type: keyword (w/.text)  <br/>engagement: Visible, Required  <br/>example: SQL Injection
vulnerability.reference | CVE – CVE-2019-6111 A resource that provides additional information, context, and mitigations for the identified vulnerability. This could replace sor_url from SSC, or it could be used to provide a CVE/CWE reference URL if known  <br/>type: keyword  <br/>engagement: Visible, Optional (different from References!)  <br/>example: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2019-6111
vulnerability.severity | Critical/High/Medium/Low, indicates the severity of the issue Critical What other factors (impact/likelihood/etc.) should be included when considering risk? Should we have a risk score?  <br/>type: keyword  <br/>engagement: Visible, Required  <br/>example: Critical
saltminer.critical  <br/>saltminer.high  <br/>saltminer.medium  <br/>saltminer.low  <br/>saltminer.info | System generated field for counting severity values. If vulnerability.severity = “Critical” then saltminer.critical = 1 else saltminer.critical = 0 This pattern continues for High through Info  <br/>requires: Yes  <br/>type: Integer  <br/>engagement: Not visible, calculated by back end.
saltminer.custom_data | Placeholder for customer custom data related to an issue  <br/>type: object  <br/>engagement: Not used
saltminer.attributes.<attribute_name> | Custom attributes that apply to ISSUES used in visualizations and so on. Net new custom attributes only related to an issue.  <br/>required: No  <br/>type: keyword  <br/>engagement: Not used  <br/>example: saltminer.attributes.issue_name_in_french: “Quelque chose de mauvais”
vulnerability.audit.audited | Whether this issue has been reviewed by an auditor. Defaults to false if null  <br/>type: boolean  <br/>engagement: Not Used  <br/>example: false
vulnerability.audit.auditor | Auditor that reviewed this issue  <br/>type: keyword (w/.text)  <br/>engagement: Not Used  <br/>example: John Doe
vulnerability.audit.last_audit | Timestamp from the last audit  <br/>type: timestamp  <br/>engagement: Not Used  <br/>example: 2020-12-28T22:42:19.165783
vulnerability.scanner.api_url | REST API URL Source specific API data reference URL, links back to source data  <br/>required: No  <br/>type: text  <br/>engagement: Not Used
vulnerability.scanner.gui_url | URL to view issue in GUI Source specific reference URL, link back to original record in source system  <br/>required: No  <br/>type: text  <br/>engagement: Not used
vulnerability.scanner.id | Unique identifier from source for this issue.  <br/>required: Yes  <br/>type: keyword  <br/>engagement: Not Used  <br/>example: 12345
vulnerability.scanner.assessment_type | Scan assessment type. Must be one of these: SAST, DAST, OSS, PENTEST SAST  <br/>required: Yes  <br/>type: keyword  <br/>engagement: Visible, Optional  <br/>engagement: Not used
vulnerability.scanner.product | SCA Product used to run the scan. SCA, FOD, WebInspect  <br/>required: Yes  <br/>type: keyword  <br/>engagement: Visible, Optional  <br/>engagement: Not used
vulnerability.scanner.vendor | Fortify / FOD / Checkmarx Vendor for the scanner used to identify this issue  <br/>type: keyword  <br/>engagement: Visible, Optional  <br/>example: Fortify vulnerability.scanner.vendor Vendor for the scanner used to identify this issue Yes Yes keyword Fortify / FOD / Checkmarx Fortify
vulnerability.score.base | Scores can range from 0.0 to 10.0, with 10.0 being the most severe. Base scores cover an assessment for exploitability metrics (attack vector, complexity, privileges, and user interaction), impact metrics (confidentiality, integrity, and availability), and scope. For example (CVSS v3.1 Specification Document )  <br/>type: float  <br/>engagement: Not Used example: 5.5 vulnerability.score.base 0 to 10 score, Base scores cover an assessment for exploitability metrics (attack vector, complexity, privileges, and user interaction), impact metrics (confidentiality, integrity, and availability), and scope. ECS – Scores can range from 0.0 to 10.0, with 10.0 being the most severe No Yes  <br/>float 5.5 5.5
vulnerability.score.environmental | Scores can range from 0.0 to 10.0, with 10.0 being the most severe. Environmental scores cover an assessment for any modified Base metrics, confidentiality, integrity, and availability requirements. For example (CVSS v3.1 Specification Document )  <br/>type: float  <br/>engagement: Not Used  <br/>example: 5.5 vulnerability.score.environmental 0 to 10 score. Environmental scores cover an assessment for any modified Base metrics, confidentiality, integrity, and availability requirements. ECS – Scores can range from 0.0 to 10.0, with 10.0 being the most severe No Yes float vulnerability.score.environmental 5.5
vulnerability.score.temporal | Scores can range from 0.0 to 10.0, with 10.0 being the most severe. Temporal scores cover an assessment for code maturity, remediation level, and confidence. For example (CVSS v3.1 Specification Document )  <br/>type: float  <br/>engagement: Not Used
vulnerability.score.version | The National Vulnerability Database (NVD) provides qualitative severity rankings of “Low”, “Medium”, and “High” for CVSS v2.0 base score ranges in addition to the severity ratings for CVSS v3.0 as they are defined in the CVSS v3.0 specification. CVSS is owned and managed by FIRST.Org, Inc. (FIRST), a US-based non-profit organization, whose mission is to help computer security incident response teams across the world. For example (NVD – Vulnerability Metrics )  <br/>type: keyword  <br/>engagement: Not Used example: 2.0
Source specific attributes
saltminer.source.analyzer | Source-specific analyzer (in this case, Fortify SCA would use a SQL_Injection analyzer) No No keyword Semantic Configuration
saltminer.source.issue_status | Source-specific issue status (in this case, Fortify)  <br/>requires: No  <br/>type: keyword  <br/>example: Under Review
saltminer.source.kingdom | Source-specific kingdom identifier for this issue  <br/>required: No  <br/>type: keyword  <br/>example: Encapsulation
saltminer.source.likelihood | Source-specific likelihood score (fortify-specific in this case)  <br/>required: No  <br/>type: float  <br/>example: 3.2
The following fields are used for Engagements only (PenTest)
vulnerability.proof | Pentest markdown field containing proof of found vulnerability  <br/>required: No, if null can be set to ““  <br/>type: text  <br/>engagement: Visible, Optional, Markdown
vulnerability.details | Pentest markdown field containing details of found vulnerability  <br/>required: No, if null can be set to ““  <br/>type: text  <br/>engagement: Visible, Optional, Markdown
vulnerability.implication | Pentest markdown field containing implications of found vulnerability  <br/>required: No, if null can be set to ““  <br/>type: text  <br/>engagement: Visible, Optional, Markdown
vulnerability.recommendation | Pentest markdown field containing recommendation for resolution of found vulnerability required: No, if null can be set to ““ type: text engagement: Visible, Optional, Markdown
vulnerability.references | Pentest markdown field containing references for found vulnerability required: No, if null can be set to ““ type: text engagement: Visible, Optional, Markdown
vulnerability.category | The type of system or architecture that the vulnerability affects. These may be platform-specific (for example, Debian or SUSE) or general (for example, Database or Firewall). For example (Qualys vulnerability categories) This field must be an array. type: keyword Engagement: Not Used Note: this field should contain an array of values. example: [“Firewall”]
saltminer.is_vulnerability | Whether the issue is a vulnerability or not (always has a value) true In some cases, we may end up loading ‘best practice’ or ‘fyi’ entries that aren’t actually vuls type: boolean engagement: Not Used
saltminer.report_id | The unique report or scan identification number as provided by the scanning vendor type: keyword engagement: Not Used 1205
saltminer.scan_date | Timestamp from the related scan where the issue was last found 2018-06-29T12:36:52.430+0000 Represents the scan date when this issue was last found / confirmed type: timestamp engagement: Not Used example: 2020-12-28T22:42:19.165783
saltminer.scan_id | ??????? keyword Yes Yes Yes SaltMiner unique scan identifier
saltminer.engagement.attributes | attributes that flow down from the Engagement object. Populated by enrichment

</figure>
<!-- /wp:table -->

<!-- wp:heading -->
<h2 class="wp-block-heading">Flow down fields</h2>
<!-- /wp:heading -->

<!-- wp:heading {"level":3} -->
<h3 class="wp-block-heading">Asset Inventory</h3>
<!-- /wp:heading -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li>saltminer.asset_inv.is_production</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>saltminer.asset_inv.name</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>saltminer.asset_inv.description</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>saltminer.asset_inv.version</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>saltminer.asset_inv.attributes</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>saltminer.asset_inv.key</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:heading {"level":3} -->
<h3 class="wp-block-heading">Engagements</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>For Issues that were found as part of an engagement the following fields flow down</p>
<!-- /wp:paragraph -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li>saltminer.engagement.publish_date</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>saltminer.engagement.name</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>saltminer.engagement.customer</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>saltminer.engagement.summary</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>saltminer.engagement.scan_id</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>saltminer.engagement.attributes</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:heading {"level":3} -->
<h3 class="wp-block-heading">Assets</h3>
<!-- /wp:heading -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li>saltminer.asset.last_scan-days_policy</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>saltminer.asset.config_name</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>saltminer.asset.source_type</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>saltminer.asset.sub_type</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>saltminer.asset.is_retired</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>saltminer.asset.version_id</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>saltminer.asset.asset_type</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>saltminer.asset.host</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>saltminer.asset.ip</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>saltminer.asset.scheme</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>saltminer.asset.port</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>saltminer.asset.is_production</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>saltminer.asset.name</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>saltminer.asset.description</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>saltminer.asset.version</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>saltminer.asset.attributes</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>saltminer.scan.scan_date</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->Issue specific fields

FieldDescriptionlabelsIssue Labels, defined in ECS 
required: No 
type: dictionary 
engagement: Not used 
example: object, key value pairs TBDtagsDefined in ECS as a base fields (https://www.elastic.co/guide/en/ecs/current/ecs-base.html Base Fields | Elastic Common Schema (ECS) Reference [8.3] | Elastic) can be used on a source specific or customer specific way. 
required: No (can be blank) 
type: keyword array 
engagements: Not used 
example: [“Not an Issue”]vulnerability.is_activeIndicates whether this issue is active as defined by the source system. This is a calculated field defined as an issue being:

     is_removed = false
     is_suppressed = false
     is_filtered = false
     and for PenTest test is “Found”

required: Yes (calculated by the Manger) type: boolean engagements: Visible, not editable example: truevulnerability.source_severityBest Practice Indicates the severity of the issue, can be source-specific required: No type: keyword engagements: Visible, same as Severity, Required Example: Best Practicevulnerability.found_dateWhen the issue was first found in an scan type: timestamp engagements: Visible, Required example: 2020-12-28T22:42:19.165783vulnerability.idIdentifier used to identify this issue from an external source (not this instance) The identification (ID) is the number portion of a vulnerability entry. It includes a unique identification number for the vulnerability. For example ([Common Vulnerabilities and Exposure CVE ID](https://cve.mitre.org/about/faqs.html#what_is_cve_id)) type: keyword engagements: Not visible example: CVE-2019-00001vulnerability.is_filteredWhether or not this issue is filtered or hidden type: boolean engagements: Not visible example: falsevulnerability.is_removedIndicates whether this issues has stopped appearing in scans type: boolean engagements: Visible, Required example: falsevulnerability.is_suppressedIndicates whether this issue has been suppressed type: boolean engagements: Visible, Optional example: falsevulnerability.locationLocation of issue (i.e. URL or file) type: keyword engagements: Visible, Optional example: myfile.jsvulnerability.location_fullFull location with path of issue (i.e. URL or file) type: text engagements: Visible, Optional example: https://www.saltworks.io/myfile.jsvulnerability.removed_dateWhen the issue stopped appearing in scans type: timestamp engagements: Visible Optional (default to when an issue is removed if not provided via GUI) example: <date field>vulnerability.report_idDuplication of saltminer.report_id to make ECS happy Had to duplicate this for ECS and filtering across entities to both work keyword vulnerability.report_id Duplication of saltminer.report_id to make ECS happy Had to duplicate this for ECS and filtering across entities to both work Yes Yes keywordvulnerability.test_statusFor Pentest, indicates status of vulnerability testing. Must be one of these: [Tested, Not Tested, Found, Not Found, Out of Scope)Definition:

     Tested: Tested the issue but it WAS NOT found

     Not Tested: Have not looked at it yet

     Found: Looked for it and found it to be real.

     Not Found (May not be needed)Out of Scope

type: keyword example: Testedvulnerability.categoryThe type of system or architecture that the vulnerability affects. These may be platform-specific (for example, Debian or SUSE) or general (for example, Database or Firewall). For example (Qualys vulnerability categories) This field must be an array. type: keyword engagement: Not used, hard coded to Application Note:

     This field should contain an array of value.

     Application is the most common value for SaltMiner but some scanners may provide different values.

example: [“Application”]vulnerability.classificationCVSS The classification of the vulnerability scoring system. For example ([https://www.first.org/cvss/ )](https://www.first.org/cvss/)) ECS – this is used at some customers for export to external systems and for SSC comes from a linked rules datasource. May need to be a list instead of a single type: keyword engagement: not used example: CVSSvulnerability.descriptionThe description of the vulnerability that provides additional context of the vulnerability. For example (Common Vulnerabilities and Exposure CVE description) type: keyword (w/.text) Multi-fields:

     vulnerability.description.text (type: match_only_text)

example: In macOS before 2.12.6, there is a vulnerability in the RPC… ECS – also includes vulnerability.description which is a keyword field. For SSC, will have to come from linked rules datasource The description of the vulnerability that provides additional context of the vulnerability. For example: CVE description ECS – also includes vulnerability.description which is a keyword field. For SSC, will have to come from linked rules datasource. Often long descriptive text about the specific issue goes here. engagement: Visible, Optional required: No type: keywordvulnerability.enumerationThe type of identifier used for this vulnerability. For example (https://cve.mitre.org/about/ ) required: No type: keyword engagement: Not used example: CVEvulnerability.nameName or short description of issue required: Yes type: keyword (w/.text) engagement: Visible, Required example: SQL Injectionvulnerability.referenceCVE – CVE-2019-6111 A resource that provides additional information, context, and mitigations for the identified vulnerability. This could replace sor_url from SSC, or it could be used to provide a CVE/CWE reference URL if known type: keyword engagement: Visible, Optional (different from References!) example: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2019-6111vulnerability.severityCritical/High/Medium/Low, indicates the severity of the issue Critical What other factors (impact/likelihood/etc.) should be included when considering risk? Should we have a risk score? type: keyword engagement: Visible, Required example: Criticalsaltminer.critical saltminer.high saltminer.medium saltminer.low saltminer.infoSystem generated field for counting severity values. If vulnerability.severity = “Critical” then saltminer.critical = 1 else saltminer.critical = 0 This pattern continues for High through Info requires: Yes type: Integer engagement: Not visible, calculated by back end.saltminer.custom_dataPlaceholder for customer custom data related to an issue type: object engagement: Not usedsaltminer.attributes.<attribute_name>Custom attributes that apply to ISSUES used in visualizations and so on. Net new custom attributes only related to an issue. required: No type: keyword engagement: Not used example: saltminer.attributes.issue_name_in_french: “Quelque chose de mauvais”vulnerability.audit.auditedWhether this issue has been reviewed by an auditor. Defaults to false if null type: boolean engagement: Not Used example: falsevulnerability.audit.auditorAuditor that reviewed this issue type: keyword (w/.text) engagement: Not Used example: John Doevulnerability.audit.last_auditTimestamp from the last audit type: timestamp engagement: Not Used example: 2020-12-28T22:42:19.165783vulnerability.scanner.api_urlREST API URL Source specific API data reference URL, links back to source data required: No type: text engagement: Not Usedvulnerability.scanner.gui_urlURL to view issue in GUI Source specific reference URL, link back to original record in source system required: No type: text engagement: Not usedvulnerability.scanner.idUnique identifier from source for this issue. required: Yes type: keyword engagement: Not Used example: 12345vulnerability.scanner.assessment_typeScan assessment type. Must be one of these: SAST, DAST, OSS, PENTEST SAST required: Yes type: keyword engagement: Visible, Optional engagement: Not usedvulnerability.scanner.productSCA Product used to run the scan. SCA, FOD, WebInspect required: Yes type: keyword engagement: Visible, Optional engagement: Not usedvulnerability.scanner.vendorFortify / FOD / Checkmarx Vendor for the scanner used to identify this issue type: keyword engagement: Visible, Optional example: Fortify vulnerability.scanner.vendor Vendor for the scanner used to identify this issue Yes Yes keyword Fortify / FOD / Checkmarx Fortifyvulnerability.score.baseScores can range from 0.0 to 10.0, with 10.0 being the most severe. Base scores cover an assessment for exploitability metrics (attack vector, complexity, privileges, and user interaction), impact metrics (confidentiality, integrity, and availability), and scope. For example (CVSS v3.1 Specification Document ) type: float engagement: Not Used example: 5.5 vulnerability.score.base 0 to 10 score, Base scores cover an assessment for exploitability metrics (attack vector, complexity, privileges, and user interaction), impact metrics (confidentiality, integrity, and availability), and scope. ECS – Scores can range from 0.0 to 10.0, with 10.0 being the most severe No Yes float 5.5 5.5vulnerability.score.environmentalScores can range from 0.0 to 10.0, with 10.0 being the most severe. Environmental scores cover an assessment for any modified Base metrics, confidentiality, integrity, and availability requirements. For example (CVSS v3.1 Specification Document ) type: float engagement: Not Used example: 5.5 vulnerability.score.environmental 0 to 10 score. Environmental scores cover an assessment for any modified Base metrics, confidentiality, integrity, and availability requirements. ECS – Scores can range from 0.0 to 10.0, with 10.0 being the most severe No Yes float vulnerability.score.environmental 5.5vulnerability.score.temporalScores can range from 0.0 to 10.0, with 10.0 being the most severe. Temporal scores cover an assessment for code maturity, remediation level, and confidence. For example (CVSS v3.1 Specification Document ) type: float engagement: Not Usedvulnerability.score.versionThe National Vulnerability Database (NVD) provides qualitative severity rankings of “Low”, “Medium”, and “High” for CVSS v2.0 base score ranges in addition to the severity ratings for CVSS v3.0 as they are defined in the CVSS v3.0 specification. CVSS is owned and managed by FIRST.Org, Inc. (FIRST), a US-based non-profit organization, whose mission is to help computer security incident response teams across the world. For example (NVD – Vulnerability Metrics ) type: keyword engagement: Not Used example: 2.0Source specific attributessaltminer.source.analyzerSource-specific analyzer (in this case, Fortify SCA would use a SQL_Injection analyzer) No No keyword Semantic Configurationsaltminer.source.issue_statusSource-specific issue status (in this case, Fortify) requires: No type: keyword example: Under Reviewsaltminer.source.kingdomSource-specific kingdom identifier for this issue required: No type: keyword example: Encapsulationsaltminer.source.likelihoodSource-specific likelihood score (fortify-specific in this case) required: No type: float example: 3.2The following fields are used for Engagements only (PenTest)vulnerability.proofPentest markdown field containing proof of found vulnerability required: No, if null can be set to ““ type: text engagement: Visible, Optional, Markdownvulnerability.detailsPentest markdown field containing details of found vulnerability required: No, if null can be set to ““ type: text engagement: Visible, Optional, Markdownvulnerability.implicationPentest markdown field containing implications of found vulnerability required: No, if null can be set to ““ type: text engagement: Visible, Optional, Markdownvulnerability.recommendationPentest markdown field containing recommendation for resolution of found vulnerability required: No, if null can be set to ““ type: text engagement: Visible, Optional, Markdownvulnerability.referencesPentest markdown field containing references for found vulnerability required: No, if null can be set to ““ type: text engagement: Visible, Optional, Markdownvulnerability.categoryThe type of system or architecture that the vulnerability affects. These may be platform-specific (for example, Debian or SUSE) or general (for example, Database or Firewall). For example (Qualys vulnerability categories) This field must be an array. type: keyword Engagement: Not Used Note: this field should contain an array of values. example: [“Firewall”]saltminer.is_vulnerabilityWhether the issue is a vulnerability or not (always has a value) true In some cases, we may end up loading ‘best practice’ or ‘fyi’ entries that aren’t actually vuls type: boolean engagement: Not Usedsaltminer.report_idThe unique report or scan identification number as provided by the scanning vendor type: keyword engagement: Not Used 1205saltminer.scan_dateTimestamp from the related scan where the issue was last found 2018-06-29T12:36:52.430+0000 Represents the scan date when this issue was last found / confirmed type: timestamp engagement: Not Used example: 2020-12-28T22:42:19.165783saltminer.scan_id??????? keyword Yes Yes Yes SaltMiner unique scan identifiersaltminer.engagement.attributesattributes that flow down from the Engagement object. Populated by enrichment

Flow down fields

Asset Inventory

saltminer.asset_inv.is_production

saltminer.asset_inv.name

saltminer.asset_inv.description

saltminer.asset_inv.version

saltminer.asset_inv.attributes

saltminer.asset_inv.key

Engagements

For Issues that were found as part of an engagement the following fields flow down

saltminer.engagement.publish_date

saltminer.engagement.name

saltminer.engagement.customer

saltminer.engagement.summary

saltminer.engagement.scan_id

saltminer.engagement.attributes

Assets

saltminer.asset.last_scan-days_policy

saltminer.asset.config_name

saltminer.asset.source_type

saltminer.asset.sub_type

saltminer.asset.is_retired

saltminer.asset.version_id

saltminer.asset.asset_type

saltminer.asset.host

saltminer.asset.ip

saltminer.asset.scheme

saltminer.asset.port

saltminer.asset.is_production

saltminer.asset.name

saltminer.asset.description

saltminer.asset.version

saltminer.asset.attributes

saltminer.scan.scan_date