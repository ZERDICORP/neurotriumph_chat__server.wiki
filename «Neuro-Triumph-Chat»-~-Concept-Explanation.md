# 💡 Main Idea
This project is based on the original Turing test.  

That is, there is some chat room and two interlocutors.  
One of them is the **subject**, the second is either a human or a machine (this information is not known to the subject).  

Further, both interlocutors begin a correspondence, and after a certain number of messages, the subject is given the right to make a choice:   

_Who is talking to you: **machine** or **human**?_

The **subject** has 3 choices:

1. I think I spoke to the machine.
2. I think I spoke to a human.
3. I don't know who I was talking to.

# 💁 Explanation

The implementation of the project is based on **WebSockets**, as this is a fairly convenient technology for implementing constant two-way client-server communication.  

Next, the full life cycle of a client session will be described step by step.

***P.S. All examples when will be written in JavaScript.***

### Step #1 ~ «Binding»
> To start exchanging messages with the server, you need to bind the client web socket to the server one.    
> In JavaScript it does this like this:
```js
var socket = new WebSocket("<binding root>");
```

### Step #2 ~ «Event listening»
> After successfully connecting to the server, you should start listening for all events coming from the server, and the first event should be: **INTERLOCUTOR_FOUND**
```js
socket.onmessage = (event) => {
  event = JSON.parse(event.data);

  switch (event["type"]) {
    case "INTERLOCUTOR_FOUND":
      console.log("Interlocutor Found!");
      console.log(event["ableToWrite"] ? "You write first!" : "You write second.");
      break;
  }
};
```
> But, in case there is no one on the server to talk to, you will receive an event: **NO_ONE_TO_TALK**  
> P.S. Before receiving this event, N seconds must pass, this is necessary so that the client session has been on the server for some time, so that when another user connects, they can find each other.
```js
socket.onmessage = (event) => {
  ...
  switch (event["type"]) {
    ...
    case "NO_ONE_TO_TALK":
      console.log("No One To Talk :(");
      console.log("Try later..");
      break;  
  }
};
```

### Step #3 ~ «Chatting»
> Interlocutor found? So we can start chatting.  
> 
> Just keep in mind that this is not a regular chat, there are a few rules here:  
> 1. The interlocutors write in turn (who writes first is determined randomly).
> 2. Messages can be written only after a delay of N seconds (it is necessary that the machine is not recognized by instant responses).
> 3. You can make a choice only after the Nth number of messages (so that you cannot make a choice immediately after finding the interlocutor, because this does not make sense).
> 
> Here is an example of a function to send a message:
```js
const sendMessage = (message) => {
  socket.send(JSON.stringify({
    "type": "CHAT_MESSAGE",
    "message": message
  }));
};
```
> Before sending a message, you do not need to save it locally, as it will still be received by you from the server (that is, each message is sent to both the recipient and the sender). To receive messages, let's add a branch to our switch-case:
```js
socket.onmessage = (event) => {
  ...
  switch (event["type"]) {
    ...
    case "CHAT_MESSAGE":
      console.log("Message: " + event["message"]);
      break;
  }
};
```

### Step #4 ~ «Choice»
> If the user, as the subject, decides that he knows who his interlocutor is, he can make a choice.  
> Below is the function:  
> P.S. You can see in the [API documentation](https://github.com/ZERDICORP/neurotriumph_chat__server/wiki/%C2%ABNeuro-Triumph-Chat%C2%BB-~-WebSockets-API-Documentation) what kind of **"choice"** field should be.
```js
const makeChoice = (choice) => {
  socket.send(JSON.stringify({
    "type": "MAKE_A_CHOICE",
    "choice": choice
  }));
};
```
> After you have made your choice, expect to receive one of the following events from the server: **YOU_ARE_RIGHT** or **YOU_ARE_WRONG**
```js
socket.onmessage = (event) => {
  ...
  switch (event["type"]) {
    ...
    case "YOU_ARE_RIGHT":
      console.log("You are right!");
      break;
      
    case "YOU_ARE_WRONG":
      console.log("You are wrong :(");
      break;
  }
};
```

### Step #5 ~ «Again»
> Once the choice has been made, you will be disconnected from the server, so if the user wants to have another testing session, a new websocket session must be created.

# 📄 Remarks
We've seen a simple client implementation above, but it's important to note a few details..

### Remark #1 ~ «Two users in one chat room»
> Since the server is designed to randomly select a interlocutor, it may happen that both interlocutors are users.  
> In this case, they both become test subjects.  
>
> That is, to put it simply, in the real Turing test there is an examiner - a person who communicates with the subject on a par with the machine.  
>
> In our implementation, there are no examiners, there are only users (subjects) and machines.  
>
> If two users enter the chat room, then neither of them knows who is on the other side, so the users are testing each other :]

### Remark #2 ~ «Interlocutor has left the chat room»
> If our interlocutor is a user, this means that after the N-th number of messages, he, like us, can make a choice.  
>
> In this case, we will receive a **DISCONNECT** event with the reason - **INTERLOCUTOR_MAKE_A_CHOICE**, if the user simply interrupted the websocket session, the reason will be - **INTERLOCUTOR_DISCONNECTED**.

### Remark #3 ~ «Delay before sending messages»
> Yes, before answering the interlocutor, or writing the first message, you need to wait a certain amount of time (for how long - read the [API documentation](https://github.com/ZERDICORP/neurotriumph_chat__server/wiki/%C2%ABNeuro-Triumph-Chat%C2%BB-~-WebSockets-API-Documentation)).  
>
> This delay is necessary because without it, the machine will give an instantaneous response that is easily noticed by the subject.  
>
> You can calculate how long the user needs to wait before sending an answer using simple logic:  
> 1. We receive the **CHAT_MESSAGE** event from the interlocutor.
> 2. Update the local time variable.
> 3. After the Nth amount of time, we notify the user that he can send an answer.
>
> Btw, In JavaScript this is easily done with `setTimeOut(...)` (no need for any local variables, just run the code after N seconds).

### Remark #4 ~ «IDK Choice»
> In addition to choosing "this is a machine" or "this is a human", the subject can say "I don't know who I'm talking to", so we also have an **IDK** choice ("I don't know").  
> 
> But, if the user does not know who he is talking to, then he is interested in knowing the correct answer, so the **YOU_ARE_RIGHT** or **YOU_ARE_WRONG** events are no longer suitable.  
>
> There are two more events for this: **IT_WAS_A_HUMAN** (if the subject was talking to a human) and **IT_WAS_A_MACHINE** (actually, if the interlocutor was a machine).