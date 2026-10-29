# EnumJX wiki

EnumJX brings stable enum members, lookup and parsing, metadata, immutable bitwise combinations, and optional React select components to JavaScript. Created by [Sanket Shahane](https://sanketshahane.in/) · [GitHub](https://github.com/sanketshahane05/) · [MIT license](https://github.com/sanketshahane05/enumjx/blob/main/LICENSE).

**Links:** [Repository](https://github.com/sanketshahane05/enumjx) · [npm package](https://www.npmjs.com/package/enumjx) · [Live demo](https://sanketshahane05.github.io/enumjx/) · [Issues](https://github.com/sanketshahane05/enumjx/issues)

## Quick start

Install with `npm install enumjx`, then:

```js
import { Enums } from 'enumjx';

const Status = Enums.Status('Active', 'Pending', 'Done');
const copy = Status.Active;
console.log(copy === Status.Active);             // true
console.log(Status.fromName('active') === copy); // true
for (const member of Status) console.log(member.name, member.value);
```

For a browser page without a build tool, use the standalone ES module (no React dependency):

```html
<script type="module">
  import { Enums } from 'https://cdn.jsdelivr.net/npm/enumjx@0.1.1/enums.min.js';
  const Status = Enums.Status('Active', 'Pending');
  document.body.textContent = Status.Active.name;
</script>
```

The CDN file is an ES module. Use `type="module"`; a classic `<script src="...">` tag cannot load it. Pin the version in the URL for stable behavior.

## Define members

```js
const Command = Enums.Command('Start', 'Continue', 'Stop');
const Color = Enums.Color(['Red', 'Green', 'Blue']);
const Http = Enums.Http({ Ok: 200, NotFound: 404 });
const State = Enums.State([
  { Name: 'Active', Value: 'active', Label: 'Active now',
    Description: 'Work is running', Aliases: ['running'] },
  { Name: 'Paused', Value: 'paused', Label: 'On hold',
    Data: { color: 'orange' } }
]);
```

Members are frozen singletons. Automatic numeric values start at 1. Explicit values can be unique strings, finite numbers, or booleans. Duplicate names, values, and conflicting aliases are rejected. Each call creates a new enum class; keep and reuse the returned class if identity matters.

## Lookup and parsing

```js
State.fromName('active');       // State.Active
State.fromValue('paused');      // State.Paused
State.from('running');          // State.Active (alias)
State.parse('missing');         // throws
State.tryParse('missing');      // null
State.hasName('Active');        // true
State.values();                 // array of members
State.names();                  // array of names
State.entries();                // [name, member] pairs
```

Lookup ignores case by default. Pass `{ caseSensitive: true }` as the final declaration option for exact spelling. For C#-style `tryParse`, pass an output object: `const out = {}; if (State.tryParse('active', out)) console.log(out.value);` JavaScript does not have C#'s `out x` syntax.

## Bitwise combinations

Every enum has a separate `bitwise()` API, keeping ordinary lookup separate from flags:

```js
const Command = Enums.Command('Start', 'Continue', 'Stop');
const bits = Command.bitwise();
let selection = bits.combine([Command.Start, Command.Stop]);
selection.mask;                     // 5
bits.has(selection, Command.Start); // true
bits.membersOf(selection);          // [Command.Start, Command.Stop]
selection = bits.add(selection, [Command.Continue]);
selection = bits.remove(selection, [Command.Start]);
selection = bits.toggle(selection, [Command.Stop]);
```

For members whose own values must be powers of two, declare flags:

```js
const Permission = Enums.Permission.flags('Read', 'Write', 'Delete');
Permission.Read.value;  // 1
Permission.Write.value; // 2
Permission.Delete.value; // 4
```

Combinations are immutable and belong to their enum. Masks are numbers for up to 31 members and `BigInt` for larger sets. `.flags(...)` supports up to 64 members. Use `bits.fromMask(mask)`, `bits.fromJSON(json)`, or `bits.parse('Start, Stop')` to restore a combination.

## JSON and metadata

```js
Enums.fromJson('["Start","Stop"]', 'Command');
Enums.fromJson('{"name":"Command","members":["Start","Stop"]}');
const definition = State.toDefinition();
const Restored = Enums.fromJson(JSON.stringify(definition));
```

A restored enum is a **new class**, so its members do not share object identity with the original. `JSON.stringify(State.Active)` writes member data by default; `State.fromJSON(parsed)` restores one member. Declaration options include `jsonMode: 'name'`, `'value'`, or `'both'`. Members also support labels, descriptions, aliases, custom frozen `Data`, and deprecation metadata.

## React

The main npm import also exports `EnumSelect`, `EnumMultiSelect`, and `EnumCombinationSelect`:

```jsx
import { Enums, EnumSelect } from 'enumjx';
const Role = Enums.Role('Admin', 'User');
<EnumSelect enumType={Role} value={role} onChange={setRole} />
```

React is a peer dependency. Vanilla browser users can import `enums.js` or `enums.min.js` directly, without React. See the [README](https://github.com/sanketshahane05/enumjx#readme) for the full React examples and API notes.

## Development

```sh
npm install
npm run check
```

The check command builds the minified module, runs JavaScript tests and TypeScript checks, and previews npm package contents. Please report bugs or propose features in [GitHub Issues](https://github.com/sanketshahane05/enumjx/issues).
