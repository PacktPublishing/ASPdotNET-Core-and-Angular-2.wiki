You can use this workaround to overcome a rather common issue which is happening due to [DefinitelyTyped/core-js](https://github.com/DefinitelyTyped/DefinitelyTyped/issues/15140) issue which strongly affects the Visual Studio TypeScript compiler.

The compilation errors you can receive are the following:

> Error	TS2693	Build:'Map' only refers to a type, but is being used as a value here.

> Error	TS2693	Build:'Promise' only refers to a type, but is being used as a value here.

> Error	TS2693	Build:'Set' only refers to a type, but is being used as a value here.

> Error	TS2304	Build:Cannot find name 'Iterable'.

> Error	TS2304	Build:Cannot find name 'IterableIterator'.

> Error	TS2304	Build:Cannot find name 'MapConstructor'.

> Error	TS2304	Build:Cannot find name 'Iterator'.

> Error	TS2304	Build:Cannot find name 'PromiseConstructor'.

> Error	TS2304	Build:Cannot find name 'PropertyKey'.

> Error	TS2304	Build:Cannot find name 'SetConstructor'.

> Error	TS2304	Build:Cannot find name 'Symbol'.

> Error	TS2304	Build:Cannot find name 'WeakMapConstructor'.

> Error	TS2304	Build:Cannot find name 'WeakSetConstructor'.

> Error	TS2339	Build:Property 'for' does not exist on type 'SymbolConstructor'.

> Error	TS2339	Build:Property 'hasInstance' does not exist on type 'SymbolConstructor'.

> Error	TS2339	Build:Property 'isConcatSpreadable' does not exist on type 'SymbolConstructor'.

> Error	TS2339	Build:Property 'iterator' does not exist on type 'SymbolConstructor'.

> Error	TS2339	Build:Property 'keyFor' does not exist on type 'SymbolConstructor'.

> Error	TS2339	Build:Property 'match' does not exist on type 'SymbolConstructor'.

> Error	TS2339	Build:Property 'replace' does not exist on type 'SymbolConstructor'.

> Error	TS2339	Build:Property 'search' does not exist on type 'SymbolConstructor'.

> Error	TS2339	Build:Property 'species' does not exist on type 'SymbolConstructor'.

> Error	TS2339	Build:Property 'split' does not exist on type 'SymbolConstructor'.

> Error	TS2339	Build:Property 'toPrimitive' does not exist on type 'SymbolConstructor'.

> Error	TS2339	Build:Property 'toStringTag' does not exist on type 'SymbolConstructor'.

> Error	TS2339	Build:Property 'unscopables' does not exist on type 'SymbolConstructor'.

.. and so on.

The problem is due to an internal issue within that third-party library. It can be fixed by specifying a fixed/unaffected version, so our project won't update it anymore with the latest build (which is causing the issue).

In order to do that open the project's package.json file and replace this:

`"scripts": {`
  `"postinstall": "typings install dt~core-js --global"`
`}`

with this:

`"scripts": {`
  `"postinstall": "typings install dt~core-js@0.9.7+20161130133742 --global"`
`}`

In Apr, 22 2017 the GitHub code has been patched to to fix the source code in this way as well. It's worth nothing that there are many other possible ways to work around this problem: this one has been chosen because it doesn't require any significative change to the source code, thus making it easier to pull off for those whoever purchased the book.

For further info regarding this issue, [read here](http://www.ryadel.com/en/error-ts2693-buildmap-refers-type-used-value-core-js-typescript/#more-6848).
