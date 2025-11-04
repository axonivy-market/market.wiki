![Axon Ivy Banner - Mountain in Summer](https://github.com/axonivy-market/market/blob/master/.github/mountain_banner_summer.png)

Anything that can be coded and wrapped in an Ivy project can be offered as market product. To distribute it in a safe and effective way, the product must be provided to be usable in a Maven-compatible workspace. The code, its build infrastructure and the target repository are made available (free of charge) on Github.

A good example of how a market product needs to be set up is the [Adobe Acrobat Sign Connector](https://github.com/axonivy-market/adobe-acrobat-sign-connector) for connectors and [DB Utils](https://github.com/axonivy-market/db-utils) for utilities. You can refer to this connector/utility if you're unsure about implementing your product.

The following steps will help you create a new market extension.

## Initialize a new repository

1. Login to Github.com or create a new account if you do not have one yet.
2. Create a product repository **for your organization** using the [template](https://github.com/axonivy-market/market-product/generate).

Please note:  
- The setup guidelines below are for connectors. If your product is a utility, replace `connector` with `utils` in the examples.

![create-repo](img/create-repo.png)

- After creating a repository, navigate to the Actions tab and run the workflow **initialize-market-extension-publishing**. This process automatically updates the module name, type, and version in the POM files, product.json, and the headers of the README.

![initial-script](img/initialize-market-script.png)

![script-options](img/publishing-workflow-options.png)

Each repository is structured into three distinct projects
* Main project – contains the core implementation of the extension
* Demo project (suffix *-demo*) – provides example use cases and showcases how the extension can be applied
* Test project (suffix *-test*) – includes automated tests that validate the functionality and stability of the extension

3. Clone the created repository onto your local disc.
![clone](https://github.com/user-attachments/assets/485b644a-70fb-4b35-bde9-2d17d3f9ca49)

4. Import your local repository into the Axon Ivy Designer via `Import` -> `Maven` -> `Existing Maven Project`
![import](https://github.com/user-attachments/assets/f317e8be-f8c2-44f8-a3c5-0c7da2b8b966)

Now you can start with the [implementation of your product](https://github.com/axonivy-market/market/wiki/c2-Product-Development), its demo use cases and the tests.