Using `NODE_CONFIG_PARSER` you can provide `node-config` with an alternative path from which to load the parser definitions and file types resolution order.

You'll need to create a new file which imports from `config/parser` and exports the same `Parser` object after applying modifications. 

Modifying the default parser is done using the following methods:
- [getParser](#getparserextension)
- [setParser](#setparserextension-parser)
- [getFilesOrder](#getfilesorderextension)
- [setFilesOrder](#setfilesorderordersetfilesorderextension-index)

```js
const Parser = require('config/parser');
// Modify using Parser API
module.exports = Parser;
```

It may look simple (because it is!) but with it you can define any parser your heart desires.

### Parser Examples
```js
import Parser from 'config/parser';

// coffeescript parser
import 'coffeescript/register';
// once registered, coffee files are loaded as any other js file 
Parser.setParser('coffee', Parser.getParser('js'));

// custom yaml parser
import { safeLoad } from 'yaml-parser';
function yamlParser(filename, content) {
  return safeLoad(content);
}
// note that when you override supported types
// their resolution order doesn't change
Parser.setParser('yml', yamlParser);
Parser.setParser('yaml', yamlParser);

// Hocon parser
import hoconParser from 'hocon-parser';
Parser.setParser('hocon', (filename, content) => hoconParser(content));

// override json parser so json files are parsed as json5
Parser.setParser('json', Parser.getParser('json5'));

export default Parser;  // must be exported!
```

## getParser(extension)

Gets the parser of a given `extension`.

<table>
<tr><th>param</th><th>type</th><th>description</th></tr>
<tr><td>extension</td><td>string</td><td>name of the corresponding file extension</td></tr>
</table>

```js
const Parser = require('config/parser');
const xmlParser = Parser.getParser('xml');
Parser.setParser('rss', xmlParser);
module.exports = Parser;
```

## setParser(extension, parser)

Sets the parser for a given `extension`.

Both `filename` and `content` are provided to support both use cases, but normally you will only use one of the two. `filename` to file types which are required, such as `coffee` and `ts` files, while `content` can be used by any string parser available to you. (`ini`, `hocon` or you own custom parser, you name it!)

Note that when adding support for a previously unknown file extension it is automatically appended to the files resolution 
order, giving it priority over all other file types in the resolution order, while existing exntesions keep their previous resolution order. 

`setFileOrder` can be used to override default file resolution order heuristics.

<table>
<tr><th>param</th><th>type</th><th>description</th></tr>
<tr><td>extension</td><td>string</td><td>name of the corresponding file extension</td></tr>
<tr><td>parser</td><td>function</td><td>provide a parser function, which expects filename and content as arguments, and returns an object containing parsed results to be merged.
<br><br>
<table>
<tr><th>param</th><th>type</th><th>description</th></tr>
<tr><td>filename</td><td>string</td><td>an absolute path to the configuration file</td></tr>
<tr><td>content</td><td>string</td><td>string content of the configuration file</td></tr>
</table>

</td></tr>
</table>

```js
const ini = require('ini');
const Parser = require('config/parser');
Parser.setParser('ini', (filename, content) => ini.parse(content));
module.exports = Parser;
```

## getFilesOrder([extension])

Gets information about the order in which file types are resulted and merged.
Returns the entire files order array, unless called with an `extension` argument in which case it will return the extension's index in the files order array. This can be used with `setFilesOrder` to make specific changes.

<table>
<tr><th>param</th><th>type</th><th>description</th></tr>
<tr><td>extension</td><td>string</td><td>file extension name</td></tr>
</table>

```js
const ini = require('ini');
const Parser = require('config/parser');
Parser.getFilesOrder(); // ['js', 'json', 'json5', 'yaml', ... ]
module.exports = Parser;
```

## setFilesOrder(order)<br>setFilesOrder(extension, index)

Sets which extensions will be support by `node-config` (automatically loaded) and their resolution order.

### setFilesOrder(order)

<table>
<tr><th>param</th><th>type</th><th>description</th></tr>
<tr><td>order</td><td>array</td><td>an array containing file extensions in the desired order of resolution</td></tr>
</table>

```js
const Parser = require('config/parser');
Parser.getFilesOrder(); // ['js', 'json', 'json5', 'yaml', ... ]
Parser.setFilesOrder(['yaml', 'yml', 'json', 'json5', 'js']);  // file types not present will not be parsed
module.exports = Parser;
```

### setFilesOrder(extension, index)

<table>
<tr><th>param</th><th>type</th><th>description</th></tr>
<tr><td>extension</td><td>string</td><td>file extension name</td></tr>
<tr><td>index</td><td>integer</td><td>an index to move extension to in the files order array</td></tr>
</table>

```js
// make sure json5 files are resulted before json files
Parser.setFilesOrder('json5', Parser.getFilesOrder('json')); 
```

## parse(filename, content)

Used internally to match and execute a parser according to `filename`'s extracted extension.

<table>
<tr><th>param</th><th>type</th><th>description</th></tr>
<tr><td>filename</td><td>string</td><td>an absolute path to the configuration file</td></tr>
<tr><td>content</td><td>string</td><td>string content of the configuration file</td></tr>
</tr>
</table>
