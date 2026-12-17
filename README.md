# MixItUp now has native AltStream support

MixItUp 1.9.0 released today, a full release version with native Altstream support.

With this, **FoxedItUp is officially retired**. I will no-longer be developing or supporting it, and would encourage you to migrate over to the official methods.

It's been a good couple of months, and I'm really happy that Altstream is now big enough that we're seeing official integrations and not needing workarounds.

I'd like to thank everybody who used FIU. And especially thanks to Macha for AltstreamLib, Tim@MIU, and - of course - Ashe, Myou and Mara

I'll keep the repo up. I think it may serve as a nice reference for doing an MIU integration

Check out my other Altstream integrations: [StreamDeck](https://github.com/LumKitty/AltStreamDeck), [BeatSaberPlus](https://github.com/LumKitty/BSP-AltStream/)



**Original readme below:**

## Partial MixItUp support for AltStream.online

This is early alpha software. You are on your own, good luck.  
How it works is we run a separate app that connects to AltStream as if it were a streamer bot and then relays those commands to MixItUp via the developer API.  
The purpose of this app is to bring basic functionality for Twitch streamers moving to AltStream, while we wait for the MixItUp devs to notice the site and implement full support!  

### Instructions
1. Enable the MixItUp developer API: Services -> Developer API -> Connect
2. Run FoxedItUp.exe
3. It will create a new Settings.json and BanList.txt file
4. Provide your channel name and bot token when prompted (do not do this while streaming your desktop!)
5. Review the !command banlist file (see below)
6. If you had to amend the banlist, restart FoxedItUp

The app should now connect to both AltStream and MixItUp. Any !commands received in chat will be relayed to MixItUp if the command exists there.

Note: If you are not running MixItUp Preview v1.8.210 or later, only the main name will be used, as MixItUp doesn't let me see any of the 
alternate names. For example if your command is called "ShoutOut" and the options are !shoutout and !so, only !shoutout will work. If there 
are any spaces in your command name, these will be removed (e.g. Content Warning becomes !contentwarning)

Any channel point redeems must have the exact same name on AltStream as they do on Twitch (or whatever platform you are taking them from)

Raid, Follow, Tip & Sub alerts must use the Generic -> "Channel Raided" event in MIU, not e.g. the "Twitch Channel Raided" event.  

Events fired from FIU should set $PlatformEx = AltStream. You can check for that before responding on Twitch, for example  
Redeem events set $AltRedeemID. This can be used to automatically mark redeems as complete (see the HTTP server section below)

If you don't like the new theming, edit Settings.json and set DisableColor to true  

### Known issues
- Follow alerts not currently working as this was changed to require a stream key

### Security Warning (BanList.txt)
The current public release of MixItUp does not give me visibility of any permissions you have set on commands, and the dev API bypasses permissions anyway. 
This means that by default commands you have restricted to Moderators only, or Streamer only, are made available to everyone on AltStream.  

The current public preview of MixItUp (1.8.210 or higher) does give me visibility of permissions and these are enforced by default. However we cannot
track "regular" users so these are downgraded to just "user" or "follower" as appropriate. 
Subscriber is untested!

For the mainline release the only way to remain secure is to ban all !commands that are not generally available to everyone. By default I fill this list with
the MixItUp pre-made commands that are mod-only, but if you have made any custom commands, you will need to add them here and actually test that
they get banned. I will not be held responsible if a rando runs your !endstream command or whatever. You have been warned!

You should also ban any commands that use currency/inventory, see the next section for why

### Issues with MIU currency/inventory and actions that refer to the calling user
Because we're spoofing twitch. If an altstream user doesn't have a twitch account with an identical name, then as far as MIU is concerned they
don't exist. Where users do exist, I would need to look them up by name and provide the MIU ID for them in order for certain commands to work.
This is risky because some may exist, some may not and some may actually be different people. If I did this it would appear to work most of
the time, sometimes have the wrong person and sometimes have no-one. When it's no-one it defaults to the streamer

Therefore I have chosen to not implement this. This means that any MIU action that refers to the calling user, such as checking or adding to inventory
will not work properly. You can work around some of these by explicitly referencing $UserName, but that still has risks.

I recommend simply not using these types of commands. The most common example is daily checkin or First redeems

### Missing MIU special identifiers

```UserID```          - MIU-specific, can't guarantee it even exists!  
```UserDisplayRoles``` - Beyond my scope to translate into every language  
```UserTitle```        - MIU-specific. Could do in future  
```UserTime```         - MIU-specific. Not tracking altstream presence so can't really do  
```UserHours```  
```UserMinutes```  
```UserLastSeenAge```  - Not tracking users between sessions  
```UserLastSeenPrecise```  
```UserFollowAge```    - Unavailable in upstream API  
```UserFollowDays```  
```UserFollowMonths```  
```UserFollowYears```  
```UserSubAge```       - We don't have this info in AltStream  
```UserSubMonths```  
```UserSubTier```      - I don't think this exists on AltStream?  
```UserSubBadge```     - Maybe possible need to check API  
```UserInChat```       - Not tracking users  
```UserIsRegular```    - Not tracking users  
```UserIsVIP```        - I don't think this exists either  
```UserIsSpecialityExcluded``` - MIU-specific  
```UserBitsLifeTimeAmount``` - Not tracking users  
```UserTotalStreamsWatched```  
```UserTotalAmountDonated```  
```UserTotalSubsGifted```  
```UserTotalSubsReceived```  
```UserTotalChatMessagesSent```  
```UserTotalTimesTagged```  
```UserTotalCommandsRun```  
```UserTotalMonthsSubbed```  
```UserModerationStrikes```  
```UserGameQueuePosition```  
```UserPatreonTier```  
```UserNotes```

TargetUser____ special identifiers are sent if the first word of a chat command is a recognised user name on AltStream

### HTTP server - for sending from MIU to AltStream

Currently there are four endpoints:  
http://localhost:41757/alt/chat - Send a chat message  
Method: Post  
Body: Message to send  

http://localhost:41757/alt/shoutout - Shoutout a user  
Method: Post  
Body: Username to Shoutout  

http://localhost:41757/alt/redeem - Mark redeem as fulfilled  
or http://localhost:41757/alt/redeem?refund=true  
Method: Put  
Body: ID of redeem to mark as fulfilled (or refunded)  

http://localhost:41757/fiu/quit - Quit the application  
Method: Get  

### Credits
Uses [AltStreamLib](https://github.com/MachaCeleste/AltStreamLib) by [MachaCeleste](https://altstream.online/machaceleste)  
Testing: [BeoWynn](https://altstream.online/beowynn)  
Give me a follow on [AltStream](https://altstream.online/LumKitty) or [Twitch](https://twitch.tv/LumKitty)

### Examples 
### !discord command that supports both Twitch and AltStream
<img width="818" height="1316" alt="image" src="https://github.com/user-attachments/assets/77e7fdec-e3e9-4930-a6e3-104c0d065cb3" />

### Start FoxedItUp with MixItUp
<img width="804" height="687" alt="image" src="https://github.com/user-attachments/assets/09a15268-a096-450a-89e1-815c0da40ec0" />

### Shutdown FoxedItUp when MixItUp exits
<img width="799" height="515" alt="image" src="https://github.com/user-attachments/assets/065318a4-2555-42ff-b37f-6fa9255be016" />




