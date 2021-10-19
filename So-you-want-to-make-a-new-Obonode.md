I'm going to try making an obonode from scratch.

Documentation on how obonodes work basically doesn't exist.

Documentation on how to add to the obonode library definitely doesn't exist.
Therefore I have no idea what I'm doing, despite the Slate docs saying:
```Slate lets you build rich, intuitive editors... without your codebase getting mired in complexity.```

So apparently obonode code isn't complex, I'm just not smart enough to understand how 78 separate files of uncommented black voodoo code magically combine to render a paragraph of text on the screen. My bad.

Well, there's [this wiki page](https://github.com/ucfopen/Obojobo/wiki/Anatomy-of-an-Obojobo-Node-or-Chunk) - but aside from pointing out the absolute bare minimum possible required files (and I highly suspect this page is out of date anyway), there's nothing here that explains how obonodes work or what goes into creating one from scratch.

There's also [this page in the official documentation](https://ucfopen.github.io/Obojobo-Docs/releases/v12.1.0/developers/) but if I'm being honest it seems less like a 'here's how obonodes work' and more like a 'here's what obonodes have in them and if you use the XML/JSON editor to write your content like a psychopath and any of this is missing everything will break', and I can barely make heads or tails of what these pages are trying to convey anyway.

Saying it here: As I write this I'm going to frequently point out how we're either making things up or copy/pasting them from existing code because there's no documentation. I'm doing this because the fact that there's no documentation for arguably the most complicated and important aspect of Obojobo annoys the absolute crap out of me. Presumably most of this snark will be removed whenever I translate this into an actual document for public consumption. In the meantime it helps me vent some small portion of my frustration with how convoluted and aggravating this process is, so bear with me.

So I'm going to keep my stream of thought notes here as I stumble through this ordeal. Hopefully at the end I'll have a functional obonode and enough notes here that I can translate into a 'how-to' guide for others to use in the future. Or maybe if anybody's observing the growth of this page as I slog through this process and happens to know what they're doing, they can drop nuggets of wisdom that can potentially be used to enrich whatever I end up with.

As the great Charles Martinet once said:
https://www.youtube.com/watch?v=7VvkXA6xpqI

STEP ONE:
Create a new folder under `packages/obonode`.

I'm working on https://github.com/ucfopen/Obojobo/issues/1882. I had considered maybe modifying the 'obojobo-chunks-text' node - but adding logic to insert an image and then handle wrapping the text around that image and then also still support all of the other transformational options of a text node without breaking any of the existing functionality seems pretty daunting considering I have no idea how obonodes work. I then considered modifying the 'obojobo-chunks-figure' node - but adding logic to change the position of the figure and also optionally have text that wraps around said image without also breaking how captions are handled seems pretty daunting considering I have no idea how obonodes work.

So I'm going to try to create a whole new 'obojobo-chunks-text-image' node that will serve as a sort of wrapper for the two. This way (assuming I can pull it off) the text chunk and the image chunk will remain unchanged and still have their own functionality (barring any modifications I have to make in order to support their usage in the new chunk), and all the fun new complications can be contained in a separate chunk to (hopefully) prevent breaking anything that already exists.

STEP TWO:
Like the single existing wiki page says, the `index.js` file of an obonode is kind of the first stop that Obojobo makes on its journey of discovery. So let's figure out what goes in there.

Again, there is no documentation - so we're kind of stuck looking at the existing obonodes and trying to figure out what's going on based on those.

I assume even this file has a lot of potential for nuance that I'm going to miss because there's no documentation, so let's just hope for the best.

So we create that file. Now we have a `packages/obonode/obojobo-chunks-text-image/index.js`. What goes in there?
Since there's no documentation, we'll just have to check the index.js file of an existing chunk and see if we can figure out what's going on. Since this is kind of like the existing text chunk, let's look at `packages/obonode/obojobo-chunks-text/index.js`.

```
module.exports = {
	obojobo: {
		clientScripts: {
			viewer: 'viewer.js',
			editor: 'editor.js'
		}
	}
}
```

It's a start, I guess. But we have no idea what these mean. Or what's accessing them. So maybe we should start by taking a few steps back.

STEP ZERO:

What's even looking for this file?

It's an `index.js` file so I guess it'll just be loaded by default for whatever's `import`ing or `require`ing these directories. From what I can tell, there's even MORE undocumented automagic going on in the compilation/build process that's finding all of these packages, importing them, parsing these `index.js` files into objects and then using the `clientScripts` key to add the given files to a list of Webpack entries. The specifics of that are probably not super important for the creation of the obonode itself, but it's probably worth knowing that the `gatherClientScriptsFromModules` method in `packages/util/obojobo-lib-utils/index.js` seems to be what's pulling these keys out and doing work with them.

Comparing the code above to the `index.js` file in just about any other obonode, `obonode/obojobo-chunks-materia` for example, quickly reveals that there are way more things that could be in there besides just `clientScripts`. No documentation to tell us why though, so we'll just ignore all that for now.

So we're assuming that some combination of that util function and webpack will be grabbing this file and using `clientScripts` to intelligently generate a list of files to build with it. Fair enough.

STEP THREE:

So we have an `index.js` file and that's got a `clientScripts` key pointing out two things: `viewer.js` and `editor.js`. We don't really know what those are because there's no documentation. But we've already copied and pasted this file from another obonode, so let's do the same for those two. From top to bottom, `viewer.js`. I guess we can at least start by basing this on `packages/obonode/obojobo-chunks-text/viewer.js`:

```
import Common from 'obojobo-document-engine/src/scripts/common'
import ViewerComponent from './viewer-component'

Common.Registry.registerModel('ObojoboDraft.Chunks.Text', {
	adapter: Common.chunk.textChunk.TextGroupAdapter,
	componentClass: ViewerComponent,
	default: true,
	type: 'chunk'
})
```

Okay, so it looks like this is adding some information to a registry of some kind. The actual thing doing that is in [packages/app/obojobo-document-engine/src/scripts/common/registry.js](https://github.com/ucfopen/Obojobo/blob/master/packages/app/obojobo-document-engine/src/scripts/common/registry.js#L78). It seems like this is combining the object provided with a set of reasonable defaults and then adding the resulting object to a (I assume) globally available map with the key of `ObojoboDraft.Chunks.Text`. This particular one also appears to be using some kind of [standard adapter](https://github.com/ucfopen/Obojobo/blob/master/packages/app/obojobo-document-engine/src/scripts/common/chunk/text-chunk/text-group-adapter.js) which has some method in it which I assume are being called elsewhere in the document engine to handle content dynamically. Assuming `ObojoboDraft.Chunks.Text` is being used to keep track of this specific obonode, we'll probably want to update our new copy to `ObojoboDraft.Chunks.TextImage`. Not sure what the adapter is about yet, so leave it for now and we can change it later if we have to.

On to `editor.js`. May as well copy that one from the same place. Original:

```
// Main entrypoint for editor
import Common from 'obojobo-document-engine/src/scripts/common'
import EditorNode from './editor-registration'

// register
Common.Registry.registerEditorModel(EditorNode)
```

This one's pretty much just a shell for whatever is in `./editor-registration.js`, which is [not insignificant](https://github.com/ucfopen/Obojobo/blob/master/packages/obonode/obojobo-chunks-text/editor-registration.js). It's not immediately evident what all in here is going to be useful for us, but we can see that there's really only one thing being returned:

```
const Text = {
	name: TEXT_NODE,
	menuLabel: 'Text',
	icon: Icon,
	isInsertable: true,
	isContent: true,
	helpers: Converter,
	json: {
		emptyNode
	},
	plugins
}

export default Text
```

There are some imports earlier in the file, we'll need the relevant ones of those and create the new files in the correct locations.
`TEXT_NODE` is just a constant set earlier to 'ObojoboDraft.Chunks.Text', so we can swap that out with the same string we used in our new `viewer.js` above. Not knowing what anything in `plugins` is doing, let's just pretend it doesn't exist. `emptyNode` corresponds to an adjacent .json file describing what I assume is the 'default' JSON structure of the obonode, and `Icon` is an adjacent SVG. `Converter` is yet another [huge file](https://github.com/ucfopen/Obojobo/blob/master/packages/obonode/obojobo-chunks-text/converter.js) with a lot going on in it, so we'll probably have to deal with that next. First, though, this'll probably be our end result for the time being:

```
import Converter from './converter'
import Icon from './icon'
import emptyNode from './empty-node.json'

const TextImage = {
	name: 'ObojoboDraft.Chunks.TextImage',
	menuLabel: 'Wrapped Text + Image',
	icon: Icon,
	isInsertable: true,
	isContent: true,
	helpers: Converter,
	json: {
		emptyNode
	}
}

export default TextImage
```

So now we need a few files - `converter.js`, `empty-node.json`, and `icon.js`.
`empty-node.json` is probably the easiest one to start with, since it's just a JSON object. It seems like this is the general format:

```
{
	"type":"ObojoboDraft.Chunks.NodeType",
	"content":{},
	"children":[]
}
```

We're going to be cobbling something together that contains both an image and text, so let's try this:

```
{
	"type":"ObojoboDraft.Chunks.TextImage",
	"content":{},
	"children":[
		{
			"type":"ObojoboDraft.Chunks.Figure",
			"content": {
				"size": "small",
				"alt": null,
				"url": null,
				"height": null,
				"width": null,
				"captionWidth": "image-width"
			},
			"children": [{ "text": "" }]
		},
		{
			"type":"ObojoboDraft.Chunks.Text",
			"subtype":"ObojoboDraft.Chunks.Text.TextLine",
			"content":{ "indent":0, "align": "left" },
			"children":[{ "text": "" }]
		}
	]
}
```

`icon.js` is pretty much just a React component containing an SVG to be used as the obonode's icon in the content creator. I ended up stealing the document engine icon for indentation and replacing the triangle with a hollow square:

```
import React from 'react'

const Icon = () => (
	<svg xmlns="http://www.w3.org/2000/svg">
		<path d="M16.7,8H25v1h-8.3V8z M16.7,13H25v1h-8.3V13z M7,18h18v1H7V18z M7,23h18v1H7V23z"/>
		<path d="M7,14h7.7V8H7V14z M8.2,9h5.2V13H8.2V9z"/>
	</svg>
)

export default Icon
```

From what I can see in other obonodes, `converter.js` only really needs to return an object containing two things: a `slateToObo` function to generate an Obojobo node from a Slate node, and a `oboToSlate` funtion to generate a Slate node from an Obojobo node. Since I have no idea what those do and the [converter.js for the Text obonode](https://github.com/ucfopen/Obojobo/blob/master/packages/obonode/obojobo-chunks-text/converter.js) is pretty intimidating, I'll just copy [the one for the Figure obonode](https://github.com/ucfopen/Obojobo/blob/master/packages/obonode/obojobo-chunks-figure/converter.js) instead.

Will it work? Who knows!

STEP FOUR:

So it doesn't show up as an option for a new node in the editor yet, because we haven't made any of the necessary changes to the document engine to include the new obonode. Which changes are those? Dunno! No documentation! So if we open up the inspector we can see that one of the CSS classes being applied to the thing we're looking for is `insert-menu`. If we do a file search for that we find a few things - but the one we're probably interested in is [the oboeditor editor-component.js](https://github.com/ucfopen/Obojobo/blob/master/packages/app/obojobo-document-engine/src/scripts/oboeditor/components/node/editor-component.js) component, which is where the `InsertMenu` component is provided with all of the options for new node types. Here we can see it being given a `dropOptions` prop, which is provided whatever `Common.Registry.insertableItems` is.

Okay. So now we do a search for `insertableItems`. It looks like the relevant code for the registry is [all in one place](https://github.com/ucfopen/Obojobo/blob/master/packages/app/obojobo-document-engine/src/scripts/common/registry.js), at least. We can see a `insertableItems` getter here which is running a `forEach` on some `insertMenu` variable, which itself is imported from [this file](https://github.com/ucfopen/Obojobo/blob/master/packages/app/obojobo-document-engine/config/insert_menu.json).
So ultimately the thing that determines which things appear in the editor as usable node types is a single JSON array in its own file. Sure would've been nice if that was documented somewhere so I didn't have to spend five minutes looking for it.

Anyway. Add `ObojoboDraft.Chunks.TextImage` somewhere in here and see what happens.

Nothing. Why? Dunno! No documentation!

Okay, back to the registry code. Looks like there's a call to `items.get`, and if the result of that is falsy it doesn't insert anything into the list of options. So our thing is probably not tripping it. Throw a `console.log` in there and sure enough, `item` for a `className` of 'ObojoboDraft.Chunks.TextImage' is undefined. So what do we do? We've kind of already seen the `registerModel` method nearby, that's probably failing to do something important for our new obonode. Probably because we didn't set something up properly. Because we didn't know what to do. Because there's NO. DOCUMENTATION.

Dropping some `console.log`s in the `registerModel` method suggests that we're not even getting that far with our new obonode. AWESOME. OFF 
TO A GREAT START.

Okay, so the method we're actually trying to call in our code is `registerEditorModel`, so something must be going wrong in there. Putting some `console.log`s in that one reveals that it isn't even getting THAT far. So it looks like the code we've written already isn't even running. 

Why? Dunno! No documentation!

So there must be another list somewhere that we have to add to before our new obonode will start getting picked up by whatever black voodoo nonsense keeps Obojobo running. Cool! Where is that?

Dunno! No documentation!

So let's just do a file search for, I dunno, a directory or something I guess? Let's try 'obojobo-chunks-materia', see what we get.
Looks like a 'workspaces' key in the top-level package.json contains a list of all the obonode directories individually. I assume this is being parsed somewhere in order to tell Webpack what to build. Because Obojobo is a single repo made up of a few dozen smaller repos for... reasons? In case some maniac somewhere wants to use one specific package from Obojobo but not the whole thing? I honestly don't understand the rationale, but whatever. Let's add 'packages/obonode/obojobo-chunks-text-image' to that list and see what changes.

Nothing.

Okay. Try canceling out of the current `yarn dev` and running it again to see what changes.

Nothing.

Cool, so that didn't accomplish anything either.

Why? Dunno! No documentation!

Clearly we're still missing something, so let's do another global text search for 'ObojoboDraft.Chunks.Materia' and see where else it's being used, maybe we'll stumble over the solution.

So I can see [another file](https://github.com/ucfopen/Obojobo/blob/master/packages/app/obojobo-document-json-parser/src/node-parser.js) that looks like it's meant to aggregate valid/usable obonodes. It looks like each item in `parserMap` refers to a separate file intended to accomplish... something. I guess translating JSON back into React? I dunno. No comments, no documentation.
So since we have no idea what we're doing here, just make a new file, `packages/app/obojobo-document-json-parser/src/parsers/text-image-node-parser.js` and copy the code from [the one written for the Materia obonode](https://github.com/ucfopen/Obojobo/blob/master/packages/app/obojobo-document-json-parser/src/parsers/materia-node-parser.js) and swap out 'Materia' with 'TextImage' and hope for the best. Then add a corresponding line in the `node-parser.js` file we were looking at a second ago.

Doesn't look like it did anything. Restart `yarn dev` I guess, whatever.

Aaaaand nothing happened. Amazing. Welp. Let's look at those search results again.
Looks like there's a line in [this file](https://github.com/ucfopen/Obojobo/blob/master/packages/app/obojobo-document-xml-parser/src/name-transformer.js) corresponding to each obonode type. Probably worth throwing another one in there for our new obonode. Did that do it?

NOPE.

Well, I'm all out of ideas. The only other thing I can see is that every other obonode has a ton of other files - `package.json`, `babel.config.js`, various `.ignore` files, some other configs... which don't seem like they should be important just to, y'know, make an obonode work in Obojobo... but since Obojobo is apparently set up so that any single piece of it could work on its own in some hypothetical foreign app while also working in the app that they were designed to work in, all of that seemingly extra crap is probably mandatory.
Would've been nice if that requirement was documented somewhere.

It looks like the dot files and `babel.config.js` are exactly the same between all obonodes, so those are easy copy/pastes. `package.json` seems to be mostly common between any two obonodes, with exceptions for individual dependencies. Since I have no idea what/if any dependencies this new obonode is going to have, I'll just copy [the one from the Text obonode](https://github.com/ucfopen/Obojobo/blob/master/packages/obonode/obojobo-chunks-text/package.json) and modify the 'name' key to 'obojobo-chunks-text-image'. Also the 'description' key accordingly. Let's restart `yarn dev` again to see if anything new happens.

Nope. Fantastic.

Turns out the secret that whole time was to re-run `yarn install` in the root directory. Because despite the files being where they were supposed to be, the whole absurd monorepo/workspaces setup meant that they actually weren't being recognized until yarn had a chance to 'install' them or something. Like the files were there but they weren't being built by webpack until they were symlinked in the node_modules directory or something? Who knows.

But y'know what would've maybe helped us figure this whole thing out almost immediately?

Documentation.

So okay. It's actually running our code now. Guess we can get rid of those console.logs we were desperately hoping would reveal our mistakes. And now we can see some errors in the terminal because we didn't end up making a `viewer-component.js` file. But hey, our icon is showing up in the bar to insert new nodes now. So that's progress, I guess.
`viewer-component.js` appears to be where the React component for the viewer half of an obonode goes. Dunno what all that's going to look like yet, so let's just throw something in there as a placeholder.

```
import React from 'react'
import Viewer from 'obojobo-document-engine/src/scripts/viewer'

const { OboComponent } = Viewer.components

const Text = props => (
	<OboComponent model={props.model} moduleData={props.moduleData}>
		<div>This will eventually be an image wrapped in text.</div>
	</OboComponent>
)

export default Text
```

No compilation errors and our new icon still shows up. Cool. Clicking it accomplishes nothing but spawns a few console errors. Not cool. But at least it's something.

So that error is:

```
Uncaught TypeError: Cannot read properties of null (reading 'decorate')
    at VisualEditor.decorate (visual-editor.js:633)
```

That line is:

```
if (item && item.plugins.decorate) {
```

If memory serves, some of the other obonodes' `editor-registration.js` files had `plugins` as a key on the object they were returning, so we probably need to at least have something in there. Modifying it to:

```
import Converter from './converter'
import Icon from './icon'
import emptyNode from './empty-node.json'

const TextImage = {
	name: 'ObojoboDraft.Chunks.TextImage',
	menuLabel: 'Wrapped Text + Image',
	icon: Icon,
	isInsertable: true,
	isContent: true,
	helpers: Converter,
	json: {
		emptyNode
	},
	plugins: {}
}

export default TextImage
```

Changes the error when we click on the icon in the editor to:

```
Uncaught TypeError: item.plugins.renderNode is not a function
    at VisualEditor.renderElement (visual-editor.js:673)
```

Hey, at least we can see things happening now. So it looks like there HAS to be a `renderNode` function in the `plugins` key registered to the editor. Documentation could've told us that. Looking at other nodes, it seems like `renderNode` literally just returns a React component - odds are the intention here is to have an adjacent `editor-component.js` file, but for now let's just have it return a div or something just to make sure nothing else is going wrong. Also we're going to need to import React.

```
import React from 'react'
import Converter from './converter'
import Icon from './icon'
import emptyNode from './empty-node.json'

const TextImage = {
	name: 'ObojoboDraft.Chunks.TextImage',
	menuLabel: 'Wrapped Text + Image',
	icon: Icon,
	isInsertable: true,
	isContent: true,
	helpers: Converter,
	json: {
		emptyNode
	},
	plugins: {
		renderNode(props) {
			return <div>
				Wrapped Text + Image Component
			</div>
		}
	}
}

export default TextImage
```

New error:

```
slate-react.js:1261 Uncaught Error: Cannot resolve a DOM node from Slate node: {"text":""}
```

This probably has something to do with either the `slateToObo` or `oboToSlate` functions in the adjacent `converter.js` file. Unclear how, exactly... since putting a `console.log` in both of them and trying to create a new TextImage node yields nothing, suggesting that it's not even making it that far. Putting one in `editor-registration.js`'s `plugins.renderNode` function reveals that it at least gets that far, however. So something about trying to render a plain div with some text in it is objectionable to Slate, I guess. But don't forget:
```Slate lets you build rich, intuitive editors... without your codebase getting mired in complexity.```

So it's definitely not because Slate is needlessly complicated. It's because I'm an idiot.

So let's look at other obonode types that actually work and see if we can figure out what we're still missing. Gonna look at `obojobo-chunks-break` since it's literally just a horizontal line. Thinking back, I probably should have based everything on that. Oh, well.

Looking at the `converter.js` for the Break node, we can see a line in `oboToSlate` that we don't have - ```slateNode.children = [{ text: '' }]```

So adding that to the same file for our new node and trying again does... nothing. Okay. So. Looking instead at `editor-registration.js` for the Break node, it clearly uses an adjacent `editor-component.js` file instead of just inlining the React component being returned. Fine, whatever. May as well follow convention and create a separate file.

So our new `editor-component.js` file:

```
import React from 'react'
import withSlateWrapper from 'obojobo-document-engine/src/scripts/oboeditor/components/node/with-slate-wrapper'

const TextImage = props => (
	<div>
		Wrapped Text + Image Component
	</div>
)

export default withSlateWrapper(TextImage)
```

Seems like the `withSlateWrapper` bit is critically important.

And of course it changes `editor-registration.js`:

```
import React from 'react'

import Converter from './converter'
import Icon from './icon'
import emptyNode from './empty-node.json'

import EditorComponent from './editor-component'

const TextImage = {
	name: 'ObojoboDraft.Chunks.TextImage',
	menuLabel: 'Wrapped Text + Image',
	icon: Icon,
	isInsertable: true,
	isContent: true,
	helpers: Converter,
	json: {
		emptyNode
	},
	plugins: {
		renderNode(props) {
			return <EditorComponent {...props} {...props.attributes} />
		}
	}
}

export default TextImage
```

Hey look at that, it didn't change anything. Great. So the Break component is also importing [this file](https://github.com/ucfopen/Obojobo/blob/master/packages/app/obojobo-document-engine/src/scripts/oboeditor/components/node/editor-component.js) here and returning a `Node` component with what I assume is the actual stuff we want inside it. Looks like every other obonode does the same thing, so this is probably important. May as well. New `editor-component.js`:

```
import React from 'react'
import Node from 'obojobo-document-engine/src/scripts/oboeditor/components/node/editor-component'
import withSlateWrapper from 'obojobo-document-engine/src/scripts/oboeditor/components/node/with-slate-wrapper'

const TextImage = props => (
	<Node {...props}>
		<div>
			Wrapped Text + Image Component
		</div>
	</Node>
)

export default withSlateWrapper(TextImage)
```

Look at that, no change whatsoever. This is the definition of insanity.

Maybe because the `children` key in `empty-node.json` isn't empty? Nope. Nothing there, either. No matter what we do, it gets as far as returning a React component from `plugins.renderNode` and then it throws the same error.

Converting the editor component from a functional component to a class-based component accomplishes nothing. Can put a `console.log` in the `render()` and see that it's making it that far, which is... nice, if not even a little bit helpful.

Turns out Googling the error message was the secret key. Had to render `this.props.children` out somewhere. Don't forget:
```Slate lets you build rich, intuitive editors... without your codebase getting mired in complexity.```

Absurd.

Okay. So something is rendering now. Against all odds.

So the `empty-node.json` is including a Figure chunk and a Text chunk, except that's probably a bad idea because it's treating them both as their own chunks instead of as children of this new chunk. So maybe that's not what that file is for. Dunno how else to use it though, because there's no documentation. So let's just replace it with something simpler for now:

```
{
	"type":"ObojoboDraft.Chunks.TextImage",
	"content": { },
	"children": [{ "text": "" }]
}
```

Okay then. Nothing shows up, but we're kind of expecting that. Keep getting an annoying console error about trying to perform state updates on unmounted components but we're just gonna ignore that for the time being.

So - now to actually try doing the thing. Since the `empty-node.json` idea didn't work. The hope was that we'd be able to just make a wrapper component and insert a Figure and Text node into it so that they could still have all of their necessary bits and pieces, but outside of them we could maybe orchestrate text wrapping somehow. Seems like that's just not in the cards. Remember:
```Slate lets you build rich, intuitive editors... without your codebase getting mired in complexity.```

Unless you want to do something like this, in which case you're clearly an idiot if you can't do it quickly and easily.

Okay, so reusing the existing obonode components is probably out. We're going to have to make this from scratch. Probably. Maybe it's possible to do what I wanted to do originally, but I sure don't know how.

Because there's no documentation. Also it's probably a weird use case. But how would I know if it's weird? There's no documentation to tell me what's normal.

Welp, whatever. I guess we're going to need reasonable default placeholders for the image and the text. Not really sure how that's gonna work, so I guess I'll just steal code directly out of the Figure and Text obonodes. Fun.





Y'know what, screw this I'm gonna just mangle the Figure chunk until it can work with wrapped text without breaking anything else.