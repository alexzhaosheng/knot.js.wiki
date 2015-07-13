*  `Knot.ready = function(callback)`: the call back will be called when initialize of knot.js is finished, if it's already finished, the callback will be called immediately.

* `Knot.clear = function (node)`: clear the bindings for the node and it's descendants. If node is not passed in, it clear all of the bindings on the page.

* `Knot.getDataContext = function (htmlElement)`: get the current data context from the HTML element. 

* 'Knot.getKnotVariant = function(name)': get a knot variant. for more information, please refer this link: https://github.com/alexzhaosheng/knot.js/wiki/Knot-Variant

* `Knot.setKnotVariant function(name, value)`: set a knot variant. for more information, please refer this link: https://github.com/alexzhaosheng/knot.js/wiki/Knot-Variant