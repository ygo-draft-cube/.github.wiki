## Goal

Create an application where a group of players can do cube draft and sealed draft with each, make a deck out of the drafted cards, and export it to play on an online simulator.

## Draft Examples

[Yu-Gi-Oh Cube Format - How to Play and How to Build (Outlaw Otaku)](https://www.youtube.com/watch?v=Wy9vDWfFhho)

[Outlaw's YuGiOh Cube 2](https://pastebin.com/TYAfcHNN)

[Yugioh Cube 2021! (Silver Storm Gaming)](https://www.youtube.com/watch?v=N6lTu8Mlqes)

[Cubes! The Yugioh Drafting Format - How to build, play, and run a Cube! (The Shino Duelist)](https://www.youtube.com/watch?v=NB815dGKVjA)

[Yu-Gi-Oh Cube: The Best Format (Vintage Yugioh)](https://www.youtube.com/watch?v=0nPea6__Mzg)


## Functionality

[See Design Document Functionality](https://github.com/ygo-draft-cube/.github/wiki/Design-Document-Functionality)

## API Doc
**todo: deploy the open api docs to*

Link to deployed OpenAPI Doc

## Data Objects

[See Design Document Data Objects](https://github.com/ygo-draft-cube/.github/wiki/Design-Document-Data-Objects)


## Architectural Decision Records

* Images should be stored with a filename based on the object ID that the image goes with, with a consistent format. For example, card pictures should be stored in a card-pic bucket as CardId.jpg; user profile pictures should be stored in a user-profile-pic bucket as UserId.jpg; and cube cover images should be stored in a cube-cover-image bucket as CubeId.jpg.


## Routes

### Currently used in Mocked FE API

GET /featuredCubes - DAVID

* Returns 6 Featured Cubes

GET /cubes

* Returns Cubes (Base Route, not directly used)

GET /cubes?tags=Duel+Night&_limit=3&_sort=id&_order=desc

* Returns 3 Cubes, where one of the tags in tags is 'Duel Night', sorted by the id field desc

GET /cubes?tags_like=Battle+Pack&_limit=3&_sort=id&_order=desc

* Returns 3 Cubes, where one of the tags in tags is 'Battle Pack', sorted by the id field desc

GET /cubes?search=Goat

* Returns up to 10(?) cubes, where the name/description/card names contain 'Goat', along with the number of cubes match the search query.

GET /cubes?search=Goat&_limit=10&_page=3
* Returns up to 10 cubes for page 3 (skips 1-20, returns 21-30), where the name/description/card names contain 'Goat', along with the number of cubes match the search query.

GET /popularCubes
* Returns 2-6 of the most drafted cubes in the last 30(?) days

GET /cubes/{cubeId}
* Returns cube information

### Planned

POST /cubes
* Creates a new cube
* Authorized
Body
```
name: string
description: string
```

PATCH /cubes/{id}
* Updates a cube
* Authorized
Body
```
name: string
description: string
```

POST cubes/{cubeID}/publish
* Publishes a deck; would modify featured/popular/etc if needed
* Authorized
Body
```
{private: boolean}
```

POST cubes/{cubeID}/unpublish
* Unpublishes a deck; would modify featured/popular/etc if needed
* Authorized

POST cubes/{cubeID}/draft
* Returns `RoomGUID`, `Host Attendee ID`
* Creates a Draft Room with yourself as the host

POST room/{RoomGUID}/join
* Returns `Player Attendee ID`
* Creates a entry for yourself in a room

POST room/{RoomGUID}/enter
* Enter a live draft room

POST room/{RoomGUID}/start
* Start Drafting
* Can only be called by Host

WS::Drafting
```
{
  attendee_id: string,
  card_picked: string
}
```


## Dev Notes

* https://db.ygoprodeck.com/api-guide/
* Socket Connection for each draft room. Each person gets that ID. (RoomGUID)
* Peer-to-server
