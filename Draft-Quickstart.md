_Note, wiki articles are non authoritative, draft content. See the wiki [Home page](https://github.com/cardstack/cardstack-documentation/wiki) for more details._

This Quickstart doesn't work yet. It is an example of the type of experience we could aim to deliver for new developers. When we are closer to having the CLI ready, this can go into a PR. 

## Quickstart

Welcome to Cardstack! Follow these step-by-step instructions to make your own full-stack project using the Card SDK.
The result will be an application that has lazy loading, code splitting, intelligent data caching, and some UI components to get you started.

## Installation

First, you need the following installed on your Mac, Linux, or Windows computer:

- [npm](https://www.npmjs.com/get-npm) or [yarn](https://yarnpkg.com/en/)
- [Node.js](https://nodejs.org/en/) version 8 or higher
- [Docker](https://www.docker.com/get-started) - a free container manager
- Linux and Mac systems should also install [Watchman](https://facebook.github.io/watchman/)
- If you are developing in a Windows environment, use [Bash](#todo) if you would like to be able to follow this tutorial exactly as written.

Then, install [the Cardstack CLI](#todo):

```bash
npm install -g @cardstack/cli
```

If you're new to tools like npm, watch [this video](#todo) to see someone setting up their Cardstack developer environment.

## Create the project

The Cardstack CLI creates the files you will need:

```sh
cardstack init my-project-name --tutorial
cd my-project-name
```

The `--tutorial` option will install some UI components and a stylesheet for this tutorial, in addition to the regular Card SDK files.

## Start the Hub

The Hub is the environment where your Card will run.
Make sure Docker is running by double-clicking on it.
Then, in the terminal:

```sh
cardstack run
```

Now you can visit `http://localhost:4200` and see the welcome message:

IMAGE

## Add some static content to a Card

The welcome message you saw is displayed on a Card. Open the file at `templates/default/isolated.hbs` and change the markup:

```html
<Tutorial::nav />
<h1>My first card</h1>
<p>Some text</p>
```
 
In your Card template, you can write regular HTML or Ember Handlebars.
As you make changes, your page at `http://localhost:4200` will reload.

You should see a navbar UI component and your HTML markup:

IMAGE

## Choose a data source

Next, we'll add some data persistence. In this tutorial, we'll create a form that saves results to a Cardstack-generated database.

Run the following command to generate a Card Schema that uses the postgres plugin:

```sh
cardstack generate schema  --postgres
```

You'll see a new Card Schema file, `filename.js`, which has some boilerplate in it to get you started:

```js
// show boilerplate configured to postgres
```

Add a formEntry, where we will store user inputs:

```js
// show adding schema
```

## Save some data using a Card

Now, let's set up an `input` in the card and a submit button. First, we will create our form.

```html
<label for="my-input">
    What is one of your favorite locations for photography?
</label>

<input type="text" id="my-input" value={{this.userEntry}}>

<button>
    Submit
</button>
```

Next, we tell the button what to do when clicked. In your `path/to/card.js` file, let's write a function that we can attach to the button.

```js
@action
submitLocation() {
  // save this.userEntry to postgres
}
```

Now, let's add this form action to the button we made in `path/to/card.hbs`:

```html
<button onclick={{action 'submitLocation'}}>
    Submit
</button>
```

Visit `http://localhost:4200` in your browser. When you click the button, an API request will save the entry to the database!

## Display Card Data

Once you have made some entries, it's time to display them in the app. Add the following to your `path/to/card.hbs`, below the button:

```html
<h1>Previous entries</h1>
<ul>
  {{#each content.formEntries as |entry|}}
     <li>
        {{entry}}
     </li> 
  {{/each}}
</ul>

```

Visit `http://localhost:4200` to see your list of favorite locations.

## Sharing Cards via Workflow

TODO - show card-to-card interactions

## Deploy your app

Cardstack projects can be deployed to any major cloud provider. In this tutorial, we'll show you how to deploy to Azure or Heroku. Since we didn't add authentication into this app yet, keep in mind that anyone can submit things through your form. To learn about authentication, see the "Learn more" section below.

### Azure

Azure is a hosting service with broad international support.

If you don't have Azure already, set up an account following [these instructions](#todo).

Then, to deploy your Card to Heroku, use the following command:

```sh
cardstack deploy --to azure
```

### Heroku

Heroku requires minimal configuration and it has a generous free tier that does not require a credit card to use.

If you don't have Heroku already, set up an account following [these instructions](#todo).

Then, to deploy your Card to Heroku, use the following command:

```sh
cardstack deploy --to heroku
```

When it's finished, your app's URL will be shown. Visit it to see your app live!

## Share your card by publishing to npm:

npm is one of the places where other developers look to discover open source cards that others have made. Would you like to share your card for others to use?

Follow [these instructions](#todo) to set up your npm account for the first time. Fill out the `package.json` for your project to list yourself as the author, add the GitHub project link, and a short description.

Then, submit your Card to npm:

```sh
npm publish ...
```

Visit [npmjs.com](https://npmjs.com) to see the listing for your Card!

## Learn more

This is just the beginning of what the Card SDK can do. Follow the Cardstack [Tutorial](#todo) and [Guides](#todo) to add features like authentication, routing, integrating with other data sources, caching, and more!