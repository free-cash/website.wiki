# freeca.sh JS API Documentation

## Introduction

The freeca.sh gaming platform provides a JavaScript API so that users may create their own front ends, or JavaScript bots, to play in freeca.sh.

## Getting started

The current version of the freeca.sh library (v20180107) must be included in the header of the HTML file with the following snippet:

```
<script src="https://freeca.sh/js/freecash.20180107.c.js"></script>
```

This will expose a variable `freeca$h` that contains all the necessary functions required to interact with the gaming platform.

## Gaming user account lifecycle

Every user account follows a specific lifecycle:

* Account birth
  * When the page the library is resident in is loaded on a new device, there is no account reference to work from. In this scenario, the library will automatically spawn a new account with a fresh `mkey`. To prevent against account spam, a minimum amount of computational work needs to be completed on the client side before the account can be accessed.
  * Once the minimum amount of work is completed, the library will automatically create the account and mark it anonymous.
  * Anonymous accounts can play games and continue to generate chips, but cash outs and referral links are not supported.
* Account registration
  * Any point after an account is initialised a user can attach an email address and a password to the account. This will allow the user to log in to this account from any other device, earn more chips on that device, and/or play games on that device.
  * Registered accounts can earn chips in multiple locations simultaneously, however all accounts are restricted to only having one active game running at a time.
  * The exception to this are the lotteries. Lotteries are not counted towards total active games.
* Create game
  * Anonymous and registered accounts are allowed to create one game at a time and place wagers.
  * Wagers are immediately deducted from player accounts and placed into the gaming pot.
* Game play
  * Each game will have its own governing rules and processes of game play, and the user is engaged in game play until they exit the game or the game ends.
* End game
  * Every game has a definitive end, and once completed the player is either marked as winner or loser of that game. If they win, their account is credited immediately with the appropriate pot amount.
  * Upon conclusion of a game, a new game can be created.

## API methods

### freeca$h.register_event_listener(callback_fn);

This function is designed to allow the developer to put in place a catch-all listener for all events fired by the library. Internal events are broadcast using this method, and callback responses to any user invoked methods are fired to this listener (if the optional callback handler is provided to an invoked method then the event is fired on both).

This method is recommended to be used for UI handling of passive events such as balance updates, or login status.

Every event will contain an `event` field along with the fields applicable for that event - check the full description of each API method below for a full list of fields. An example response is:

```
{
  "event" : "register_event_listener",
  "status" : true
}
```

The following events are broadcast to this listener:

* register_event_handler
  * **Fields**
    * `status` = `true`
  * The event is fired with status true when the event handler is attached
* update_balance
  * Periodically the library will request the server for an update to current account balance. Any new credits added as a result of CPU work done by the client is highlighted, along with the total current account balance. This is useful for automatically updating the balance readout on screen to the user.
* create_anonymous_user
  * The anonymous user account creation, as part of the gaming user lifecycle, is automatic, and notification of when this is successfully completed is useful for UI handling. Particularly because no account action can be taken until an anonymous account is available.
* register_from_anonymous
  * Once a user has requested for conversion of anonymous to registered, the server response to this is fired
* login
  * Fired on successful and unsuccessful login attempts
* create_game
  * Triggered when a request to create a game comes back - successfully or unsuccessfully
* show
  * When the response for a show request returns, this method is fired

### freeca$h.update_balance(callback_fn);

This function is automatically invoked when CPU work is confirmed to have completed a task for freeca.sh in the background. It can also be called manually.

* **Fields expected**
  * `callback_fn` - a function that expects to receive one object variable
    * **Callback parameters returned**
      * `status` - `true` if the server provided a response to the request, `false` otherwise
      * `credited` - `int` value of how many chips have been added to the account
      * `balance` - `int` value of the current total account balance


### freeca$h.create_anonymous_user(callback_fn);

This function is automatically invokved when sufficient CPU work has been completed for an account to be created. It can also be manually triggered if desired.

* **Fields expected**
  * `callback_fn` - a function that expects to receive one object variable
    * **Callback parameters returned**
      * `status` - `true` if an anonymous was created, `false` otherwise
      * `added` - `int` value of the number of chips that have been added to the account based on the CPU work completed
      * `balance` - `int` value of the total chips within the account

### freeca$h.register_from_anonymous(email, password, callback_fn);

When a user elects to register their account, this function should be invoked. Doing so will allow them to login to the same account from multiple devices, and enable cash-outs as well as referral links.

* **Fields expected**
  * `email` - a well formatted valid email address (e.g. `william@gmail.com`)
  * `password` - a `string` of any length that will be assigned to protect the user account
  * `callback_fn` - a function that expects to recieve one object variable
    * **Callback parameters returned**
      * `status` - `true` if the account was successfully registered, `false` otherwise

### freecash.create_game(game_name, starting_bet, callback_fn);

To create a new game this method must be invoked. Upon success a unique game ID is produced along with the table state.

* **Fields expected**
  * `game_name` - currently supported games are: `highlow`
  * `starting_bet` - an `int` value greater than 1 and less than the game maximum bet value
  * `callback_fn` - a function that expects to receive one object variable
    * **Callback parameters returned**
      * `status` - `true` if a game was created, `false` otherwise
      * `game_id` - the unique reference ID required to take further action on this game
      * `game_stage`- an `int` that is `1` if the game is active, `9` if it has ended
      * `player_turn` - an variable that indicates which player's turn it is. _It is safe to ignore this variable for now. It will be used in the future_
      * `next_action` - what game API action is expected to be called next
      * `table_state` - an object that describes the current table layout

* **`table_state` Object elements**
  * `dealer` - contains an array of `card` objects
  * `player` - contains an array of `card` objects

* **`card` Object elements**
  * `hidden` - _optional_ if set to `true` it means that the player should only see the back of the card
  * `suit` - _optional_ a single letter to denote the card suit
    * C - clubs
    * D - diamonds
    * H - hearts
    * S - spades
  * `suit_number` - _optional_ an integer representation of the suit to allow for easy comparison
    * 0 - clubs
    * 1 - diamonds
    * 2 - hearts
    * 3 - spades
  * `number` - _optional_ the human friendly card label (e.g. A,2,3,...,10,J,Q,K)
  * `compare_number` - _optional_ the machine friendly card label for the card sequence, with A as `0`, 2 as `1`, all the way until K as `12`

### freeca$h.show(game_id, game_vars, callback_fn);

This function is called at the last move, or end of a game. It requests for all cards to be shown face up so that players know the result of the game.

* **Fields expected**
  * `game_id` - the unique identifier `game_id` provided in `freeca$h.create_game`
  * `game_vars` - expected as a `JSON array`, where different games may require different parameters in order to conclude the game. See game specifics for what this may look like
  * `callback_fn` - a function that expects to receive one object variable
    * **Callback parameters returned**
      * `status` - `true` if a show was successfully called, `false` otherwise
      * `game_id` - replay of the same `game_id` provided as confirmation
      * `game_stage` - `int` to indicate game status, expected to be `9`
      * `balance` - `int` that shows the latest user balance as a result of this game
      * `result` - an object that describes the final result of the game, this varies by game - see game specifics for what this may look like

## Game Specifics

### High/low

High/low is a simple game that allows the player to bet against the house. This game abides by the following sequence:

1. Player places initial table wager
2. One card is dealt to the player that they can see, and then one to the dealer that they cannot see
3. The player then declares if they think their card is higher or lower than the dealer's card
4. The dealer card is turned over, and if the player is correct they win, otherwise they lose

The following rules apply:

* 2 is the lowest card
* A is the highest card
* Suits do not matter
* In the event that the dealer and player cards are the same number, dealer wins

**freeca$h.show variables**

* `game_vars` - a JSON array in the format:
```
{
  "highlow": "low" | "high"
}
```
  * where `low` is used when the player thinks their card is lower than the dealer's, and `high` otherwise

* `result` Object elements
  * `bet_total` - an `int` value representing the total pot value
  * `dealer_card` - a single `card` object representing the dealer card (see **freeca$h.create_game** for details on this object)
  * `player_card` - a single `card` object representing the player card (see **freeca$h.create_game** for details on this object)
  * `player_win` - an `int` that is 1 or above if the player has won the game, 0 or negative if the player has lost this game
