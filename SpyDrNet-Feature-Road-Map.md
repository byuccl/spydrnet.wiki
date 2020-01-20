# Current Release in progress

## Release 1.0

# Future Release

## Release 1.1.0
* API
  * Callback (Dallin)
* Examples
  * Add more comments to examples to explain what is going on (Michael)
  * Fix bug in "Stats" example. Add overall statistics ("how many times a LUT4 is used?") (Michael)
  * More examples:
    * Non-leaf definitions instanced once (Michael)
    * Flattening using Python (See development branch) (Michael)
    * Create a connectivity graph example (Example with NetworkX) (Andrew)
* Add release notes
* Documentation
  * Icon: Create one with vector graphics, create smaller versions (provide a set of official SpydrNet icons) (Andrew)
  * Add links to related projects on "Other Information" in "Introduction" section (Dallin)
  * API Section: consider cleaning up organization a bit (Andrew)
  * Provide a figure of a very simple circuit and highlight what objects represent each of these components. (Dallin)
  * Add githublink to landing page. (Dallin)
* Target date: **January 10, 2020**

## Release 1.2.0
* API
  * EDIF Data manager (Dallin)
  * Cloning / Deep Copy (Dallin)
  * Serialization (JSON Parser and Composer) (Dallin)
  * ['NAME'] property (Andrew)
  * EDIF.properties to top_level (Andrew)
  * "Virtual Instances" (Andrew)
* Parser
  * Update parser to use data manager and ['NAME'] property (Andrew)
  * Convert all edif examples to verilog using vivado (Michael)
  * Convert all edif examples to vhdl using vivado (Michael)
  * Verilog parser (Michael)
  * Verilog composer (Michael)
  * Verilog to EDIF attempt (Michael)
  * Edif to Verilog attempt (Michael)
* Examples
  * Simple TMR example (brute force triplication with single output voters) (Andrew)
  * DWC?
* Target date: **January 24, 2020**

## Release 1.3.0
* make all instances have unique definitions
* Uniquify

## Release 1.4.0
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