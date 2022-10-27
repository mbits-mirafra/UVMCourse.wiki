
## Base Classes  
The UVM library defines a set of base classes and utilities that facilitate the design of modular, scalable, reusable verification environments.

![Untitled Diagram drawio](https://user-images.githubusercontent.com/110398433/198198740-3624c9bc-6cc2-411e-b92a-d263fae62aaa.png)  

          Fig-1 Base classes in UVM


### UVM_void  

This doesn't have any purpose, but servers as base class for all UVM classes.  

### UVM_object  
All components and transactions derive from uvm_object, which defines an interface of core class-based operations: create, copy, compare, print, sprint, record, etc.  It also defines interfaces for instance identification (name, type name, unique id).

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
      mb.display();
   end

endmodule
```
**Output**  
![obj_ut](https://user-images.githubusercontent.com/110509375/198099588-0950776a-0e87-4a1e-9724-f10b5e6d9b9a.png)  

          Fig-2 Output of UVM_object
**GitHub Code Link:**    https://github.com/muneeb-mbytes/UVM_Course/blob/b7_Team_BJT/basics/base_classes/obj_class/obj_ut/obj_ut.sv  
**GitHub log file link:**  https://github.com/muneeb-mbytes/UVM_Course/blob/b7_Team_BJT/basics/base_classes/obj_class/obj_ut/obj_ut.sv  


### UVM_report_object  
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

          Fig-3 Output of UVM_report_object  


**GitHub Code Link:**  https://github.com/muneeb-mbytes/UVM_Course/blob/b7_Team_BJT/basics/base_classes/obj_class/obj_rep/obj_rep.sv    
**GitHub log file link:**  https://github.com/muneeb-mbytes/UVM_Course/blob/b7_Team_BJT/basics/base_classes/obj_class/obj_rep/obj_rep_op.log  

### UVM_component   
The uvm_component class is the root base class for all UVM components.  Components are quasi-static objects that exist throughout simulation.  This allows them to establish structural hierarchy much like modules and program blocks.

|Hierarchy | Description|
|-- | --|
|Phasing | defines a phased test flow that all components follow, with a group of standard phase methods and an API for custom phases and multiple independent phasing domains to mirror DUT behavior|
|Configuration | provides methods for configuring component topology and other parameters ahead of and during component construction.|
|Reporting | provides a convenience interface to the uvm_report_handler.  All messages, warnings, and errors are processed through this interface.|
|Transaction recording | provides methods for recording the transactions produced or consumed by the component to a transaction database (vendor specific).|
|Factory | provides a convenience interface to the uvm_factory.  The factory is used to create new components and other objects based on type-wide and instance-specific configuration.|
### UVM_root  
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

module tb();

   my_comp cp;

   initial begin

      cp= new("cp",null);
      cp.display();

   end

endmodule
```
**Output**    
![root](https://user-images.githubusercontent.com/110509375/198099363-f6f7f222-8f72-4f1f-b4f1-add5cfdeed4d.png)   

          Fig-4 Output of UVM_root 


**GitHub Code Link:** https://github.com/muneeb-mbytes/UVM_Course/blob/b7_Team_BJT/basics/base_classes/root_class/root.sv 

**GitHub log file link:**  https://github.com/muneeb-mbytes/UVM_Course/blob/b7_Team_BJT/basics/base_classes/root_class/root_op.log  
    

### UVM_transaction  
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

          Fig-5  Output of UVM_transaction  


**GitHub Code Link:**  https://github.com/muneeb-mbytes/UVM_Course/blob/b7_Team_BJT/basics/base_classes/transcation/tran.sv    
**GitHub log file link:**   https://github.com/muneeb-mbytes/UVM_Course/blob/b7_Team_BJT/basics/base_classes/transcation/tran_op.log


### UVM_sequence_item  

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

          Fig-6 Output of UVM_sequence_item


**GitHub Code Link:**  https://github.com/muneeb-mbytes/UVM_Course/blob/b7_Team_BJT/basics/base_classes/seq_item/seq.sv    
**GitHub log file link:** https://github.com/muneeb-mbytes/UVM_Course/blob/b7_Team_BJT/basics/base_classes/seq_item/seq_op.log    

### UVM_sequence  
UVM sequence is a container that holds data items (uvm_sequence_items) which are sent to the driver via the sequencer.  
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
![sequence](https://user-images.githubusercontent.com/110509375/198206323-a1937fb6-3153-4a6f-867a-00955ab5d927.png)

**GitHub Code Link:** https://github.com/muneeb-mbytes/UVM_Course/blob/b7_Team_BJT/basics/base_classes/seq/seq.sv

**GitHub log file link:** https://github.com/muneeb-mbytes/UVM_Course/blob/b7_Team_BJT/basics/base_classes/seq/seq_op.log
  
## UVM Object 
UVM Object is basically a class in which functions to print, copy and compare objects of the same class are defined.  
So, it is important to import _uvm_object_ class and also extend from this class to use these methods in our test bench configuration.  

![UVM Object (1)](https://user-images.githubusercontent.com/113417505/197861832-1da8110a-8896-4f65-998c-ba13c40be0ee.png) 

          Fig-7 UVM_object 

### UVM_object_print

#### print()  

This function prints the content i.e., name, size, datatype and value of the variable in table format by default. 

Here is a basic example to know how **_print_** function of **_uvm_object_** works.  

**Code Snippet**  

```
class example extends uvm_object;
   int a[3];
   string b;
   bit [2:0]c;

   `uvm_object_utils_begin(example)
   `uvm_field_sarray_int(a, UVM_DEFAULT)
   `uvm_field_string(b, UVM_DEFAULT)
   `uvm_field_int(c, UVM_DEFAULT)
   `uvm_object_utils_end

   function new(string name="example");

      super.new(name);
      this.a={1,2,3};
      this.b="HELLO";
      this.c=4;

   endfunction

endclass

```

          Fig-8 Creating a class which extends _uvm_object_  


```
class test extends uvm_test;

   `uvm_component_utils(test)

   function new(string name="test", uvm_component parent=null);

      super.new(name,parent);

   endfunction

   function void build;

      example Ex = example::type_id::create("Ex");
      Ex.print();

   endfunction

endclass

module uvm_object_print_tb;

   initial begin
      run_test("test");
   end

endmodule

```  

          Fig-9 Creating a test class to print contents of above class   

**Output**

![Screenshot (463)](https://user-images.githubusercontent.com/113417505/197953233-b58ca5fb-8855-4466-9e9e-c92ab1164d92.png)  

          Fig-10 Output of UVM_object_print  

**GitHub Code Link:**  
**GitHub Test Bench code link:**   
**GitHub logfile Link:**
  

#### do_print()   

Instead of using macros in the print() function we can explicitly write a do_print() function in which we use the object of uvm_printer to print the required contents of the class.

**Code Snippet**  

Here, a new function do_print() is added to the code which overwrites the parent class function. 

```  
import uvm_pkg::*;
`include "uvm_macros.svh"

class example extends uvm_object;

   string b;
   bit [2:0]c;
   `uvm_object_utils(example)

   function new(string name="example");

      super.new(name);
      this.b="HELLO";
      this.c=4;

   endfunction

   function void do_print(uvm_printer printer);

      super.do_print(printer);
      printer.print_string("b",b);
      printer.print_int("c",c,$bits(c));

   endfunction

endclass

**TB code:-**

import uvm_pkg::*;
`include "uvm_object_do_print.sv"
`include "uvm_macros.svh"

class test extends uvm_test;

   `uvm_component_utils(test)

   function new(string name="test", uvm_component parent=null);
      
      super.new(name,parent);

   endfunction

   function void build;

      example Ex = example::type_id::create("Ex");
      Ex.print();

   endfunction

endclass

module uvm_object_do_print_tb;

   initial begin
     
      run_test("test");

   end
endmodule
```

          Fig-11 do_print()   

And the test bench class remains same as the previous one(used for print() function).  

> do_print() function is by default called by print() function.

   
**Output**

![Screenshot (465)](https://user-images.githubusercontent.com/113417505/197954148-cd761b5b-4db0-479d-a41f-e0d623a522f3.png) 

          Fig-12 Output of do_print() 


**GitHub Code Link:**    
**GitHub Test Bench code link:**   
**GitHub logfile Link:**    


#### sprint()  

It returns the formatted content in string format. And this function is called inside a macro in the test bench class.

**Code Snippet**  

```
import uvm_pkg::*;
`include "uvm_macros.svh"

class example extends uvm_object;
   int a[3];
   string b;
   bit [2:0]c;

   `uvm_object_utils_begin(example)
   `uvm_field_sarray_int(a, UVM_DEFAULT)
   `uvm_field_string(b, UVM_DEFAULT)
   `uvm_field_int(c, UVM_DEFAULT)
   `uvm_object_utils_end



   function new(string name="example");
      super.new(name);
      this.a={1,2,3};
      this.b="HELLO";
      this.c=4;

   endfunction
endclass

**TB code:-**

import uvm_pkg::*;
`include "uvm_object_print.sv"
`include "uvm_macros.svh"

class test extends uvm_test;
   `uvm_component_utils(test)

   function new(string name="test", uvm_component parent=null);

      super.new(name,parent);

   endfunction

   function void build;

      example Ex = example::type_id::create("Ex");
      `uvm_info(get_type_name(),$sformatf("Contents:%s",Ex.sprint()),UVM_LOW);

   endfunction
endclass

module uvm_object_sprint_tb;
   initial begin
      run_test("test");
   end
endmodule
```

Here, the test bench class remains same as the previous one(used for print() function) and instead of print() a macro is used in which sprint() is called.

```  
 `uvm_info(get_type_name(),$sformatf("Contents:%s",Ex.sprint()),UVM_LOW);
```
          Fig-13 sprint() 

**Output**

![Screenshot (467)](https://user-images.githubusercontent.com/113417505/197962590-9eb8955a-0ba9-4827-a841-1f59f31279fb.png)  

          Fig-14 Output of sprint()


**GitHub Code Link:**   
**GitHub Test Bench code link:** 
**Github Logfile link:**   

#### convert2string()  

This function returns a string instead of printing the contents in a predefined format. And we can print the contents in a single line.

**Code Snippet**  

```  
 import uvm_pkg::*;
`include "uvm_macros.svh"

class example extends uvm_object;
   string b;
   bit [2:0]c;

   `uvm_object_utils(example)

   function new(string name="example");

      super.new(name);
      this.b="HELLO";
      this.c=4;

   endfunction

   function string convert2string();

      string s=" ";
      $sformat(s,"b = %s",b);
      $sformat(s,"c = %0h",c);
      return s;

   endfunction

endclass

**TB code:-**

import uvm_pkg::*;
`include "uvm_object_conv2str.sv"
`include "uvm_macros.svh"

class test extends uvm_test;
   `uvm_component_utils(test)

   function new(string name="test", uvm_component parent=null);

      super.new(name,parent);

   endfunction

   function void build;

     example Ex = example::type_id::create("Ex");
     `uvm_info(get_type_name(),$sformatf("Contents:%s",Ex.convert2string()),UVM_LOW)

   endfunction

endclass

module uvm_object_conv2str_tb;

   initial begin
      run_test("test");
   end

endmodule
```
          Fig-15 convert2string()   

> Similar to sprint() function convert2string() is also called inside the test bench class.

**Output**




**GitHub Code Link:**    
**GitHub Test Bench code link:** 
**Github Logfile link:** 


















 
 