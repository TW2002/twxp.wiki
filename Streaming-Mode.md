Streaming Mode de allows you to create a connection that you can stream without giving away you location:

![image](https://user-images.githubusercontent.com/3355654/86335897-b6c5b700-bc14-11ea-9677-3163537a3798.png)

Meanwhile you are playing in another connection that you are not streaming:

![image](https://user-images.githubusercontent.com/3355654/86335798-9695f800-bc14-11ea-9c59-602e26ef818f.png)

Both screen are connected to the same game, but the streaming connection is Obfuscated enough that the viewer can tell what you are doing, but hopefully not where you are doing it. This version only Obfuscates numbers, all numbers, anywhere in the data stream. Originally, I wanted to replace the numbers with dashes or some other symbol, but a popular TradeWars helper will hard crash if you send it something other than a number when it is expecting one.

### Sure they will know where you are if you go to SOL, Stardock, Rylos, or Alpha Centauri, and they may know the names of additional ports if they have probed the universe. In a future version I may hide port names and other infomation that might be used to locate you or your assets.

To enable streaming mode, simply open two or more connections and the press "$/" on the connection you want to stream. You can also enable streaming mode in the configuration, and all "View Only" connections will be in Streaming Mode. You can also use this method on a single computer. Set view only connection IP to your local subnet (i.e. 192.168.1.*) and a connection to you IP (i.e. 192.168.1.10) will be in Streaming Mode, but connections to LocalHost (127.0.0.1) will be full control and not Obfuscated.

Have fun and let me know if you are going to stream you next DeathMatch Obfuscated!

