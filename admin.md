Administrate the Bot
====================



In order to administrate the bot, you need to add you JID to the config.py as Bot Administrator:

config.py
::
    [...]
    BOT_ADMINS = ('gbin@somewhere.com',)
    [...]

Note : for hipchat you will need to find you real JID like : 
::
    [...]
    BOT_ADMINS = ('14748_54169@chat.hipchat.com',)
    [...]

It is a list so you can elect several persons to be admin i.e ('14748_54169@chat.hipchat.com','23423_25673@chat.hipchat.com')
 