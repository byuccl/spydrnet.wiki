* Read everything in the documentation
* Dive in. As you go, you’ll learn and also discover questions you have
* Functions to write that can help learning as you go:
  * Print all libraries and their definitions
  * Print the hierarchy of the design starting from the top instance
  * Print which wires/cables connect which instances/ports
* Parents, children, definitions, instances, and references
  * Run the following in minimal.py:  
    ```  
    temp = next(netlist.libraries[0].get_instances("and2_1"),None)  
    print("Instance:",temp.name)  
    print("Reference:",temp.reference.name)  
    print("Parent:",temp.parent.name)  
    ```
  * So……..
  * It looks inside library[0] for the instance “and2_1”. When it finds it, it prints its name, its reference, and its parent.
  * widget instances AND2 as and2_1
  * widget is the parent of and2_1
  * and2_1 is the child of widget
  * AND2 is the reference of and2_1
  * See [image](https://byuccl.github.io/spydrnet/docs/stable/_images/ExampleCircuit.png), it’s pretty much what minimal.py is

* Here is a good exercise to learn libraries, definitions, and instances: [example_hierarchy.py](https://drive.google.com/file/d/1lTfg_pafBf88I7Bl7xoomqWky3JdjjLm/view?usp=sharing)
  * Read through it. Learn it.
  * Then implement the staff portion
  * You may want to add your function that prints each library with its definitions


