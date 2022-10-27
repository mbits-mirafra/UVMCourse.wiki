# uvm object compare  

## compare()
`uvm_object` is a base_class which have many common functions like **print**,**copy** and **compare** in it. These functions are available to all the child classes of uvm_object base_class.  
Deep compares members of this data object with those of the object provided in the **rhs** (right-hand side) argument, returning 1 on a match, 0 othewise.  
The compare method is not virtual and should not be overloaded in derived classes.  

This is the function general **syntax** for a **compare()** method in base_class **uvm_object**  
`function bit compare(uvm_object rhs, uvm_comparer comparer=null);`  

The optional `comparer` argument specifies the comparison policy. It allows you to control some aspects of the comparison operation. It also stores the results of the comparison, such as field-by-field miscompare information and the total number of miscompares.  
If a compare policy is not provided, then the global `uvm_default_comparer` policy is used.  

**Syntax**:  
`class_name object_1,object_2;`  
`object_1.compare(object_2);`  

**code snippet**:  
```
`include "uvm_macros.svh"
import uvm_pkg::*;

class object extends uvm_object;
   rand bit [3:0]a;
   rand bit [2:0]b;
  
   `uvm_object_utils_begin(object)
      `uvm_field_int(a,UVM_DEFAULT)
      `uvm_field_int(b,UVM_DEFAULT)
   `uvm_object_utils_end
  
   function new(string name = "object");
      super.new(name);
   endfunction:new

endclass:object

class sample;

   object obj_1,obj_2;
  
   function void creating();
      obj_1 = object::type_id::create("obj_1");
      obj_2 = object::type_id::create("obj_2");
   endfunction:creating
  
   function void randomization();
      void'(obj_1.randomize() with {a inside {1,2,3};});
      void'(obj_2.randomize() with {a inside {4,5,6};});
   endfunction:randomization
  
   function void comparing();
      if(obj_1.compare(obj_2))
      begin
         `uvm_info("v","obj_1 matching with obj_2",UVM_LOW)
         obj_1.print();
         obj_2.print();
      end
      else
      begin
         `uvm_error("v","obj_1 is not matching with obj_2")
         obj_1.print();
         obj_2.print();
      end
   endfunction:comparing
  
   function void copying();
      obj_2.copy(obj_1);
   endfunction:copying
 
endclass:sample

module top;
   sample s = new;
   
   initial begin:BEGIN_I
      
      s.creating();
      repeat(3)
      begin:BEGIN_LOOP
         s.randomization();
         s.comparing();
      end:BEGIN_LOOP
      s.copying();
      s.comparing();
   
   end:BEGIN_I
  
endmodule:top
```

**output**:  
In the below Fig- , we are doing comparision between two objects of same class i.e., obj_1 and obj_2. There are two rand variables **a** and **b** after randomization we are comparing all the variables in both the objects if any one of the variable was not matched then the simulator gives an **info_message** as Mismatched.  
Next we are doing copy of all the variables from obj_1 to obj_2 Then again we compare both the objects.  

![compare](https://user-images.githubusercontent.com/110411714/198214382-cdbb88ec-c555-42a1-af33-edcfb0285a0e.png)

                    Fig- : Output for uvm_object compare method.  

**Github lab link**: https://github.com/muneeb-mbytes/UVM_Course/blob/b7_Team_BJT/basics/obj_compare/uvm_object_compare.sv  

**Github log_file link**: https://github.com/muneeb-mbytes/UVM_Course/blob/b7_Team_BJT/basics/obj_compare/compare.log  

## do_compare()  

The `do_compare` method is the virtual user-definable hook called by the `compare` method. A derived class should override this method to include its fields in a compare operation. It should return 1 if the comparison succeeds, 0 otherwise.  
To compare the fields of a derived class, that class should override the `do_compare` method.  

**Syntax**:  
`virtual function bit do_compare (uvm_object rhs,uvm_comparer comparer);`  