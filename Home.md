Welcome to the Multiplayer-Snake-Game wiki!

![](https://i.gyazo.com/348d7a5f11031ae2708c2888a0be8f78.png)

This application was created as a project for my network programming class. It has helped me learn a lot about multithreading and encryption as well as putting data structures and algorithms together to make a simple game. This application is meant to be a fun game to play with your friends. The goal of the game is to try and get the other snakes to run into you which will make them lose.

## Game Rules

All snakes start off with 3 segments. To gain more segments you need to eat the white fruit that appear randomly around the playing grid.

![](https://i.gyazo.com/64b8f5adb88f0b95cef9450e3dc40c63.gif)

You are able to move through your own snake _one_ time and there will be a indicator on your snake to show that you have moved through a given location. If you move into your snake more than once you will lose.

![](https://i.gyazo.com/81c07ec9d5827b355657beb0b54867ce.gif)

If you run into an enemy snake at all, you will lose. The last snake that is still alive is the winner of the game.

![](https://i.gyazo.com/e64b8cda75055357dba4d6f5bc10d01e.gif)

There is also a powerup you can get that makes your snake transparent and allows you to move through your own snake or enemy snakes without losing for a few seconds.

![](https://i.gyazo.com/1bf9b1bebb7e9ebe47890380c5ab2600.gif)

## Hosting and Connecting

To host a game, simply open the application, type in your local IPv4 address (or localhost) as well as a name, then press host.

![](https://i.gyazo.com/3bc2ee08eec43fd467c31a09a796e6e0.gif)

To connect to a game, the process is similar. If you are playing on the same network, you can simply type in the host's IPv4 address. If you are on a different network, you would have to port forward or use Hamachi, then use the public IP address of the host to connect. Although it is possible to play this across networks, I created the game to simply play on LAN. In this example below I am connecting all of the clients from the same computer to make it easier for me to show. Notice how when the clients from another window connect, the host's window is immediately updated even though they are separate processes. This is because it is using socket programming for IPC.

![](https://i.gyazo.com/f34de2c49898de4dce07397b332f9eaa.gif)

Before the game starts, each client will have their box highlighted with their player color so it is easy to tell who is who

![](https://i.gyazo.com/5f667af883834e3415018313cc42094d.png)