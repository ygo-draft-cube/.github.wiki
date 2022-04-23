[Back to Design Document](https://github.com/ygo-draft-cube/.github/wiki/Design-Document)

## Card
_depends on what is accessible from the YGO Pro API_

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

## Cube

### Model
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

### Example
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