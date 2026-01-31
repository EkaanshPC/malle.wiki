# malle
The function **malle** is the main function in the Malle package.

# Quick Example:
```jsx
function foo(...args){
const [stri] = malle().expect({name:"stri",type:"string"}).guess(args)
return Number(stri)
}
foo("lol") // NaN
foo("101") // 101
```

# returns 
[MalleClass](MalleClass)