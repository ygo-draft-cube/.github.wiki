## Goal

Create an application where a group of players can do cube draft and sealed draft with each, make a deck out of the drafted cards, and export it to play on an online simulator.

## Functionality


[See Design Document Functionality](https://github.com/ygo-draft-cube/.github/wiki/Design-Document-Functionality)


## API Doc
**todo: deploy the open api docs to*

[Link to deployed OpenAPI Doc]()

## Objects

### Card (depends on what is accessible from the YGO Pro API
```
{
  "id": Int,
  "name": String,
  "type": String,
  "desc": String,
  "race": String,
  "archetype": String,
  "card_sets": {
    "set_name": String,
    "set_code": String,
    "set_rarity": String,
    "set_rarity_code": String,
    "set_price": String
  }[],
  "banlist_info": {
    "ban_tcg": String,
    "ban_ocg": String,
    "ban_goat": String
  },
  "card_images": {
    "id": Int,
    "image_url": String,
    "image_url_small": String
  }[],
  "card_prices": {
    "cardmarket_price": Int,
    "tcgplayer_price": String,
    "ebay_price": String,
    "amazon_price": String,
    "coolstuffinc_price": String
  }[]
}
```

Example
```
{
  "id": 55144522,
  "name": "Pot of Greed",
  "type": "Spell Card",
  "desc": "Draw 2 cards.",
  "race": "Normal",
  "archetype": "Greed",
  "card_sets": [
    {
      "set_name": "Battle Pack 2: War of the Giants",
      "set_code": "BP02-EN129",
      "set_rarity": "Mosaic Rare",
      "set_rarity_code": "(MSR)",
      "set_price": "8.11"
    },
    {
      "set_name": "Battle Pack 2: War of the Giants",
      "set_code": "BP02-EN129",
      "set_rarity": "Rare",
      "set_rarity_code": "(R)",
      "set_price": "5.97"
    },
    ....
    {
      "set_name": "Yugi's Legendary Decks",
      "set_code": "YGLD-ENB26",
      "set_rarity": "Common",
      "set_rarity_code": "(C)",
      "set_price": "0"
    }
  ],
  "banlist_info": {
    "ban_tcg": "Banned",
    "ban_ocg": "Banned",
    "ban_goat": "Limited"
  },
  "card_images": [
    {
      "id": 55144522,
      "image_url": "https://storage.googleapis.com/ygoprodeck.com/pics/55144522.jpg",
      "image_url_small": "https://storage.googleapis.com/ygoprodeck.com/pics_small/55144522.jpg"
    }
  ],
  "card_prices": [
    {
      "cardmarket_price": "0.33",
      "tcgplayer_price": "3.14",
      "ebay_price": "1.99",
      "amazon_price": "13.78",
      "coolstuffinc_price": "3.99"
    }
  ]
}
```

### Cube
```
{
  "id": Int,
  "tags": String[],
  "name": String,
  "description": String,
  "image": String,
  "numberOfPlayers": String,
  "cardIds": Int[]
}
```

Example
```
{
  "id": "1",
  "tags": [
    "Duel Night"
  ],
  "name": "PILOT - Legend Of Blue Eyes White Dragon | Duel Night #1",
  "description": "Lomo adaptogen tote bag irony. Authentic taxidermy squid raclette lo-fi. Meggings butcher stumptown copper mug typewriter hexagon poutine brooklyn gastropub chambray street art.",
  "image": "assets/dark-magician.jpg",
  "numberOfPlayers": "4",
  "cardIds": [
    34853266,
    34853266,
    ....
    53582587
  ]
}
```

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
