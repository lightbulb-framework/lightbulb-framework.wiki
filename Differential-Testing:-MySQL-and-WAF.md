# Scenario

Let's examine the scenario in which we have a WAF and we want to find a bypass for it's filter. However, we need this bypass to be a valid SQL injection payload that will be triggered in the backend SQL database.  

Currently, lightbulb framework provides only a utility module for MySQL databases, so let's assume that the backend database is also MySQL. This payload does not necessary need to follow the valid SQL syntax, it only needs to be correctly parsed and executed from our backend database (E.g, It may be a non documented but accepted syntax by MySQL).

Our strategy is to use lightbulb in order to learn the model of what MySQL thinks as valid query, and the model of what the targeted WAF thinks as malicious SQL injection attack, and compare the models.

***

# Initiate the SQL Handler that will perform Membership Requests to the in-scope SQL database

We create a "SQLHandler" that contains:

* The **Database Server listening host**, (HOST) which is the host that the SQL connection will be made.
* The **Database Server listening port**, (PORT) which is the port that the SQL connection will be made.
* The **Database Username**, (USERNAME), which will be used to authenticate to the database.
* The **Database Password**, (PASSWORD), which will be used to authenticate to the database.
* The **Database Name**, (DATABASE), which will be used to select the testing database.
* The **query to be tested** (PREFIX_QUERY), which will be the expected query that we have found the sql injection but cannot find an payload to trigger. It does not need to have the correct values.

So we create the handler and name it "my_query_handler_a". We can use this name to assign it to the algorithm later.

use SQLHandler as my_query_handler_a

```
define HOST 127.0.0.1
define PORT 3306
define USERNAME root
define PASSWORD root
define DATABASE fuzzing
define PREFIX_QUERY 'SELECT id FROM a WHERE a = **;'
```

We use the keyword "back" to return to main menu.

```
back
```

***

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

