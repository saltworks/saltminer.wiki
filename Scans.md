Scan specific fields

| Field Name | Description |
| :-- | :-- |
id | identifier for this document
timestamp | system timestamp for this document
saltminer.scan.critical | System generated sum for the scan for this severity
saltminer.scan.high | System generated sum for the scan for this severity
saltminer.scan.medium | System generated sum for the scan for this severity
saltminer.scan.low | System generated sum for the scan for this severity
saltminer.scan.info |  
saltminer.scan.scan_date | Timestamp from the related scan
saltminer.scan.report_id | unique identifier for this assessement
saltminer.scan.assessment_type | Engine category (SAST, DAST, OPEN, PENTEST)
saltminer.scan.product_type | Source specific type of scan (i.e. SCA, mobile, static, etc.)
saltminer.scan.product | Product used to run the scan
saltminer.scan.vendor | Vendor for the scanner used to identify this issue
saltminer.scan.rulepacks | Rulepack(s) used to identify vulnerabilities in this scan
saltminer.asset.composite_key |  
saltminer.asset.id |  
saltminer.asset.source_id |  
saltminer.asset.config_name |  
saltminer.asset.source_type |  
saltminer.asset.subtype |  
saltminer.asset.is_saltminer_source |  
saltminer.asset.is_retired |  
saltminer.asset.version_id |  
saltminer.asset.asset_type |  
saltminer.asset.host |  
saltminer.asset.ip |  
saltminer.asset.scheme |  
saltminer.asset.port |  
saltminer.asset.is_production |  
saltminer.asset.name |  
saltminer.asset.description |  
saltminer.asset.version |  
saltminer.asset.attributes.<attribute_name> |  
saltminer.asset_inv.key |  
saltminer.asset_inv.attributes.<attribute_name> | inventory asset attributes
saltminer.asset_inv.name | Asset (or application) name
saltminer.asset_inv.description | Asset description
saltminer.asset_inv.version | Application version name
saltminer.asset_inv.is_production | Production flag used to determine if an app/ver is prod or non-prod
saltminer.engagement.name | Name of pentest engagement that created this issue
saltminer.engagement.id | ID of pentest engagement that created this issue
saltminer.engagement.publish_date | Date engagement was published (can be null)
saltminer.engagement.customer | Customer for whom the engagement is made
saltminer.internal.agent_id | Agent identifier for Sync Agent that was the source of this scan

**Flow down fields**