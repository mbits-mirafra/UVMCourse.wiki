## Introduction
## Base Classes  
The UVM library defines a set of base classes and utilities that facilitate the design of modular, scalable, reusable verification environments.
### uvm_object  
All components and transactions derive from uvm_object, which defines an interface of core class-based operations: create, copy, compare, print, sprint, record, etc.  It also defines interfaces for instance identification (name, type name, unique id, etc.) and random seeding.
### uvm_report_object  
The uvm_report_object provides an interface to the UVM reporting facility.  Through this interface, components issue the various messages that occur during simulation.  Users can configure what actions are taken and what file(s) are output for individual messages from a particular component or for all messages from all components in the environment.  Defaults are applied where there is no explicit configuration.
### uvm_component   
The uvm_component class is the root base class for all UVM components.  Components are quasi-static objects that exist throughout simulation.  This allows them to establish structural hierarchy much like modules and program blocks.

|Hierarchy | provides methods for searching and traversing the component hierarchy.|
|-- | --|
|Phasing | defines a phased test flow that all components follow, with a group of standard phase methods and an API for custom phases and multiple independent phasing domains to mirror DUT behavior|
|Configuration | provides methods for configuring component topology and other parameters ahead of and during component construction.|
|Reporting | provides a convenience interface to the uvm_report_handler.  All messages, warnings, and errors are processed through this interface.|
|Transaction recording | provides methods for recording the transactions produced or consumed by the component to a transaction database (vendor specific).|
|Factory | provides a convenience interface to the uvm_factory.  The factory is used to create new components and other objects based on type-wide and instance-specific configuration.|

 
 