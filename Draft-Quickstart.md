_Note, wiki articles are non authoritative, draft content. See the wiki [Home page](https://github.com/cardstack/cardstack-documentation/wiki) for more details._

## An important note

This quickstart is a forward-looking design document that informs our next steps of development, and should not be used to build Cards yet. It does not work as-written currently. After there is a release of the CLI and the quickstart is published to [docs.cardstack.com](https://docs.cardstack.com/), that is the point where developers should give it a try, so stay tuned on Discord and Twitter for announcements. Technical progress is tracked in Issues, if you would like to follow along with which part we're working on next!

The goal of this quickstart is to keep it as short and sweet as possible. The target audience is developers who are comfortable with command line tools. More documentation work is underway with detailed information, in a resources that we refer to as the Cardstack Guides. The Guides will have resources for both technical and non-technical audiences.

## Quickstart

Welcome to Cardstack! Follow these step-by-step instructions to make your own full-stack project using the Card SDK.
The result will be an application that has lazy loading, code splitting, intelligent data caching, and some UI components to get you started.
## Installation

First, you need the following installed on your Mac, Linux, or Windows computer:

- [git](https://git-scm.com/)
- [npm](https://www.npmjs.com/get-npm) and [Node.js](https://nodejs.org/en/)
- [yarn](https://yarnpkg.com/en/)
- [Docker](https://www.docker.com/get-started) - a free container manager
- [Ember CLI](https://cli.emberjs.com/release/)
- Linux and Mac systems should also install [Watchman](https://facebook.github.io/watchman/)
- If you are developing in a Windows environment, use [Bash](https://docs.microsoft.com/en-us/windows/wsl/install-win10) if you would like to be able to follow this tutorial exactly as written.
- It is optional, but recommended, to install the [Ember Inspector](https://guides.emberjs.com/release/ember-inspector/) for debugging your front end work.

Developers should be familiar with JavaScript, HTML, and git in order to follow
along with these Guides.

Then, install the Cardstack CLI:

Future:

```bash
npm install -g @cardstack/cli
```

Current:
```bash
git clone https://github.com/cardstack/cardstack.git
cd cardstack
yarn install
alias cardstack='node ~/<path to cardstack repo>/cardstack/packages/cli/bin/cardstack.js'
```

## Start up the backend services

`cardstack start`

This will ensure that the supporting Docker services are running and then start the Cardstack Hub (the standardized backend/server that supports all cards). You only need to run this one time to support all local card development, no matter how many card projects you are working on.

## Create a Card

The Cardstack CLI creates the files you will need:

Future:

```sh
cardstack new my-card-name
cd my-card-name
cardstack play .
> Your card is loaded into the Hub, preview it at
> http://localhost:4200/?isolate=your-card/new
```
Now you can follow the link and see the welcome message:

Your card contains files like:

 - `components/isolated.hbs`
 - `components/isolated.js`
 - `components/isolated.css`
 - `components/embedded.hbs`
 - `components/embedded.js`
 - `components/embedded.css`

All cards present in two different formats: *isolated* and *embedded*. The *isolated* format is the "full screen" format, the *embedded* format is small and intended to appear inside other cards.

Current:
```
cardstack new my-card-name
```

This will generate the files. `cardstack play` is a work in progress. Everything after this point describes the work plan.

## Add some static content to a Card

We'll start by working on the isolated template.

Open the file at `components/isolated.hbs` and change the markup:

```html
<h1>My first card</h1>
<p>Some text</p>
```

In your Card template, you can write regular HTML or Ember Handlebars.
As you make changes, your page at `http://localhost:4200` will reload. (It's not necessary to keep running `cardstack play`.)

## Adding some dynamic content to a Card (UI is only editing instances)

 - tell the user how to edit the schema.js file directly
 - have them put the `{{card.title}}` reference into the template
 - now you see a editable field in the right edge
 - if you fill it out, the right edge now shows an unsaved state
 - when you save, we visually show that your new card instance goes *somewhere*. Probably into the bottom edge, because that's always available as a generic card browser.
 - you can swap between instances using the bottom edge
 - you can hit "New" and start with a blank instance.
 - you can delete instances
 - your instances are actually saved in ~/.cardstack/your-stuff-repo

---

(getting to here first seems good)

---

## Adding some dynamic content to a Card (fancy version, UI is also editing definitions)

 - add the template reference to the content *first*: `{{card.title}}`
 - shows a message in the right edge about unknown field title, with a button to create it
 - when you create it you get to pick its field-type
 - when you create it, we are writing out an updated schema.js file for you in the definition.
 - now you see a editable field in the right edge
 - if you fill it out, the right edge now shows an unsaved state
 - when you save, we visually show that your new card instance goes *somewhere*. Probably into the bottom edge, because that's always available as a generic card browser.

## Search for and integrate a third-party card with interesting features

 - use card embedding to synthesize a dashboard combining some of your own info and some of the third-party sourced info

## Create your second card and see that is works nicely with the first

There's no separate "project" to work in, if you make a separate card, all your existing stuff is still visible and integrated.

## Deploy your app

Cardstack projects can be deployed to any major cloud provider. In this tutorial, we'll show you how to deploy to Azure or Heroku. Since we didn't add authentication into this app yet, keep in mind that anyone can submit things through your form. To learn about authentication, see the "Learn more" section below.

### Azure?
### Heroku?

## Share your card

Get your card into the catalog that we searched earlier, so other people can build off it.

Publish to NPM?
Register with The Card Catalog?

## Learn more

This is just the beginning of what the Card SDK can do. Follow the Cardstack [Tutorial](#todo) and [Guides](#todo) to add features like authentication, routing, integrating with other data sources, caching, and more!

# V3

- adopting a card via UI? a bottom-edge card browser
