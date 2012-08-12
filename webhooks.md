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
    return "OK"
```

This will listen to POST request on http://yourserver.com/test/, and return "OK" in the response body
