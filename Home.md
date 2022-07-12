Welcome to knot.js Wiki! 
The first thing you need to know about knot.js is CBS.

CBS Basic
CBS stands for Cascading Binding Sheet. It is intended to extract binding logic from your HTML. In addition to the clean HTML, you also get the structured, clean, easily readable data binding logic that is defined in CBS.

CBS is not only looks like CSS, it works almost in the same manner as CSS.
A typical CBS often has these parts:

`SELECTOR { LEFT_ACCESSPOINT : RIGHT_ACCESS_POINT }`

Here is an example:

`#userNameInput{value:user_name}`

The above bind the user_name property of current data context object to the value property of the input with id "userNameInput".

* To enable CBS in your page, you just need to add the line below to reference knot.js package:

   ` <script src="[PATH_TO_KNOTJS]/knot.min.js"></script>`

* Selector works in exactly the same way as CSS Selector. It can be any of the [CSS selectors](http://www.w3schools.com/cssref/css_selectors.asp) or an Object Selector. For more information about the Selector, please follow this link:[Selector(Wiki@GitHub)](https://github.com/alexzhaosheng/knot.js/wiki/Selector)
* Each section ends with ";"
* Access Point is the description of where you want to bind to the target, it depends on the target.
  1. Left Access Point is on the object selected by "Selector" (in most case, it's a HTML element). It can be any properties on the HTML element, or it can be a path like "style.backgroundColor".
  2. Right Access Point is on the current Data Context. It can be properties or path of value like "address.postCode". And it can also be the absolute path of value that starts with "/". In this case, knot.js ignores the current Data Context and get the data from the global scope.
  3. Access Point is extensible. The component created by knot.js often supports it's own special Access Points. Please check the document of the component that you are using.
  4. For more information about the Access Point, please follow this link: [Access Point(Wiki@GitHub)](https://github.com/alexzhaosheng/knot.js/wiki/Access-Point)
* There are four Binding Types: : for two-way binding, "=>","<=" for one-way binding and "=" for one-off binding. For more information about Binding Types, please follow this link:[Binding-types(Wiki@GitHub)](https://github.com/alexzhaosheng/knot.js/wiki/Binding-types)
Just use ":" if you don't know which type you should use.
* Data Context is the data you want to bind to the HTML element.
  1. Data Context is specified by the Access Point named "dataContext". Here's an example:
`body{ dataContext: /model }`
  2. If there's no dataContext specified, a HTML node inherits it's Data Context from the closest DOM ancestors that has Data Context.

* You can embed a CBS declaration into another by adding "->" before the selector. This makes your CBS looks more structured and easier for reading. 
Here's example:

`/*this is the "traditional" way*/
.example input{value:name;}
.example .message{text: name;}
/*This is the better way in CBS. They are identical in result*/
.example{
    -> input{value:name;};
    -> .message{text: name;};
}`




`<script type="text/cbs" class="exampleCBS">
            .knot_example {
                /*
                    Set the default dataContext of all elements in example to "/greetingModel",
                    which is window.greetingModel that created in Javascript
                */
                dataContext: /greetingModel;


                /*
                    Bind "value" of the input to "name".  Since the dataContext is window.greetingModel,
                    it is actually bind to window.greetingModel.name.
                    Another way to do the same thing is to use absolute path:
                    "value[immediately:1]: /greetingModel.name"
                    "[immediately:1]" is the binding option, it tells knot.js to update for each of the
                    key stroke. We'll talk about it later
                */
                -> input{
                    value[immediately:1]: name;
                };

                /*Bind to the textContent of .helloString to show the name after "Hello" */
                -> .helloString{
                    text: name;
                }
            }
        </script>
        <script type="text/javascript" class="exampleJS">
            //Use a simple plain object as the model, the data awareness system will
            //monitor the changes of the object automatically
            window.greetingModel = {name:"Alex"};
        </script>
        <div class="knot_example">
            <h3>Greeting from knot.js (V2)</h3>
            <p>
                <label>Input your name here: </label>
                <input type="text">
            </p>
            <p>
                Hello <b class="helloString"></b>
            </p>
        </div>
