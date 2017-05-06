# Scenario

Let's examine the scenario in which we have a WAF and we want to find a bypass for it's filter. However, we need this bypass to be a valid JavaScript payload that will be triggered in our in-scope Browser. In contrast with the previous example, this time, we want to find a payload that will also circumvent the existing Browser anti-XSS Filter.

This payload does not necessary need to follow the valid JavaScript syntax, it only needs to be correctly parsed and executed from our Browser (E.g, It may be triggered only in one browser such as IE), and it needs to not be escaped by the browser's anti-xss protection filter.

Our strategy is to use lightbulb in order to learn the model of what our Browser thinks as valid JavaScript and not an XSS attack, and the model of what the targeted WAF thinks as malicious JavaScript, and compare the models.

***

# Initiate the Browser Filter Handler that will perform Membership Requests to the in-scope Browser and will also trigger its anti-XSS protection filter each time to verify that the payloads are not being caught.

We create a "BrowserFilterHandler" that contains:

* The **Web Server listening port**, (WBPORT) which is the port that the control HTML page will be served.
* The **Web Sockets server listening port**, (WSPORT) which is the port that the Web Sockets server will listen for connections. It should be noted that the control HTML page uses the Web Sockets to receive payloads that will be tested in the browser, and returns the boolean result (Valid or Invalid).
* The **Host** that the above servers will be listening (HOST). This can be used to define a different host in the case we want to test in a VM.
* Whether we want the **inversed response** or not (BROWSERPARSE). In some cases we may want to create the opposite model using the received boolean variables.
* The **time to wait for JavaScript to be triggered** when testing a payload (DELAY). This may differs between browsers. 

So we create the handler and name it "my_query_handler_a". We can use this name to assign it to the algorithm later.

use BrowserFilterHandler as my_query_handler_a

```
define WSPORT 8000
define WBPORT 8080
define HOST localhost
define BROWSERPARSE True
define DELAY 50
```

We use the keyword "back" to return to main menu.

```
back
```

***

# Initiate the HTTP Handler that will perform Membership Requests to the targeted WAF

Suppose that we have the following installation of PHPIDS:

* PHPIDS 0.7.0: http://83.212.105.5/PHPIDS07/

We create an "HTTPHandler" that contains:

* **A signature** that indicates when the WAF blocks/rejects an input as malicious ("BLOCK") or a signature that indicates a possible bypass ("BYPASS"). This signature can be a string in the response.
* **The parameter name** ("PARAM") that will be used in the HTTP GET/POST request in order to provide a payload for testing.
* **The type of the HTTP requests** (POST/GET) that will be used ("REQUEST_TYPE")
* **The URL of the WAF** ("URL")
* **The rule that will be used as a seed** for learning the waf model ("RULE"). This is good to be one existing rule of the known WAF in order to speed up the model generation. However, it can also be an estimated approximation of the rule.

So we create an HTTPHandler and name this "my_query_handler_b". Using this name we can assign it in the SFADiff algorithm later.

```
use HTTPHandler as my_query_handler_b
```

We define the URL of the WAF location

```
define URL http://83.212.105.5/PHPIDS07/
```

We define the signature that indicates when the WAF blocks/rejects an input as malicious ("BLOCK"). In the current case, the signature is the word "impact" that appears in the WAF response.

```
define BLOCK impact
```

We use the keyword "back" to return to main menu.

```
back
```

## Initiate SFADiff algorithm instances, and provide the appropriate SEED files and the previously initiated HTTP and Browser Handlers

The next step, is to initiate the SFADiff algorithm. We need to instances that will run in parallel and learn the model for the Browser and the WAF.

So we create the first instance for the Browser and we name it "my_sfadiff_a". We can later initiate the algorithm with this name.

```
use SFADIFF as my_sfadiff_a
```

The following step is to define the file which will contain the seed for the algorithm. This is good to be one approximation of a valid JavaScript payload in order to speed up the model generation. 

```
define SEED_FILE {library}/regex/BROWSER/html_p_attribute.y
```

Then, we provide the previously created Browser Handler. This handler will be used every time the algorithm needs to perform a membership query to the Browser.

```
define HANDLER my_query_handler_a
```

Since we are only interested on finding a input that will be contained in the browser model and not in the WAF model, we set the "DFA1_MINUS_DFA2" variable to true. (In the case that we wanted just a fingerprint, this wouldn't be necessary).

```
define DFA1_MINUS_DFA2 True
```

We use the keyword "back" to return to main menu.

```
back
```

We do the same for the WAF and create another instance of the learning algorithm:

```
use SFADIFF as my_sfadiff_b
define SEED_FILE {library}/regex/BROWSER/html_p_attribute.y
define HANDLER my_query_handler_b
define DFA1_MINUS_DFA2 True
back
```

Finally, we start the two instances of the algorithm:

```
start my_sfadiff_a my_sfadiff_b
```
