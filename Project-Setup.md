Anything that can be coded and wrapped in an Ivy Project, can be served as market product. We will need it as maven compliant workspace in order to distribute it in a secure and effective way. The code, it's build infrastructure and target repository will live for free on Github.

A popular example for the steps being explained is the [A-Trust](https://github.com/axonivy-market/a-trust-connector) connector.

Here's how to set it up:

1. Login to Github.com or create an account in advance if you have yet none.
2. Create your own product repo by copying from our [template](https://github.com/axonivy-market/market-product/generate).
![create](img/create-repo.png)
3. Adjust the names in the `pom.xml` right there on Github
    1. Click on the pom.xml and start editing
    ![edit](img/pom-edit.png)
    1. set your product `name` and `artifactId`.
    ![edit](img/pom-name.png)
    1. save your changes by committing to master
    ![edit](img/pom-commit.png)
4. Clone the created repository onto your local disc.
    ![clone](img/repo-clone.png)
5. Import your local repository into the Axon IvyDesigner via `Import` -> `Maven` -> `Existing Maven Project`
    ![import](img/import-maven.png)
4. Use the Axon IvyDesigner to create 3 distinct projects within the local repository.
	1. The main project that contains your product to share
	2. A demo project that demonstrates a valid use-case of your product
	3. A test project (created using the`New Ivy Test Project wizard`), that proofs the quality of the product
5. Add, commit and push the created project files to Github.com. 
    1. A Github Action build will run automatically and verify that the projects can be built and published with Maven.
6. Finally, you can implemented your product, it's Demo and the Tests.