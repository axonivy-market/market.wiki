# Product

Here are the steps on how your built product can be added to the official Axon Ivy Market.

## Initiate

To get into the Axon Ivy Market you need another Maven artifact called the *product artifact*. The product artifact includes the product files. If you have started from the market product template, you can find it in the folder [MY-PRODUCT-NAME-product](https://github.com/axonivy-market/market-product/tree/master/MY-PRODUCT-NAMED-product). Replace the variable `MY-PRODUCT-NAME` in all files (`README.md`, `product.json`. `pom.xml`) and also in the name of the folder. 


## Product Files

### The Market Product Documentation

The **README.md** is markdown formatted text file to promote and describe the features of
your product. This readme will be shown on your product detail page. 

You may refer to images, such as screenshots, within the file. Simply add such images
into the product directory (e.g. under ``doc/img/myScreen.png``) and include
it in your readme with a relative link ```![myFancyFeature](doc/img/myScreen.png)```.

Demo (## Demo) and Setup (## Setup) section headers will be shown as separate tabs in the market.


### Product Installer

The **product.json**: Describes the installation of your product to an Axon Ivy Designer. 
It will be processed, when a user clicks on the 
`Install` button in the [Axon Ivy Market web](https://market.axonivy.com) interface.
The `product.json` must be written in JSON format. We recommend using an editor, such as VS Code, for this.

#### How to adapt

The default `product.json` from the template outlines all valid installer scenarios. You must customize it as follows:

- Pick the installer you want to use, and modify the `groupIds` (MY-GROUP-ID) and the `artifactIds` (MY-PRODUCT-NAME) to match your product.
- Remove installer sections, that you are not using.
- Keep the dynamic `${version}` attribute. It refers the maven attribute which must be installed, and will be injected from the market according to the version, that the customer selected. 

#### Custom installation

You can simulate the installation into a real Designer locally. 

- Install the state of your product in your local maven repo by running `mvn clean install` in the repository root.
- In the Designer: use the `CTRL+ALT+I` key-combo to start the product installation from a custom source.
- Provide the path to your `product.json` in URI compatible format (e.g.
 `file:/home/myuser/dev/market/market/connector/myconnector/product.json`) and
proceed to the normal installation process by pressing `OK`.
- Before installing, expand the 'JSON' install block: replace all `${version}` occurrences 
with your locally available version (e.g. `10.0.0-SNAPSHOT`).



# Market Integration

That it can be shown in the official market you need to deploy
your product to a maven artifactory and we need to create a 
new entry in the market.

## Deploy to maven artifactory

All products are integrated with an maven artifactory. Basically you can 
deploy to anywhere but we recommend to use our setup. By default the GitHub
Actions in your repository out of the template will deploy to the GitHub maven package repository.
And we just have added a mirror of this (maven.axonivy.com). All what
you need to do is to start a release build.

![Release Build](https://github.com/axonivy/market/blob/master/doc/img/releaseBuild.png)

The release build will:

1) Deploy the maven artifacts to the GitHub package registry
2) Will tag your repository with the current version
3) Will create a new PR to raise the version to the next development version, which you should approve and merge


## Publish & celebrate

Once you made it to this point, you have already built your first market
product. Please don't keep it private in your local fork, but create an issue [here](https://github.com/axonivy-market/market/issues) 
so that we can publish to the [Axon Ivy Market](https://market.axonivy.com)

It is a pure joy to share re-usable workflow products with the community!
