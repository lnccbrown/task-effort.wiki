### Setting Port in Cloned Repository Version
* Trigger event codes are set in both:
1. /src/config/trigger.js
2. /public/config/trigger.js

* Default port name is set in 
/public/config/trigger.js
under comName. But you do not need to edit this. 'COM7' is a default value.

### Setting Port in Installer/App Version
In order to get the task sending triggers in your respective setup, you should [create an environment variable](https://docs.oracle.com/en/database/oracle/r-enterprise/1.5.1/oread/creating-and-modifying-environment-variables-on-windows.html#GUID-DD6F9982-60D5-48F6-8270-A27EC53807D0) named COMNAME and set the value to whatever your serial port name is (e.g. for us that is COM7). And then run the task via the installers on the releases page (i.e. no need to use npm to run the task).