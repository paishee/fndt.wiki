type for function data<br>
type: `Class`

arguments:
> - *f* `Function`<br>
> function input to fetch from<br>
> works with most functions

<br>

| <h3> Properties</h3> | <h3> Type </h3> | <h3> Description </h3> |
| - | - | - |
| <b>[🛈](https://github.com/paishee/fndt/wiki/FunctionData.name) name</b> | `String` | fetched name of the function |
| <b>[🛈](https://github.com/paishee/fndt/wiki/FunctionData.dataName) dataName</b> | `String` | name of the given function |
| <b>[🛈](https://github.com/paishee/fndt/wiki/FunctionData.body) body</b> | `String` | body of the function |
| <b>[🛈](https://github.com/paishee/fndt/wiki/FunctionData.arguments) arguments</b> | `Object` | function arguments |
| <b>[🛈](https://github.com/paishee/fndt/wiki/FunctionData.isAsync) isAsync</b> | `Boolean` | if the function is an async function |
| <b>[🛈](https://github.com/paishee/fndt/wiki/FunctionData.isArrow) isArrow</b> | `Boolean` | if the function is an arrow function |
| <b>[🛈](https://github.com/paishee/fndt/wiki/FunctionData.data) data</b> | `Function` | the given function |
| <b>[🛈](https://github.com/paishee/fndt/wiki/FunctionData.string) string</b> | `String` | the given function as a string |

<br>

<table>
<tr>
<td>JS</td><td>Output</td>
</tr>
<tr>
<td>
  
```js
const { FunctionData } = require('fndt');


function test(a, b="placeholder") {       
    console.log(a, b);
}


console.log(new FunctionData(test));
```

</td>

<td>

```js
FunctionData {
    name: "test",
    dataName: "test",
    body: "console.log(a, b);",
    arguments: { a: null, b: "placeholder" },
    isAsync: false,
    isArrow: false,
    data: Function,
    string: "function test(a, b="placeholder") {
        console.log(a, b);
    }"
}
```
  
</td>

</tr>
</table>

<br> <h1> [🢀 Back](https://github.com/paishee/fndt/wiki) </h1>