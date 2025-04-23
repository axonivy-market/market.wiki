![Axon Ivy Banner - Mountain in Summer](https://github.com/axonivy-market/market/blob/master/.github/mountain_banner_summer.png)

Anything that can be coded and wrapped in an Ivy project can be offered as market product. To distribute it in a safe and effective way, the product must be provided to be usable in a Maven-compatible workspace. The code, its build infrastructure and the target repository are made available (free of charge) on Github.

A good example of how a market product needs to be set up is the [Adobe Acrobat Sign Connector](https://github.com/axonivy-market/adobe-acrobat-sign-connector) for connectors and [DB Utils](https://github.com/axonivy-market/db-utils) for utilities. You can refer to this connector/utility if you're unsure about implementing your product.

**ℹ️ Info**: For connectors use native REST API. Only use SDK if it provides more features or is a lot easier to implement and is less than 50 MB

The following steps will help you to create your market product.

## Initialize a new repository
1. Login to Github.com or create a new account if you do not have one yet.
2. Create your own product repository by copying our [template](https://github.com/axonivy-market/market-product/generate). 

Please note:  
- The setup guidelines below are for connectors. If your product is a utility, replace `connector` with `utils` in the examples.

![create](https://github.com/user-attachments/assets/aa454529-7b10-4470-b65f-cfc4ea1c8cf3)

3. Customize the `<name>` and `<artifactId>` in the `pom.xml` directly in your browser
    1. Click on `pom.xml` and start editing
    ![edit](https://github.com/user-attachments/assets/ebc3d39f-b260-4487-a99f-5bc7d5ae6731)
    1. Set your product `groupId`, `name` and `artifactId`
       * Connectors:
    ![edit](https://github.com/user-attachments/assets/fd171b12-359d-4662-a386-6b485f61cb2c)
       * Utilities
    ![edit](https://github.com/user-attachments/assets/20994d1a-da9c-4303-a178-361d6a2f8e31)
    1. Indicate the platform version that supports your product by settings the `<version>`
    1. Save your changes by committing to master
    ![edit](https://github.com/user-attachments/assets/3d072505-2c32-4cd7-9ec8-497b399bd6d0)
4. Configure the GitHub workflow permissions to "Read and Write" to enable additional capabilities, such as uploading test reports in CI built, generating release draft for new PR in release-drafter, ensuring a smooth build process and preventing failures.
![image](https://github.com/user-attachments/assets/a7bc4dc3-281b-4e47-ab06-01f45804408e)

5. Either you can take on the role of CODEOWNER with full responsibilities for maintaining and reviewing the repository, or Team Octopus can assume that role by default.
![config](https://github.com/user-attachments/assets/154a0cfa-27bc-414c-a19e-1781663abd52)

6. Clone the created repository onto your local disc.
    ![clone](https://github.com/user-attachments/assets/485b644a-70fb-4b35-bde9-2d17d3f9ca49)
7. Import your local repository into the Axon Ivy Designer via `Import` -> `Maven` -> `Existing Maven Project`
    ![import](https://github.com/user-attachments/assets/f317e8be-f8c2-44f8-a3c5-0c7da2b8b966)

## Create your product projects
Use the Axon Ivy Designer to create three distinct projects within the local repository:
1. A main project
1. A demo project
1. A test project

Create the new project from the previously imported module project.
![new](https://github.com/user-attachments/assets/ba557ca2-1e68-4c66-8edf-b21a25161e3c)

### Main Project
Create the main project that contains the product you want to share. Make sure that the name matches the name you entered in the “pom.xml” in step 3.
![new-main](https://github.com/user-attachments/assets/1791dcf8-0f1b-4274-911a-aee22050eb50)

### Demo Project
Create a project that demonstrates a valid use-case of your product. After clicking Next in the wizard, set the previously created project as dependency.
![new-demo](https://github.com/user-attachments/assets/1b7a9823-24dd-49ed-bb81-92f404a07186)
![new-dep](https://github.com/user-attachments/assets/f1d53ab1-79f2-4eb5-8385-ccc84ca9e765)

Go to `pom.xml` and change the version of your product to `${project.version}`. You no longer need
to maintain the correct version here.

### Test Project
Create a test project (created using the `New Ivy Test Project` wizard) that assures the quality of the product.
![new-test](https://github.com/user-attachments/assets/bf61ccf4-81a7-44ba-a8ba-739c4f2928ca)

1. Select the product as project under test and pick testing flavors you would like to use.
![test-flavour](https://github.com/user-attachments/assets/21cb78c8-c98a-4899-a06d-90539592401c)
1. Change the project name so it ends with `-test`.
![test-naming](https://github.com/user-attachments/assets/bad388c0-c808-413a-a43a-4f193987b214)
1. After creating the test project, a sample test file will be generated in the src_test folder. Review and modify or remove it as needed to prevent potential CI/CD build failures.
![test-sample](https://github.com/user-attachments/assets/c2ecbf9b-7e2b-4241-a5f0-0969cdde1e97)

Again go to `pom.xml` and change the version of your product to `${project.version}`- so you no longer need
to maintain the correct version here.

To prevent that the test artifact gets deployed to the maven repository, disable the deployment by adding
this code snippet to the `pom.xml` of your test project.

```
<build>
  ...
  <pluginManagement>
    <plugins>
      <plugin>
        <artifactId>maven-deploy-plugin</artifactId>
        <version>3.0.0-M1</version>
        <configuration>
          <skip>true</skip>
        </configuration>
      </plugin>
    </plugins>
  </pluginManagement>
  ...
</build>
```
### Product Folder
One important note: Please make sure to replace **MY-PRODUCT-NAME-product** with the actual name of your product. This is crucial because keeping the placeholder name **MY-PRODUCT-NAME-product** can cause build failures during deployment. For example, **slack-connector-product** for connector and **db-utils-product** for utils.

Failing to update the product name could result in build issues, preventing successful deployment and publication. So, before proceeding, double-check that your product name from three projects mentioned above and product folder follows the correct format and are consistent.

### Streamline versions
Navigate to “pom.xml” in all 3 created projects and open the deployment editor. Set the same project version as in the main pom.xml module (e.g. “12.0.0-SNAPSHOT”).
It should match the version of the Axon Ivy platform you will be working with.

## Push to Remote
1. Add, commit and push the created project files to Github.com. 
    1. A GitHub Action build will run automatically and verify that the projects can be built and published with Maven.
1. Now you can start with the [implementation of your product](https://github.com/axonivy-market/market/wiki/c2-Product-Development), its demo use cases and the tests.

> [!NOTE]  
> If the **CI build** and/or **Dev build** fails after pushing the files, don’t worry! The Octopus team will assist you in resolving the build issues both before and after onboarding your product.