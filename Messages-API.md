## GET /messages/{id}
 - get message
### Request
#### Path Paramaters
|key|Type|Required?|Description|
|:---|:---|:---|:---|
|id|Long|True|The ID of Message|

### Response
[Message](https://github.com/line-school2018summer/kyoto-a-api/wiki/Structs#message)

## PUT /messages/{id}
 - update message
### Request
#### Path Paramaters
|key|Type|Required?|Description|
|:---|:---|:---|:---|
|id|Long|true|The ID of target message|

#### Body
|key|Type|Required?|Description|
|:---|:---|:---|:---|
|text|String|true|text for update|

### Response
[updated Message](https://github.com/line-school2018summer/kyoto-a-api/wiki/Structs#message)

## DELETE /message/{id}
- delete message
### Request
#### Path Paramaters
|key|Type|Required?|Description|
|:---|:---|:---|:---|
|id|Long|true|id of target message|

### Response
Boolean
