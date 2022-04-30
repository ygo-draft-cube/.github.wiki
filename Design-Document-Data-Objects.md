[Back to Design Document](https://github.com/ygo-draft-cube/.github/wiki/Design-Document)

## Card
_Depends on what is accessible from the YGO Pro API_

### Model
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
}
```

### Example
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
    ...
  ],
  "banlist_info": {
    "ban_tcg": "Banned",
    "ban_ocg": "Banned",
    "ban_goat": "Limited"
  }
}
```

## Cube

### Model
```
{
  "id": Int,
  "tags": String[],
  "name": String,
  "description": String,
  "cards": {id: Int, name: String, rarity: String}[],
  "numberOfRounds": Int,
  "packPerRound": Int,
  "cardPerPack": Int,
  "idealNumberOfPlayers": Int,
  "maxNumberOfPlayers": Int,
  "createdOn": DateTime,
  "lastUpdatedOn": DateTime,
  "author": {
    "id": Int,
    "name": String
  },
  "rarityBreakdown": {
    "common": Int,
    "rare": Int,
    "superRare": Int,
    "ultraRare": Int,
    "ultimateRare": Int
  }
}
```

### Example
```
{
  "id":1,
  "tags":[
    "Duel Night"
  ],
  "name":"PILOT - Legend Of Blue Eyes White Dragon | Duel Night #1",
  "description":"Lomo adaptogen tote bag irony. Authentic taxidermy squid raclette lo-fi. Meggings butcher stumptown copper mug typewriter hexagon poutine brooklyn gastropub chambray street art.",
  "cards":[
    {
      "id":85639257,
      "name":"Aqua Madoor",
      "rarity":"COMMON"
    },
    "..."
  ],
  "numberOfRounds":1,
  "packPerRound":5,
  "cardPerPack":15,
  "idealNumberOfPlayers":4,
  "maxNumberOfPlayers":5,
  "createdOn":"2022-04-28T02:41:55.255Z",
  "lastUpdatedOn":"2022-04-28T02:41:55.255Z",
  "author":{
    "id":1,
    "name":"Author's Name"
  },
  "rarityBreakdown":{
    "common":14,
    "rare":1,
    "superRare":0,
    "ultraRare":1,
    "ultimateRare":0
  }
}
```