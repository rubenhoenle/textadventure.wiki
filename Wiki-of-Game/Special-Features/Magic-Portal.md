In the game, magic portals can be created. In this context, a ' magic portal' is a way with several possibilities as destination, which leads to the situation that the user can take two times the same way, but walks each time to a different room.

This is achieved through adding several ways in a room with the same name and the same direction. When using the 'look around' command, at most one way per direction is displayed. Through a modified getWayForDirection-Method in Game, the move-command receives a random way if there are multiple ways in the same direction. 

The magic portal can be blocked if all ways have the Waystate BLOCKED or INVISIBLE and can be made ACTIVE trough an interactive object, which enables all ways with the same name.

Example:
````json
 {
      "name": "magical cave",
      "description": "You're in a round cave. There is total silence. It's so peaceful, everything's even. \nLight from the middle of the ceiling bathes the room in a pleasant light. You imagine \nthat you could stay here forever...",
      "ways": [
        {
          "direction": "south",
          "from": "magical cave",
          "to": "cave with nothing but three ways",
          "name": "way",
          "description": "There is a way leading 'south'"
        },
        {
          "direction": "north",
          "from": "magical cave",
          "to": "cave with nothing but three ways",
          "name": "Portal",
          "description": "There is a portal leading 'north'",
          "state": "INVISIBLE"
        },
        {
          "direction": "north",
          "from": "magical cave",
          "to": "beach",
          "name": "Portal",
          "description": "There is a portal leading 'north'",
          "state": "INVISIBLE"
        },
        {
          "direction": "north",
          "from": "magical cave",
          "to": "flower meadow",
          "name": "Portal",
          "description": "There is a portal leading 'north'",
          "state": "INVISIBLE"
        },
        {
          "direction": "north",
          "from": "magical cave",
          "to": "forest path with four directions",
          "name": "Portal",
          "description": "There is a portal leading 'north'",
          "state": "INVISIBLE"
        },
        {
          "direction": "north",
          "from": "magical cave",
          "to": "village square",
          "name": "Portal",
          "description": "There is a portal leading 'north'",
          "state": "INVISIBLE"
        },
        {
          "direction": "north",
          "from": "magical cave",
          "to": "cliff above the ship graveyard",
          "name": "Portal",
          "description": "There is a portal leading 'north'",
          "state": "INVISIBLE"
        }

'