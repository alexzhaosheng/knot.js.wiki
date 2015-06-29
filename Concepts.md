Here are the list for the concepts of knot.js

#### Access Point
Access Point is the core idea of knot.js. It is something you want to bind with. It can be a property of a Javascript object, or a CSS Style of a HTML element. It is often made up with a target and the Access Point description. For example: `#userNameInput.value` refers to the "value" property on `#userNameInput` element (an HTML DOM object with id "userNameInput"), in this case "user" is the target and "name" is the Access Point description.   
  
Note target is often be omitted to use the default object of current data context as the target or be modified by the [Target Modifier](https://github.com/woodheadz/knot/wiki/Concepts#target-modifier)  
  
Access Point is extended by [Access Point Provider](https://github.com/woodheadz/knot/wiki/Concepts#access-point-provider)  

#### Knot
Knot always ties up two Access Points (The Left Access Point and the Right Access Point). It is defined in this way:  
    `value: name`  
"value" is the Left Access Point, "name" is the Right Access Point
  
When knot ties up the Access Points, there is often different data context for each of the Access Point. This is decide by [Knot Builder](https://github.com/woodheadz/knot/wiki/Concepts#knot-builder)


#### Knot Builder


#### Access Point Provider

#### Target Modifier