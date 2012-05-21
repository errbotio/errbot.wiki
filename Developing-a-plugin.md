Writing a simple plugin
-----------------------

Let say you want to make an helloWorld plugin.
Create those files in the "builtins" directory for a quick try,  I will explain below how to correctly package and/or distribute your plugin.

First define a class implementing BotPlugin with a method decorated by @botcmd as follow :

helloWorld.py
::
    from botplugin import BotPlugin
    from jabberbot import botcmd

    class HelloWorld(BotPlugin):
        @botcmd
        def hello(self, mess, args):
            """ this command says hello """
            return 'Hello World !'

Then you need to put some metadescription in a .plug file.

helloWorld.plug
::
    [Core]
    Name = HelloWorld
    Module = helloWorld

    [Documentation]
    Description = let's say hello !

Start/restart the bot with the command !restart if it has been started with the shell script helper.

That's it !
You can check if the plugin correctly load with the !status command.
Then you can check if the hello command is correcly bound with !help.
Then you can try it : !hello
