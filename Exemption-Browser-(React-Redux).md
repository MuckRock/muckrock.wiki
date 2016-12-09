In order to browse exemptions and appeals in a user-friendly way with instant feedback, we use a small Javascript application to interface with the MuckRock API and render this data. To manage the user interface, we use the [React](https://facebook.github.io/react/) framework. To manage the application state, we use the [Redux](http://redux.js.org) framework. The following will explain how they work together to drive this small application, as well as the design decisions that led into using them.

The exemption browser application is located at [`muckrock/muckrock/assets/js/exemptionBrowser`](https://github.com/MuckRock/muckrock/tree/master/muckrock/assets/js/exemptionBrowser).

# File-by-file

## `app.jsx`

The first thing you'll notice about `app.jsx` is the filename. `.jsx` is a filetype extension that indicates that the file uses the `JSX` markup defined by React, which hybridizes Javascript and HTML syntax in order to make it easier to define HTML elements in Javascript.

Working from the bottom of the file up, the exemption browser application is bound to a DOM element with the `id` of `exemptionBrowser`. The application is made up of an `ExemptionBrowserContainer` wrapped by a `Provider` that takes a `store`. [The `store` is a Redux concept](http://redux.js.org/docs/basics/Store.html): a single, immutable dictionary that holds the entire state of the application. The `Provider` connects the store to the React framework.

Above this, the `store` is created from a `reducer` and middleware. A `devTool` is included as well: if your browser has the [Redux DevTools Extension](http://zalmoxisus.github.io/redux-devtools-extension/index.html) installed, then it will be activated (you should install it, it's very helpful!). Finally, above this, the `reducer` is created by combining other reducers. Quickly, [a `reducer` is another Redux concept](http://redux.js.org/docs/basics/Reducers.html): it's a function that given an [action](http://redux.js.org/docs/basics/Actions.html) will deterministically transform a store.

## `reducer.js`

Here we provide all of our reducer logic (how we want to transform a store upon an action) in once place. We provide an `initialState` that defines the default state of the application when it loads.

## `actions.js`

Here we define the actions that inform the `reducer` how to transform the `store`. Most of our actions are simple, and are functions that only return a dictionary with some action `type` and some additional piece of data (inputs to the function are defined when dispatching the action).

Some of our actions, `searchExemptions` and `submitExemption` are more complex, because they involve API calls. These actions are functions that return a function (in other words, a [`thunk`](https://github.com/gaearon/redux-thunk), according to the library we use that makes this possible). The returned functions are then evaluated, and they:

* dispatch actions before making an API call, usually to set up a loading state, or something like that
* return an API call that dispatches a specific action when the request succeeds, using the data returned by the call, and another specific action when the request fails, using the returned error

These are basically compositions of simpler actions we've defined higher in the file, with logic to determine when and how to dispatch those simpler actions.

## `api.js`

Very simple file that sets up a utility to make our API requests.

## `/containers`

The containers directory holds containers, which are React components that interface with the application state and pass data to the presentational components contained within the `/components` directory (see below). Each container provides a mapping between store data and component props. It's more of a utility thing, and makes code reuse easier because we could use the same component with two different containers, mapping different data for each.

## `/components`

The files in our components directory do the heavy lifting of rendering our user interface. It's pretty much vanilla React at this point.

# Stores, reducers, and actions: but why?

This seems like a lot of stuff just to render one microapplication, doesn't it? Well, it is, but an API backed application ends up being pretty complex in its own right. We need to manage loading states and failure states in addition to success states like list views and detail views. We also need to keep the data in-memory as we do this, so we're making the minimum number of remote calls possible.

While I started trying to write this application in something like jQuery, the complexity of just conditionally _rendering_ became complicated really quickly. While on the surface using React with Redux produces more files, what matters is that it affords the application a sensible structure and design pattern. Control only flows in one direction, container → component → action → reducer → store, before looping back to the container again. Because of this, the role of each piece is well defined and predictable. It makes it easier to debug, as well as have actions _over here_ effect components _over there_ without becoming a tangled mess of logic.

I hope that as MuckRock adds more complex, interactive interfaces, this will provide an existing template for those interfaces. For example, I can imagine the task system or request composer being rewritten with Javascript in React and Redux in order to produce a highly interactive but also very maintainable experience.