## PRIVACY POLICY

By using our services, you have entrusted your information to us. We will absolutely protect your information.
We automatically collect the following information:
- First and last name, username, and user id
- Chat title, username/chat link, chat/group id

From the data we get, what data do we store in our database?
We only store the chat/channel id you provide when you run the command <code>/ignore</code> and <code>/setlog</code>
We will not record any messages received by bots. We do not install loggers in any form, whether bots are invited to groups, bots are kicked, messages are received or deleted, and so on.

We never leak the data we store, and we will make sure it remains safe. unless you leak it yourself.

## About setlog features

We never install loggers on our bots, and this feature is independent of our responsibility as developers. This feature aims to make it easier for group admins to manage their groups. **So the privacy policy for this feature depends on each of the rules that apply to the group.** 
What data will sending to log channel/chat that group? 
- New ignored or unignored channel. It will send a message containing : admin name,admin id, ignored or unignore channel ids, chat id where it happened. 
- Forwarding message to channel/chat log when user sending message as channel and that channel not included in the ignored list.

We are added a protect_content to message before being sent to the channel/chat log to make sure that message is save. 

Schema message will look like : 
### When setting log channel 
```ts
`This <chatLogType> has been set as log of <chatType> <chatId> by <adminId>. All message log will have a protect content.`
```
### When ignored channel 
```ts
`New ignored channel.
ChannelId : -100xxxxxxx
ChatId : -xxxxxx
Admin : Admin Name Link (mention)
AdminId : xxxxxx (admin id)
#new`
```
### When unignored channel 
```ts
`New unignored channel.
ChannelId : -100xxxxxxx
ChatId : -xxxxxx
Admin : Admin Name Link (mention)
AdminId : xxxxxx (admin id)
#remove`
```
### When unignored channel sending message
Forwarding that message to channel/chat log then followed by sending a message: 
```ts
`forwarding message from <chatType> (<chatId>)
#report`
```

## Terms And Condition
By using our bot and source code, you must meet the following requirements : 
- Make the best use of bots.
- Agree with our privacy policy.
- Don't make crash or not responding the bot.