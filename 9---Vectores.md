Funciones de vectores:

Find
Findindex
filter
slice
map
como separar la información en un arrow function con operadores ternarios

## Find:
El método find() devuelve el valor del primer elemento del array que cumple la función de prueba proporcionada.
```javascript
const array1 = [5, 12, 8, 130, 44];

const found = array1.find(element => element > 10);

console.log(found);
// expected output: 12
```
El método findIndex() devuelve el índice del primer elemento de un array que cumpla con la función de prueba proporcionada. En caso contrario devuelve 
```
const array1 = [5, 12, 8, 130, 44];

const isLargeNumber = (element) => element > 13;

console.log(array1.findIndex(isLargeNumber));
// expected output: 3
```
