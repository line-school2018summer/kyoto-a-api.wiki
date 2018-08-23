## GET /messages/{id}
 - get message
### Request
#### Request Headers
|key|Type|Required?|Description|
|:---|:---|:---|:---|
|Token|String|True|JMT Token|

#### Path Paramaters
|key|Type|Required?|Description|
|:---|:---|:---|:---|
|id|Long|True|The ID of Message|

### Response
[Message](https://github.com/line-school2018summer/kyoto-a-api/wiki/Structs#message)

## PUT /messages/{id}
 - update message
### Request
#### Request Headers
|key|Type|Required?|Description|
|:---|:---|:---|:---|
|Token|String|True|JMT Token|

#### Path Paramaters
|key|Type|Required?|Description|
|:---|:---|:---|:---|
|id|Long|true|The ID of target message|

#### Body
 - Body must be a JSON style.

|key|Type|Required?|Description|
|:---|:---|:---|:---|
|text|String|true|text for update|

### Response
[Message](https://github.com/line-school2018summer/kyoto-a-api/wiki/Structs#message)

## DELETE /message/{id}
- delete message
### Request
#### Request Headers
|key|Type|Required?|Description|
|:---|:---|:---|:---|
|Token|String|True|JMT Token|

#### Path Paramaters
|key|Type|Required?|Description|
|:---|:---|:---|:---|
|id|Long|true|id of target message|

### Response
Boolean
