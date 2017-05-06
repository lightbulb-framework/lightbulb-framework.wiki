# Using the library thought interactive CLIFF interface:

First move to library:

```
(lightbulb) library
```

Then list the available modules:

```
(lightbulb) modules
+-------------------+---------------------------------------+--------+
| Name              | Value                                 | Type   |
+-------------------+---------------------------------------+--------+
| configs           | Folder containing WAF configurations  | Folder |
| grammars          | Folder containing grammars            | Folder |
| regex             | Folder containing regular expressions | Folder |
| trees             | Folder containing distinguish trees   | Folder |
| my_saved_models   | My saved models                       | Folder |
| my_saved_regex    | My saved regex                        | Folder |
| my_saved_trees    | My saved trees                        | Folder |
| my_saved_grammars | My saved grammars                     | Folder |
+-------------------+---------------------------------------+--------+
```

you can list also these folders by typing the keyword "modules" and the selected folder

```
(lightbulb) modules regex
+---------------+-----------------------------+--------+
| Name          | Value                       | Type   |
+---------------+-----------------------------+--------+
| BROWSER       | Rules for browser fuzzing   | Folder |
| EXPOSE240     | Automatic transformed rules | Folder |
| MODSEC227     | Automatic transformed rules | Folder |
| MODSEC228     | Automatic transformed rules | Folder |
| MODSEC229     | Automatic transformed rules | Folder |
| MODSECCURRENT | Automatic transformed rules | Folder |
| MYSQL         | Rules for mysql fuzzing     | Folder |
| PHPIDS040     | Automatic transformed rules | Folder |
| PHPIDS050     | Automatic transformed rules | Folder |
| PHPIDS060     | Automatic transformed rules | Folder |
| PHPIDS063     | Automatic transformed rules | Folder |
| PHPIDS064     | Automatic transformed rules | Folder |
| PHPIDS065     | Automatic transformed rules | Folder |
| PHPIDS070     | Automatic transformed rules | Folder |
+---------------+-----------------------------+--------+
```

```
(lightbulb) modules  regex/PHPIDS070
+------+-------------------------------+-------+
| Name | Value                         | Type  |
+------+-------------------------------+-------+
| 1    | Automatic transformed ruleset | Regex |
| 10   | Automatic transformed ruleset | Regex |
| 11   | Automatic transformed ruleset | Regex |
| 12   | Automatic transformed ruleset | Regex |
| 13   | Automatic transformed ruleset | Regex |
| 14   | Automatic transformed ruleset | Regex |
| 15   | Automatic transformed ruleset | Regex |
| 16   | Automatic transformed ruleset | Regex |
| 17   | Automatic transformed ruleset | Regex |
| 18   | Automatic transformed ruleset | Regex |
.....
```

you can obtain info about the module using the keyword "info" and the name of the module

```
(lightbulb) info  regex/PHPIDS070

Component PHPIDS070 Information:
+-------------+--------------------------------------------------------------------------------------------------------+
| Name        | Value                                                                                                  |
+-------------+--------------------------------------------------------------------------------------------------------+
| Author      | George Argyros, Ioannis Stais                                                                          |
| Description | Automatic transformed rules                                                                            |
| Type        | Folder                                                                                                 |
| Path        | /usr/local/lib/python2.7/site-packages/lightbulb/data/regex/PHPIDS070 |
| Comments    |                                                                                                        |
+-------------+--------------------------------------------------------------------------------------------------------+
```

you can view a file using the "cat" keyword

```
(lightbulb) cat  regex/PHPIDS070/1

Component 1 Information:
+------+-----------------------------------------------------------------------------+
| Name | Value                                                                       |
+------+-----------------------------------------------------------------------------+
| 1    | s [ ]                                                                       |
|      | w [a-z0-9A-Z]                                                               |
|      | W [^a-z0-9A-Z]                                                              |
|      | d [0-9]                                                                     |
|      | %%                                                                          |
|      | ((\"[^\"]*[^\-]?\>)|([^a-zA-Z ]{s}*\/\>)|(\>\")) printf('attack detected'); |
|      | %%                                                                          |
|      |                                                                             |
+------+-----------------------------------------------------------------------------+
```

You can search for a specific type using the "search" keyword

```
(lightbulb) search xss
+-------------------+---------------------------------------------+---------+---------------------------------------------------------------------------+
| Name              | Value                                       | Type    | Path                                                                      |
+-------------------+---------------------------------------------+---------+---------------------------------------------------------------------------+
| attribute_swf_xss | Tests common HTML attributes in Flash files | Grammar | /site-packages/lightbulb/data/grammars/attribute_swf_xss.y                |
| attribute_xss     | Tests common HTML attributes                | Grammar | /site-packages/lightbulb/data/grammars/attribute_xss.y                    |
| tag_xss           | Tests common HTML tag prefixes              | Grammar | /site-packages/lightbulb/data/grammars/tag_xss.y                          |
+-------------------+---------------------------------------------+---------+---------------------------------------------------------------------------+


```

