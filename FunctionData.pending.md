if the data is pending or not<br>
type: `Boolean`

<table>
<tr>

<td> JS </td>

</tr>
<tr>

<td>

```js
const fndt = require('fndt');


function test(a, b="placeholder") {       
    console.log(a, b);
}


let fd = fndt.fetch(test, (data) => {
    console.log(data.pending); // after it's done pending
});


console.log(fd.pending); // while it's still pending
```

</td>

</tr>
<tr>

<td> Output </td>

</tr>

<tr>
<td>

```js
true
false
```

</td>
</tr>
</table>
 

<br> <h1> [🢀 Back](https://github.com/paishee/fndt/wiki/FunctionData) </h1>