

| Name | Description | Found in |
| :-- | :-- | :-- |
|id | ID for document, system generated, do not use. |  
|is_production | Production flag used to determine if an app/ver is prod or non-prodrequired: Yestype: boolean | inventory_assets <br/>assets <br/> scans <br/> issues |
|name | Asset (or application) name <br/>required: Yes <br/>type: keyword (w/.text)  <br/>example: JuiceShop | inventory_assets <br/>assets <br/>scans <br/>issues |
|description | Asset description <br/>type: keyword (w/.text) | inventory_assets <br/>assets <br/>scans <br/>issues |
|version | Application version name <br/>type: keyword (w/.text) <br/>example: v1.0 | inventory_assets <br/>assets <br/>scans <br/>issues |
|attributes.<attribute_name> | Custom attributes that apply to APP/VERSION used in visualizations and so on <br/>type: object(sets of name value pair)example {“CIO”: “John Doe”, “BU”: “Manufacturing”} | inventory_assets <br/>assets <br/>scans <br/>issues |
|key | Asset Inventory Key (Universal Asset identifier, i.e. from CMDB or other official app DB) Note, this is the primary key for flow down fields. <br/>type: keyword <br/>example: AAID-12345 | inventory_assets <br/>assets <br/>scans <br/>issues |

