# Binding Root
```
ws://188.187.188.37:8001/api/v1/bind
```

# :inbox_tray: Incoming Events

### «Interlocutor Found» Event
> When connecting a client websocket to the server, you should expect this event, it literally means that the interlocutor is found.
```
{
  "type": "INTERLOCUTOR_FOUND",
  "timeLabel": <long>,
  "ableToWrite": <boolean>
}
```

### «No One To Talk» Event
> Also, after connecting the client's websocket to the server, this event will mean that the interlocutor is not found at the moment.
```
{
  "type": "NO_ONE_TO_TALK"
}
```

### «Chat Message» Event
> This event can be received after receiving the «INTERLOCUTOR_FOUND» event, when one of the interlocutors sends a message.
```
{
  "type": "CHAT_MESSAGE",
  "message": <string>
}
```

### «You Are Right» Event
> This event will be received if the user has made a right choice.  
> The user will then be removed from the chat.
```
{
  "type": "YOU_ARE_RIGHT"
}
```

### «You Are Wrong» Event
> This event will be received if the user has made a wrong choice.  
> The user will then be removed from the chat.
```
{
  "type": "YOU_ARE_WRONG"
}
```

### «It Was A Human» Event
> This event will be received if the user found it difficult to answer, and his interlocutor was a human.  
> The user will then be removed from the chat.
```
{
  "type": "IT_WAS_A_HUMAN"
}
```

### «It Was A Machine» Event
> This event will be received if the user found it difficult to answer, and his interlocutor was a machine.  
> The user will then be removed from the chat.
```
{
  "type": "IT_WAS_A_MACHINE"
}
```

### «Disconnect» Event
> This event will be received if the user's interlocutor left the chat, or made a choice.  
> Obviously, after receiving this event, the user will be removed from the chat.
```
{
  "type": "DISCONNECT",
  "reason": <reason> {
    INTERLOCUTOR_DISCONNECTED,
    INTERLOCUTOR_MAKE_A_CHOICE
  }
}
```

# :outbox_tray: Outgoing Events

### «Chat Message» Event
> This event contains the user's message.
```
{
  "type": "CHAT_MESSAGE",
  "message": <string>
}
```

### «Make A Choice» Event
> An event should be sent if the user has decided to make a choice.
```
{
  "type": "MAKE_A_CHOICE",
  "choice": <choice> {
    ITS_A_HUMAN,
    ITS_A_MACHINE,
    IDK (I Don't Know)
  }
}
```