![Neighborhood Marketplace: A neighborhood's listings as photo cards, with search, category buttons and a price filter.](.github/neighborhood-marketplace.png)

# Neighborhood Marketplace

An open source neighborhood marketplace for neighbors who sell and give away things nearby, with photo listings, search and categories, saved searches and messages between buyer and seller. Use the neighborhood marketplace as it is, or ask an AI agent such as Claude Code for each change your neighborhood needs.

**[Run the neighborhood marketplace on your machine](https://elements.dev/apps/neighborhood-marketplace)**

The app's code is open source and MIT licensed. You pay for the Elements tooling, and a free trial gets you started. Need help? Write to hello@elements.dev.

## Features

- **Browse listings.** Each neighborhood has its own listings with photos and prices. A neighbor searches by words, picks a category, sets a price limit or shows only free things.
- **Post a listing.** A neighbor posts a title, price or free, category, condition, description and up to six photos.
- **Listing status.** A seller marks a listing Available, Pending or Sold. Neighbors who have the listing open see the change right away.
- **Messages.** A buyer writes to the seller from a listing. Each conversation shows both sides' messages, and unread conversations carry a badge.
- **Saved listings and searches.** A neighbor saves a listing to come back to it, or saves a search to repeat it later.
- **Match emails.** When a new listing matches a saved search, the neighbor who saved the search gets an email. A neighbor gets one email per listing however many searches match.

## Elements

You continue building the neighborhood marketplace with your own AI agent and the Elements tooling.

Elements is a build server, full stack framework, Postgres database and deployment, engineered as one system. This neighborhood marketplace is built with these parts of Elements:

- **Sign-in and sessions.** Neighbors sign up with a neighborhood, sign in with a password and only see listings from their own neighborhood.
- **Live tables.** Listings, saved items, conversations and messages update on every open page when a neighbor changes them.
- **File uploads.** A seller attaches up to six photos to a listing.
- **Jobs.** A background job finds the saved searches that match a new listing and sends the emails.
- **Email.** The email that tells a neighbor a new listing matches a saved search.
- **RPC functions.** The browser calls server functions directly, such as the function that creates a listing with its photos.

The build server checks the agent's work as the agent builds: it type checks the server and browser code, applies migrations and reports each error to the agent. A security mistake, such as calling a server-only function from the browser, is a compile error. The agent reads the report and fixes its own mistakes before it tells you a feature is done. The same checks run on every feature you ask for next.
