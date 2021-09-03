## Meeting notes, 03.09.2021
Present: Jens, Adrien (took these minutes)

***

__Agreed to__
* create our own "app" opensuse account for acessing username + passwd services and let us tell the heroes about it (Jens is gonna include that in the email, see below)
* have Jens deploy a stripped-down version of Nemesis as a distinct Telegram bot, to demo the API
* determine the division of labour between the API and the "main/ official" consumer of the API (e.g. the rewritten Nemesis bot) hosted in a separate openSUSE repository)


***

__Assigned these tasks__

Jens:
* will send an email to admin-o-o and request access to the ipsilon oauth2 server
    *  the goal is to have the user do the entire auth flow against opensuse infra so that we can just get a session token for our own purposes (= identify it as a unique, logged in, openSUSE user)
     * the user should have the least steps possible to do themselves
     * Access to the openSUSE email server for sending notifications
* is going to set up something on Azure
* is going to deploy a stripped-down version of Nemesis under a different Telegram bot to demo the API's modules
* is gonna add Ad to Nemesis Admin

Adrien:
* will create a separate redis instance for "testing in production"
* will share some resources about creating docker images with Jens

***

__Things to follow up on__

Jen's _Nemesis_ bot will need to be rewritten async; some of its most useful features:
* admin commands
* afk responder
* anti-flood
* export app settings in GDPR-compliant manner
* ban (wrapper around Telegram ban interface + extension to "global banlist")
* filters (censorship or search)
* user permissions by default: download stickers as png, chat info (can be disabled)
* google translate
* customize bot replies to a different language
* (perhaps rewrite on recent bot API) cherry-picking message types
* (perhaps rewrite on recent bot API) chat log
* query users/chats/
* purge all user data from the bot's db
* markdown helper
* stats
* utility for deleting batches of messages
* mute (just like ban interface)
* make a replied-to-message #-queryable
* reporting via private message proxied by the bot
* reputation (+/- votes)
* rss (inject RSS feed into chat)
* rules helper
* discovers / saves new users when they send messages
* broadcast
* warnings
* welcome (greetings / byebyes / CAPTCHA)
* whisper