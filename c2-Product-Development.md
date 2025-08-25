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

# End2End Testing
Our End-to-End Testing feature ensures that critical services remain accessible and responsive. It not only tests internal logic but also focuses on verifying that the URLs and APIs used by the system are still alive and functioning correctly.



In the pom file of ${projectname}-test, we should add a dependency that is used for setting up E2E tests.

    <dependency>
      <groupId>com.axonivy.utils.e2etest</groupId>
      <artifactId>e2e-test-utils</artifactId>
      <version>[1.0.0,)</version>
    </dependency>
If your project cannot pull/install this library, please make sure that your repository has been declared.

    <repository>
        <id>maven.axonivy.com</id>
        <url>https://maven.axonivy.com</url>
    </repository>

Add parameters in the pom file according to that what you declared in the file variable. You must declare it in systemPropertyVariables tag
* in the example below, there are two fields in the variable file. That is username, and authKey
* `<testEnvironment>${testEnvironment}</testEnvironment>` is always mandatory -> This is an environment variable used to make a decision on whether to run a real test or not.
* You can copy the exact statelessTestsetReporter from the pom file. (just need to modify for systemPropertyVariables)

      <plugin>
        <artifactId>maven-surefire-plugin</artifactId>
        <configuration>
          <systemPropertyVariables>
            <username>${skribble.username}</username>
            <authKey>${skribble.authKey}</authKey>
            <testEnvironment>${testEnvironment}</testEnvironment>
          </systemPropertyVariables>
          <statelessTestsetReporter
            implementation="org.apache.maven.plugin.surefire.extensions.junit5.JUnit5Xml30StatelessReporter">
            <disable>false</disable>
            <usePhrasedFileName>false</usePhrasedFileName>
            <usePhrasedTestSuiteClassName>true</usePhrasedTestSuiteClassName>
            <usePhrasedTestCaseClassName>true</usePhrasedTestCaseClassName>
            <usePhrasedTestCaseMethodName>true</usePhrasedTestCaseMethodName>
          </statelessTestsetReporter>
        </configuration>
      </plugin>

Create a file .github/workflows/e2e.yml and declare the maven command line to pass the parameters, you can see example via link: [Skribble e2e file](https://github.com/axonivy-market/skribble-connector/blob/master/.github/workflows/e2e.yml)

<img width="896" height="490" alt="image" src="https://github.com/user-attachments/assets/a237445c-0b1f-48d3-8f55-fbb1a7c79900" />

Then add secret variable in the setting of repository

<img width="1179" height="532" alt="image" src="https://github.com/user-attachments/assets/cbadcb40-d7c7-47b8-8565-c87e822f927a" />

In the test **JAVA** file , please add 2 runnable methods, one for configuring the real environment and one for setting up the mock environment. You can modify them to accept any arguments you want, just ensure that your methods will return a Runnable instance.

Example:

<img width="646" height="349" alt="image" src="https://github.com/user-attachments/assets/8dc1fd9b-02f5-49e7-8698-56cc3ad083a0" />

After that in the test classes , add the annotation@ExtendWith(MultiEnvironmentContextProvider.class) on the top of class name

<img width="568" height="141" alt="image" src="https://github.com/user-attachments/assets/63b6a7c6-1530-453c-953a-1d14d13e7550" />

Last step, in the method that has `@beforeEach` annotation. You have to call the method `determineConfigForContext` from `E2ETestUtils`.

This methods need 3 arguments:
* Context Name: a string name that determine Real or Mock Environment
* Runnable for REAL environment
* Runnable for MOCK setting up

<img width="834" height="92" alt="image" src="https://github.com/user-attachments/assets/c8163b1a-d219-4b6f-9c03-8a9323608ef2" />

To determine which environment we are running in the test. You can simply write the code that [**OPTIONAL**]

<img width="971" height="217" alt="image" src="https://github.com/user-attachments/assets/4916b6d0-959a-4be3-990b-d35bd7ae963e" />

In the designer if you want to run a test in REAL ENVIRONMENT → simply set argument `-DtestEnvironment=E2E`

<img width="932" height="800" alt="image" src="https://github.com/user-attachments/assets/e2e70987-ce11-46d9-a7b1-f88c20a6dc78" />
