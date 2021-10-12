I'm going to try making an obonode from scratch.
Documentation on how obonodes work basically doesn't exist.
Documentation on how to add to the obonode library definitely doesn't exist.
Therefore I have no idea what I'm doing, despite the Slate docs:
```Slate lets you build rich, intuitive editors... without your codebase getting mired in complexity.```
So apparently obonode code isn't complex, I'm just not smart enough to understand how 78 separate files of uncommented black voodoo code magically combine to render a paragraph of text on the screen. My bad.

Well, there's https://github.com/ucfopen/Obojobo/wiki/Anatomy-of-an-Obojobo-Node-or-Chunk - but aside from pointing out the absolute bare minimum possible required files, there's nothing here that explains how obonodes work or what goes into creating one from scratch.
There's also https://ucfopen.github.io/Obojobo-Docs/releases/v12.1.0/developers/ but if I'm being honest it seems less like a 'here's how obonodes work' and more like a 'here's what obonodes have in them and if you use the XML/JSON editor to write your documents like a psychopath and any of this is missing everything will break', and I can barely make heads or tails of what these pages are trying to convey anyway.

Saying it here: I'm going to frequently point out how we're either making things up or copy/pasting them from existing code because there's no documentation. I'm doing this because the fact that there's no documentation for arguably the most complicated and important aspect of Obojobo annoys the absolute crap out of me. Presumably most of this snark will be removed whenever I translate this into an actual document for public consumption. In the meantime, bear with me.

So I'm going to keep my stream of thought notes here as I stumble through it. Hopefully at the end I'll have a functional obonode and enough notes here that I can translate into a 'how-to' guide for others to use in the future. Or maybe if anybody's observing the growth of this page as I slog through this process and happens to know what they're doing, they can drop nuggets of wisdom that can potentially be used to enrich whatever I end up with.

God have mercy on our souls.
STEP ONE:
Create a new folder under `packages/obonode`.

I'm working on https://github.com/ucfopen/Obojobo/issues/1882. I had considered maybe modifying the 'obojobo-chunks-text' node - but adding logic to insert an image and then handle wrapping the text around that image and then also still support all of the other transformational options of a text node without breaking any of the existing functionality seems pretty daunting considering I have no idea how obonodes work. I then considered modifying the 'obojobo-chunks-figure' node - but adding logic to change the position of the figure and also optionally have text that wraps around said image without also breaking how captions are handled seems pretty daunting considering I have no idea how obonodes work.

So I'm going to try to create a whole new 'obojobo-chunks-text-image' node that will serve as a sort of wrapper for the two. This way (assuming I can pull it off) the text chunk and the image chunk will remain unchanged and still have their own functionality (barring any modifications I have to make in order to support their usage in the new chunk), and all the fun new complications can be contained in a separate chunk to (hopefully) prevent breaking anything that already exists.

STEP TWO:
Like the single existing wiki page says, the `index.js` file of an obonode is kind of the first stop that Obojobo makes on its journey of discovery. So let's figure out what goes in there.
Again, there is no documentation - so we're kind of stuck looking at the existing obonodes and trying to figure out what's going on based on those.

I assume even this file has a lot of potential for nuance that I'm going to miss because there's no documentation, so let's just hope for the best.

So we create that file. Now we have a `packages/obonode/obojobo-chunks-text/index.js`.


