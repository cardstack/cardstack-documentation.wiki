_Note, wiki articles are non authoritative, draft content. See the wiki [Home page](https://github.com/cardstack/cardstack-documentation/wiki) for more details._

This Quickstart doesn't work yet. It is an example of the type of experience we could aim to deliver for new developers. When we are closer to having the CLI ready, this can go into a PR. 

## Quickstart

Welcome to Cardstack! Follow these step-by-step instructions to make your own full-stack project using the Card SDK.

## Installation

To get started, you will need the following installed on your computer:

- [npm](https://www.npmjs.com/get-npm) or [yarn](https://yarnpkg.com/en/)
- [Node.js](https://nodejs.org/en/) version 8 or higher
- [Docker](https://www.docker.com/get-started) - a free container manager
- Linux and Mac systems should also install [Watchman](https://facebook.github.io/watchman/)

Then, install [the Cardstack CLI](#todo):

```bash
npm install -g @cardstack/cli
```

If you're new to developing in JavaScript, watch [this video](#todo) to see someone setting up their Cardstack developer environment.

## Start the Hub

The Hub is the environment where your Card will run.

```sh
cardstack run
```

Now you should be able to visit `http://localhost:4200` and see the welcome message:

IMAGE

## Add some static content to a Card

The welcome message you saw is displayed on a Card. Open the file at `path/to/file` and change the markup:

```html
some markup
```
 
Your page at `http://localhost:4200` will reload. In your Card template, you can write regular HTML or Ember Handlebars.

## Choose a data source

## Use the data in your Card

## Deploy your project

Cardstack projects can be deployed to any major cloud provider. In this example, we'll use Heroku because it requires minimal configuration and it has a generous free tier that does not require a credit card to use.

If you don't have Heroku already, set up a Heroku account following [these instructions](todo).

Then, to deploy your Card to Heroku, use the following command:

```
cardstack deploy --to herku
```

When it's finished, your app's URL will be shown. Visit it to see your app live!

## Learn more

This is just the beginning of what the Card SDK can do. Follow the Cardstack [Tutorial](#todo) and [Guides](#todo) to add features like authentication, routing, integrating with other data sources, caching, and more!