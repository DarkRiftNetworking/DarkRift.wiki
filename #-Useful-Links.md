This page contains a list of links to useful DarkRift resources.

# DarkRift
- [Official Website](http://darkriftnetworking.com/)
- [DarkRift GitHub](https://github.com/DarkRiftNetworking)

## DarkRift 2
- [Documentation](http://darkriftnetworking.com/DarkRift2/Docs/)
- [Bug Tracking & Feature Requests](https://github.com/DarkRiftNetworking/DarkRift-Networking/issues)
- [Kanban Boards](https://github.com/DarkRiftNetworking/DarkRift-Networking/projects)
- [A performance benchmark between DR2 & other popular networking frameworks](https://github.com/nxrighthere/BenchmarkNet/wiki/Benchmark-Results)

# Community
- [Community Wiki (You're reading it)](https://github.com/DarkRiftNetworking/DarkRift-Networking/wiki)
- DarkRift on Unity Forums
  - [DarkRift 1 Thread](https://forum.unity3d.com/threads/darkrift-fast-and-flexible-cross-platform-networking.320185/)
  - [DarkRift 2 Thread](https://forum.unity.com/threads/darkrift-networking-2.516271/)
  - [DarkRift 2 WIP Thread](https://forum.unity3d.com/threads/darkrift-networking-2-the-next-level-of-networking.380800/)
- [Community Discord Invite](https://discordapp.com/invite/cz2FQ6k)

## Plugins
- [Wage's Boilerplate plugin](https://github.com/mwage/DarkRift2_Boilerplate)
- [MSF-Ported plugins](https://github.com/proepkes/MSF-DarkRiftServer)

## Network Listeners
- [ENET Listener](https://github.com/LestaAllmaron/ENetListener)
- [WebSocket Listener](https://github.com/flejmer/DarkRift2-WebSocketListener)
- [Steamworks Listener](https://github.com/Derek-R-S/DarkRift2_SteamworksP2P)
- [Steamworks P2P Socket Listener](https://github.com/nico1207/DarkRift2_Steamworks_P2P_Sockets)

## Scripts
This section contains useful code snippets that are not plugins.
- [Console for headless embedded server](https://garry.tv/2014/04/23/unity-batchmode-console/)
- [Use unity quaternions outside of Unity(standalone server)](https://gist.github.com/aeroson/043001ca12fe29ee911e)
- Float Crusher => Convert floats to any size (by Miren) [(first script)](http://hatebin.com/dopbqjqhoo) [(second script)](http://hatebin.com/jejcnyvqsv)
- [A completly accurate timer for standalone with server performance tracking(by Allmaron)](https://github.com/LestaAllmaron/Clock)
- [Visual Studio Extension that autogenerates the 'Serialize' and 'Deserialize' methods for classes that implement IDarkRiftSerializable](https://marketplace.visualstudio.com/items?itemName=KristjanHornung.DarkRiftSerializables)
- [DarkRift UnityClient Extension Methods - Useful 1 liners for sending & receiving messages](https://github.com/Reousa/darkrift-client-extension) 
- [DarkRift Extension](https://github.com/Reousa/darkrift-extension) - A collection of DR2 Extension Methods, Interfaces & one-liners for (de)serializing, sending & receiving messages. 

## Articles
[A huge collection of networking resources](https://github.com/MFatihMAR/Awesome-Game-Networking)

### Networking General

### Networking for Games
[[Video] Yasil MMO beginner tutorial series for Darkrift 1](https://www.youtube.com/watch?v=nUylVv9Za7g&list=PLvO7fz6A4uxjdl28Nh7b0i3jSXx4lrJg-)

[[Video]Overwatch Basic Networking Concepts for FPS](https://www.youtube.com/watch?v=vTH2ZPgYujQ)

[[Video]Unity Multiplayer Tutorial(Darkrift 2) - TicTacToe by HappySpider](https://www.youtube.com/watch?v=wqs39RIXmxc&t=1517s)

[Client-Authorative Server Architecture, Prediction and Reconciliation, Interpolation, Lag Compensation](http://www.gabrielgambetta.com/client-server-game-architecture.html)

[Client Side Prediction in Unity](http://www.codersblock.org/blog/client-side-prediction-in-unity-2018)

[DarkRift 2 Tutorial for Unity 3D by MateriaGames/TheUncas](https://materiagame.com/2019/02/06/darkrift-2-networking-for-unity-3d-part-1-concepts)

[Unity Embedded FPS tutorial by Allmaron](https://lukestampfli.github.io/EmbeddedFPSExample/guide/introduction.html)

[Comprehensive Standalone Tutorial by Robodiog](https://dev.to/robodoig/unity-multiplayer-bottom-to-top-46cj)

[Embedded RPG tutorial by Ace](https://www.benderj.com/)

[[Video]How to make a multiplayer game with DarkRift 2 series](https://www.youtube.com/watch?v=P1SayM0sqcA&list=PLJ-eQ5jYmzWRkfU5XkyIzwxohyrLfX9ky&ab_channel=MemoryLeak)
### Architecture and Patterns
[Photon Loadbalancing Article](https://doc.photonengine.com/en-us/onpremise/current/applications/loadbalancing/application)

[Seamless World Game Server(MMO)](https://gameserverarchitecture.com/2016/03/pattern-seamless-world-game-server/)

[Responsibility Oriented Design](https://gameserverarchitecture.com/2015/12/pattern-responsibility-oriented-game-server/)

[Map-Centric Game Server](https://gameserverarchitecture.com/2015/12/pattern-responsibility-oriented-game-server/)

### Server Programming Algorithms
[Steering Behaviors](https://gamedevelopment.tutsplus.com/series/understanding-steering-behaviors--gamedev-12732)

### Deploying servers
[Digital Ocean \w docker](https://www.youtube.com/watch?v=BI03pa3D7Vk&feature=emb_logo)
This will require some modification for DarkRift based servers, you'll need to change the ports from `26000/udp` to `4296/udp` and `4296/tcp`.

[Microsoft PlayFab + DarkRift tutorial](https://dev.to/robodoig/unity-multiplayer-bottom-to-top-46cj)

### Other
[GDPR for developers](https://techblog.bozho.net/gdpr-practical-guide-developers/)