![Axon Ivy Banner - Mountain in Summer](https://github.com/axonivy-market/market/blob/master/.github/mountain_banner_summer.png)

Anything that can be coded and wrapped in an Ivy project can be offered as market extension. To distribute it in a safe and effective way, the extension must be provided to be usable in a Maven-compatible workspace. The code, its build infrastructure and the target repository are made available (free of charge) on Github.

Market extensions can serve different purposes:

* **Connectors** enable integration with external systems and services (e.g. [Adobe Acrobat Sign](https://github.com/axonivy-market/adobe-acrobat-sign-connector)).

* **Solutions** provide complete, ready-to-use process applications that solve a business problem (e.g. [Process Analyzer](https://market.axonivy.com/process-analyser?version=13.1.2#tab-description)).

* **Utilities** offer general-purpose helper functions or technical components (e.g. [Database Utilities](https://market.axonivy.com/db-utils?version=13.1.1#tab-description)).

## Initialize a new repository

1. Login to Github.com or create a new account if you do not have one yet.
2. Create a repository **for your organization** using the [template](https://github.com/axonivy-market/market-product/generate).

- After creating the repository in your account, navigate to the Actions tab and run the workflow **initialize-market-extension-publishing**. 

<img width="600" alt="image" src="https://github.com/user-attachments/assets/90bf9ef5-f5a1-4503-aac1-7f9cd4e6a5e8" />


- This process supports you with some documentation tasks by automatically updating some key information — such as the product name (used, for example, on our [Market Homepage](https://market.axonivy.com/) as the extension name), the category (e.g. connector, solution, or utility — see above), and the version. These values are automatically written to the POM file, the product.json, and the headers of the README file.

<img width="400" alt="image" src="https://github.com/user-attachments/assets/ed2d5e3a-8298-4880-9762-879e09d58ada" />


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