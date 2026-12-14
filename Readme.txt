Welcome
========

WsChat is a Simple chat Program that uses a relay and a WebSocket server to work.
It is simple and safe from very low-level hackers.

How to start the Relay
=======================
1. Open the "WebSocket-Server_v3" folder and run "Start_Server-v3.bat".
2. Open "WsChat-Relay_v2.html" in your browser.
3. Press that green flag.
4. Type in the typebox "ws://localhost:8080" or mostly any Websocket server that acts like this one.

How to connect the clients
===========================
1. Open "WsChat-Client_v2.html" In your browser
2. type into the typebox "ws://localhost:8080" or mostly any Websocket server that acts like this one with the relay running on it.

How to connect the clients (On a different computer)
=====================================================
Make sure the Computer is connected to the computer running the Relay.
Computer 1: The computer running the Relay
Computer 2: The computer that is gonna run the client
1. Open the Client HTML (""WsChat-Client_v2.html")
2. Get Computer's 1 IP (Open CMD, type "ipconfig", you should get something like: 192.168.x.x)
3. Type in the typebox "ws://192.168.x.x:8080" (note: remove the "x" and replace it with the real value)

Registering an Username
========================
1. On the Relay, Press <Space>
2. Type in the typebox "{Register.User}"
3. Type a name in the typebox, then an password.
(You can make more Usernames)

Using an registered Username
=============================
1. On the Client, Press 2.
2. Type in the name you registered, then the password.

Deleting/Banning an Username
=============================
If a Username in your chat acts bad (Saying bad things, being rude, not stoping)
1. On the Relay, Press <Space>
2. type in the typebox "{Delete.User}"
3. Type the Bad Username

Changing user Levels
=====================
If you want to level up or down an Username.
1. On the relay, press <Space>
2. Type in the typebox "{Change.User.Level}"
3. Type the Username
4. Pick 1, 2, 3, 4, 5, 6, 7, or 8.
(Only use "3" for Moderation bots)

Saying as the Console
======================
If someone on your chat is doing something you said not to do in your rules.
1. On the relay, Press <Space>
2. Type in the typebox "{Say.Console}"
3. type what you want to say.
