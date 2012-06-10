## be admin

In order to administrate the bot, you need to add you JID to the config.py as Bot Administrator:

_config.py_
```python
# [...]
BOT_ADMINS = ('gbin@somewhere.com',)
# [...]
```
Note : for hipchat you will need to find you real JID like : 
```python
# [...]
BOT_ADMINS = ('14748_54169@chat.hipchat.com',)
# [...]
```
It is a list so you can elect several persons to be admin i.e 
```python
BOT_ADMINS = ('14748_54169@chat.hipchat.com','23423_25673@chat.hipchat.com')
```

## Startup the bot in daemon mode

an err.sh helper is there as a base for you to implement a simple daemon.
The principle is that it detach the process and loops when the bot restart.
It is made so when the bot requires a refresh, it will automatically restart (typically when you update the bot or uninstall a plugin, the installations can be done in hot mode)

## Contact one 2 one the bot

Invite the bot in your roster, it should accept you instantly.
then you can start to query the bot with for example *!status* that will give you the list of active plugins.

```
I am alive with those plugins :
         ChatRoom
         PollBot
```

## Querying the repos

A repo is a package that contains one or several plugins. it is referenced by an url pointing to the update location. You can get the list of repos with *!repos*

```
Current plugins repos : 
    err-pollbot     -> git@github.com:gbin/err-pollbot.git
```

## Installing a new repo

You can install a repo by specifying for example a git url to the command **!install** like :

```
!install git@github.com:gbin/err-weatherbot.git
```

The bot will answer something like :
```
    A new plugin repository named err-weatherbot has been installed correctly from 
    git@github.com:gbin/err-weatherbot.git. Refreshing the plugins commands...
    Plugin reload done.
```

You can then check if the repo is correctly set with **!repos** again :
```
Current plugins repos : 
    err-weatherbot  -> git@github.com:gbin/err-weatherbot.git
    err-pollbot     -> git@github.com:gbin/err-pollbot.git
```

You can check the plugins installed with **!status** :
```
I am alive with those plugins :
    ChatRoom
    PollBot
    WeatherBot
```

Now the new command should appear in **!help**.

## Uninstalling a repo

Just **!uninstall** and the name of the repo as given by **!repos**. (be careful: I talk about repos, not plugin names !)

```
!uninstall err-weatherbot
```

Upgrade the core and plugins
----------------------------
The command **!upgrade** can upgrade either the core, specific plugins or everything at the same.
I will use git to update and restart if necessary.

Disable / Reenable temporarily a plugin
---------------------------------------
You can use **!unload** to unload (disable without uninstalling) a plugin
The reverse command is **!load**.
Be careful those commands take a plugin symbolic name as parameter.