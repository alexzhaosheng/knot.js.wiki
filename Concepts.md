Here are the list for the concepts of knot.js

#### Access Point
Access Point is the core idea of knot.js. It is something you want to bind with. It can be a property of a Javascript object, or a CSS Style of a HTML element. It is often made up with a target and the Access Point description. For example: #userNameInput.value refers to the "value" property on "#userNameInput" element (an HTML DOM object with id "userNameInput"), in this case "user" is the target and "name" is the Access Point description. Note target can be omitted to use the default object of current context as the target or be modified by the [Target Modifier](https://github.com/woodheadz/knot/wiki/Concepts#target-modifier)
Access Point is extended by [Access Point Provider](https://github.com/woodheadz/knot/wiki/Concepts#access-point-provider)

#### Knot
Knot always ties up two Access Points. It is defined in this way:
`value: name`


#### Access Point Provider

#### Target Modifier