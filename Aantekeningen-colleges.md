Week 1
# College 1
## Introductie
### Planning
![screenshot of planning](https://github.com/deannabosschert/real-time-web-1920/blob/master/src/img/documentation/planning.png)

### The Rona
- Focussing is harder at home (try to hack this by having your webcam on, following a daily planning including breaks and share advice with your peers)
- Open questions in class do not work very well in video calls (try to do so by interrupting via mic or chat, ask a student assistent for help and send a DM to the teachers if you're struggling)
- Collaboration is different now (peer assignments via 1-on-1 video calls, and group sessions in Discord)
- Try to make it as fun as possible

### What real-time technologies do you use?
- Uber (location tracker)
- Tinder (matches)
- NS Reisplanner (rail road information)
- Marktplaats.nl (header bidding)
- Facebook (in-app notifications)
- Google Drive (multiuser collaboration)
- Teleconferencing (video)

### Rule The World (RTW)
Build a Real-Time data application with frontend AND backend
- Frontend coding -> Web App From Scratch
- Backend coding -> Progressive Web App
- A concept and data source -> You

### Learning goals
During this course you will learn how to:
> “Create a "live" web app which reflects changes to the back-end data model in reactive front-end views, using real-time, event-based, messaging technologies like sockets or server-sent-events.”

- Deal with real-time complexity
- Handle real-time client-server interaction
- Handle real-time data management
- Handle multi-user support

### Assignment
Website that visually represents a real-time data source
* Frontend app with a connection to backend Node server
* Backend Node server with a connection to real-time data source
* A web page that responds to data changes in real-time
* An authorization module that securely exposes a data source to a user

### Examples
- [Learn HTML together](https://github.com/BasPieren/real-time-web-1819#real-time-web-cmda-minor-web--2018-2019-%EF%B8%8F) by Bas
- [Brexit bubble breaker](https://github.com/JimvandeVen/real-time-web-1819#real-time-web-cmda-minor-web--2018-2019) by Jim
- [Play Spotify together](https://github.com/Mennauu/real-time-web-1819#real-time-web-cmda-minor-web-1819) by Menno

### Evaluation
* Work will be evaluated based on the course rubric which is tested against a live demo of your App and your readme
* We will NOT be looking at your code
* Meet a baseline to pass the course, add complexity to improve your grade

### Week by Week
**Week 1: Hello Server**
Make a unique barebone real-time app (and deploy it)

**Week 2: Sharing is Caring**
Store, manipulate and share data between server-client
Design a meaningful RTW app

**Week 3: Let’s take this show on the road**
Hook up a database and build out your app

**Week 4: Finish it**
Finish and publish your real-time project

### Principles
* **[How it feels to learn JavaScript](https://hackernoon.com/how-it-feels-to-learn-javascript-in-2016-d3a717dd577f)**  
_Framework and library independent setup_ 

* **[“first do it, then do it right, then do it better”](https://hackernoon.com/how-it-feels-to-learn-javascript-in-2016-d3a717dd577f)**  
_Iterative approach_ 

* **[If it’s not documented it won’t be used](https://hackernoon.com/how-it-feels-to-learn-javascript-in-2016-d3a717dd577f)**  
_Holistic documentation_ 


## The Web App Universe

### Components
#### Virtual Components
* Frontend App (served by Express webserver)
* Frontend: Socket.io module to communicate with backend web server
* Backend: Web server (serves frontend through process manager running your app on node)
* Backend: Database Server (serves data)
* Backend: Socket Server (handles communication between web server and client)
* Security layer (both on front- and backend)
* API for interacting with DB backend
* Web Browser
* OAuth protocol

#### Physical Components
* Client computer (with browser)
* Web Server Host
* External Database Host (e.g. Slack)
* DNS server
* User ;)

![example of web app structure](https://github.com/deannabosschert/real-time-web-1920/blob/master/src/img/documentation/web-app-universe-example.png)

![example of web app structure](https://github.com/deannabosschert/real-time-web-1920/blob/master/src/img/documentation/web-app-structure-example.png)

### Socket.io
“Aims to make real-time apps possible in every browser and mobile device”.

> “Socket.io allows you to set up a socket connection between client and server and to emit and catch events on a continuous full-duplex connection stream. Which is nice.” -Laurens Aarnoudse

![screenshot example usage of socket.io](https://github.com/deannabosschert/real-time-web-1920/blob/master/src/img/documentation/socketio-example.png)

### Resources
* [Node.js documentation](https://nodejs.org/en/docs/)
* [Socket.io documentation](https://socket.io/docs/)
* [Express.js documentation](https://expressjs.com/en/api.html)
* [Real-time APIs (sockets ++)](https://docs.google.com/spreadsheets/d/1YKMTvdWVbzJ-CXDCHBEH2n3KofcQTN7EerTOEXy9MHI/edit?usp=sharing)
* [Hardcore vanilla](http://vanilla-js.com)

# College 2 
## Live code session by [Guido Bouman](https://github.com/guidobouman)
> A small demo to demonstate sockets beyond the basic demo.

### [Chat demo](https://github.com/guidobouman/rtw-chat)- link to repo
![screenshot of chat example in live coding session by guido](https://github.com/deannabosschert/real-time-web-1920/blob/master/src/img/documentation/screenshot-rtw-chat-guido.png)
