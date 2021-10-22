* Read everything in the [documentation](https://byuccl.github.io/spydrnet/docs/stable/index.html)
  * work through the tutorial
  * look through and run the examples
* Dive into using SpyDrNet. As you go, you’ll learn and discover questions you have
* Consult the [cheat sheet](https://github.com/byuccl/spydrnet/wiki/Definitions-Cheat-Sheet) for simple definitions of each API element
* Functions you could write to help illustrate the SpyDrNet objects:
  * Print the names of all libraries and their definitions
  * Print the hierarchy of the design starting from the top instance
  * Print which wires/cables connect which instances/ports
  * Note: example implementations of these functions can be found in [this example](https://byuccl.github.io/spydrnet/docs/stable/auto_examples/basic/display_info.html)
* Parents, children, definitions, instances, and references
  * Run the following in [minimal.py](https://byuccl.github.io/spydrnet/docs/stable/auto_examples/basic/minimal.html#sphx-glr-auto-examples-basic-minimal-py):  
    ```  
    temp = next(netlist.libraries[0].get_instances("and2_1"),None)  
    print("Instance:",temp.name)  
    print("Reference:",temp.reference.name)  
    print("Parent:",temp.parent.name)  
    ```
  * So……..
  * The function looks inside library[0] for the instance named “and2_1”. When it finds it, it prints its name, its reference, and its parent.
  * widget contains an instance of the AND2 definition. That instance is and2_1
  * widget is the parent of and2_1
  * and2_1 is the child of widget
  * AND2 is the reference of and2_1
  * See [image](https://byuccl.github.io/spydrnet/docs/stable/_images/ExampleCircuit.png), it’s pretty much what minimal.py is

* Here is a good exercise to learn libraries, definitions, and instances: [example_hierarchy.py](https://drive.google.com/file/d/1lTfg_pafBf88I7Bl7xoomqWky3JdjjLm/view?usp=sharing)
  * Read through it. Learn it.
  * Then implement the staff portion
  * You may want to add your function that prints each library with its definitions

* Try out SpyDrNet for yourself
  * Open an old Vivado project, open the elaborated design, get the netlist by typing "write_edif <filename>" in the tcl console
  * Then use SpyDrNet to parse it (use netlist = sdn.parse(file_name)) 
  * Look through all the info it gets for you. Notice how the instances and definitions match up with the design you created in Vivado.

* Ports, pins, cables, and wires
  * Ports are the input/output ‘slots’ of each definition (e.g. A,B, and Q of a simple AND gate)
  * Pins are on ports
  * Wires connect pins to pins. Wires can connect to as many pins as desired (not just two)
  * Ports (inputs and outputs of stuff) are connected by pins and wires
  * Cables are bundles of wires. Wires are inside cables

* Try writing your own simple netlist from scratch using SpyDrNet (use [minimal.py](https://byuccl.github.io/spydrnet/docs/stable/auto_examples/basic/minimal.html#sphx-glr-auto-examples-basic-minimal-py) as a model)

* Metadata, and the EDIF.properties and Verilog.properties dictionaries
  * Metadata is the stuff not in the module but is still important information (e.g. timescale)
  * The dictionaries store metadata stuff that we want to remember. When the parser sees it, it puts that information into the dictionary so we can remember it and put it back later

* Inner and Outer Pins
  * Inner pins are on definitions. Every definition has one set of inner pins
  * Outer pins are on instances. Each instance has a set of outer pins that corresponds to its reference definition’s inner pins
  * These pins are the bridge between the definition and outside instances
  * To see where inner and outer pins are used,  run the following in minimal.py (it looks at each instance and its reference and says if each’s pins are inner or outer)
```
def pin_type(current_instance):
    print("Instance:",current_instance.name," Reference definition:",current_instance.reference.name)
    for pin in current_instance.pins:
        if pin.__class__ is sdn.OuterPin:
            print("   Instance pin is outer")
        elif pin.__class__ is sdn.InnerPin:
            print("   Instance pin is inner")
    for pin in current_instance.reference.get_pins():
        if pin.__class__ is sdn.OuterPin:
            print("   Definition pin is outer")
        elif pin.__class__ is sdn.InnerPin:
            print("   Definition pin is inner")
 
for instance in netlist.get_instances():
    pin_type(instance)
```







