# Scenario

Let's examine the scenario in which we have a WAF and we want to find a bypass for it's filter. We want to test a large number of potential XSS or SQL attack vectors. Brute-forcing all the possible vectors is not efficient, since the amount of the potential payloads and their combinations is huge. Ordinary fuzzing will not help, since this is a blackbox test and we have no idea about the coverage in the targeted WAF or Filter. We choose to use the GOFA algorithm and perform learning of the targeted WAF model.

In this scenario, our attack payloads are defined as grammar in the following simple form. 

```
S: A main
main: query_exp
query_exp: groupby_exp | order_exp | limit_exp | procedure_exp | into_exp | for_exp | lock_exp | ; select_exp | union_exp | join_exp
groupby_exp: GROUP BY column_ref ascdesc_exp
order_exp: ORDER BY column_ref ascdesc_exp
limit_exp: LIMIT intnum
into_exp: INTO output_exp intnum
procedure_exp: PROCEDURE name ( literal )
literal: string | intnum
select_exp: SELECT name
union_exp: UNION select_exp
ascdesc_exp: ASC | DESC
column_ref: name
join_exp: JOIN name ON name
for_exp: FOR UPDATE
lock_exp: LOCK IN SHARE MODE
output_exp: OUTFILE | DUMPFILE
string: name
intnum: 1
name: A

```

Furthermore, we exploit the availability of open-source SQL grammars and use them as inputs

***

# Initiate the HTTP Handler that will perform Membership Requests to the targeted WAF

Suppose that we have the following installation of PHPIDS:

* PHPIDS 0.7.0: http://83.212.105.5/PHPIDS07/

We create an "HTTPHandler" that contains:

* **A signature** that indicates when the WAF blocks/rejects an input as malicious ("BLOCK") or a signature that indicates a possible bypass ("BYPASS"). This signature can be a string in the response.
* **The parameter name** ("PARAM") that will be used in the HTTP GET/POST request in order to provide a payload for testing.
* **The type of the HTTP requests** (POST/GET) that will be used ("REQUEST_TYPE")
* **The URL of the WAF** ("URL")
So we create an HTTPHandler and name this "my_query_handler". Using this name we can assign it in the GOFA algorithm later.

```
use HTTPHandler as my_query_handler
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

## Initiate GOFA algorithm instance, and provide the appropriate TEST files and the previously initiated HTTP Handler.

So we create an instance for the GOFA algorithm and we name it "my_gofa". We can later initiate the algorithm with this name.

```
use GOFA as my_gofa
```

The following step is to define the file which will contain the tests for the algorithm. This must be contain valid JavaScript or SQL payloads in order to produce correct results: 

```
define TESTS_FILE   {library}/grammars/query_sql.y
define TESTS_FILE_TYPE GRAMMAR
```

Then, we provide the previously created HTTP Handler. This handler will be used every time the algorithm needs to perform a membership query to the WAF or Filter.

```
define HANDLER my_query_handler
```

We use the keyword "back" to return to main menu.

```
back
```

Finally, we start the instance of the algorithm:

```
start my_gofa
```

***