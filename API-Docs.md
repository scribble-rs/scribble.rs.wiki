The scribble.rs API consists of an HTTP interface and a websocket interface.
The HTTP interface has two usecases. One being the server side rendered parts of the official web client and the other the REST-API usable by external applications.

All paths in the internal API start with `ssr` and resemble method names seen in programming.

## Public HTTP API

The public HTTP offers two endpoints. One for creating a lobby and one for joining it.

### /v1/lobby

This method creates a new lobby.

**Parameters**

| Query Parameter | Description | Type |
| - | - | - |
| username | Determines the username displayed ingame. If the name is too long, it gets trimmed. | A string of a length from `1` to `30`. |
| language | Selects the word set used in the lobby. | One of `english`, `italian` or `german`. |
| max_players | Determines the maximum amount of people that can join | An integral number between `2` and `24`. |
| drawing_time | Determines the amount of seconds that a player has time to choose a word. | An integral number between `60` and `300` |
| rounds | Amount of rounds that the game takes to complete. | An integral number between `1` and `20`. |
| custom_words | Custom words to use instead of or on top of the word set. | A comma separated list of words. The words can contain any characters. |
| custom_words_chance | Determines how often the custom word pool gets accessed. | An integral number between `1` and `100`. |
| enable_votekick | Decides whether players can kick each other by voting. | Either `true` or `false`. |
| clients_per_ip_limit | Decides how many players can have the same IP in one lobby. | An integral number between `1` and `24`. |

**Answer**

As a result you get a json object containing the following:

| Name | Value |
| - | - |
| lobbyId | ID of the newly created Lobby. |
| drawingBoardBaseWidth | The unscaled width of canvas in order to scale drawing instructions. |
| drawingBoardBaseHeight | The unscaled height of canvas in order to scale drawing instructions. |

On top of that the cookie `Usersession` gets set.

## /v1/enterLobby

**Header**

Entering a lobby as an existing player (rejoining) requires the header value `Usersession` to be set to your previous usersession value.

**Query Parameters**

| Name | Description | Type |
| - | - | - |
| lobby_id | Determines which lobby to join. | A valid UUID returned by the API previously. |
| username | Determines the username if no usersession was supplied | A string with a length between `1` and `30`. |

**Answer**

As a result you get a json object containing the following:

| Name | Value |
| - | - |
| lobbyId | ID of the newly created Lobby. |
| drawingBoardBaseWidth | The unscaled width of canvas in order to scale drawing instructions. |
| drawingBoardBaseHeight | The unscaled height of canvas in order to scale drawing instructions. |

On top of that the cookie `Usersession` gets set.

## /v1/ws

This endpoint establishes the websocket connection necessary for all major game functionality.

**Header**

This endpoint requires a valid usersession in the `Usersession` field of the header.

**Paramters**

| Name | Description | Type |
| - | - | - |
| lobby_id | ID of the lobby to establish a websocket connection for. | A valid UUID previously sent by the API. |