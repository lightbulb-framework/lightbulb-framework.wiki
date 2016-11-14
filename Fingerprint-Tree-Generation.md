# Scenario

Let's examine the scenario in which we have a list of known Web Application Firewalls, and one unknown (black-box). 

Our target is to identify which of these know WAFs matches the unknown WAF.

***

## List of Known WAFs

Suppose that we have the following installations of known WAFs:

* Expose: http://83.212.105.5/expose/
* PHPIDS 0.7.0: http://83.212.105.5/PHPIDS07/
* PHPIDS 0.6.5: http://83.212.105.5/PHPIDS065/
* PHPIDS 0.6.4: http://83.212.105.5/PHPIDS064/
* PHPIDS 0.6.3: http://83.212.105.5/PHPIDS063/
* PHPIDS 0.5.0: http://83.212.105.5/PHPIDS05/
* PHPIDS 0.4.0: http://83.212.105.5/PHPIDS04/
* ModSecurity CRS: https://byteharbor.com/lab/MODSEC300/
* WebCastellum 1.8.4: http://byteharbor.com:8080/miniapp/

We create a file named "waf_conf1.json" (Already exists in library) with the following format:

For each known WAF, we provide:
* **A signature** that indicates when the WAF blocks/rejects an input as malicious ("BLOCK") or a signature that indicates a possible bypass ("BYPASS"). This signature can be a string in the response.
* **The parameter name** ("PARAM") that will be used in the HTTP GET/POST request in order to provide a payload for testing.
* **The type of the HTTP requests** (POST/GET) that will be used ("REQUEST_TYPE")
* **The URL of the WAF** ("URL")
* T**he rule that will be used as a seed** for learning the waf model ("RULE"). This is good to be one existing rule of the known WAF in order to speed up the model generation. However, it can also be an estimated approximation of the rule.

At the end, the file will look like the following:

```
{
    "1": {
        "data": {
            "BLOCK": "impact", 
            "PARAM": "test",
            "BYPASS": "", 
            "REQUEST_TYPE": "GET",
            "RULE": "{library}/regex/EXPOSE240",
            "URL": "http://83.212.105.5/expose/"
        }, 
        "name": "Expose 2.4.0"
    }, 
    "2": {
        "data": {
            "BLOCK": "impact", 
            "PARAM": "test",
            "BYPASS": "", 
            "REQUEST_TYPE": "GET", 
            "RULE": "{library}/regex/PHPIDS070",
            "URL": "http://83.212.105.5/PHPIDS07/"
        }, 
        "name": "PHPIDS 0.7.0"
    },
    "3": {
        "data": {
            "BLOCK": "impact", 
            "PARAM": "test",
            "BYPASS": "", 
            "REQUEST_TYPE": "GET", 
            "RULE": "{library}/regex/PHPIDS065",
            "URL": "http://83.212.105.5/PHPIDS065/"
        }, 
        "name": "PHPIDS 0.6.5"
    },
    "4": {
        "data": {
            "BLOCK": "impact", 
            "PARAM": "test",
            "BYPASS": "", 
            "REQUEST_TYPE": "GET", 
            "RULE": "{library}/regex/PHPIDS064",
            "URL": "http://83.212.105.5/PHPIDS064/"
        }, 
        "name": "PHPIDS 0.6.4"
    }, 
    "5": {
        "data": {
            "BLOCK": "impact", 
            "PARAM": "test",
            "BYPASS": "", 
            "REQUEST_TYPE": "GET", 
            "RULE": "{library}/regex/PHPIDS063",
            "URL": "http://83.212.105.5/PHPIDS063/"
        }, 
        "name": "PHPIDS 0.6.3"
    },  
    "6": {
        "data": {
            "BLOCK": "impact", 
            "PARAM": "test",
            "BYPASS": "", 
            "REQUEST_TYPE": "GET", 
            "RULE": "{library}/regex/PHPIDS050",
            "URL": "http://83.212.105.5/PHPIDS05/"
        }, 
        "name": "PHPIDS 0.5.0"
    }, 
    "7": {
        "data": {
            "BLOCK": "impact", 
            "PARAM": "test",
            "BYPASS": "", 
            "REQUEST_TYPE": "GET", 
            "RULE": "{library}/regex/PHPIDS040",
            "URL": "http://83.212.105.5/PHPIDS04/"
        }, 
        "name": "PHPIDS 0.4.0"
    }, 
    "8": {
        "data": {
            "BLOCK": "permission", 
            "PARAM": "lala", 
            "BYPASS": "", 
            "REQUEST_TYPE": "GET", 
            "RULE": "{library}/regex/MODSECCURRENT",
            "URL": "https://byteharbor.com/lab/MODSEC300/"
        }, 
        "name": "ModSecurity Latest"
    },
    "9": {
        "data": {
            "BLOCK": "", 
            "PARAM": "test",
            "BYPASS": "Popups", 
            "REQUEST_TYPE": "GET", 
            "RULE": "{library}/regex/WEBCASTELLUM183",
            "URL": "http://byteharbor.com:8080/miniapp/"
        }, 
        "name": "WebCastellum 1.8.4"
    }
}
```
This file already exists in the library and can be used by providing the following path "{library}/configs/waf_conf1.json"

***

## Fingerprint Tree Generation 

In order to start the fingerprint tree generation we have to select the module with the following command:

```
use gen_waf_tree
```

Then we have to define as input the previously created configuration file, that contains our knowledge about known WAFs:

```
define FILE_IN  {library}/configs/waf_conf1.json
```

We also have to define as output the file that the fingerprint tree will be saved:

```
define FILE_OUT /tmp/waf_tree.json
```

Finally, we can initiate the algorithm:

```
start
```

[![Fingerprint Tree Generation](https://j.gifs.com/El6j1m.gif)](https://www.youtube.com/watch?v=W9ql0frowLU)

***

## Fingerprint Tree Verification

We can verify that our generated tree is correct, following a similar approach. Initially, we select the appropriate module:

```
use verify_waf_tree
```

Then we provided the previously generated fingerprint tree:

```
define FILE  {library}/trees/waf_tree1.json
```

We also provide our knowledge about the known WAFs, by giving the file that we created previously:

```
define WAFCONF  {library}/configs/waf_conf1.json
```

Then, we can initiate the algorithm:

```
start
```

[![Verify Tree](https://j.gifs.com/JZ7BKg.gif)](https://youtu.be/eN2Zcr6dwFQ)

***

## Identifying a WAF (black-box)

We select the module that performs the black-box WAF identification from the available ones:

```
use distinguish_waf
```

Then, We define the location for the fingerprint tree, which was previously generated and will be use for the WAF identification:

```
define FILE  {library}/trees/waf_tree1.json
```

For the blackbox WAF, we provide again the same information. It is absolutely necessary to provide at least the URL and the signature that indicates when the WAF blocks/rejects an input as malicious ("BLOCK") or allows a possible bypass ("BYPASS"). 

```
define URL http://83.212.105.5/expose/
define BLOCK impact
```

Finally, we start the algorithm:

```
start
```

[![Distinguish a WAF](https://j.gifs.com/g5Q0Dk.gif)](https://youtu.be/tYy7ZTv_Q-A)