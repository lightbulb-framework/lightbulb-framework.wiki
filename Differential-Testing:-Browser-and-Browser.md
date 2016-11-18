# Scenario

Let's examine the scenario in which we have two Browsers and we want to create a fingerprint that will allow us to distinguish them. This fingerprint will be a difference on the HTML/JavaScript language that they assume as valid. As a result,one browser will execute the discovered fingerprint while the other will ignore it.

***

## Initiate Browser Handlers that will perform Membership Requests to the in-scope Browsers

We create a "BROWSERHandler" that contains:

* The **Web Server listening port**, (WBPORT) which is the port that the control HTML page will be served.
* The **Web Sockets server listening port**, (WSPORT) which is the port that the Web Sockets server will listen for connections. It should be noted that the control HTML page uses the Web Sockets to receive payloads that will be tested in the browser, and returns the boolean result (Valid or Invalid).
* The **Host** that the above servers will be listening (HOST). This can be used to define a different host in the case we want to test in a VM.
* Whether we want the **inversed response** or not (BROWSERPARSE). In some cases we may want to create the opposite model using the received boolean variables.
* The **time to wait for JavaScript to be triggered** when testing a payload (DELAY). This may differs between browsers. 

So we create the handler and name it "my_query_handler_a" for the first browser and "my_query_handler_b" for the second. We can use this name to assign it to the algorithm later.

```
use BROWSERHandler as my_query_handler_a
define WSPORT 8001
define WBPORT 8081
define BROWSERPARSE True
define DELAY 150
define HOST localhost
back
use BROWSERHandler as my_query_handler_b
define WSPORT 8002
define WBPORT 8082
define BROWSERPARSE True
define DELAY 150
define HOST localhost
back
```

The DELAY is set to 150 in order to be able to test this on Firefox in a VM. For chrome, lower values can be used, such as 50.

***

## Initiate SFADiff algorithm instances, and provide the appropriate SEED files and the previously initiated Browser Handlers

The next step, is to initiate the SFADiff algorithm. We need to create two instances that will run in parallel and learn the model for the two Browsers.

So we create the instances and we name them "my_sfadiff_a" and "my_sfadiff_b". We can later initiate the algorithm with this name.
```
use SFADIFF as my_sfadiff_a
define SEED_FILE {library}/regex/BROWSER/html_img_attribute.y
define HANDLER my_query_handler_a
back
use SFADIFF as my_sfadiff_b
define SEED_FILE {library}/regex/BROWSER/html_img_attribute.y
define HANDLER my_query_handler_b
back
```

It should be noted, that we don't use the "DFA1_MINUS_DFA2" value, because we only need a difference, which can be valid to any of the models.

***

Then, we are ready to start the execution of the algorithm:

```
start my_sfadiff_a my_sfadiff_b
```

[![Differential Testing: Browser and Browser](https://j.gifs.com/lOD771.gif)](https://www.youtube.com/watch?v=QyOw_TziYaU)