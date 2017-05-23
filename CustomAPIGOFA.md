Initially, we import the custom API class. Furthermore, since we are using the custom API, we can either declare new or import the already existing handlers for the membership queries
```
from lightbulb.api.api import LightBulb
from lightbulb.core.utils.httphandler import HTTPHandler
```

We define the parameters for the GOFA module and the handler as a dictionary

```
configuration = {'TESTS_FILE_TYPE': 'FLEX', 'ALPHABET': '32-57,58-64,65-126', 'SEED_FILE_TYPE': None, 'TESTS_FILE': '{library}/regex/BROWSER/html_p_attribute.y','DFA1_MINUS_DFA2': False, 'SAVE': False, 'HANDLER': None, 'SEED_FILE': None}
handlerconfig = {'URL': 'http://127.0.0.1/~fishingspot/securitycheck/index.php', 'BLOCK':'Impact', 'REQUEST_TYPE':'GET','PARAM':'input','BYPASS':None, 'PROXY_SCHEME': None, 'PROXY_HOST': None, 'PROXY_PORT': None, 'PROXY_USERNAME': None, 'PROXY_PASSWORD': None,'USER_AGENT': "Mozilla/5.0", 'REFERER': "http://google.com"}
```

We initiate the algorithm and print the results

```
lightbulbapp = LightBulb()
stats = lightbulbapp.start_gofa_algorithm(
    configuration,
    HTTPHandler,
    handlerconfig)

print stats
```