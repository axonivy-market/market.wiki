# Implement
Implement your product in the main project created in the setup phase. You may use all the tools and feature of the AxonIvy Designer, such as Maven dependencies, OpenAPI Rest Clients or pure Java, to implement your market product. 

To make your features easy to reuse however, you should add Callable Sub Processes as wrappers for the features that can be used by consumers of your product. 

## Connectors
In the Process Editor's Activity Drawer there is a generic element called [Connector](https://dev.axonivy.com/doc/dev/designer-guide/process-modeling/process-elements/connector-browser.html). Most market products implement some kind of a connector to an existing third-party service or technology stack and should therefore be listed as connector element.
However, to be listed in this drawer, the developer has to mark Callable SubProcess StartEvents as `connector` natured. You can do so by opening the Inscription Editor of the start, and adding the `connector` Tag in [Name tab](https://dev.axonivy.com/doc/dev/designer-guide/process-modeling/process-elements/common-tabs.html#name-tab).

To raise the attraction of your start, you may also add a description and assign a special icon to it. The Icon and Description will be shown in the connector browser of the end user.
![set-icon](img/dev-assign-icon.png)

# Demonstrate
Market products should expose their feature-set for all market customers in a comprehensive way. Therefore you should add a Demo process and maybe some Html Dialogs that show classic use-cases of your product. They must be added to the `-demo` project created in the setup phase.

Try to build a demo that requires little or no manual setup effort, so that interested customers can quickly experiment with your product.

If your Demo includes Html Dialogs, please use a `frame` based layout for your dialog. So that it neatly integrates into any version of the Axon.ivy Portal.

![frame-layout](img/dev-demo-hd-layout.png)

# Quality
Products promoted in the Axon.ivy Market should go through thorough quality tests to meet our customers expectations. To keep the quality as the product evolves, automated unit or integration tests are a must. Fortunately the Axon.ivy Platform has integrated many ways to write fast and effective tests. See our docs [Concepts Testings](https://dev.axonivy.com/doc/9.2/concepts/testing/index.html).

What's more, no extra effort has to be spent to setup build jobs for tests written with the platform tooling. A Maven build will run on each and every push to your product repository, by the Github Actions infrastructure you inherited from the market-product template repository.