# uvm_factory  
As the name says, uvm_factory is used to create components and objects. UVM Factory is also known as Factory registration. With the help of lightweight proxies, Object and component types are registered with the factory to the actual objects and components being created.   

**Steps to follow to write class for uvm_object and  uvm_component**   
1. Factory registration  
2. Default constructor new()   
3. Component and object creation   

## Factory registration  
Using a pre-defined factory macro both uvm_component and uvm_object must be registered with the factory.

**Factory registration for uvm_component**  

      class our_test extends uvm_test;    
      // factory registration for test    
      `uvm_component_utils(our_test)   
       ...   
       ...    
      endclass       


**Factory registration for uvm_object**  

     class reg_seq extends uvm_sequence #(seq_item);   
     // factory registration for sequence     
     `uvm_object_utils(reg_seq)    
      ...    
      ...    
     endclass     




## Default constructor new()
The constructors for uvm_object and uvm_components are a virtual methods that is they have a fixed template that needs to be followed.  

**Constructor for uvm_component**  
Two arguments are provided for the default constructor: name and parent.   
1. The name denotes an instance name for an object.
2. The parent denotes the handle to its parent. In the constructor, the parent argument is null and the actual parent can be provided while creating an 
   object.
3. All derived classes must call super.new() methods.  

**Note**
Any component whose parent is set to null becomes a child of uvm_top.  
 
     class our_test extends uvm_test;   
    `uvm_component_utils(our_test)   
   
      // default constructor for test    
      function new(string name = "our_test", uvm_component parent = null)   
       super.new(name, parent);    
      endfunction    
     ...    
     ...   
    endclass     

**Constructor for uvm_object**  

In an object, we can only have one argument, unlike a component. 
 
    class reg_seq extends uvm_sequence #(seq_item);
    `uvm_object_utils(reg_seq)

     // default constructor for sequence
     function new(string name = "reg_seq")
      super.new(name);
     endfunction
     ...
     ...  
    endclass  

## Component and object creation    
The create() method of the wrapper class is used to create objects for the uvm_object and uvm_component classes.  
1. Component instances and component hierarchy are created in the build phase.  
2. uvm_object are created in run time, so create UVM objects in the run phase.   

**Syntax for component creation**    
`handle_name = class_name :: type_id :: create("name",parent)`    

**Syntax for object creation**   
`handle_name = class_name :: type_id :: create("name")`  

# uvm_factory  
As the name says, uvm_factory is used to create components and objects. UVM Factory is also known as Factory registration. With the help of lightweight proxies, Object and component types are registered with the factory to the actual objects and components being created.   

**Steps to follow to write class for uvm_object and  uvm_component**   
1. Factory registration  
2. Default constructor new()   
3. Component and object creation   

## Factory registration  
Using a pre-defined factory macro both uvm_component and uvm_object must be registered with the factory.

**Factory registration for uvm_component**  

      class our_test extends uvm_test;    
      // factory registration for test    
      `uvm_component_utils(our_test)   
       ...   
       ...    
      endclass       


**Factory registration for uvm_object**  

     class reg_seq extends uvm_sequence #(seq_item);   
     // factory registration for sequence     
     `uvm_object_utils(reg_seq)    
      ...    
      ...    
     endclass     




## Default constructor new()
The constructors for uvm_object and uvm_components are a virtual methods that is they have a fixed template that needs to be followed.  

**Constructor for uvm_component**  
Two arguments are provided for the default constructor: name and parent.   
1. The name denotes an instance name for an object.
2. The parent denotes the handle to its parent. In the constructor, the parent argument is null and the actual parent can be provided while creating an 
   object.
3. All derived classes must call super.new() methods.  

**Note**
Any component whose parent is set to null becomes a child of uvm_top.  
 
     class our_test extends uvm_test;   
    `uvm_component_utils(our_test)   
   
      // default constructor for test    
      function new(string name = "our_test", uvm_component parent = null)   
       super.new(name, parent);    
      endfunction    
     ...    
     ...   
    endclass     

**Constructor for uvm_object**  

In an object, we can only have one argument, unlike a component. 
 
    class reg_seq extends uvm_sequence #(seq_item);
    `uvm_object_utils(reg_seq)

     // default constructor for sequence
     function new(string name = "reg_seq")
      super.new(name);
     endfunction
     ...
     ...  
    endclass  

## Component and object creation    
The create() method of the wrapper class is used to create objects for the uvm_object and uvm_component classes.  
1. Component instances and component hierarchy are created in the build phase.  
2. uvm_object are created in run time, so create UVM objects in the run phase.   

**Syntax for component creation**    
`handle_name = class_name :: type_id :: create("name",parent)`    

**Syntax for object creation**   
`handle_name = class_name :: type_id :: create("name")`    

* **Example**  

      `include "uvm_macros.svh"  
       import uvm_pkg::*;  

      //Extend seq from uvm_sequence_item  
      class seq extends uvm_sequence_item;  

       //a is rand variable and bit data type  
       rand bit a;  

       //UVM Factory Registration Macro  
       `uvm_object_utils_begin(seq)  
       `uvm_field_int(a,UVM_DEFAULT)  
       `uvm_object_utils_end  

       //constructor Method  
       function new(input string name = "seq");  
       super.new(name);  
       endfunction  
       endclass  

       module top;
       seq s1;

       //Within initial
       initial 
           begin
          //create an instance of seq using factory creat()
             s1= seq::type_id::create("s1");
               //repeating 5 time using repeat
                repeat(5) 
                   begin
                //usimg `uvm_info to displaying
                   `uvm_info("INFO","factory is created by using create method",UVM_NONE);
                   void'(s1.randomize());
    
                s1.print();
               end  
              end  
            endmodule   


**Github lab code link**


**Github log code link** 

In the above example, here trying to create a factory method by using the create method. we extend the class name is seq by using UVM inbuild library is uvm_sequence_item and after that initializing the Factory registration Macro. then we are declaring the constructor method inside that we mention the class name then  
s1 is the handle of the seq class we using this syntax to create the Factory method `handle_name= class_name::type_id::create("handle_name");` then class_handle.print using to printing the output.  



# Example to explain object and component creation   

### Why do we need factory registration in UVM?  
The factory requires knowledge of every class type that is produced within the testbench through a procedure known as registration. With the help of certain UVM macros classes can be registered with the factory, as well as methods that allow derived types to override certain types and instances of class objects.          

* **Example**   

below code is without using create method 

     `include "uvm_macros.svh"
      import uvm_pkg::*;

      //Extend seq from uvm_sequence_item
      class seq extends uvm_sequence_item;

      //a is rand variable and bit data type
      rand int a;

      //UVM Factory Registration Macro
      `uvm_object_utils_begin(seq)
      `uvm_field_int(a,UVM_DEFAULT)
      `uvm_object_utils_end

      //constructor Method
      function new(input string name = "seq");
      super.new(name);
      endfunction
  
      //constraint Method
      constraint cons1{a inside {[5:10]};}
      endclass


      //Extend extend_seq from seq;
      class extend_seq extends seq;
       //UVM Factory Registration 
       `uvm_object_utils(extend_seq);
  
       //constructor Method
      function new (input string name="extend_seq");
       super.new(name);
      endfunction

      //constraint method
      constraint cons2 {a inside {9};}
      endclass


      module top;
      seq s1;
      extend_seq s2;
  
      function void build();
      void'(s1.randomize());
      s1.print();
      endfunction


     //Within initial
      initial 
            begin
            //create an instance of seq using factory new()
       s1=new();
              //repeating 5 time using repeat
                repeat(5)  begin
                    //using `uvm_info to displaying
                    `uvm_info("B_INFO","1...factory is created by using create method",UVM_NONE);
      //        s1=seq::type_id::create("s1");  
               build ();
                  end
                    factory.set_type_override_by_type(seq::get_type(),extend_seq::get_type());
        
              repeat(5)  begin
                  //usimg `uvm_info to displaying
                  `uvm_info("A_INFO","2...factory is created by using new method",UVM_NONE);
      //           s1=seq::type_id::create("s1");  
                 s1=new();
             build();       
             end
        end
      endmodule


In this example,  
