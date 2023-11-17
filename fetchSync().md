fetches the data of a function in sync (WARNING: may cause code hanging)<br>
type: `Function`

arguments:
> - *f* `Function`<br>
> function input to fetch from<br>
> works with most functions

> - *?callback* `Function`<br>
> optional function that runs when the function data is fetched<br>

> - *?catcher* `Function`<br>
> optional function that catches errors<br>

<br>

<table>
<tr>
<td>JS</td><td>Output</td>
</tr>
<tr>
<td>
  
```js
const fndt = require('fndt');


function test(a, b="placeholder") {       
    console.log(a, b);
}


console.log(fndt.fetchSync(test))
```

</td>

<td>

```js
FunctionData {
    pending: false,
    name: "test",
    dataName: "test",
    body: "console.log(a, b);",
    arguments: { a: null, b: "placeholder" },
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