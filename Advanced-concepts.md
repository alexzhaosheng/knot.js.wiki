#### Access Point
Access Point is the core idea of knot.js. It is something you want to bind with. It can be a property of a Javascript object, or a CSS Style of a HTML element. It is often made up with a target and the Access Point description. For example: `#userNameInput.value` refers to the "value" property on `#userNameInput` element (an HTML DOM object with id "userNameInput"), in this case "user" is the target and "name" is the Access Point description.   
  
Note target is often be omitted to use the default object of current data context as the target or be modified by the [Target Modifier](https://github.com/woodheadz/knot/wiki/advanced-concepts#target-modifier)  
  
Access Point is extended by [Access Point Provider](https://github.com/woodheadz/knot/wiki/advanced-concepts#access-point-provider)  

#### Knot
Knot ties up two Access Points together,  the two Access Points are called the Left Access Point and the Right Access Point. When the    
When knot ties up the Access Points, there is different data context for each of the Access Point. This is decide by [Knot Builder](https://github.com/woodheadz/knot/wiki/advanced-concepts#knot-builder)

#### Access Point Provider
Access Point Provider provide the ability of set value/get value as well as observing the change for a particular type(s) of data.

#### Knot Builder
Knot Builder take the responsibility of organizing knot configuration, managing the data context and tie/untie a knot by calling KnotManager. 
Now there's only one Knot Builder named "HTMLKnotBuilder" which provide support to CBS and on-element binding options support and maintain data context based on the DOM structure

#### Target Modifier
Target modifier change the target from the default object in current data context to something else.
Here are the target modifiers available:  
    -`*LEFT` set target to the current data context to the default data context on the left side
    -`*RIGHT` set target to the current data context to the default data context on the left side
    -`*NULL` set target to the current data context to null