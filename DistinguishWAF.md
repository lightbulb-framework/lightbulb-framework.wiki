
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