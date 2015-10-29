## Methods

- [connect](#connect)
- [disconnect](#disconnect)
- [reconnect](#reconnect)
- [getChatHistory](#getchathistory)
- [sendChat](#sendchat)
- [moderateSkip](#moderateskip)
- [moderateDeleteChat](#moderatedeletechat)
- [moderateBanUser](#moderatebanuser)
- [moderateUnbanUser](#moderateunbanuser)
- [moderateKickUser](#moderatekickuser)
- [moderateMuteUser](#moderatemuteuser)
- [moderateUnmuteUser](#moderateunmuteuser)
- [moderateRemoveDJ](#moderateremovedj)
- [updub](#updub)
- [downdub](#downdub)
- [getMedia](#getmedia)
- [getScore](#getscore)
- [getPlayID](#getplayid)
- [getTimeRemaining](#gettimeremaining)
- [getTimeElapsed](#gettimeelapsed)
- [getUser](#getuser)
- [getUserByName](#getuserbyname)
- [getSelf](#getself)
- [getCreator](#getcreator)
- [getDJ](#getdj)
- [getUsers](#getusers)
- [getStaff](#getstaff)
- [isCreator](#iscreator)
- [isOwner](#isowner)
- [isManager](#ismanager)
- [isMod](#ismod)
- [isVIP](#isvip)
- [isResidentDJ](#isresidentdj)
- [isStaff](#isstaff)

---

#### connect

Connect to a room using its slug. (the part after https://dubtrack.fm/join/)

`bot.connect('friendship-is-magic');`

###### Arguments
**slug** `string` The room slug to connect to

---

#### disconnect

Disconnect from the currently connected room.

`bot.disconnect();`

---

#### reconnect

Reconnect to the currently connected room.

`bot.reconnect();`

---

#### getChatHistory

Get the last 512 chat message events.

`bot.getChatHistory();`

###### Returns

```javascript
[
    {
        message: 'test',
        time: 1445428545192,
        type: 'chat-message',
        user: {userObject},
        id: '5609c755970e920300a44e88-1445428545192'
    },
    {...}
]
```

---

#### sendChat

Send a message in the chat. 

_Note: Message will be split into multiple messages if over 140 chars._

`bot.sendChat('test');`

###### Arguments
**message** `string` The message to send

---

#### moderateSkip

Skip the currently playing song.

`bot.moderateSkip(callback);`

###### Arguments
**callback** `requestCallback` An optional callback to execute after the request completes

---

#### moderateDeleteChat

Delete a chat message.

`bot.moderateDeleteChat('5609c755970e920300a44e88-1445428545192', callback);`

###### Arguments
**id** `string` The id of the message to delete

**callback** `requestCallback` An optional callback to execute after the request completes

---

#### moderateBanUser

Ban a user from the room.

`bot.moderateBanUser('5609c755970e920300a44e88', time, callback);`

###### Arguments
**id** `string` The id of the user to ban

**time** `number` An optional duration in minutes (defaults to 0 for forever)

**callback** `requestCallback` An optional callback to execute after the request completes

---

#### moderateUnbanUser

Unban a user from the room.

`bot.moderateUnbanUser('5609c755970e920300a44e88', callback);`

###### Arguments
**id** `string` The id of the user to unban

**callback** `requestCallback` An optional callback to execute after the request completes

---

#### moderateKickUser

Kick a user from the room.

`bot.moderateKickUser('5609c755970e920300a44e88', msg, callback);`

###### Arguments
**id** `string` The id of the user to kick

**msg** `string` An optional kick message

**callback** `requestCallback` An optional callback to execute after the request completes

---

#### moderateMuteUser

Mute a user.

`bot.moderateMuteUser('5609c755970e920300a44e88', callback);`

###### Arguments
**id** `string` The id of the user to mute

**callback** `requestCallback` An optional callback to execute after the request completes

---

#### moderateUnmuteUser

Unmute a user.

`bot.moderateUnmuteUser('5609c755970e920300a44e88', callback);`

###### Arguments
**id** `string` The id of the user to unmute

**callback** `requestCallback` An optional callback to execute after the request completes

---

#### moderateRemoveDJ

Remove DJ from the queue.

`bot.moderateRemoveDJ('5609c755970e920300a44e88', callback);`

###### Arguments
**id** `string` The id of the user to remove

**callback** `requestCallback` An optional callback to execute after the request completes

---

#### updub

Updub the currently playing song.

`bot.updub();`

---

#### downdub

Downdub the currently playing song.

`bot.downdub();`

---

#### getMedia

Get the currently playing mediaObject.

`bot.getMedia();`

###### Returns

`{mediaObject}` or `undefined`

---

#### getScore

Get the current room score.

`bot.getScore();`

###### Returns

`{updubs: 5, downdubs: 0}` or `undefined`

---

#### getPlayID

Get the current play ID.

_Useful for checking against `id` in `roomPlaylistUpdate` to verify the same media is playing in an async database callback._

`bot.getPlayID();`

###### Returns

`'5626ec596d3e992800d9c461'` or `undefined`

---

#### getTimeRemaining

Get the time remaining of the current media in milliseconds.

`bot.getTimeRemaining();`

###### Returns

`number` or `undefined`

---

#### getTimeElapsed

Get the time elapsed of the current media in milliseconds.

`bot.getTimeElapsed();`

###### Returns

`number` or `undefined`

---

#### getUser

Get a user by their ID.

`bot.getUser('5609c755970e920300a44e88');`

###### Arguments
**id** `string` The id of the user to get


###### Returns

`{userObject}` or `undefined`

---

#### getUserByName

Get a user by their username.

`bot.getUser('fimbot');`

###### Arguments
**username** `string` The username of the user to get

###### Returns

`{userObject}` or `undefined`

---

#### getSelf

Get the bot.

`bot.getSelf();`

###### Returns

`{userObject}`

---

#### getCreator

Get the creator of the room.

`bot.getCreator();`

###### Returns

`{userObject}` or `undefined`

---

#### getDJ

Get the current DJ.

`bot.getDJ();`

###### Returns

`{userObject}` or `undefined`

---

#### getUsers

Get users in the room.

`bot.getUsers();`

###### Returns

```javascript
[
  {userObject},
  {...}
]
```

---

#### getStaff

Get staff in the room.

`bot.getStaff();`

###### Returns

```javascript
[
  {userObject},
  {...}
]
```

---

#### isCreator

Check if the user is the room creator.

`bot.isCreator({userObject});`

###### Arguments
**object** `userObject` The user to check

###### Returns

`true` or `false`

---

#### isOwner

Check if the user is a room owner.

`bot.isOwner({userObject});`

###### Arguments
**object** `userObject` The user to check

###### Returns

`true` or `false`

---

#### isManager

Check if the user is a room manager.

`bot.isManager({userObject});`

###### Arguments
**object** `userObject` The user to check

###### Returns

`true` or `false`

---

#### isMod

Check if the user is a room mod.

`bot.isMod({userObject});`

###### Arguments
**object** `userObject` The user to check

###### Returns

`true` or `false`

---

#### isVIP

Check if the user is a room VIP.

`bot.isVIP({userObject});`

###### Arguments
**object** `userObject` The user to check

###### Returns

`true` or `false`

---

#### isResidentDJ

Check if the user is a room resident DJ.

`bot.isResidentDJ({userObject});`

###### Arguments
**object** `userObject` The user to check

###### Returns

`true` or `false`

---

#### isStaff

Check if the user is member of the room staff.

`bot.isStaff({userObject});`

###### Arguments
**object** `userObject` The user to check

###### Returns

`true` or `false`
