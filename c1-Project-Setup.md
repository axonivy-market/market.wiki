Anything that can be coded and wrapped in an Ivy project can be served as market product. In order to distribute it in a secure and effective way, the Ivy infrastructure needs the product available as a Maven compliant workspace. The code, its build infrastructure and target repository will live (free of charge) on Github.

A great example on how a market product needs to be setup is the [A-Trust](https://github.com/axonivy-market/a-trust-connector) connector. You can use this connector as reference if you are unsure on how to implement your product.

Follow these steps to create your market product:

## Initialize a new repository
1. Login to Github.com or create a new account if you do not have one yet.
2. Create your own product repo by copying our [template](https://github.com/axonivy-market/market-product/generate).
![create](img/create-repo.png)
3. Adjust the names in the `pom.xml` right in your browser
    1. Click on the pom.xml and start editing
    ![edit](img/pom-edit.png)
    1. Set your product `name` and `artifactId`
    ![edit](img/pom-name.png)
    1. Indicate the platform version that supports your product by settings the `<version>`
    1. Save your changes by committing to master
    ![edit](img/pom-commit.png)
4. Clone the created repository onto your local disc.
    ![clone](img/repo-clone.png)
5. Import your local repository into the Axon Ivy Designer via `Import` -> `Maven` -> `Existing Maven Project`
    ![import](img/import-maven.png)

## Create your product projects
Use the Axon Ivy Designer to create three distinct projects within the local repository:
1. A main project
1. A demo project
1. A test project

Create the new project from the previously imported module project.
![new](img/project-new-child.png)

### Main Project
Create the main project that contains the product you want to share. Be careful that the name matches the one you entered in the pom.xml back in step 3.
![new-main](img/project-new-wizard.png)

### Demo Project
Create a demo project that demonstrates a valid use-case of your product. After clicking Next in the wizard, set the previously created project as dependency.
![new-demo](img/project-wizard-new-demo.png)
![new-dep](img/project-wizard-new-demo-dependent.png)

After you create your demo process make sure to add 'demo' tag on the start request element. That will allow automatically opening the process upon project import.

Go to `pom.xml` and change the version of your product to `${project.version}`. So you no longer need
to maintain the correct version here.

### Test Project
Create a test project (created using the `New Ivy Test Project` wizard) that assures the quality of the product.
![new-test](img/project-new-test.png)

1. Select the product as project under test and pick testing flavors you would like to use.
![test-flavour](img/project-new-test-flavour.png)
1. Change the project name so it ends with `-test`.
![test-naming](img/project-new-test-naming.png)

Go to `pom.xml` and change the version of your product to `${project.version}`. So you no longer need
to maintain the correct version here.

To prevent that the test artifact gets deployed to the maven repository. Disable the deployment by adding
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
      </plugin>`
    </plugins>`
  </pluginManagement>`
  ...
</build>
```

### Streamline versions
In all 3 created projects, navigate to `pom.xml` and open the Deployment editor. Set the same project version as in the main module pom.xml (e.g. `9.2.0-SNAPSHOT`)
It should likewise match a release of the Axon Ivy platform you are going to comply with.

## Push to Remote
1. Add, commit and push the created project files to Github.com. 
    1. A GitHub Action build will run automatically and verify that the projects can be built and published with Maven.
1. Finally, you can start [implementing your product](c2-Product-Development), its demo and the tests.