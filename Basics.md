## Introduction
## Base Classes  
The UVM library defines a set of base classes and utilities that facilitate the design of modular, scalable, reusable verification environments.
### uvm_object  
All components and transactions derive from uvm_object, which defines an interface of core class-based operations: create, copy, compare, print, sprint, record, etc.  It also defines interfaces for instance identification (name, type name, unique id, etc.) and random seeding.

**Code Snippet**  
```
`include "uvm_macros.svh"
import uvm_pkg::*;

typedef enum{RED, GREEN, BLUE} color_type;

class my_object extends uvm_object;

  color_type c;

  function  new(string name="my_object");

    super.new(name);
    `uvm_info("NEW", "creating my_object", UVM_LOW)

  endfunction

  function void display();
    for(int i = 0;i<3;i++)begin

    `uvm_info("my_object created", $sformatf("colour: %0s", c.name()), UVM_LOW)
    
    `uvm_info("ID", $sformatf("id: %0d",c), UVM_LOW)
    c=c.next();
    end

  endfunction:display

endclass:my_object

my_object mb;
module tb();

  initial begin
    mb = new();
   // run_test("test");
    mb.display();
  end

endmodule
```
**Output**  
![obj_ut](https://user-images.githubusercontent.com/110509375/198099588-0950776a-0e87-4a1e-9724-f10b5e6d9b9a.png)


### uvm_report_object  
The uvm_report_object provides an interface to the UVM reporting facility.  Through this interface, components issue the various messages that occur during simulation.  Users can configure what actions are taken and what file(s) are output for individual messages from a particular component or for all messages from all components in the environment.  Defaults are applied where there is no explicit configuration.

**Code Snippet**  

```
`include "uvm_macros.svh"
import uvm_pkg::*;


class my_object extends uvm_object;

  function new(string name = "my_object");
    super.new(name);
    `uvm_info("NEW", "creating my_object class", UVM_LOW)
  endfunction

  function void display();

    `uvm_info("1", "hi_high", UVM_HIGH)
    `uvm_info("2", "hello_none", UVM_NONE)
    `uvm_info("3", "ciao_deb", UVM_DEBUG)
    `uvm_info("4", "hey_med", UVM_MEDIUM)
    `uvm_info("5", "hola_low", UVM_LOW)
    `uvm_info("6", "bonjour_full", UVM_FULL)

  endfunction:display

endclass:my_object

module tb();

  my_object mb;
  
  initial begin

    mb = new;
    mb.display();
  
  end

endmodule
```
**Output**  
![obj_rep](https://user-images.githubusercontent.com/110509375/198099467-7c224096-1b21-4313-951c-3ea3ccc9d626.png)

### uvm_component   
The uvm_component class is the root base class for all UVM components.  Components are quasi-static objects that exist throughout simulation.  This allows them to establish structural hierarchy much like modules and program blocks.

|Hierarchy | Description|
|-- | --|
|Phasing | defines a phased test flow that all components follow, with a group of standard phase methods and an API for custom phases and multiple independent phasing domains to mirror DUT behavior|
|Configuration | provides methods for configuring component topology and other parameters ahead of and during component construction.|
|Reporting | provides a convenience interface to the uvm_report_handler.  All messages, warnings, and errors are processed through this interface.|
|Transaction recording | provides methods for recording the transactions produced or consumed by the component to a transaction database (vendor specific).|
|Factory | provides a convenience interface to the uvm_factory.  The factory is used to create new components and other objects based on type-wide and instance-specific configuration.|
### uvm_root  
The uvm_root class is special uvm_component that serves as the top-level component for all UVM components, provides phasing control for all UVM components, and other global services.

**Code Snippet**  
```
`include "uvm_macros.svh"
import uvm_pkg::*;


class my_comp extends uvm_component;

  bit [3:0]a;

  function  new(string name="my_comp", uvm_component parent);

    super.new(name, null);
    `uvm_info("NEW", "creating my_comp", UVM_LOW)

  endfunction

  function void display();

    for(int i = 0;i<3;i++)
    begin
      `uvm_info("Randamaizing", $sformatf("a: %0d", a), UVM_LOW)
      `uvm_info("STAT", $sformatf("Randamaize successful"), UVM_LOW)   
      a = $urandom();
    end

  endfunction:display

endclass:my_comp
/*
class test extends uvm_test;
  function new(string name = "test",uvm_component parent);
    super.new(name,parent);
  endfunction
    my_comp cp = new("cp",null);
  function disp();
    uvm_top.cp.display();
  endfunction
endclass
*/
module tb();

  my_comp cp;

  initial begin
   // uvm_top = cp;
   
  cp= new("cp",null);
    uvm_top.display();
  end

endmodule
```
**Output**    
![root](https://user-images.githubusercontent.com/110509375/198099363-f6f7f222-8f72-4f1f-b4f1-add5cfdeed4d.png)

### uvm_sequence  
UVM sequence is a container that holds data items (uvm_sequence_items) which are sent to the driver via the sequencer.

### uvm_sequence_item  
The base class for user-defined sequence items and also the base class for the uvm_sequence class.  The uvm_sequence_item class provides the basic functionality for objects, both sequence items and sequences, to operate in the sequence mechanism.

**Code Snippet**  
```
`include "uvm_macros.svh"
import uvm_pkg::*;

class my_seq_item extends uvm_sequence_item;

  rand bit [3:0] a;
  constraint c {a>9;}

  function new(string name = "my_seq_item");

    super.new(name);

  endfunction
 
  function void display();

    `uvm_info("Randomize", $sformatf("a = %0d",a),UVM_LOW)

  endfunction

endclass

module tb;

  my_seq_item s;
  
  initial begin

    s=new();
    repeat(3) begin

      void'(s.randomize());
      s.display();

    end
  end
endmodule
```
**Output**  
![seq](https://user-images.githubusercontent.com/110509375/198102028-a09a03f4-ee68-45f7-a5e3-b63458581d66.png)

### uvm_transaction  
The uvm_transaction is the root base class for UVM transactions, which, unlike uvm_components, are transient in nature.  It extends uvm_object to include a timing and recording interface.

**Code Snippet**  
```
`include "uvm_macros.svh"
import uvm_pkg::*;

class my_tran extends uvm_transaction;

  randc bit [3:0] a;
  constraint c {a>9;}

  function new(string name = "my_seq_item");

    super.new(name);

  endfunction
 
  task display();

   #1 `uvm_info("Randomize", $sformatf("[%0t]a = %0d",$time,a),UVM_LOW)

 endtask

endclass

module tb;

  my_tran t;
  
  initial begin

    t=new();
    repeat(3) begin

      void'(t.randomize());
      t.display();

    end
  end
endmodule
```
**Output**  
![transaction](https://user-images.githubusercontent.com/110509375/198114307-ec59fbff-df2b-4904-9ac8-8295155e1f51.png)
  

 
 