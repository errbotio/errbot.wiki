## Content
- [Tips before you get started](#tips_before_you_start)
- [Writing a simple plugin](#helloworld)
- [imports for versions [<v1.6.x]] (#deprecation)
- [Returning multiple responses](#yield)
- [Sending a message to a specific user or MUC](#send)
- [make err split the arguments for you [v1.2.1]](#split_args_with)
- [subcommands [v1.2.0]](#subcommands)
- [Version checking [v1.3.0]](#min_err_version)
- [Allow the admin to configure your plugin from the chat [v1.3.0] with an improvement [v1.4.1]](#configuration)
- [Start a poller [v1.4.0]](#poller)
- [Implementing a callback to listen to every messages in the chatrooms](#callback)
- [Serve HTML from your plugin with xhtml-im templating [v1.5.1]](xhtml-im-templating)
- [Webhooks [v1.6.0]](Webhooks)
- [Python version [v2.0.0]](#python)
- [Testing your plugin](#testing)

<a name="tips_before_you_start"></a>
## Tips before you get started
### Add a development directory in the plugin searchpath

Make a directory to host your new plugin or plugins and set it in config.py 
```python
BOT_EXTRA_PLUGIN_DIR = '/home/path/to/plugin/root'
```

### Start the bot in test mode (optional but it helps)

You can start the bot with the "-T" command line parameter.
It runs the bot in test mode, a kind of single user mode on pure console (no XMPP server involved here).

It will prompt you :
```
# err.py -T
[...]
INFO:Plugin activation done.
Talk to  me >> _
```
Then you can enter all the available commands and it will trust you as an admin.
Combine it with the debug mode of an IDE and you have a super snappy environment to try out and debug your code. 

### Use our plugin skeleton

We've written a [minimal plugin](https://github.com/zoni/err-skeleton) which shows the basic layout of a simple plugin. Save yourself some time by using this template as a starting point.

<a name="helloworld"></a>
## Writing a simple plugin

Let say you want to make an helloWorld plugin.
First define a class implementing BotPlugin with a method decorated by @botcmd as follow :

_helloWorld.py_
```python
from errbot import BotPlugin, botcmd # Note: if you use a version < 1.6.0 see below.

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

If something goes wrong to can inspect the last lines of the log instantly with **!log tail**

<a name="deprecation"></a>
## imports for versions [<v1.6.x]

For v1.0.0 to v1.5.1:

```python
from errbot.botplugin import BotPlugin
from errbot.jabberbot import botcmd
```
Actually those still work under 1.6.x but they will generate a deprecation warning.

<a name="yield"></a>
## Returning multiple responses [v2.0.0]

Often, with commands that take a long time to run, you may want to be able to send some feedback to the user that the command is progressing. Instead of using a single `return` statement you can use `yield` statements for every line of output you wish to send to the user.

For example, in the following example, the output will be "Going to sleep", followed by a 10 second wait, followed by "Waking up".

_plugin_example.py_
```python
    from errbot import BotPlugin, botcmd
    from time import sleep

    class PluginExample(BotPlugin):
        @botcmd
        def longcompute(self, mess, args):
            yield "Going to sleep"
            sleep(10)
            yield "Waking up"
```

<a name="send"></a>
## Sending a message to a specific user or MUC

Sometimes, you may wish to send a message to a specific user or a groupchat, for example from pollers or on webhook events. You can do this with `self.send()`:

```python
# To send to a user
self.send("user@host.tld/resource", "Boo! Bet you weren't expecting me, were you?", message_type="chat")
# Or to send to a MUC
self.send("conference.host.tld/room", "Boo! Bet you weren't expecting me, were you?", message_type="groupchat")
```

<a name="split_args_with"></a>
## make err split the arguments for you [v1.2.1]
With the split_args_with argument to botcmd, you can specify a delimiter of the arguments and it will give you an array of strings instead of a string

```python
    @botcmd(split_args_with=' ')
    def action(self, mess, args):
        # if you send it !action one two three
        # args will be ['one', 'two', 'three']
```

<a name="subcommands"></a>
## subcommands [v1.2.0]
If you put an _ in the name of the function, err will create for you a subcommand.
It is useful to categorize a feature

```python
    @botcmd
    def basket_add(self, mess, args):
        # it will respond to !basket add

    def basket_remove(self, mess, args):
        # it will respond to !basket remove
```
Note: for backward compatibility it will also answer to !basket_add and !basket_remove

<a name="min_err_version"></a>
## Version checking [v1.3.0]
You can enforce a minimal and maximal version of err if you know that your plugin won't be compatible outside the range.
You just have to define min_err_version and/or max_err_version as a property or field. Note: the version is inclusive.
It MUST be defined as a string with 3 numbers dotted like '1.3.0'

_plugin_example.py_
```python
from errbot import BotPlugin

class PluginExample(BotPlugin):
    min_err_version = '1.2.2'
    [...]
```

<a name="configuration"></a>
## Allow the admin to configure your plugin from the chat [v1.3.0]
Err can keep a simple python object for the configuration of your plugin.
I avoids asking for the admin to edit config.py, restart the bot...

In order to enable this feature, you need to give a configuration template (ie. a config example) by overriding the get_configuration_template method, for example a plugin requesting a dictionary with 2 entries in there.

_plugin_example.py_
```python
from errbot import BotPlugin

class PluginExample(BotPlugin):
    def get_configuration_template(self):
        return {'ID_TOKEN' : '00112233445566778899aabbccddeeff', 'USERNAME':'changeme'}
    
```
This is the minimal implementation.

Then from the admin you will be able to request the default template with !config PluginExample.
Then it will instruct you to do a !config PluginExample {'ID_TOKEN' : '00112233445566778899aabbccddeeff', 'USERNAME':'changeme'} with the real values in there.

You will be able to recall the config set with again: !config PluginExample

From within your code, your config will be in self.config

```python
    @botcmd
    def mycommand(self, mess, args):
        # oh I need my TOKEN !
        token = self.config['ID_TOKEN'] # <- Note: this is already a real python dict here
```

[new in v1.4.1]

Now the framework will do be default a strict check on structure and types or the config :
by default it will do only a BASIC check. You need to override it if you want to do more complex checks.
it will be called before the configure callback. Note if the config_template is None, it will never be called

It means recusively:
1. in case of a dictionary, it will check if all the entries and from the same type are there and not more
2. in case of an array or tuple, it will assume array members of the same type of first element of the template (no mix typed is supported)

If you need a more complex validation you need to override check_configuration :
```python
def check_configuration(self, configuration):
    # ... and here check the configuration as in v1.3.0 for the configure (see below)
    # if you encounter a validation error you need to throw a errbot.util.ValidationException).
```

[otherwise if you are still on v1.3.0 you need to do that....]

But be careful, you might want to be more defensive towards the user input to be sure the plugin will run with it.
For that, override the method configure.
Note: if you have no configuration set yet, it will pass you None as parameter, you code has to take care of this case.
Note 2: Don't forget to call super otherwise the framework will not store it.

For example : 

_plugin_example.py_
```python
from errbot import BotPlugin

class PluginExample(BotPlugin):
    def configure(self, configuration):
        if configuration: # if it is not configured ignore
            if type(configuration) != dict:
                raise Exception('Wrong configuration type')
            if not configuration.has_key('ID_TOKEN') or not configuration.has_key('USERNAME'):
                raise Exception('Wrong configuration type, it should contain ID_TOKEN and USERNAME')
            if len(configuration) > 2:
                raise Exception('What else did you try to insert in my config ?')
        super(PluginExample, self).configure(configuration)
```

<a name="callback"></a>
## Implementing a callback to listen to every messages in the chatrooms

You can add a specific callback that will be called on any message sent on the chatroom.
It is useful to react at specific keywords even the the bot is not called explicitely with the ! commands.

_plugin_example.py_
```python
from errbot import BotPlugin

class PluginExample(BotPlugin):
    def callback_message(self, conn, mess):
        if mess.getBody().find('cookie') != -1:
            self.send(mess.getFrom(), "What what somebody said cookie !?", message_type=mess.getType())
```
_Note: Up to and including version 1.6.7, Err suffered from a [bug](https://github.com/gbin/err/issues/98) where this could cause an infinite loop when called from within a MUC_

<a name="poller"></a>
## Make the bot poll for a specific function [v1.4.0]

Simply register your polling function at activation time:

_plugin_example.py_
```python
from errbot import BotPlugin
import logging

class PluginExample(BotPlugin):
    def my_callback(self):
        logging.debug('I am called every minute')

    def activate(self):
        super(PluginExample, self).activate()
        self.start_poller(60, self.my_callback)
```

This is the simplest case. See Botplugin for added parameters, starting several pollers, stopping pollers etc ...

<a name="python"></a>

## Specify the python compatibility of a plugin [v2.0.0]

Since v2.0.0 Err is Python 3 compatible so you need to be able to specify on which version of python your plugin can run for forward and backward compatibility.

In your .plug file you need to add a section Python with the entry Version in it like this :
```ini
[Core]
Name = HelloWorld
Module = helloWorld
    
[Documentation]
Description = let's say hello !

[Python]
Version = 2
```

The value of Version can be :
- **2** for Python 2 only plugin
- **2+** for Python 2 and 3 plugin
- **3** for Python 3 plugin

It is highly recommended to make your plugin compatible with 2 and 3 during the transition. You can use the tool <a href="https://pypi.python.org/pypi/six/">Six</a> to help you do that.

<a name="testing"></a>
## Testing your plugin

Just as Err has tests that validates that it behaves correctly so should your plugin. Err is tested using Python's ``unittest`` module and because we already provide some utilities for that we highly advise you to use ``unittest`` too.

We're going to write a simple plugin named ``myplugin.py`` with a ``MyPlugin`` class. It's tests will be stored in ``test_myplugin.py`` in the same directory.

### Interacting with the bot
Lets go for an example, *myplugin.py*:

```python
from errbot import BotPlugin, botcmd

class MyPlugin(BotPlugin):
    @botcmd
    def mycommand(self, message, args):
        return "This is my awesome command"

```

This does absolutely nothing shocking, but how do you test it? We need to interact with the bot somehow, send it ``!command`` and validate the reply. Fortunatly Err provides some help.

Our test, *test_myplugin.py*:

```python
import os
from errbot.backends.test import FullStackTest, pushMessage, popMessage

class MyPluginTests(FullStackTest):
    def setUp(self):
        me = os.path.dirname(os.path.realpath(os.path.abspath(__file__)))
        # Adding /la/bla to path is needed because of the path mangling
        # FullStackTest does on extra_test_file.
        plugin_dir = os.path.join(me, 'la', 'bla')
        super(MyPluginTests, self).setUp(extra_test_file=plugin_dir)

    def test_command(self):
        pushMessage('!command')
        self.assertIn('This is my awesome command', popMessage())
```

Lets walk through this line for line. First of all, we import ``FullStackTest``, ``pushMessage`` and ``popMessage`` from the backends tests, there allow us to spin up a bot for testing purposes and interact with the message queue.

Then we define our own test class subclassing from FullStackTest so we get a bot. We define our own ``setUp()`` method because we need to pass the current directory we're executing from to ``FullStackTest`` so that it knows to add that directory to the bot's plugin path.

After that we define our first ``test_``method which simply sends a command to the bot using ``pushMessage()`` and then asserts that the response we expect, ``This is my awesome command`` is in the message we receive from the bot which we get by calling ``popMessage()``.

### Helper methods
Often enough you'll have methods in your plugins that do things for you that are not decorated with ``@botcmd`` since the user never calls out to these methods directly.

Such helper methods can be either instance methods, methods that take ``self`` as the first argument becaus they need access to data stored on the bot or class or static methods, decorated with either ``@classmethod`` or ``@staticmethod``.

```python
class MyPlugin(BotPlugin):
    @botcmd
    def mycommand(self, message, args):
        return mycommand_helper()

    @staticmethod
    def mycommand_helper():
        return "This is my awesome command"
```

The ``mycommand_helper`` method does not need any information stored on the bot whatsoever or any other bot state, it can function standalone but it makes sense organisation-wise to have it be a member of the ``MyPlugin`` class.

Such methods can be tested very easily, without needing a bot:

```python
import unittest
import myplugin

class MyPluginTests(unittest.TestCase):

    def test_mycommand_helper(self):
        expected = "This is my awesome command"
        result = myplugin.MyPlugin.mycommand_helper()
        self.assertEqual(result, expected)
```

Here we simply import ``myplugin`` and since it's a ``@staticmethod`` we can directly access it through ``myplugin.MyPlugin.method()``.

Sometimes however a helper method needs information stored on the bot or manipulate some of that so you declare an instance method instead:

```python
class MyPlugin(BotPlugin):
    @botcmd
    def mycommand(self, message, args):
        return mycommand_helper()

    def mycommand_helper(self):
        return "This is my awesome command"
```

Now what? We can't access the method directly anymore because we need an instance of the bot and the plugin and we can't just send ``!mycommand_helper`` to the bot, it's not a bot command (and if it were it would be ``!mycommand helper`` anyway).

What we need now is get access to the instance of our plugin itself. Fortunately for us, there's a method that can help us do just that.

```python
import os
from errbot.backends.test import FullStackTest
from errbot import plugin_manager

class MyPluginTests(FullStackTest):
    def setUp(self):
        me = os.path.dirname(os.path.realpath(os.path.abspath(__file__)))
        # Adding /la/bla to path is needed because of the path mangling
        # FullStackTest does on extra_test_file.
        plugin_dir = os.path.join(me, 'la', 'bla')
        # Call our parent's setUp() method but pass our directory to
        # extra_test_file so our plugin is loaded.
        super(MyPluginTests, self).setUp(extra_test_file=plugin_dir)

    def test_mycommand_helper(self):
        plugin = plugin_manager.get_plugin_obj_by_name('MyPlugin')
        expected = "This is my awesome command"
        result = plugin.mycommand_helper()
        self.assertEqual(result, expected)
```

There we go, we first grab out plugin thanks to a helper method on ``plugin_manager`` and then simply execute the method and compare what we get with what we expect. You can also access ``@classmethod`` or ``@staticmethod`` methods this way, you just don't have to.

### Pattern
It's a good idea to split up your plugin in two types of methods, those that directly interact with the user and those that do extra stuff you need.

If you do this the ``@botcmd`` methods should only concern themselves with giving output back to the user and calling different other functions it needs in order to fulfill the user's request.

Try to keep as many helper methods simple, there's nothing wrong with having an extra helper or two to avoid having to nest fifteen if-statements. It becomes more legible, easier to maintain and easier to test.

If you can, try to make your helper methods ``@staticmethod`` decorated functions, it's easier to test and you don't need a full running bot for those tests.

### All together now

*myplugin.py*:

```python
from errbot import BotPlugin, botcmd

class MyPlugin(BotPlugin):
    @botcmd
    def mycommand(self, message, args):
        return mycommand_helper()

    @botcmd
    def mycommand_another(self, message, args):
        return mycommand_another_helper()
    
    @staticmethod
    def mycommand_helper();
        return "This is my awesome command"

    def mycommand_another_helper(self);
        return "This is another awesome command"
```

*test_myplugin.py*:

```python
import os
import unittest
import myplugin
from errbot.backends.test import FullStackTest, pushMessage, popMessage
from errbot import plugin_manager

class MyPluginBotTests(FullStackTest):
    def setUp(self):
        me = os.path.dirname(os.path.realpath(os.path.abspath(__file__)))
        # Adding /la/bla to path is needed because of the path mangling
        # FullStackTest does on extra_test_file.
        plugin_dir = os.path.join(me, 'la', 'bla')
        super(MyPluginBotTests, self).setUp(extra_test_file=plugin_dir)

    def test_mycommand(self):
        pushMessage('!command')
        self.assertIn('This is my awesome command', popMessage())

    def test_mycommand_another(self):
        pushMessage('!command another')
        self.assertIn('This is another awesome command', popMessage())


class MyPluginStaticMethodTests(unittest.TestCase):

    def test_mycommand_helper(self):
        expected = "This is my awesome command"
        result = myplugin.MyPlugin.mycommand_helper()
        self.assertEqual(result, expected)


class MyPluginInstanceMethodTests(FullStackTest):
    def setUp(self):
        me = os.path.dirname(os.path.realpath(os.path.abspath(__file__)))
        # Adding /la/bla to path is needed because of the path mangling
        # FullStackTest does on extra_test_file.
        plugin_dir = os.path.join(me, 'la', 'bla')
        # Call our parent's setUp() method but pass our directory to
        # extra_test_file so our plugin is loaded.
        super(MyPluginInstanceMethodTests, self).setUp(extra_test_file=plugin_dir)

    def test_mycommand_another_helper(self):
        plugin = plugin_manager.get_plugin_obj_by_name('MyPlugin')
        expected = "This is another awesome command"
        result = plugin.mycommand_another_helper()
        self.assertEqual(result, expected)

if __name__ == '__main__':
        unittest.main()
```

You can now simply run ``python test_myplugin.py`` to execute the tests.

### PEP-8 and code coverage

If you feel like it you can also add syntax checkers like ``pep8`` into the mix to validate your code behaves to certain stylistic best practices set out in PEP-8.

First, install pep8: ``pip install pep8``

Then, add this to your ``test_myplugin.py``:

```python
import pep8

class TestCodeFormat(unittest.TestCase):
    """Test suite that validates our code adheres to certain standards."""

    def test_pep8_conformance(self):
        """Test that we conform to PEP8."""
        pep8style = pep8.StyleGuide(quiet=True)
        result = pep8style.check_files(['myplugin.py', 'test_myplugin.py'])
        self.assertEqual(result.total_errors, 0,
                         "Found code style errors (and warnings).")
```

You also want to know how well your tests cover you code. 

To that end, install coverage: ``pip install coverage`` and then run your tests like this: ``coverage run --source=myplugin.py test_myplugin.py``.

You can now have a look at coverage statistics through ``coverage report`` 
```
Name        Stmts   Miss  Cover
-------------------------------
myplugin      49      0   100%
```

It's also possible to generate an HTML report with ``coverage html`` and open the resulting ``htmlcov/index.html``.

### Travis and Coveralls
Last but not least, you can run your tests on [Travis-CI](https://travis-ci.org) so when you update code or others submit pull requests the tests will automatically run confirming everything still works.

In order to do that you'll need a ``.travis.yml`` similar to this:

```
language: python
python:
  - 3.3
install:
  - pip install -q yapsy==1.10.2-pythons2n3 err==2.0.0rc2 --use-mirrors --use-wheel
  - pip install -q pep8 coverage coveralls --use-mirrors --use-wheel
script:
  - coverage run --source=myplugin.py test_myplugin.py
after_success:
  - coveralls
notifications:
  email: false
```

Most of it is self-explanatory except perhaps the ``after_success``. The author of this plugin uses [Coveralls.io](https://coveralls.io) to keep track of code coverage so after a successful build we call out to coveralls and upload the statistics. It's for this reason that we ``pip install [..] coveralls [..]`` in the ``.travis.yml``.

Also note the that we're force installing a specific Yapsy version. This is needed because Yapsy's choice to append ``-python2n3`` causes newer versions of pip to consider it a pre-release thus refusing it to install if not explicitly asked to. Unfortunately the previous stable of Yapsy on 1.9.x which pip would pick is not Python 3 compatible.

The ``-q`` flag causes pip to be a lot more quiet and ``-use-wheel`` will cause pip to use wheels if available, speeding up your builds if you happen to depend on something that builds a C-extension.

Both Travis-CI and Coveralls easily integrate with Github hosted code.