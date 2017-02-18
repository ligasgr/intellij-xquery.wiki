## Definition of multiple data sources for running your xquery code
* For Saxon you can specify your own configuration file and the jar file (in case you have your own Saxon-PE or Saxon-EE)
![](http://ligasgr.github.io/intellij-xquery/images/features/runner/data_sources1.png)

* For MarkLogic in the port you should specify the additional XDBC server that you have to configure if it was not configured before (more details [here](https://docs.marklogic.com/guide/admin/xdbc))
![](http://ligasgr.github.io/intellij-xquery/images/features/runner/data_sources2.png)

* Multiple types of data sources can be configured (port in cases other than MarkLogic is just the default port)
![](http://ligasgr.github.io/intellij-xquery/images/features/runner/data_sources3.png)

## Running of main modules
* To run the main module either create the configuration yourself from scratch by going to menu Run -> Edit Configurations... and click + to add new one
* Or press right click in the module and select Run (or just press ctrl-shift-f10) and most of the details will be filled in for you
![](http://ligasgr.github.io/intellij-xquery/images/features/runner/run_config1.png)

* To edit the input parameters just select the variable to edit and press edit button then fill in the details (you don't always need the namespace)
![](http://ligasgr.github.io/intellij-xquery/images/features/runner/run_config2.png)

* Once you're happy just press the Run button in the configuration window and see the results
![](http://ligasgr.github.io/intellij-xquery/images/features/runner/run_console.png)
