# Implement
You need to implement your product in the main project created during the [Project-Setup](c1-Project-Setup). To implement your market product, you may use all the tools and feature of the Axon Ivy Designer, such as Maven dependencies, OpenAPI Rest Clients or pure Java.

To facilitate the reuse of your functions, you should add one or more callable sub-processes as wrappers for the functions that can be used by the users of your product.

## Connectors
In the Process Editor's Activity drawer there is a generic element called [Connector](https://dev.axonivy.com/doc/dev/designer-guide/process-modeling/process-elements/connector-browser.html). In the activity drawer of the process editor, there is a common element called connector. Most market products implement a connector to an existing third-party service or technology stack. These should be listed here as a connector element.

To be listed in this drawer, you must mark your Callable SubProcess StartEvents as `connector`: Open the label editor of the start element and add the tag “Connector” on the [Name] tab (https://dev.axonivy.com/doc/dev/designer-guide/process-modeling/process-elements/common-tabs.html#name-tab).
![set-tag-connector](img/dev-assign-tag-connector.png)

You can also make the start element of your connector more useful and appealing by adding a description and assigning it a special icon. The icon and description are displayed in the end user's connection browser.
![set-icon](img/dev-assign-icon.png)

# Demonstrate the features
Market products should demonstrate their functionality in an easily understandable way. You should therefore add a demo process and perhaps some html dialogs that show helpful use cases of your product.

Demo processes must be located in the `-demo` project created during the [Project-Setup](c1-Project-Setup). In addition, the main “Start” request should be tagged “DEMO” so that it is automatically opened and displayed to the user of your connector after the product installation.

![set-tag-demo](img/dev-assign-tag-demo.png)

Try to create a demo that requires little or no manual setup so that other interested parties can quickly try your product.

If your demo includes Html dialogs, please use a `frame` based layout for your  dialogs. In this way, it can be easily integrated into any version of the Axon Ivy Portal.

![frame-layout](img/dev-demo-hd-layout.png)

# Quality
The products offered on the Axon Ivy Market are subjected to thorough quality control. Automated unit and integration tests are a must in order to maintain a high level of quality in the further development of the product. Fortunately, the Axon Ivy Platform offers many ways to write fast and effective tests. You can find more information about testing in chapter [Test concepts](https://dev.axonivy.com/doc/9.2/concepts/testing/index.html).

Furthermore, you don't have to put any extra effort into setting up build jobs for your tests. A Maven build is executed every time you push to your product repository, thanks to the GitHub action infrastructure you inherited from the market-product template repository.