Load your favorite bot, or switch bots using the new bot loader.

![image](https://user-images.githubusercontent.com/3355654/66711669-d1d65b00-ed55-11e9-820c-1c68c6c0e673.png)

Bot loader kills **ALL** scripts before loading your bot, including system scripts to make sure no conflicting daemons or support files are running. You can easily load or switch bots with a single click.

Bots are defined in twxp.cfg:
'''
[Bot:Mom]
Name=Mind Over Matter Bot
Script=Mombot\mombot.cts
[Bot:Zed]
Name=Zed Bot Unleashed
Script=z-authorise.cts,z-bot.cts
'''

If you have another bot, you can easly add it to the file:
```
[Bot:Xide]
Xide's x-bot
Script=x-bot.ts
```

The above would add Xide's x-bot to the bot loader, although I am not quite sure how to use this one. There are actually several other bots in the public scripts, but none of them have been updated to work with TWGS 2.xx.