Err has a little webserver integrated that can bridge web notifications (webhooks) directly to your plugins.

As usual, here is a cookbook.

First you need to configure your webserver :
Do :
```
!config Webserver
```
And follow the instructions to configure it (listening IP, PORT, usual stuff).

Now all you need to do for a plugin of yours to listen to a specific URI is to add a @webhook decorator:

_plugin.py_
```python
from errbot.builtins.webserver import webhook
@webhook(r'/test/')
def test(self, incoming_request):
    logging.debug(repr(incoming_request))
    return "OK"
```

This will listen to POST requests on http://yourserver.com/test/, and return "OK" in the response body.

Note1: if you don't return or return None, the framework will assume an empty 200 response.

Note2: if the incoming request is of mimetype json, the framework will parse it and incoming_request will be the parsed json structure directly