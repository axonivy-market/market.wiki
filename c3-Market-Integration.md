# Market Integration

Here are the steps on how your built product can be added to the official Axon Ivy Market.

## Initiate

1. Create a private fork of this repository by clicking on this [fork](https://github.com/axonivy/market/fork) link.
1. Clone the forked repository to your computer.
1. Create a new directory with the name of your product under the `market` directory of
   your local `Axon Ivy Market` repository fork. Within this directory the
   following files are essential and must exist:


## Product Files

- **README.md**: A markdown formatted text file to promote and describe the features of
  your product. This readme will be shown on your product detail page. You may
  refer to images, such as screenshots, within the file. Simply add such images
  into the product directory (e.g. under ``doc/img/myScreen.png``) and include
  it in your readme with a relative link ```![myFancyFeature](doc/img/myScreen.png)```.
  Demo (## Demo) and Setup (## Setup) section will handled and promote in separate
  tabs in the market.
- **logo.png**: An image displaying your product or brand icon. It will be used
  on the market search overview page, in the header of the product detail page
  and in the Axon Ivy Designer install wizard. The logo must be square shaped.
- **meta.json**: The product meta file to describe your product integration into
  the market and also the Designer install recipe. See the next section for
  details.


## Product meta.json

This file defines how your product is being integrated into the [Axon Ivy Market
web](https://market.axonivy.com) interface and its install procedure.

The meta.json must be written in JSON format. We recommend using an editor for this,
such as VS Code.

### Minimal content

You may copy the `meta.json` from an existing product, such as the Sftp-Connector [meta.json](https://github.com/axonivy/market/blob/master/market/connector/sftp/meta.json), and adapt it for
your needs.

The most important contents of a `meta.json` file are:

```
{
	"id": "mytechnicalproductid",
	"name": "Product name under which it should be published in the market",
	"description": "Comprehensible short description",
	"listed": false,
	"vendor": "Axon Ivy AG",
	"platformReview": "4.5",
	"sourceUrl": "https://github.com/axonivy/market",
	"language": "English",
	"industry": "Cross-Industry",
	"compatibility": "9.2+",
	"type": "connector",
	"tags": ["list", "of", "search", "tags" ],
	"installers": [
		{
			....
		}
	]
}
```

As `type` you need to choose one of "connector", "process", "solution" or "util".

### Custom installation

Once you set the `id` and `name` of your product in the `meta.json` you can already
simulate its installation into a real Designer. Use the `CTRL+ALT+I` combo in the
Axon Ivy Designer to start the product installation from a custom source.
Provide the path to your `meta.json` in URI compatible format (e.g.
`file:/home/myuser/dev/market/market/connector/myconnector/meta.json`) and
proceed to the normal installation process by pressing `OK`.

### Product Installer Reference

The available installers can be found in the product documentation of the Axon
Ivy Platform: https://developer.axonivy.com/doc/dev/market-installer-reference/

## Publish & celebrate

Once you made it to this point, you have already built your first market
product. Please don't keep it private in your local fork, but fire us a pull
request in order to integrate it into the official Axon Ivy Market.

It is a pure joy to share re-usable workflow products with the community!
