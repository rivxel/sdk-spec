# player.message

## Description

Sends a message to a player.

## Parameters

| Field | Type | Required |
|---|---|---|
| uuid | string | Yes |
| message | string | Yes |

## Example

Send a message to a player:

```json
{
  "method": "player.message",
  "params": {
    "uuid": "1234",
    "message": "Hello!"
  },
  "id": 1
}
