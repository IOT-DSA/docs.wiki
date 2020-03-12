#### Request fields

- **path** (string)
  - Path of the node to query
- **mode** (enum['live', 'snapshot'])
  - whether the query listen to children change, like when children nodes are added or removed, or when configs attributes have value change
- **query** (structure)
  - **"?configs"** ("*" or array or string)  optional
    - list of configs the shows in result of the query
    - when value is "*", result has all configs
    - when omitted, the query result ignores config
  - **"?attributes"** ("*" or array or string)  optional
    - list of attributes the shows in result of the query
    - when value is "*", result has all attributes
    - when omitted, the query result ignores attribute
  - **"any node name"** (filter structure, see filters section below)  optional
    - query for a specific node, show it in result when node exists and match filters
  - **"?actions"** wildcard action node (filter structure, see filters section below)  optional
    - query for all action nodes except those already have a filter with its name
  - **"*"** wildcard node (filter structure, see filters section below)  optional
    - query for all non-action children nodes except those already have a filter with its name
  
#### Filter Structure
- empty filter => always match
  - {}
  - show the node in response as long as the nod exist
- equal
  - {"field": fieldName, "=": value, "mode":"live"}
  - mode is optional, when omitted, it means snapshot (check only once)
- not equal
  - {"field": fieldName, "!=": value, "mode":"live"}
- greater
  - {"field": fieldName, ">": numberValue, "mode":"live"}
- less
  - {"field": fieldName, "<": numberValue, "mode":"live"}
- greater equal
  - {"field": fieldName, ">=": numberValue, "mode":"live"}
- less equal
  - {"field": fieldName, "<=": numberValue, "mode":"live"}
- match any 
  - {"any": array of filters}
- match all
  - {"all": array of filters}

Filter's **fieldName** can be a config, an attribute, a node name, or "?value"
- When its a node name, use that child node's value
- when node value or child node doesn't exist, treat value as null, so {"=":null} should match the filter


#### Response
same as list method response, see https://github.com/IOT-DSA/docs/wiki/Methods#list

### Request Example
```javascript
{
  "rid": 1,
  "method": "query",
  "path": "/downstream/abc",
  "mode": "live", // listen to children change
  "query" : {
    "?configs": "*", // all configs
    "?attributes": ["@unit"],
    "nodeA": {}, // show nodeA if it exists
    "nodeB": {"field": "?value", ">": 1}, // show nodeB if its value is number and value > 1
    "nodeC": {"field": "version", "=": 3}, // show nodeC if it has child node version and version's value is 3
    "*" : {"all":[{"field": "$type", "=": "number"}, {"field": "@unit", "=": "kWh"}]} // show all the other children if they match both filters
  }
}
```