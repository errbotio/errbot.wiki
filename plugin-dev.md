# Plugin Development

## Writing a simple plugin

Let say you want to make an helloWorld plugin.
Make a directory to host your new plugin and set in config.py 
```python
BOT_EXTRA_PLUGIN_DIR = '/home/path/to/plugin/root'
```
First define a class implementing BotPlugin with a method decorated by @botcmd as follow :

_helloWorld.py_
```python
from errbot.botplugin import BotPlugin
from errbot.jabberbot import botcmd

class HelloWorld(BotPlugin):
    @botcmd                               # this tag this method as a command
    def hello(self, mess, args):          # it will respond to !hello
        """ this command says hello """   # this will be the answer of !help hello
        return 'Hello World !'            # the bot will answer that
```
Then you need to put some metadescription in a .plug file.

_helloWorld.plug_
```
[Core]
Name = HelloWorld
Module = helloWorld
    
[Documentation]
Description = let's say hello !
```
Start the bot or restart it if it is already live with the command **!restart**.

Note : Module must match the name of the python module your main class is

That's it !
You can check if the plugin correctly load with the **!status** command.
Then you can check if the hello command is correctly bound with **!help**.
Then you can try it : **!hello**

If something goes wrong to can inspect the last lines of the log instantly with **!taillog**

## Sending a message asynchronously while computing a command

Often, with commands that takes long, you want to be able to send some feedback to the user that the command is progressing.
You can use the helper send to achieve that.

_plugin_example.py_
```python
    from errbot.botplugin import BotPlugin
    from errbot.jabberbot import botcmd

    class PluginExample(BotPlugin):
        @botcmd
        def long_compute(self, mess, args):
            self.send(mess.getFrom(), "/me is computing ... ", message_type=mess.getType())
            [...] # long processing
            return "Done !"
```

## Implementing a callback to listen to every messages in the chatrooms

You can add a specific callback that will be called on any message sent on the chatroom.
It is useful to react at specific keywords even the the bot is not called explicitely with the ! commands.

_plugin_example.py_
```python
from errbot.botplugin import BotPlugin
from errbot.jabberbot import botcmd

class PluginExample(BotPlugin):
    def callback_message(self, conn, mess):
        if mess.find('cookie'):
            self.send(mess.getFrom(), "What what somebody said cookie !?", message_type=mess.getType())
```

       