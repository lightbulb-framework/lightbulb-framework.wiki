The modules of lightbulb, are the ready-to-use instances of the lightbulb framework. This means that you don't have to setup core module and a utility module in order to perform an operation. These modules also can perform more complex operations, such as WAF identification, or generating a WAF distinguishing tree. However, the provided modules may be a little restrictive and may not fit to your needs.

Typing the keyword "modules" will list the available modules.

```
(lightbulb) modules

Avaliable Modules:
+----------------------+-----------------------------------------------------------------------------------------+
| Name                 | Value                                                                                   |
+----------------------+-----------------------------------------------------------------------------------------+
| difftest_browser_waf | Generates a large number of mutations in an input string and tests browser and WAF      |
| distinguish_waf      | Identifies a WAF filter using a distinguish tree                                        |
| gen_waf_tree         | Generates a distinguish tree for a list of WAF filters                                  |
| models_op            | Perform automata operations on learned models or flex files                             |
| test_browser         | Learns a Browser parser using a file containing regular expressions or grammar as input |
| verify_waf_tree      | Verifies a distinguish tree for a list of WAF filters                                   |
+----------------------+-----------------------------------------------------------------------------------------+
```

Using the keyword "info" you can obtain more information on the available modules:

```