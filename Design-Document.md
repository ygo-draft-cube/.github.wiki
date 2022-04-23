## Goal

Create an application where a group of players can do cube draft and sealed draft with each, make a deck out of the drafted cards, and export it to play on an online simulator.

## Functionality


[See Design Document Functionality](https://github.com/ygo-draft-cube/.github/wiki/Design-Document-Functionality)


## API Doc
**todo: deploy the open api docs to*

[Link to deployed OpenAPI Doc]()

## Data Objects

[See Design Document Data Objects](https://github.com/ygo-draft-cube/.github/wiki/Design-Document-Data-Objects)


## Draft Room


## Architectural Decision Record


---------

## Misc

Socket Connection for each draft room. Each person gets that ID. (RoomGUID)

draftee record for everyone that joins.
Who can send invite, generate url with the id in it, send invite to friends ot join room 
clickable link
"Join Room" Feature where you can type in the room id
Optional Room Limit, to start `Host` clicks `Start Draft`

Peer-to-server

We need prebuilt cubes available
Goat, Edison, Reaper, early, synchro, xyz, etc

Search/Filter cards to add to cube


https://db.ygoprodeck.com/api-guide/

Cube
```
{
id: ?
name: string
description: string
cards: [
id: string
]
image: string (new property, this is the url of an image)
createdBy: ref
}
```

Functionalities:
Draft Room
POST .../room/{ConferenceGUID}/start (Start the draft)
Only Host attendee_id is allowed to send
all else return Forbidden 403
WS::Broadcast/Receive
{
card-picked: CardID
attendee_id: Int 
}
POST .../room/{ConferenceGUID}/join
Cubes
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

		Cube Name: “ratha’s Cube”
		Cube Description: Best CUBE
		CardId: 1, 2,3, 4, 5, 6, 7

		Response : cubeID

{
        id: 3,
        name: "Ratha's Cube",
        description: `Sky Strikers all the time`,
        image: "https://static.wikia.nocookie.net/yugioh/images/4/47/Scapegoat-OW.png/revision/latest?cb=20140619032211",
        // stored as
        cardIds: ["26077387", "37351133", "14558127", "59438930"]
        // returned as
        cards: [{
            id: "26077387",
            name: "Sky Striker Raye",
            image: "https://static.wikia.nocookie.net/yugioh/images/4/47/Scapegoat-OW.png/revision/latest?cb=20140619032211"
        },{
            id: "37351133",
            name: "Sky Striker Hayate",
            image: "https://static.wikia.nocookie.net/yugioh/images/4/47/Scapegoat-OW.png/revision/latest?cb=20140619032211"
        },{
            id: "14558127",
            name: "Sky Striker Kagaya",
            image: "https://static.wikia.nocookie.net/yugioh/images/4/47/Scapegoat-OW.png/revision/latest?cb=20140619032211"
        },{
            id: "59438930",
            name: "Sky Striker Afterburn",
            image: "https://static.wikia.nocookie.net/yugioh/images/4/47/Scapegoat-OW.png/revision/latest?cb=20140619032211"
        },]
    }
