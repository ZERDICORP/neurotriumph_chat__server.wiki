> Please take a look at this page below before reading the documentation to better understand what you are dealing with:  
> [«Neuro Triumph Chat» ~ Concept Explanation](https://github.com/ZERDICORP/neurotriumph_chat__server/wiki/%C2%ABNeuro-Triumph-Chat%C2%BB-~-Concept-Explanation)

# 🔗 Binding Root
```
ws://188.187.188.37:8001/api/v1/bind
```

# ⚓ Constants

### 🕒 chat_messaging_delay
> Delay before sending a message.
```
5000 ms
```

### 🙋 required_number_of_messages_to_make_a_choice
> Some mandatory number of messages required to be able to make a choice (all messages from both interlocutors are counted).
```
10
```

# 📥 Incoming Events

### 📨 «Interlocutor Found»
> When connecting a client websocket to the server, you should expect this event, it literally means that the interlocutor is found.
```
{
  "type": "INTERLOCUTOR_FOUND",
  "ableToWrite": <boolean>
}
```

### 📨 «No One To Talk»
> Also, after connecting the client's websocket to the server, this event will mean that the interlocutor is not found at the moment.
```
{
  "type": "NO_ONE_TO_TALK"
}
```

### 📨 «Chat Message»
> This event can be received after receiving the «INTERLOCUTOR_FOUND» event, when one of the interlocutors sends a message.
```
{
  "type": "CHAT_MESSAGE",
  "message": <string>
}
```

### 📨 «You Are Right»
> This event will be received if the user has made a right choice.  
> The user will then be removed from the chat.
```
{
  "type": "YOU_ARE_RIGHT"
}
```

### 📨 «You Are Wrong»
> This event will be received if the user has made a wrong choice.  
> The user will then be removed from the chat.
```
{
  "type": "YOU_ARE_WRONG"
}
```

### 📨 «It Was A Human»
> This event will be received if the user found it difficult to answer, and his interlocutor was a human.  
> The user will then be removed from the chat.
```
{
  "type": "IT_WAS_A_HUMAN"
}
```

### 📨 «It Was A Machine»
> This event will be received if the user found it difficult to answer, and his interlocutor was a machine.  
> The user will then be removed from the chat.
```
{
  "type": "IT_WAS_A_MACHINE"
}
```

### 📨 «Disconnect»
> This event will be received if the user's interlocutor left the chat, or made a choice.  
> Obviously, after receiving this event, the user will be removed from the chat.
```
{
  "type": "DISCONNECT",
  "reason": <"INTERLOCUTOR_DISCONNECTED" or
             "INTERLOCUTOR_MAKE_A_CHOICE">
}
```

# 📤 Outgoing Events

### 📨 «Chat Message»
> This event contains the user's message.
```
{
  "type": "CHAT_MESSAGE",
  "message": <string>
}
```

### 📨 «Make A Choice»
> An event should be sent if the user has decided to make a choice.
```
{
  "type": "MAKE_A_CHOICE",
  "choice": <"ITS_A_HUMAN" or
             "ITS_A_MACHINE" or
             "IDK" (I Don't Know)>
}
```