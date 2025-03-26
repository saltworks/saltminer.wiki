Engagement specific fields

| Name | Description |
| :-- | :-- |
|id | System generated, does not flow down <br/>  ID for the Engagement that shows up in children, not in any Enrichment indices. <br/>required: Yes <br/>type: keyword <br/>example: <GUID> |
| saltminer.engagement.publish_date | When engagement published <br/>Publish date <br/>required: No  <br/>nullable <br/>type: timestamp <br/>example: 2020-11-02T23:57:04.344886 |
| saltminer.engagement.name | Engagement name <br/>required: Yes <br/>type: keyword <br/>example: http://Saltminer.io Pentest 001
| saltminer.engagement.customer | Customer identifier for engagement <br/>required: Yes <br/>display name: Customer <br/>type: keyword <br/>example: ACME Fireworks Inc.|
| saltminer.engagement.summary | Summary description of the engagment <br/>required: Yes <br/>type: text |
| saltminer.engagement.subtype | The sub-type for the engagement, for example this could be Mobile, Web, API or any other user defined | value for the types of assessments that can be performed. <br/>display name: Subtype <br/>required: Yes <br/>type: keyword |
| saltminer.engagement.scan_id | Scan id that ties to this engagement. Because an Engagement (PenTest) is a special sort of assessment we treat it in may ways like a scan. This field points from the Engagement to it’s corresponding “scan” record” <br/>required: Yes <br/>type: keyword |
| saltminer.engagement.attachments[0].file_name | attachment file name (array) <br/>required: No <br/>type: text <br/>example: file.docx |
| saltminer.engagement.attachments[0].uri |  attachment download uri (array) <br/>required: No <br/>type: text <br/>example: [guid].docx |
| saltminer.engagement.critical <br/>saltminer.engagement.high <br/>saltminer.engagement.medium <br/>saltminer.engagement.low <br/>saltminer.engagement.info | System generated sum of open issues for the engagement/scan for this severity <br/>required: Yes <br/>type: integer <br/>example: 100 |
| saltminer.engagement.attributes | objects |

**These fields flow down into the Engagements indices**
* saltminer.asset_inv.is_production
* saltminer.asset_inv.name
* saltminer.asset_inv.description
* saltminer.asset_inv.version
* saltminer.asset_inv.attributes
* saltminer.asset_inv.key