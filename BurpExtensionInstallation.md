If you wish to use the new GUI, you can use the extension for the [Burp Suite](https://portswigger.net/burp/). 

## BApp Store

The extension is already available in the BApp Store. You can directly install LightBulb by navigating at the Burp Extender tab.

## Manual Installation

You can also use the following steps to install the latest version of the extension from this repository manually in Burp.

First, it is recommended to increase the available memory for Burp using the following command:

`java -Xmx2048M -jar /path/to/burpbinary`

Also, Lightbulb uses the native binary of flex parser. As a result, it is recommended to install flex before using the tool. In Debian system it can be installed with the following command:

`apt install flex`

Then, you have to setup a working environment with Burp Proxy and Jython

1. Download the latest Jython from [here](http://www.jython.org/downloads.html) **
2. Find your local python packages installation folder *
3. Configure Burp Extender to use these values, as shown below *

<img src="https://lightbulb-framework.github.io/assets/images/burp_jython_python.png" width="300">

4. Select the new LightBulb module ("BurpExtension.py") and set the extension type to be "Python"

<img src="https://lightbulb-framework.github.io/assets/images/burp_extension.png" width="600">

*You can ignore this step, and install the standalone version which contains all the required python packages included. You can download it [here](https://github.com/lightbulb-framework/lightbulb-framework/files/4853727/lightbulb-framework.zip)

**The latest Jython 2.7.X is supported. However MySQL Differential Learning may still require an older version (eg. Jython 2.5.X) since the MySQL connector jar cannot be dynamically imported in the classpath.