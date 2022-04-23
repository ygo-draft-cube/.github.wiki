## Goal

Create an application where a group of players can do cube draft and sealed draft with each, make a deck out of the drafted cards, and export it to play on an online simulator.

## Functionality


[See Design Document Functionality](https://github.com/ygo-draft-cube/.github/wiki/Design-Document-Functionality)


## API Doc
**todo: deploy the open api docs to*

[Link to deployed OpenAPI Doc]()

## Data Objects

[See Design Document Data Objects](https://github.com/ygo-draft-cube/.github/wiki/Design-Document-Data-Objects)


## Architectural Decision Records

...


## Implementation Decisions

...


## Dev Notes

* https://db.ygoprodeck.com/api-guide/
* Socket Connection for each draft room. Each person gets that ID. (RoomGUID)
* Peer-to-server

### Routes

POST .../room/{ConferenceGUID}/start (Start the draft)
* Only Host attendee_id is allowed to send
* all else return Forbidden 403
```
WS::Broadcast/Receive
{
card-picked: CardID
attendee_id: Int 
}
```

POST .../room/{ConferenceGUID}/join

GET .../cubes
query params: limit/search/page
Returns list of cubes [???]

GET .../cubes/{cubeID}

POST .../cubes/{cubeID}/draft
Start off Creating the draft room
Result, redirect link to the room, they are the Host attendee ID

GET .../featured-cubes - DAVID

POST .../cube
Create a cube
Requires Loged in User account

