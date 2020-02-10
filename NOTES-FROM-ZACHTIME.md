Module = Draft = Document

JSON structure that gets rendered with React into HTML

Each piece is a 'chunk'

Chunk = viewer react component and editor react component.

Look up 'test-object.json'.

Module -> Sections -> Pages -> Chunks

Everything in the system is constantly firing and saving events. Each even has a type, time, user ID, and payload - just a JSON blob of data. Events are also versioned.

PostgreSQL database thinger - browse the DB with Postico (or PSQL).

See Obojobo docs regarding Events reference, docs are pretty complete regarding what events have what datas.

There's a WHOLE MESS of chunk types, just play with 'em.

Repository interface  lists all yer modules - it's a WYSIWYG editor by default with options to use XML or JSON.

Document engine - student viewer interface

parsers to switch between view types

module selecter is the picker/lti interface

repository is the dashboard for module picking

`obonode` contains all the chunk components

chunks' viewer and editor files register all the stuff necessary for the editor/viewer interfaces to know how to transform JSON into React 

