Initially, we import the custom API class. Furthermore, since we are using the custom API, we can either declare new or import the already existing handlers for the membership queries
```
from lightbulb.api.api import LightBulb
from lightbulb.core.utils.browserhandler import BrowserHandler
from lightbulb.core.utils.httphandler import HTTPHandler
```

We define the parameters for the SFAdiff modules and the handlers as a dictionary

```
configuration_A = {'TESTS_FILE_TYPE': None, 'ALPHABET': '32-57,58-64,65-126', 'SEED_FILE_TYPE': 'FLEX', 'TESTS_FILE': None,'DFA1_MINUS_DFA2': True, 'SAVE': False, 'HANDLER': None, 'SEED_FILE': '{library}/regex/BROWSER/html_p_attribute.y'}
configuration_B = {'TESTS_FILE_TYPE': None, 'ALPHABET': '32-57,58-64,65-126', 'SEED_FILE_TYPE': 'FLEX', 'TESTS_FILE': None,'DFA1_MINUS_DFA2': True, 'SAVE': False, 'HANDLER': None, 'SEED_FILE': '{library}/regex/BROWSER/html_p_attribute.y'}
handlerconfig_A = {'WSPORT': 8000,'WBPORT': 8080, 'BROWSERPARSE': True, 'DELAY': 50, 'HOST': 'localhost'}
handlerconfig_B = {'URL': 'http://127.0.0.1/~fishingspot/securitycheck/index.php', 'BLOCK':'Impact', 'REQUEST_TYPE':'GET','PARAM':'input','BYPASS':None, 'PROXY_SCHEME': None, 'PROXY_HOST': None, 'PROXY_PORT': None, 'PROXY_USERNAME': None, 'PROXY_PASSWORD': None,'USER_AGENT': "Mozilla/5.0", 'REFERER': "http://google.com"}
```

We initiate the algorithm and print the results

```
lightbulbapp = LightBulb()
stats = lightbulbapp.start_sfadiff_algorithm(
    configuration_A,
    configuration_B,
    handlerconfig_A,
    handlerconfig_B,
    BrowserHandler,
    HTTPHandler)

print stats
```