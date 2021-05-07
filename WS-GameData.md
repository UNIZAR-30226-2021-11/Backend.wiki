# New format
```json
{
  "status": "normal",
  "game_state": {
    "points_team_a": 0,
    "points_team_b": 11,
    "points_sing_a": 0,
    "points_sing_b": 0,
    "current_round": 2,
    "players": {
      "players": [
        {
          "cards": [
            {
              "suit": "bastos",
              "val": 5,
              "points": 0,
              "playable": true
            },
            {
              "suit": "espadas",
              "val": 1,
              "points": 11,
              "playable": true
            },
            {
              "suit": "oros",
              "val": 1,
              "points": 11,
              "playable": true
            },
            {
              "suit": "espadas",
              "val": 2,
              "points": 0,
              "playable": true
            },
            {
              "suit": "espadas",
              "val": 7,
              "points": 0,
              "playable": true
            },
            null
          ],
          "id": 43,
          "pair": 1,
          "username": "",
          "can_play": false,
          "can_sing": false,
          "sing_suit": "",
          "can_change": false,
          "singing_suits": null
        },
        {
          "cards": [
            {
              "suit": "bastos",
              "val": 10,
              "points": 3,
              "playable": true
            },
            {
              "suit": "copas",
              "val": 10,
              "points": 3,
              "playable": true
            },
            {
              "suit": "espadas",
              "val": 3,
              "points": 10,
              "playable": true
            },
            {
              "suit": "bastos",
              "val": 11,
              "points": 2,
              "playable": true
            },
            {
              "suit": "copas",
              "val": 7,
              "points": 0,
              "playable": true
            },
            null
          ],
          "id": 42,
          "pair": 2,
          "username": "",
          "can_play": true,
          "can_sing": false,
          "sing_suit": "",
          "can_change": true,
          "singing_suits": null
        },
        {
          "cards": [
            {
              "suit": "oros",
              "val": 3,
              "points": 10,
              "playable": true
            },
            {
              "suit": "copas",
              "val": 12,
              "points": 4,
              "playable": true
            },
            {
              "suit": "copas",
              "val": 4,
              "points": 0,
              "playable": true
            },
            {
              "suit": "oros",
              "val": 10,
              "points": 3,
              "playable": true
            },
            {
              "suit": "oros",
              "val": 5,
              "points": 0,
              "playable": true
            },
            null
          ],
          "id": 41,
          "pair": 1,
          "username": "",
          "can_play": false,
          "can_sing": false,
          "sing_suit": "",
          "can_change": false,
          "singing_suits": null
        },
        {
          "cards": [
            {
              "suit": "bastos",
              "val": 6,
              "points": 0,
              "playable": true
            },
            {
              "suit": "bastos",
              "val": 12,
              "points": 4,
              "playable": true
            },
            {
              "suit": "oros",
              "val": 12,
              "points": 4,
              "playable": true
            },
            {
              "suit": "bastos",
              "val": 1,
              "points": 11,
              "playable": true
            },
            {
              "suit": "espadas",
              "val": 4,
              "points": 0,
              "playable": true
            },
            null
          ],
          "id": 40,
          "pair": 2,
          "username": "",
          "can_play": false,
          "can_sing": false,
          "sing_suit": "",
          "can_change": false,
          "singing_suits": null
        }
      ]
    },
    "triumph_card": {
      "suit": "copas",
      "val": 5,
      "points": 0,
      "playable": false
    },
    "vueltas": false,
    "arrastre": false,
    "ended": false,
    "winner_pair": 2,
    "cards_played_round": [
      {
        "suit": "oros",
        "val": 7,
        "points": 0,
        "playable": true
      },
      {
        "suit": "oros",
        "val": 6,
        "points": 0,
        "playable": true
      },
      {
        "suit": "espadas",
        "val": 10,
        "points": 3,
        "playable": true
      },
      {
        "suit": "espadas",
        "val": 11,
        "points": 2,
        "playable": true
      }
    ]
  }
}
```

# Old format
```json
{
   "points_team_a":0,
   "points_team_b":0,
   "points_sing_a":0,
   "points_sing_b":0,
   "current_round":0,
   "players":{
      "players":[
         {
            "cards":[
               {
                  "suit":"espadas",
                  "val":11,
                  "points":2,
                  "playable":false
               },
               {
                  "suit":"bastos",
                  "val":4,
                  "points":0,
                  "playable":false
               },
               {
                  "suit":"oros",
                  "val":12,
                  "points":4,
                  "playable":false
               },
               {
                  "suit":"copas",
                  "val":5,
                  "points":0,
                  "playable":false
               },
               {
                  "suit":"copas",
                  "val":3,
                  "points":10,
                  "playable":false
               },
               {
                  "suit":"espadas",
                  "val":12,
                  "points":4,
                  "playable":false
               }
            ],
            "id":0,
            "pair":1,
            "username":"PEPE",
            "can_play":false,
            "can_sing":false,
            "sing_suit":"",
            "can_change":false,
            "singing_suits":null
         },
         {
            "cards":[
               {
                  "suit":"espadas",
                  "val":7,
                  "points":0,
                  "playable":false
               },
               {
                  "suit":"copas",
                  "val":7,
                  "points":0,
                  "playable":false
               },
               {
                  "suit":"espadas",
                  "val":6,
                  "points":0,
                  "playable":false
               },
               {
                  "suit":"oros",
                  "val":4,
                  "points":0,
                  "playable":false
               },
               {
                  "suit":"bastos",
                  "val":5,
                  "points":0,
                  "playable":false
               },
               {
                  "suit":"espadas",
                  "val":3,
                  "points":10,
                  "playable":false
               }
            ],
            "id":1,
            "pair":2,
            "username":"PEPE",
            "can_play":true,
            "can_sing":false,
            "sing_suit":"",
            "can_change":false,
            "singing_suits":null
         },
         {
            "cards":[
               {
                  "suit":"oros",
                  "val":7,
                  "points":0,
                  "playable":false
               },
               {
                  "suit":"oros",
                  "val":1,
                  "points":11,
                  "playable":false
               },
               {
                  "suit":"bastos",
                  "val":11,
                  "points":2,
                  "playable":false
               },
               {
                  "suit":"oros",
                  "val":10,
                  "points":3,
                  "playable":false
               },
               {
                  "suit":"copas",
                  "val":2,
                  "points":0,
                  "playable":false
               },
               {
                  "suit":"copas",
                  "val":11,
                  "points":2,
                  "playable":false
               }
            ],
            "id":2,
            "pair":1,
            "username":"PEPE",
            "can_play":false,
            "can_sing":false,
            "sing_suit":"",
            "can_change":false,
            "singing_suits":null
         },
         {
            "cards":[
               {
                  "suit":"copas",
                  "val":6,
                  "points":0,
                  "playable":false
               },
               {
                  "suit":"espadas",
                  "val":5,
                  "points":0,
                  "playable":false
               },
               {
                  "suit":"bastos",
                  "val":3,
                  "points":10,
                  "playable":false
               },
               {
                  "suit":"bastos",
                  "val":12,
                  "points":4,
                  "playable":false
               },
               {
                  "suit":"oros",
                  "val":11,
                  "points":2,
                  "playable":false
               },
               {
                  "suit":"espadas",
                  "val":1,
                  "points":11,
                  "playable":false
               }
            ],
            "id":3,
            "pair":2,
            "username":"PEPE",
            "can_play":false,
            "can_sing":false,
            "sing_suit":"",
            "can_change":false,
            "singing_suits":null
         }
      ]
   },
   "triumph_card":{
      "suit":"espadas",
      "val":10,
      "points":3,
      "playable":false
   },
   "vueltas":false,
   "arrastre":false,
   "ended":false,
   "winner_pair":0,
   "cards_played_round":[
      {
         "suit":"oros",
         "val":7,
         "points":0,
         "playable":false
      },
      {
         "suit":"oros",
         "val":1,
         "points":11,
         "playable":false
      },
      {
         "suit":"bastos",
         "val":11,
         "points":2,
         "playable":false
      },
      {
         "suit":"oros",
         "val":10,
         "points":3,
         "playable":false
      }
   ]
}
```