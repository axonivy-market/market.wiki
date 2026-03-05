# How to implement
To implement your new market extension, you may use all the tools and features of the Axon Ivy Designer, such as Maven dependencies, OpenAPI Rest Clients or pure Java.

To make your functions reusable, add one or more callable sub-processes that act as wrappers around them. These sub-processes can then be used by users of your product.

## Labeling****
In the activity drawer of the process editor, there is a common element called [Connector](https://dev.axonivy.com/doc/dev/concepts/3rd-party-integration/process-extensions.html#connector-elements). Most market products implement a connector to an existing third-party service or technology stack. These should be listed here as a connector element.

To be listed in this drawer, you must mark your Callable SubProcess StartEvents as `connector`: Open the label editor of the start element and add the tag “connector” on the [Name Tab](https://dev.axonivy.com/doc/dev/designer-guide/process-modeling/process-elements/common-tabs.html#name-tab).
![set-tag-connector](https://github.com/user-attachments/assets/72292e59-b8d9-4586-bb73-7dc1daa358de)

Enhance the start element of your connector by adding a description and assigning a custom icon to make it more useful and visually appealing. The icon and description will appear in the end user's connection browser. To set an icon, select `Custom Icon` -> `Import`.
![set-icon](https://github.com/user-attachments/assets/2b5c0740-19c8-4deb-868c-cdbd0bd62258)

The result will be:
![result](https://github.com/user-attachments/assets/56fb13b3-7732-49ff-998f-649f5491190b)

## Set up and structure Variables
When implementing your product, you may need to configure variables such as `secretKey`, and `accessToken`. Define all variables in YAML format following a hierarchical structure based on your project's `groupId`. This ensures clear namespacing, preventing conflicts across different projects in the marketplace. To manage these variables effectively, refer to the [Variables Editor](https://developer.axonivy.com/doc/latest/en/designer-guide/configuration/variables.html) documentation.

> [!TIP]  
> Use **camelCase** for variable keys to avoid warning.

### Steps

1. Take your `groupId` from the `pom.xml` file
2. Split it by dots (`.`)
3. Create a nested YAML structure following the same hierarchy
4. Place your project-specific variables under the deepest level

### Example

If your `pom.xml` contains:

```xml
<groupId>com.axonivy.utils.db</groupId>
```

Then structure your `variables.yaml` as:

```yaml
Variables:
  com:
    axonivy:
      utils:
        db:
          # Database connection string
          database: ""
          # Database username
          username: ""
          # Maximum connection pool size
          maxPoolSize: 10
```

### Benefits

- **Namespace isolation**: Prevents variable name collisions between different projects
- **Clear ownership**: Immediately identifies which project owns which variables
- **Maintainability**: Easier to locate and manage variables in large applications
- **Consistency**: Standardized approach across all marketplace projects

> [!NOTE]  
> This structure applies to new projects and future development. Existing projects may continue using their current variable structure to avoid breaking changes.

### Keeping secrets out of GitHub

Storing secrets directly in source-controlled files such as `variables.yaml`, configuration files, or other project resources can lead to unintended leaks of sensitive information like certificates, API keys, passwords, or tokens into GitHub. Even if removed later, they can still be recovered from the repository history.

Secrets must never be hardcoded or committed to GitHub. Instead, use secure handling practices as described below:

1. Use `app.yaml` in the designer folder for local development  
When testing locally in Axon Ivy Designer, place secrets in **[engineDir]/configuration/applications/designer/app.yaml** (which is ignored by Git) so they are available for your local environment without being committed.

2. Ignore secrets in Git  
Update `.gitignore` to exclude any files that contain secret (`app.yaml`, `.env`, private keys, certificates, etc.) to prevent accidental commits.

3. Provide example files for others  
Create a safe template such as `app.example.yaml` or `.env.example` with placeholder values so other developers know the expected variable names without exposing actual secrets.

4. For CI/CD and production  
Store secrets securely in your deployment environment (e.g., GitHub Actions secrets, AWS Secrets Manager, Azure Key Vault) and inject them at build or runtime.


> [!IMPORTANT]  
> Once a secret is committed, it should be treated as compromised and replaced immediately. See [ways to remove secrets in commits](https://1ivy.atlassian.net/wiki/spaces/MARP/pages/822149130/How+to+setup+a+security+scan+and+remove+secrets+in+commits).

# Demonstrate the features
Market products should demonstrate their functionality in an easily understandable way. You should therefore add a demo process and perhaps some html dialogs that show helpful use cases of your product.

Demo processes must be located in the `-demo` project created during the [Project-Setup](https://github.com/axonivy-market/market/wiki/c1-Project-Setup#demo-project). In addition, the main “Start” request should be tagged “demo” so that it is automatically opened and displayed to the user of your connector after the product installation.

![set-tag-demo](https://github.com/user-attachments/assets/1e1138da-1312-4adf-bf4a-aa5355e012d7)

Try to create a demo that requires little or no manual setup so that other interested parties can quickly try your product.

If your demo includes Html dialogs, please use a `frame` based layout for your  dialogs. In this way, it can be easily integrated into any version of the Axon Ivy Portal.

![frame-layout](https://github.com/user-attachments/assets/4c8ac715-e9bb-4eb3-ae2b-8b93756b2c19)

# Quality
The products offered on the Axon Ivy Market are subjected to thorough quality control. Automated unit and integration tests are a must in order to maintain a high level of quality in the further development of the product. Fortunately, the Axon Ivy Platform offers many ways to write fast and effective tests. You can find more information about testing in chapter [Test concepts](https://dev.axonivy.com/doc/dev/concepts/testing/index.html).

Furthermore, you don't have to put any extra effort into setting up build jobs for your tests. A Maven build is executed every time you push to your product repository, thanks to the GitHub action infrastructure you inherited from the market-product template repository.

Add, commit and push the created project files to Github.com. 
    1. A GitHub Action build will run automatically and verify that the projects can be built and published with Maven.

# CSpell Check Integration

We provide an integrated **CSpell check** feature in our CI build pipeline.

CSpell automatically validates spelling across each repository during every CI build. It compares the content against a predefined dictionary of commonly accepted words that is configured in the CI workflow.

You can find these default predefined words [here](https://raw.githubusercontent.com/axonivy-market/github-workflows/master/cspell.json).

## Adding Custom Words

In some cases, CSpell may flag a word as incorrect even though it is valid within the extension’s specific context (for example, domain-specific terminology).

To prevent false positives, you can define additional accepted words by creating the following file: `.github/cspell-extra-words.txt`

<img width="475" height="49" alt="image" src="https://github.com/user-attachments/assets/a6f99c7a-af14-466c-9a8b-242be4c2978b" />

<img width="546" height="118" alt="image" src="https://github.com/user-attachments/assets/b501fb7c-d1cf-4efd-9a9c-3b076aecff39" />

### File Format

- Each word must be separated by commas.
- All listed words will be treated as valid during the CSpell check.
- During the CI build, these custom words will be merged with the default CSpell dictionary.


## Error Reporting

If CSpell detects any unknown words:

- The CI build will generate a report listing all detected spelling issues.
- After the CI build completes, the report can be downloaded from the **Artifacts** section.

This ensures consistent spelling validation across all connectors while still allowing flexibility for project-specific terminology.

<img width="859" height="294" alt="image" src="https://github.com/user-attachments/assets/fb457b5e-1e30-473c-9c51-1ddbcea30340" />

<img width="1110" height="325" alt="image" src="https://github.com/user-attachments/assets/935b1b20-56a3-40e6-a76b-871c42147398" />

<img width="1123" height="239" alt="image" src="https://github.com/user-attachments/assets/5f25eaab-9b3e-4b78-bd4b-d8649fe6d181" />


> [!NOTE]  
> If the **CI build** and/or **Dev build** fails after pushing the files, don’t worry! The Octopus team will assist you in resolving the build issues both before and after onboarding your product.