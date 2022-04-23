## Goal

Create an application where a group of players can do cube draft and sealed draft with each, make a deck out of the drafted cards, and export it to play on an online simulator.

## Functionality

### Generic Draft Room Statuses
Functionality associated with the status of draft room, regardless of user level.

1. Draft rooms should be **live** and in a **setup state** from the moment the room host enters the room, until the moment they start the draft. If the room owner no longer wishes to run that draft, they can cancel the draft and the room is disbanded.

1. Draft rooms should be **live** and in a **drafting state** from the moment the room owner starts the draft, until the moment the draft has finished. If the room owner no longer wishes to run that draft, they can cancel the draft and the room is disbanded. Room will only remain in a ready-to-draft state for a certain number of hours, after which they will automatically disband.

1. Once the drafting is done in a room, the room should still be **live** but enter a **deck-building state**. Once in this state, there is no longer a need for a host for the room, so the original host cannot disband the room for all players. If all players in the room leave the room, then the room is no longer considered live and is disbanded.

1. For all above the states, there are is a time limit of how long the room can exist in that state before it is automatically disbanded. For example, the moment a room enter a drafting state, it will remain a maximum of 24 hours in that state. If after 24 hours, it has not progressed to the next state, and the host has not disbanded it, then it will be automatically be no longer considered live and will be disbanded.


### Warning Indicators
Functionality associated with Deck building, regardless of player level

#### Speed Duels
1. Main Decks containing between 20 and 30 cards should have an indicator that this is a legal Speed Duel deck.
1. Main Decks containing less than 20 cards should have a warning indicator that there are too few cards in the main deck.
1. Main Decks containing more than 30 cards should have a warning indicator that there are too many cards in the main deck.
1. Extra Decks containing non-fusion cards should have an indicator that the extra deck is using 'Non-Fusion Extra Deck Monsters'.
1. Side Decks containing non-fusion cards should have an indicator that the side deck is 'Siding Non-Fusion Extra Deck Monsters'.
1. Extra Decks containing more then 6 cards should have a warning indicator that there are too many cards in the extra deck.
1. Side Decks containing more then 6 cards should have a warning indicator that there are too many cards in the side deck.

#### Advanced Format
1. Main Decks containing between 40 and 60 cards should have an indicator that this is a legal Advanced Format deck.
1. Main Decks containing less than 40 cards should have a warning indicator that there are too few cards in the main deck.
1. Main Decks containing more than 60 cards should have a warning indicator that there are too many cards in the main deck.
1. Extra Decks containing more then 15 cards should have a warning indicator that there are too many cards in the extra deck.
1. Side Decks containing more then 15 cards should have a warning indicator that there are too many cards in the side deck.


### All Users
_Functionality available to all users of the site; no registration required_

1. Users should be able to see the cubes publicly published on the site; search and filter cubes based on certain criteria; learn more information about a cube; and start a draft room for that cube.

1. Users should be able to create a draft room; set a maximum number of players that can join that room; generate a Join Room Link that can be shared; kick players from the room; set the deck format (Speed Duel or Advanced Format); and start the draft at any time.

1. Users should be able to join a draft room; set a name for themselves in the room (defaults to their username if they are logged in); and participate in the draft.

1. Users in a live room should be able to leave the page or site, come back, and resume where they left off. If returning to the site, the site should have an indicator that the user is part of a live room.

1. Once the User has finished drafting, they should be able to see all of the cards they drafted in that room, and be able to export those cards in a format compatible with the [YGO Pro Collection Manager](https://www.reddit.com/r/yugioh/comments/gdtd89/yugioh_collection_manager_updates/). This state/these cards should also be saved automatically on the backend.

1. Once the User has finished drafting, they should be able to create any number of decks with the drafted cards. These decks can contain as many or as little cards as the user wants in their main/extra/side decks, but warnings indicators should be in place depending on how many cards are in each of those decks.

1. Once the User has finished making a deck, they should be able to export the deck in a format compatible with simulator (.ydk files). Deck building warning indicators should not prevent the user from exporting a deck, but it should be indicate to the user that the deck may not import properly in all simulators.

1. Users can not be part of more than 1 draft room at a time. If they are the host of a room and try to host or join another room, they will be prompted to disband the first room. If they are simply a player in a room, they will be prompted to leave the first room.

### Registered Users
_Functionality available to registered users; registration is free_

1. Users should be able to create a cube and add any TCG/OCG card to the cube. This cube will initially be marked as incomplete until the user is ready to publish it, at which point it's available publicly for anyone to draft using it. Cube may be modified by the original owner at any time. (Registered Users)

1. Users should be able to rate and comment on publicly published cubes. (Registered Users)

1. Users should be able to fork a cube, copying the card contents of it to their new cube, but not the name/description/image/etc. A forked cube should have a public indicator pointing to the cube it was forked from. (Registered Users)

### Supporters
_Functionality available to registered users that have linked an active Patreon subscription_

1. Users should have a drafted results page with all cards they have they drafted in the past. This includes any drafts the user was part of prior to becoming a Supporter. Users will no longer see this if they are no longer a Supporter.

1. Users should be able to privately publish a cube. Private cubes are only visible to the users and not available in any cube search/filter. Any page showing information about the cube should check that the user querying is the owner of the cube. Private cubes can be drafted but the room drafting the cube must be started by the owner. Once the owner creates the room, any users using the Join Room Link can draft from that Cube. Private Cubes are no longer draftable/editable if they are no longer a Supporter, but can be changed to Public/Unpublished manually.

1. Users should be able to see drafting statistics of a cube, such as most popularly drafted cards by round/picks, and most popular cards used in main/extra/side decks. Users will no longer see this if they are no longer a Supporter.

1. While drafting, Users should be able to a 'score' associated with each card available to pick. Users will no longer see this if they are no longer a Supporter.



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
