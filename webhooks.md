Err has a little webserver integrated that can bridge web notifications (webhooks) directly to your plugins.

As usual, here is a cookbook.

### Webserver configuration

First you need to configure your webserver :

Do :
```
!config Webserver
```
And follow the instructions to configure it (listening IP, PORT, usual stuff).

### A simple webhook (good for the straight "application/json" mimetype or flat content)

Now all you need to do for a plugin of yours to listen to a specific URI is to add a @webhook decorator:

_plugin.py_
```python
from errbot.builtins.webserver import webhook
@webhook
def test(self, incoming_request):
    logging.debug(repr(incoming_request))
    return "OK"
```

This will listen to POST requests on http://yourserver.com/test/, and return "OK" in the response body.

Note1: if you don't return or return None, the framework will assume an empty 200 response.

Note2: if the incoming request is of mimetype json, the framework will parse it and incoming_request will be the parsed json structure directly

### A webhook with a custom URI pattern 

_plugin.py_
```python
from errbot.builtins.webserver import webhook
@webhook(r'/custom_uri/.*/')
def test(self, incoming_request):
    logging.debug(repr(incoming_request))
    return "OK"
```
Same as above except that everything that matches the pattern of the regular expression r'/custom_uri/.*/' will callback your method.

### A webhook for form encoded posts (for example the "application/x-www-form-urlencoded" mimetype)

A good example is the github format that posts a form with a "payload" param.

It is still stupid simple to implement it, you just have to pass a form_param :

_github.py_
```python
from config import CHATROOM_PRESENCE
from errbot.botplugin import BotPlugin
from errbot.builtins.webserver import webhook

class Github(BotPlugin):
    @webhook(r'/github-notifs/', form_param = 'payload')
    def notification(self, payload):
        self.send(CHATROOM_PRESENCE[0], 'Commit on %s !' % payload['repository']['name'], message_type='groupchat')
```