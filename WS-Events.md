# Create (and join) a new game
```
{
    "game_id": 1,
    "player_id": 1,
    "pair_id": 1,
    "username": "javierherrer",
    "event_type": 0,
}
```

# Join a game
```
{
    "game_id": 1,
    "player_id": 1,
    "pair_id": 1,
    "username": "javierherrer",
    "event_type": 1,
}
```

# Leave game
```
{
    "game_id": 1,
    "player_id": 1,
    "event_type": 2,
}
```

# Play a card
```
{
    "game_id": 1,
    "player_id": 1,
    "card": {
                 "suit": "oros",
                 "val": 8,
            }
    "event_type": 3,
}
```

# Change card
```
{
    "game_id": 1,
    "player_id": 1,
    "changed": true,
    "event_type": 4,
}
```

# Sing
```
{
    "game_id": 1,
    "player_id": 1,
    "suit": "oros",
    "has_singed": true,
    "event_type": 5,
}
```

# Pause game
```
{
    "game_id": 1,
    "player_id": 1,
    "event_type": 6,
}
```
# Vote pause
```
{
    "game_id": 1,
    "player_id": 1,
    "vote": true,
    "event_type": 7,
}
```
# Create single game
```
{
    "game_id": 1,
    "player_id": 1,
**    "pair_id": 1,**
    "username": "javierherrer",
    "event_type": 8,
}
```