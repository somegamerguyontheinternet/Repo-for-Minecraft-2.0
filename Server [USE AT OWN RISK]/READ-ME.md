 	You may have came across the warning and thought "What makes this so dangerous?" or something similar.

Well, because you are reading this document, I will show you what is safe and what isn't











#  						                     			**-UNSAFE-**





### Port Forwarding

 -This is the most mainstream process to make your Minecraft Server (or really anything else similar) public when hosting it on your device, this allows other people to connect to your device running the forwarded service. This is dangerous because Minecraft server software (and other server software) does not have very many in-built safety features.





#  		*-SIDE-NOTES- (STILL IMPORTANT)*





### Online Mode Functionality

-Many Minecraft servers use Online Mode for force Minecraft account log-ins to make sure no one is simply trying to hijack your/their network.

The reason this doesn't work for versions before 1.0 is because of the switch for Mojang to Microsoft accounts. It is about a 50/50 chance of online

mode to function for this version. This is because Microsoft may block the connection to the authentication servers even though this came after 1.5.1, because the version info is completely erased from Microsoft's servers and no one has yet tried to see if it still allows players to join the server with online mode enabled. To try this in "server.properties" set "online-mode" to true. This is **NOT** recommended. Do not get excited if the server starts, that should work just fine, but the test is to see if you will be able to connect to the server. Try forwarding (or preferably tunneling) to connect on a different Wi-Fi network, because that is the most likely for online mode to kick in.









### Log4j (Log4Shell-affected) Vulnerability

-Log4j is one of the libraries that Minecraft uses to function, especially multiplayer. Except that is a **bit of a problem**. This is because the very first version of Minecraft to 1.18.0 uses an older version that has **lots of vulnerability problems and ways to get attacked and compromised**. For playing public multiplayer, it is highly recommended to play on 1.18.1 or above. ***This is not just a MultiMC issue*** as many believe, this is actually simply a Minecraft issue that you cannot really get away from.











#  	           -***MEDIUM*** SAFETY-



### Tunneling your network

-This is another popular option to make your Minecraft server public except it is **much safer than direct forwarding.** This makes it so that the server is handled on a different device as well as your own. This allows you to have **much higher protection than forwarding your own network.** This is because instead of connecting to your network they connect to an external server that is connected to your device. This is only medium safety though, as hijacking their servers (which is fairly difficult) can result in connecting to your device. Even so, **tunneling is much safer than forwarding.**





### Keep in mind...

-Log4j and online mode may still cause vulnerability.









#  		      **-SAFE-**







### Using a completely external hosting provider

-This is safer because it is not you are not hosting the server\*







### Staying LAN

-This means that **no** **forwarding or tunneling** is envoled (similar to "Open to LAN" button) **BUT,** this means it will not be public and the ip will be "localhost" and **only people on the same wifi network can join.** If "localhost" fails, type your devices **local ip**. Read "YourNetwork.txt" for more info.





\*Make sure you trust your hosting provider and keep in mind Log4j is both a client and server side issue.











## Other-







### How to tunnel

-Either get SquidServers [**here**](https://squidservers.com/) \[Ctrl + Click to visit] to automatically manage tunnels by opening the app and pressing "Manage Tunnels" and creating a TCP tunnel with 25565 as the local port and enabling the tunnel. After that share the tunnel domain \[Same as IP, but fancier] with your friends.



Or directly install what it is powered by [Playit.gg](https://playit.gg/) \[Ctrl + Click to visit].



To learn how to manually get [Playit.gg](https://playit.gg/), click here. (Credit to KasaiSora \[@KasaiSora] for making this video) \[Ctrl + Click to visit]





Credit to the community on [***Internet Archive***](https://archive.org/) and [***The Minecraft Java Fandom Wiki***](https://minecraft.fandom.com/wiki/Minecraft_Wiki) for preserving these files \[Ctrl + Click to visit].

