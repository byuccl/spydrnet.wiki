Release 1.0.0
=========
This release contains: everything you need to represent a netlist, accompanying documentation, demos, distribution.

Currently we have most of this complete. We have 98% test coverage. Two tricky constructs need implmented, basically how to handle pins on the outside of an instance. Basically just populate them, if instance reference changes with a matching definition, great, otherwise disconnect all wires?

Still need parser updated to match the API, also address the downto issue.

How is documentation?

How are demos?

Feature for Future Releases
===========================

Relsease 1.1.0
--------------
* Clarify license
* Callback
* Data manager
* update parser to use data manager
* verilog parser


Release 1.2.0
-------------
* cloning
* serializtion
* deep copy

Release 1.3.0
------------
* make all instances have unique definitions
* Uniquify

Release 1.4.0
-------------
* virtual instances support

Future Release
--------------
* connectors / inverters
* resource utilization tracker
* vendor primitive library support
* device support (bad cuts, resource tracking).
* Connectivity graph, sequential graph, graph analysis (NetworkX support).
* factories for parameterizable primitives.
* Pyeda support.
* FOSS EDA ecosystem support?
* C++ implementation?
* more languages

Functionality we want to support:
=================================

* TMR across hierarchy (targeting microblaze).
* DWC across hierarchy
* Flattening a design.
* Make non-leaf definitions unique.
* Translation from one netlist format into another.
* Report leaf-cell utilization
* Report how many nets a netlist has
* topological sort of libraries, definitions, cells, detect dependency loops (this library uses a definition in another library, but that definition instances a definition in the same library.
* clock domain analysis:
  * Identify clock sources.
  * Identify clock domain crossings.
  * Identify synchronizers.

Demos:
======

* Hello world, low level
* Hello world, parser
* Hello world, more advanced
* showing how to iterate though the netlist
* reports
  * report all leaf cells and total instances of each
  * report total nets
  * report total instances

EDIF to generic netlist transformations:
========================================

* Merge scalar cables into a single array cable.
* Naming, go with a single name, caching EDIF.identifier is fine, but'NAME' is where it is at.
* array to scalar
* reordering of pins
* ofuscations of netlist for security
* actually changing how a lut is wired without changing functionality

# Future Work

For the release:
We need good API examples
Complete API, object removal
We need good documentation

Prerelease for before the holidays

- check the projects tab on github for some information on this.
- we need to define the documentation pre-release as well.

We need a release check

1.1.0
new formats
merge netlists
constraint handling

Serializer of the itermediate representation look into pickle (for now) and json
Properties and names need work
callbacks
property management 

EDIF parser rework to use the creation API
EDIF composer rework to use the analysis API

Add plugin capability. - this should probably be discussed more with nailed down details.