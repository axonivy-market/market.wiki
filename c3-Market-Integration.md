# Product

Here are the steps on how your built product can be added to the official Axon Ivy Market.

## Initiate

To get into the Axon Ivy Market you need another Maven artifact called the product artifact. The product artifact includes the product files.

The product artifact is defined in the folder `${project.name}-product`
https://github.com/axonivy-market/market-product/tree/master/%24%7Bproject.name%7D-product

## Product Files

- **README.md**: A markdown formatted text file to promote and describe the features of
  your product. This readme will be shown on your product detail page. You may
  refer to images, such as screenshots, within the file. Simply add such images
  into the product directory (e.g. under ``doc/img/myScreen.png``) and include
  it in your readme with a relative link ```![myFancyFeature](doc/img/myScreen.png)```.
  Demo (## Demo) and Setup (## Setup) section will handled and promote in separate
  tabs in the market.
- **product.json**: The product json file to describe your product integration into
  the market and also the Designer install recipe. See the next section for
  details.


## product.json

This file defines how your product will be installed when a user clicks on the
`Install` button in the [Axon Ivy Market web](https://market.axonivy.com) interface.

The `product.json` must be written in JSON format. We recommend using an editor for this,
such as VS Code.

### Minimal content

You may copy the `product.json` from an existing product, such as the SFTP-Connector [product.json](https://github.com/axonivy-market/sftp-connector/blob/master/sftp-connector-product/product.json), and adapt it for
your needs.

The most important contents of a `product.json` file are:

```
{
  "properties": {
    ....
  }
  "installers": [ {
    ....
    }
  ]
}
```

### Custom installation

You can simulate its installation into a real Designer. Use the `CTRL+ALT+I` combo in the
Axon Ivy Designer to start the product installation from a custom source.
Provide the path to your `product.json` in URI compatible format (e.g.
`file:/home/myuser/dev/market/market/connector/myconnector/product.json`) and
proceed to the normal installation process by pressing `OK`.

### Product Installer Reference

The available installers can be found in the product documentation of the Axon
Ivy Platform: https://developer.axonivy.com/doc/dev/market-installer-reference/



# Market Integration

## Deploy to maven artifactory

## Publish & celebrate

Once you made it to this point, you have already built your first market
product. Please don't keep it private in your local fork, but fire us a pull
request in order to integrate it into the official Axon Ivy Market.

It is a pure joy to share re-usable workflow products with the community!

## How to get in the official market
--> Create a issue

