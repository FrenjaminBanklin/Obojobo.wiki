This text will follow along with the [Obojobo Training Issue](https://github.com/ucfopen/Obojobo/issues/89), which touches briefly on a multitude of Obojobo's mechanics.

# Start the Dev Environment

Follow the instructions on the [Obojobo GitHub Repository's Main Page](https://github.com/ucfopen/Obojobo) to get the Obojobo dev environment running and log in - there's a lot of stuff that goes on in those few steps that I'll have to try remembering to come back and expand on later. Do the branch checkout etc. as well (following the guidelines in the [Obojobo Contributing Wiki page](https://github.com/ucfopen/Obojobo/wiki/Contributing)) then start following the instructions. Follow also the [Obojobo Style Guidelines](https://github.com/ucfopen/Obojobo/wiki/Developer-Code-Style-Guide).

It might not hurt to also run `yarn:test` prior to doing anything just to establish that if anything breaks it's absolutely your fault.

# So You Want a Button in the Module Viewer's Left-Hand Navigation Area

Like the issue supposes, you want to add a button to the left-hand nav area of the module viewer that turns the nav red to indicate some kind of 'red alert' status, and we also want to log when it's turned on and when it's turned off - so we need to be able to write a log to the database and persist the 'red alert' status across page loads.

There are instructions specifying what to put where, but let's pretend they don't exist. Assume only baseline knowledge: React and Flux for the frontend, NodeJS + Express for the backend, PostgreSQL for the database, Jest for unit testing (both ends). Every action generates an event and every event is logged forever in the database for analytical purposes.

The first problem to solve is finding the code that generates the nav area. Obojobo source code (not counting necessary configuration or descriptive code contained in the root directory) is all contained in the `packages` directory. It is further divided up according to the purpose of the code - `app` for application code, `obonode` for OboNode definitions (read more at [the Obojobo docs](https://ucfopen.github.io/Obojobo-Docs/releases/v6.0.1/developers/), mostly things that go into the editor), and `util` for utility functions.

We want to add a button to the nav area, so we need to find the code for the component - it's not one of the nodes available in the editor so it probably won't be with the rest of the OboNode code in `obonode`, and nothing in `util` is being used in the source code, so it's going to be somewhere in `app`. That doesn't narrow it down a whole lot, though.

`app` has six further divisions in it, as follows:
* `obojobo-document-engine`: Contains code pertaining to the rest of the frontend that isn't covered in the other app directories? Seems like a lot of miscellany.
* `obojobo-document-json-parser` Contains code pertaining to translating JSON objects into the Obojobo document engine.
* `obojobo-document-xml-parser`: Contains code pertaining to translating XML objects into the Obojobo document engine.
* `obojobo-express`: Contains code pertaining to the vast majority of the Obojobo backend - API endpoints, database migrations and abstraction models, views, etc.
* `obojobo-module-selector`: Contains code pertaining to learning module lookup and selection.
* `obojobo-repository`: Contains code pertaining to the Obojobo learning module repository, including front end components, backend routes and API endpoints, and database migrations and abstraction models.

Given the basic understanding of what's in all of those, probably the navigation area is somewhere in `obojobo-document-engine`. There's an `index.js` file here that exports two main things: the 'viewer' and the 'editor'. We're looking for the nav area in the viewer, so look further in the `src/scripts/viewer` folder to find the component that renders the nav area.

Now we're in `packages/app/obojobo-document-engine/src/scripts/viewer`, where there are numerous files and subdirectories. The `index.js` here will give a rough idea of what's going on - but since we're looking for the component rendering the navigation area, look at the 'components' part of the export of this file. It's got four things in it: `ViewerApp`, `Logo`, `Header`, and `OboComponent`. It's probably in one of those. Looking at each of the files being required to generate those, eventually it's pretty plain that the only one that makes sense is `ViewerApp`.

`ViewerApp` is exported from `components/viewer-app.js`. Looking at the imports in that, we can see a `Nav`, `NavStore`, and `NavUtil`. All three seem like they'll be important, but `Nav` is probably where the button itself will go.

`components/nav.js` is where the component code is - this is where the actual clickable button needs to be implemented. Throw a `<Button>RED ALERT</Button>` anywhere in there, zip boom pow new button on the page.

STEP ONE COMPLETE.

We want the nav area to turn red to indicate whether it's currently in 'red alert' mode. Per the code guidelines, every class indicating some kind of state must also have a class indicating the opposite of that state - so our `is-red-alert` class will need a counterpart `is-not-red-alert` class. Luckily the `isOrNot` utility method will do this for us, so don't worry too much about it. All of the classes being applied to a component need to be in a single string that's passed to the rendered element's `className` property.

Classes for components are stored right next to the components, so adjacent to `nav.js` there should be a `nav.scss`. Per the style guidelines, a style to indicate the 'red alert' state would be `is-red-alert`. Per the `stylelint` rules, colors have to be stored in variables. Ultimately, we'll probably end up with something like:
```
...

.viewer--components--nav {
	$color-nav-bg-red-alert: #ff0000;
...
	&.is-red-alert {
		background-color: $color-nav-bg-red-alert;
	}
...
```

We don't need any rules for `is-not-red-alert` because there won't be any visual change to indicate it.

In the component's `render` method, all of the classes that should be applied to the component are stored in a constant named `className` - so we'll need to add the `is-red-alert` class to that list somehow. It looks like all of the other variable classes are coming out of the `navState` prop being passed into the component, so this should probably come from there as well. Inside the `render` method for the `ViewerApp` component (the parent component, which we found earlier), we can see that `Nav` is passed the `navState` prop, which itself is `ViewerApp`'s `state.navState`, which is being initialized in `ViewerApp`'s `constructor` method (we can also see that it's being reset any time `onNavStoreChange` is called, and `onNavStoreChange` is being passed as a callback to `NavStore.onChange`, but we'll have to get to that later). It's being given a value in `componentDidMount` after a few asynchronous calls.

First thing that's happening is a call to `APIUtil.requestStart`. `APIUtil` is defined in `obojobo-document-engine/src/scripts/viewer/util/api-util.js`, and handles communication between the document viewer and the backend. The specifics of its `requestStart` method aren't really important right now, since all we care about is adding a button to the nav bar that toggles 'Red Alert' mode. But for posterity, it makes a call to 'api/visits/start' - the code that runs at that point can be found in `obojobo-express/routes/api/visits.js`. What's important is that it provides an object corresponding to this visit to this draft of this document.

Anyway, some stuff happens after the visit object is received. The next method in the promise chain that runs is `APIUtil.getDraft` - again, not really super important what happens there yet, but it provides an object corresponding to the document draft with the provided ID. After that succeeds, `NavStore.init` is run - a bit further down in the code, `ViewerApp`'s `state.navState` is set to the result of `NavStore.getState`, so it's probably time to look at `NavStore`.

`NavStore` can be found at `obojobo-document-engine/src/scripts/viewer/stores/nav-store.js`. `NavStore` is a Flux store. There's [a lot going on with Flux](https://www.cabotsolutions.com/2017/01/detailed-study-flux-react-js-application-architecture), but for now it's easiest to think of it as a way of managing the state of a thing according to events that occur that are relevant to that thing, and potentially making the state of that thing available to components without cluttering those components too much with logic for handling that thing's state.

To catch up a bit, recall that we saw `NavStore.onChange` being fed a callback that alters `ViewerApp.state.navState`. `NavStore` doesn't have its own `onChange` method, but the class it extends (`Common/Flux/Store`) does. We can see that in `obojobo-document-engine/src/scripts/common/flux/store.js`. `onChange` basically just assigns the given callback to run whenever `Dispatcher` receives a change event, which is likely going to be fired by the adjacent `triggerChange` method.

Likewise, `NavStore.getState` isn't really a method on `NavStore`, but on `Common/Flux/Store` - it just returns the store's `state`.

All of that exploration was to figure out where `Nav`'s `navState` prop was coming from and to figure out how to add another state property to track the nav's 'red alert' status. In `NavStore.init`, we'll need to add a property to keep track of whether the red alert status is enabled or not. Presumably we'll be initializing this new property with the rest of the draft/visit data, too. But set it to `false` by default just in case whatever's initializing the store doesn't have the red alert status.
```
class NavStore extends Store {
...
	init(draftId, model, startingId, startingPath, visitId, viewState = {}, isRedAlertEnabled = false) {
		this.state = {
			items: {},
			redAlert: isRedAlertEnabled
...
```
Now that we have a state property that we can read in the `Nav` component, we can go back to the component and assign a class based on it. But first, it's a good idea to add a method to `NavUtil` that can tell us what the red alert status is. At the moment it's pretty simple - it's a boolean on the `NavStore` state, not super complicated - but the idea is to extract any potential future logic for determining 'is red alert on; yes or no' out of the controller, so this method would save the trouble in the future.

```
const NavUtil = {
...
	isRedAlertEnabled(state) {
		return state.redAlert
	}
...
```

Then we just have to pass `navState` into that method and assign its return to a value for use.

```
export default class Nav extends React.Component {
...
	render() {
...
		const isRedAlertEnabled = NavUtil.isRedAlertEnabled(navState)
		const className =
			'viewer--components--nav' +
...
			isOrNot(isRedAlertEnabled, 'red-alert')
...
```
Just keep in mind that this is a string, so don't leave any hanging plus signs.

So now we have a button on the page, `NavStore` has a state property to keep track of red alert status, and (presumably) classes are being applied correctly based on the value of it - now we need to rig up the button to tell the store to change the red alert status. We can see elsewhere in `Nav` that there are numerous methods in `NavUtil` that interpret the state from `NavStore` and make changes to it, so `NavUtil` is probably the most prudent place for a method that changes the value of `NavStore.state.redAlert`.

Call it `setRedAlert` per code guidelines, and have it take in a boolean value we want the red alert status to be. To change the state we'll need to trigger an event in the dispatcher and pass a value to it, like:
```
const NavUtil = {
...
	setRedAlert(redAlert) {
		return Dispatcher.trigger('nav:setRedAlert', {
			value: {
				redAlert
			}
		})
	}
...
```
We also need to add an `onClick` listener to the button we made in the `Nav` component to actually run this code. Since we have to pass an argument to the new method, we'll need a method that calls the new `NavUtil` method which is itself triggered by clicking the button.

In the interest of not defining a whole new function every time the nav element is re-rendered, attach a method to the class that we can use instead. Per code guidelines, it should probably be called `onRedAlertClick`. In order to make it usable, you'll have to bind it to the class in the constructor, like so:
```
	constructor(props) {
		super(props)
...
		this.onClickRedAlert = this.onClickRedAlert.bind(this)
	}
```
And then define it elsewhere like:
```
	onClickRedAlert() {
		const isRedAlertEnabled = NavUtil.isRedAlertEnabled(this.props.navState)
		NavUtil.setRedAlert(!isRedAlertEnabled)
	}
```

Then add the `onClick` handler to the button:
```
<Button onClick={this.onClickRedAlert}>
```

This won't do anything unless there's a corresponding event for the dispatcher to listen for, though. In `NavStore`, look for the part of the code where all the dispatcher's events are defined, and add a new one for the `nav:setRedAlert` event we're planning on using.
```
class NavStore extends Store {
...
		Dispatcher.on(
			{
				'nav:setRedAlert': payload => {
					this.state.redAlert = payload.value.redAlert
					return this.triggerChange()
				},
...
```

Now clicking the button we added will toggle the background between red and white. Woo.

STEP TWO COMPLETE.


