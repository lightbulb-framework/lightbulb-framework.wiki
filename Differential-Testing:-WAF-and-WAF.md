# Scenario

Let's examine the scenario in which we have two WAFs and we want to create a fingerprint that will allow us to distinguish them. This fingerprint will be a difference on their ruleset (or even a potential bypass for one of them)

***

## Initiate HTTP Handlers that will perform Membership Requests to Known WAFs

Suppose that we have the following installations of known WAFs:

* PHPIDS 0.7.0: http://83.212.105.5/PHPIDS07/
* PHPIDS 0.6.5: http://83.212.105.5/PHPIDS065/

For each known WAF, we create an "HTTPHandler" that contains:

* **A signature** that indicates when the WAF blocks/rejects an input as malicious ("BLOCK") or a signature that indicates a possible bypass ("BYPASS"). This signature can be a string in the response.
* **The parameter name** ("PARAM") that will be used in the HTTP GET/POST request in order to provide a payload for testing.
* **The type of the HTTP requests** (POST/GET) that will be used ("REQUEST_TYPE")
* **The URL of the WAF** ("URL")
* T**he rule that will be used as a seed** for learning the waf model ("RULE"). This is good to be one existing rule of the known WAF in order to speed up the model generation. However, it can also be an estimated approximation of the rule.

So for the first WAF we create an HTTPHandler and name this "my_query_handler_a". Using this name we can assign it in the SFADiff algorithm later.

```
use HTTPHandler as my_query_handler_a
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

and for the second WAF we follow the same approach:

```
use HTTPHandler as my_query_handler_b
define URL http://83.212.105.5/PHPIDS065/
define BLOCK impact
back
```

***

## Initiate SFADiff algorithm instances, and provide the appropriate SEED files and the previously initiated HTTP Handlers

The next step, is to initiate the SFADiff algorithm. We need to instances that will run in parallel and learn the model for each WAF.

So we create the first instance for the first WAF and we name it "my_sfadiff_a". We can later initiate the algorithm with this name.

```
use SFADIFF as my_sfadiff_a
```

The following step is to define the file which will contain the seed for the algorithm. This is good to be one existing rule of the known WAF in order to speed up the model generation. However, it can also be an estimated approximation of the rule. In our case, we used the rule 12 of PHPIDS.

```
define SEED_FILE {library}/regex/PHPIDS070/12.y
```

Then, we provide the previously created HTTP Handler. This handler will be used every time the algorithm needs to perform a membership query to the WAF.

```
define HANDLER my_query_handler_a
```

We use the keyword "back" to return to main menu.

```
back
```

We do the same for the second WAF and create another instance of the learning algorithm:

```
use SFADIFF as my_sfadiff_b
define SEED_FILE {library}/regex/PHPIDS065/12.y
define HANDLER my_query_handler_b
back
```

Then, we are ready to start the execution of the algorithm:

```
start my_sfadiff_a my_sfadiff_b
```

[![Differential Testing: WAF and WAF](https://j.gifs.com/76W5BB.gif)](https://www.youtube.com/watch?v=37qKnQs6GJo)