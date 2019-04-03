[![Support Server](https://discordapp.com/api/guilds/418455732741079040/widget.png?style=shield)](https://discord.gg/sbySHxA)
[![Quote Bot](https://discordbots.org/api/widget/status/447176783704489985.svg)](https://discordbots.org/bot/447176783704489985)
[![Code Quality](https://api.codacy.com/project/badge/Grade/81a0a0e33ddd4a32882fe57ebb5d60a1)](https://app.codacy.com/app/aki-jp/Quote?utm_source=github.com&utm_medium=referral&utm_content=Deivedux/Quote&utm_campaign=Badge_Grade_Dashboard)
[![Upvote](https://aki-toga.tk/css/support.png)](https://discordbots.org/bot/447176783704489985/vote)

# Quote and reply to messages on Discord!
Quote is a Discord bot that allows users to easily quote messages, a feature that any serious messaging platform should have but is missing from Discord.

![Here is how it looks](https://cdn.discordapp.com/attachments/154295458531901441/526119544947736595/unknown.png)

## Quoting: 

### Quote with simple reaction:

***

You can quote messages by reacting with 💬 (`:speech_balloon:`) to them (this feature needs to be enabled first by using the `>reactions` command).

### Using commands and replies:
***
You can also quote messages from any channel by using the `>quote` or `>q` command, like this: `>q 507103646995972096 My Optional Reply`, where the number is the ID of the message you want to quote.

* To get message IDs you need to enable Developer Mode in Discord >settings >Appearance >Developer Mode, and right click on a message >Copy ID. ![Developer Mode](https://cdn.discordapp.com/attachments/154295458531901441/526118407071072281/unknown.png) ![Copy ID](https://cdn.discordapp.com/attachments/154295458531901441/526118743550722049/unknown.png)

### Using message links **across multiple servers!**
***
You can now quote by directly sending a link to a message, Quote will automatically embed the linked message. This feature will allow you to quote messages even from other servers that are using Quote!

* To obtain the link to a message enable Developer Mode as described above and rightclick on a message to copy it's link: ![Copy Link](https://cdn.discordapp.com/attachments/154295458531901441/526117532248047626/unknown.png)

### Other cool things about quotes:
***
The footer will contain useful information on the requester, channel of the original message and timestamp of the original message. The Original Poster name in the quote is actually a clickable link to the original message.

Special work has been done to support quoting of all kinds of messages and contents, specifically Quote supports quoting messages with one or multiple attachments, it will automatically embed images when they are the only attachment and now it will even allow quoting of Embedded messages as raw quotes. 

Some attention has been given to quoting messages from NSFW channels into normal channels, to avoid inappropriate content such as attachments to be linked.

### Other Features:
***
### Automatically delete commands:
***
You can set the bot to automatically delete the commands used to quote messages. Type `>delcommands`to activate the option server wide.


### Pinning:
***
You can define a pin channel by running the command `>pinchannel #myChannel`, and have the bot embed there any message to which you add a 📌 (`:pushpin:`) reaction to (only users with Manage Messages permission can use this to avoid spam).


### Snipe:
***
Never seen an unread message notification in a channel to then find nothing there? Quote will allow users with Manage Messages permission to check the last deleted message in a channel.
* Use the command `>snipe` to show last deleted message in the current channel.
* Add a channel identifier `>snipe #myChannel` to see last deleted message in #myChannel.

### Custom Prefix:
***
Don't like `>` as your server's prefix? You can change it by using `>prefix <your custom prefix>` eg: `>prefix !`.


### Help:
***
The bot comes with a `>help` function that shows the list of all available commands. 
You can type `>help <exampleCommand>` to see more information about each command. 

###  Anti-Bot Farm:
***
Quote will automatically leave any server with more than 20 members that has more than 70% of the population composed of Bots. These servers are often used to make bots spam messages in loops causing bot performance to degrade.


### Self-Hosting:
***
If you'd like to selfhost Quote, you are more than welcome to by following one of the guides found on our [**Documentation Page**](https://quote.readthedocs.io/en/latest/).


### New Features:
***
Interested in what the new features are/will be? Head over to our [**Trello**](https://trello.com/b/Cuazpsh8/quote-bot) under `In Progress`, `Needs Testing` and `Planned` lists.


### Suggestions:
***
Have a suggestion? Join our [**Support Server**](https://discord.gg/sbySHxA) and head over to #suggestions. Follow the template to submit your own suggestion.


## Support Quote!
***
Quote aims to be the best quoting bot on Discord and a lot of time and effort havs been invested into it. If you appreciate what Quote has to offer, please consider supporting it's sustainment and future development through [**Patreon**](https://www.patreon.com/QuoteBot) and by [**Voting for it**](https://discordbots.org/bot/447176783704489985/vote).