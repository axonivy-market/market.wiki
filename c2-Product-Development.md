# Implement
You must implement your product in the main project that was created during the [c1 Project Setup](c1-Project-Setup). To implement your market product, you may use all the tools and features of the Axon Ivy Designer, such as Maven dependencies, OpenAPI Rest Clients or pure Java.

To facilitate the reuse of your functions, you should add one or more callable sub-processes as wrappers for the functions that can be used by the users of your product.

## Connectors
In the activity drawer of the process editor, there is a common element called [Connector](https://dev.axonivy.com/doc/dev/concepts/3rd-party-integration/process-extensions.html#connector-elements). Most market products implement a connector to an existing third-party service or technology stack. These should be listed here as a connector element.

To be listed in this drawer, you must mark your Callable SubProcess StartEvents as `connector`: Open the label editor of the start element and add the tag “connector” on the [Name Tab](https://dev.axonivy.com/doc/dev/designer-guide/process-modeling/process-elements/common-tabs.html#name-tab).
![set-tag-connector](https://github.com/user-attachments/assets/72292e59-b8d9-4586-bb73-7dc1daa358de)

Enhance the start element of your connector by adding a description and assigning a custom icon to make it more useful and visually appealing. The icon and description will appear in the end user's connection browser. To set an icon, select `Custom Icon` -> `Import`.
![set-icon](https://github.com/user-attachments/assets/2b5c0740-19c8-4deb-868c-cdbd0bd62258)

The result will be:
![result](https://github.com/user-attachments/assets/56fb13b3-7732-49ff-998f-649f5491190b)

## Set up variables
When implementing your product, you may need to configure variables such as secretKey, accessToken, and others to enable dynamic runtime processes. To manage these variables effectively, refer to the [Variables Editor](https://dev.axonivy.com/doc/dev/designer-guide/configuration/variables.html) documentation.

> [!TIP]  
> To avoid any warnings, always use **camelCase** when naming variable keys for better compatibility and readability.

# Demonstrate the features
Market products should demonstrate their functionality in an easily understandable way. You should therefore add a demo process and perhaps some html dialogs that show helpful use cases of your product.

Demo processes must be located in the `-demo` project created during the [Project-Setup](https://github.com/axonivy-market/market/wiki/c1-Project-Setup#demo-project). In addition, the main “Start” request should be tagged “demo” so that it is automatically opened and displayed to the user of your connector after the product installation.

![set-tag-demo](https://github.com/user-attachments/assets/1e1138da-1312-4adf-bf4a-aa5355e012d7)

Try to create a demo that requires little or no manual setup so that other interested parties can quickly try your product.

If your demo includes Html dialogs, please use a `frame` based layout for your  dialogs. In this way, it can be easily integrated into any version of the Axon Ivy Portal.

![frame-layout](https://github.com/user-attachments/assets/4c8ac715-e9bb-4eb3-ae2b-8b93756b2c19)

# Quality
The products offered on the Axon Ivy Market are subjected to thorough quality control. Automated unit and integration tests are a must in order to maintain a high level of quality in the further development of the product. Fortunately, the Axon Ivy Platform offers many ways to write fast and effective tests. You can find more information about testing in chapter [Test concepts](https://dev.axonivy.com/doc/9.2/concepts/testing/index.html).

Furthermore, you don't have to put any extra effort into setting up build jobs for your tests. A Maven build is executed every time you push to your product repository, thanks to the GitHub action infrastructure you inherited from the market-product template repository.