## Events

- [chatMessage](#chatmessage)
- [chatSkip](#chatskip)
- [deleteChatMessage](#deletechatmessage)
- [roomPlaylistDub](#roomplaylistdub)
- [roomPlaylistGrab](#roomplaylistgrab)
- [roomPlaylistQueueUpdate](#roomplaylistqueueupdate)
- [roomPlaylistUpdate](#roomplaylistupdate)
- [roomUpdate](#roomupdate)
- [userBan](#userban)
- [userImageUpdate](#userimageupdate)
- [userJoin](#userjoin)
- [userKick](#userkick)
- [userLeave](#userleave)
- [userMute](#usermute)
- [userSetRole](#usersetrole)
- [userUnban](#userunban)
- [userUnmute](#userunmute)
- [userUnsetRole](#userunsetrole)
- [userUpdate](#userupdate)

---

#### chatMessage

```javascript
{
    message: 'test',
    time: 1445428545192,
    type: 'chat-message',
    user: {userObject},
    id: '5609c755970e920300a44e88-1445428545192'
}
```

---

#### chatSkip

```javascript
{
    type: 'chat-skip',
    user: {userObject}
}
```

---

#### deleteChatMessage

```javascript
{
    type: 'delete-chat-message',
    user: {userObject},
    id: '5609c755970e920300a44e88-1445428545192'
}
```

---

#### roomPlaylistDub

```javascript
{
    type: 'room_playlist-dub',
    user: {userObject},
    dubtype: 'updub'
}
```

---

#### roomPlaylistGrab

```javascript
{
    type: 'room_playlist-queue-update-grabs',
    user: {userObject}
}
```

---
#### roomPlaylistQueueUpdate

```javascript
{
    type: 'room_playlist-queue-update-dub',
    queue: [
        {
            id: '56704de5eb9a1968003b7a23',
            uid: '56003aba621a9e03003165b8',
            media: {mediaObject},
            user: {userObject}
        },
        {
            id: '56691ded8bed46b9007752ca',
            uid: '560980dcd3ec4d030049c986',
            media: {mediaObject},
            user: {userObject}
        },
        {...}
    ]
}
```

---

#### roomPlaylistUpdate

```javascript
{
    startTime: -1,
    type: 'room_playlist-update',
    lastPlay: {
        id: '562564be6b682b29004e7e10',
        media: {mediaObject},
        user: {userObject},
        score: {
            updubs: 5,
            grabs: 0,
            downdubs: 0
        }
    },
    media: {mediaObject},
    user: {userObject},
    id: '5626ec596d3e992800d9c461'
}
```

---

#### roomUpdate

```javascript
{
    room: {roomObject},
    type: 'room-update'
}
```

---

#### userBan

```javascript
{
    time: '0',
    user: {userObject},
    type: 'user-ban',
    mod: {userObject}
}
```

---

#### userImageUpdate

```javascript
{
    type: 'user_update',
    user: {userObject}
}
```

---

#### userJoin

```javascript
{
    user: {userObject},
    type: 'user-join'
}
```

---

#### userKick

```javascript
{
    message: '',
    user: {userObject},
    type: 'user-kick',
    mod: {userObject}
}
```

---

#### userLeave

```javascript
{
    user: {userObject},
    type: 'user-leave'
}
```

---

#### userMute

```javascript
{
    user: {userObject},
    type: 'user-mute',
    mod: {userObject}
}
```

---

#### userSetRole

```javascript
{
    user: {userObject},
    type: 'user-setrole',
    mod: {userObject}
}
```

---

#### userUnban

```javascript
{
    user: {userObject},
    type: 'user-unban',
    mod: {userObject}
}
```

---

#### userUnmute

```javascript
{
    user: {userObject},
    type: 'user-unmute',
    mod: {userObject}
}
```

---

#### userUnsetRole

```javascript
{
    user: {userObject},
    type: 'user-unsetrole',
    mod: {userObject}
}
```

---

#### userUpdate

```javascript 
{
    type: 'user-update',
    user: {userObject}
}
```