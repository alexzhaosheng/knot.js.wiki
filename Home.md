Welcome to knot.js Wiki! 
Here is a simple example of in-line CBS. For more information, please check examples and items in Wiki.


           `  <script type="text/cbs" class="exampleCBS">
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

`   
