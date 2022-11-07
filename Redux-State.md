```
{
  session: {
    user: {
      email: 'demo@aa.io',
      id: 1,
      username: 'Demo'
    }
  },
  rooms: {
    gameStatus: {
      state: 'NEW'
    },
    currentRoom: {
      description: 'this is a room for friends to play ludo',
      id: 1,
      isPublic: false,
      owner: {
        email: 'demo@aa.io',
        id: 1,
        username: 'Demo'
      },
      owner_id: 1,
      title: 'Friends Club'
    },
    currentRoomMembers: [
      {
        id: 7,
        room: {
          description: 'this is a room for friends to play ludo',
          id: 1,
          isPublic: false,
          owner_id: 1,
          title: 'Friends Club'
        },
        status: 'member',
        user: {
          email: 'marnie@aa.io',
          id: 2,
          username: 'marnie'
        }
      },
      {
        id: 6,
        room: {
          description: 'this is a room for friends to play ludo',
          id: 1,
          isPublic: false,
          owner_id: 1,
          title: 'Friends Club'
        },
        status: 'member',
        user: {
          email: 'demo@aa.io',
          id: 1,
          username: 'Demo'
        }
      }
    ],
    games: [
      {
        game_status: 'new',
        id: 3,
        mode: 'twoPlayer',
        moves: [],
        name: 'new game',
        players: [
          {
            color: 'red',
            game_id: 3,
            game_position: '2',
            id: 6,
            member: {
              id: 6,
              room: {
                description: 'this is a room for friends to play ludo',
                id: 1,
                isPublic: false,
                owner_id: 1,
                title: 'Friends Club'
              },
              status: 'member',
              user: {
                email: 'demo@aa.io',
                id: 1,
                username: 'Demo'
              }
            },
            member_id: 6,
            type: 'player'
          },
          {
            color: 'yellow',
            game_id: 3,
            game_position: '1',
            id: 5,
            member: {
              id: 7,
              room: {
                description: 'this is a room for friends to play ludo',
                id: 1,
                isPublic: false,
                owner_id: 1,
                title: 'Friends Club'
              },
              status: 'member',
              user: {
                email: 'marnie@aa.io',
                id: 2,
                username: 'marnie'
              }
            },
            member_id: 7,
            type: 'player'
          }
        ],
        room_id: 1
      },
      {
        game_status: 'new',
        id: 2,
        mode: 'twoPlayer',
        moves: [],
        name: 'test Game',
        players: [
          {
            color: 'red',
            game_id: 2,
            game_position: '2',
            id: 4,
            member: {
              id: 6,
              room: {
                description: 'this is a room for friends to play ludo',
                id: 1,
                isPublic: false,
                owner_id: 1,
                title: 'Friends Club'
              },
              status: 'member',
              user: {
                email: 'demo@aa.io',
                id: 1,
                username: 'Demo'
              }
            },
            member_id: 6,
            type: 'player'
          },
          {
            color: 'yellow',
            game_id: 2,
            game_position: '1',
            id: 3,
            member: {
              id: 7,
              room: {
                description: 'this is a room for friends to play ludo',
                id: 1,
                isPublic: false,
                owner_id: 1,
                title: 'Friends Club'
              },
              status: 'member',
              user: {
                email: 'marnie@aa.io',
                id: 2,
                username: 'marnie'
              }
            },
            member_id: 7,
            type: 'player'
          }
        ],
        room_id: 1
      }
    ],
    currentGame: {
      game_status: 'new',
      id: 3,
      mode: 'twoPlayer',
      moves: [],
      name: 'new game',
      players: [
        {
          color: 'red',
          game_id: 3,
          game_position: '2',
          id: 6,
          member: {
            id: 6,
            room: {
              description: 'this is a room for friends to play ludo',
              id: 1,
              isPublic: false,
              owner_id: 1,
              title: 'Friends Club'
            },
            status: 'member',
            user: {
              email: 'demo@aa.io',
              id: 1,
              username: 'Demo'
            }
          },
          member_id: 6,
          type: 'player'
        },
        {
          color: 'yellow',
          game_id: 3,
          game_position: '1',
          id: 5,
          member: {
            id: 7,
            room: {
              description: 'this is a room for friends to play ludo',
              id: 1,
              isPublic: false,
              owner_id: 1,
              title: 'Friends Club'
            },
            status: 'member',
            user: {
              email: 'marnie@aa.io',
              id: 2,
              username: 'marnie'
            }
          },
          member_id: 7,
          type: 'player'
        }
      ],
      room_id: 1
    },
    board: [
      [
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        ''
      ],
      [
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        ''
      ],
      [
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        'R',
        'R',
        '',
        ''
      ],
      [
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        'R',
        'R',
        '',
        ''
      ],
      [
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        ''
      ],
      [
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        ''
      ],
      [
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        ''
      ],
      [
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        ''
      ],
      [
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        ''
      ],
      [
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        ''
      ],
      [
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        ''
      ],
      [
        '',
        '',
        'Y',
        'Y',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        ''
      ],
      [
        '',
        '',
        'Y',
        'Y',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        ''
      ],
      [
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        ''
      ],
      [
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        '',
        ''
      ]
    ]
  }
}
```