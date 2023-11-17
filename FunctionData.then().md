adds a new listener for when the data finishes pending<br>
type: `Function`

arguments:
> - *callback* `Function`<br>
> callback for the listener<br>
> fired off when the data finishes pending
<br>

<table>
<tr>
<td>JS</td>
</tr>
<tr>
<td>
  
```js
const fndt = require('fndt');


function test(a, b="placeholder") {       
    console.log(a, b);
}


let fd = fndt.fetch(test);


fd.then((data) => {
    console.log(data);
});
```

</td>

</tr>
</table>

<br> <h1> [🢀 Back](https://github.com/paishee/fndt/wiki) </h1>