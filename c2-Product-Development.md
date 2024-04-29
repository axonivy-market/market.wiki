# Implement
You need to implement your product in the main project created during the [Project-Setup](c1-Project-Setup). To implement your market product, you may use all the tools and feature of the Axon Ivy Designer, such as Maven dependencies, OpenAPI Rest Clients or pure Java.

In order to make your features easy to reuse, you should add one or more Callable Sub Processes as wrappers for the features that can be used by consumers of your product.

## Connectors
In the Process Editor's Activity drawer there is a generic element called [Connector](https://dev.axonivy.com/doc/dev/designer-guide/process-modeling/process-elements/connector-browser.html). Most market products implement some kind of a connector to an existing third-party service or technology stack and should therefore be listed as connector element.

To be listed in this drawer, you have to mark your Callable SubProcess StartEvents as `connector` natured: Open the Inscription Editor of the start element and add the `connector` tag in the [Name tab](https://dev.axonivy.com/doc/dev/designer-guide/process-modeling/process-elements/common-tabs.html#name-tab).
![set-tag-connector](img/dev-assign-tag-connector.png)


In addition, you can make your connector start element more useful and appealing, by adding a description and assign a special icon to it. The icon and description will be shown in the end user's connector browser.
![set-icon](img/dev-assign-icon.png)

# Demonstrate
Market products should expose their feature-set for all market customers in a comprehensive way. Therefore, you should add a Demo process and maybe some Html Dialogs that show helpful use-cases of your product.

Demo processes must reside in the `-demo` project created during the setup phase. In addition, the main Request Start should be flagged as such with the  `DEMO` tag in order to be automatically openend and presented to the user of your connector after running the product installation process.

![set-tag-demo](img/dev-assign-tag-demo.png)


Try to build a demo that requires small or no manual setup effort so that interested customers can quickly experiment with your product.

If your Demo includes Html Dialogs, please use a `frame` based layout for your dialogs. This way, it neatly integrates into any version of the Axon Ivy Portal.

![frame-layout](img/dev-demo-hd-layout.png)

# Quality
Products promoted in the Axon Ivy Market should go through thorough quality tests to meet our customers expectations. To keep the quality high as the product evolves, automated unit or integration tests are a must. Fortunately, the Axon Ivy Platform offers many ways to write fast and effective tests. Refer to our [Testing Concepts](https://dev.axonivy.com/doc/9.2/concepts/testing/index.html) chapter for a more information about testing.

Furthermore, you do not need to spend any extra effort to setup build jobs for your tests. A Maven build will run on each and every push to your product repository, thanks to the GitHub Actions infrastructure you inherited from the market-product template repository.