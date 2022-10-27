# Reporting mechanism

The command $display is commonly used to show information and report results in a verification environment. Controlling the display statements can become difficult as design would require frequent re-compilations and hence it becomes time consuming. 

To overcome such scenarios, UVM Reporting provides a set of displaying commands and methods to change the number and types of print-messaging in any testbench without re-compiling the design.

## UVM Reporting arguments

1. uvm_severity  
2. uvm_verbosity  
3. uvm_action 


![sever](https://user-images.githubusercontent.com/110443214/198000314-6de5fb62-cd80-466e-8726-7fb37c117cfb.jpg)

                                      Figure.1. UVM reporting 


## 1.UVM_severity   

1. uvm_severity indicates the importance of the message to be displayed.  
2. Examples are info, warning, error and fatal.  

* **`uvm_info**

    Syntax: `uvm_info(ID, message, VERBOSITY); 

    ID - a unique id to form a group of messages.  
    message - The message text.  
    VERBOSITY - the verbosity of the message. 

    Calls uvm_report_info if VERBOSITY is lower than the configured verbosity of the associated reporter.  

* **`uvm_warning**  

    Syntax: `uvm_warning(ID, message);  

    Here by default verbosity is UVM_NONE.  
    It generates the run time warning.

* **`uvm_error**  

    Syntax: `uvm_error(ID, message);  

    Here by default verbosity is UVM_NONE.   
    It emits an error severity message.


* **`uvm_fatal**  

    Syntax: `uvm_fatal(ID, message);

    Here by default verbosity is UVM_NONE.  
    It generates a run-time fatal error, which terminates the simulation. 



**Code**  

        `uvm_warning("TEST", "Warning occured");  
        `uvm_info("TEST","inoformation severity--1 (info_none)", UVM_NONE);  
        `uvm_info("TEST","information severity--2 (info_medium)", UVM_MEDIUM);  
        `uvm_info("TEST","information severity--3 (info_low)", UVM_LOW);  
        `uvm_error("TEST", "Error 1");  
        `uvm_error("TEST", "Error 2");   
        `uvm_fatal("TEST", "A fatal error has occurred")  


**Output**

The below figure shows the output of uvm_severity code. We can observe that, there is two information severity statements we're getting from package. So here it count even the info getting from package.

![severity4](https://user-images.githubusercontent.com/110443214/197713151-3f824243-2e3b-464e-a839-0288f34165f9.png)  

                                      Figure.2. Output of UVM severity 


![sev](https://user-images.githubusercontent.com/110443214/197731385-fc47e604-5205-4f49-9481-279cc79e2afc.png)  

                                      Figure.3. Output analyzation


**Note:** In place of ID, we can use get_full_name(), get_type_name(), get_name(). These are built in methods.

**Code**

       `uvm_info("TEST","inoformation severity--1 (info_none)", UVM_NONE);
       `uvm_info(get_name(),"get_name() information severity--3 (info_low)", UVM_LOW);
       `uvm_info(get_full_name(),"get_full_name() inoformation severity--1 (info_none)", UVM_NONE);
       `uvm_info(get_type_name(),"get_type_name() information severity--2 (info_medium)", UVM_MEDIUM);

**Output**

![get1](https://user-images.githubusercontent.com/110443214/197986502-be8b80dd-84ca-4b9d-ad14-5c19c4481651.png)

                                      Figure.4. Using other method for ID 


* In the above code snippet, we can observe that we've used TEST as first severity ID, where we'll get that ID name in output.  
* In second, we used get_name(), where we'll get full hierarchy of the testbench, i.e [uvm_test_top].  
* In third, we used get_full_name(), which is same as get_name().  
* At last, we used get_type_name(), where we'll get only class name which we created, i.e [test].  


---

## UVM severity methods

* uvm_report_info(ID, message, VERBOSITY, filename, line);

   ID - a unique id to form a group of messages.  
   message - The message text  
   verbosity - the verbosity of the message.  
   filename/line - If required to print filename and line number from where the message is issued, use macros, as shown in below code snippet.    

* uvm_report_warning(ID, message, VERBOSITY, filename, line);  

* uvm_report_error(ID, message, VERBOSITY, filename, line);  

* uvm_report_fatal(ID, message, VERBOSITY, filename, line);  

**code**  

      uvm_report_info("TEST","inoformation severity--1 (info_none)", UVM_NONE);
      uvm_report_info("TEST","inoformation severity--1 (info_none)", UVM_NONE,`__FILE__,`__LINE__);
      uvm_report_error("TEST", "Error 1",UVM_NONE,`__FILE__,`__LINE__);
      uvm_report_warning("TEST", "Warning occured", UVM_NONE,`__FILE__,`__LINE__);
      uvm_report_fatal("TEST", "A fatal error has occurred", UVM_NONE,`__FILE__,`__LINE__);

**Output**  

The below figure shows the output of uvm_severity method code. We can observe that, there is two information severity statements we're getting from package. So here it count even the info getting from package.

![sev1](https://user-images.githubusercontent.com/110443214/197986590-1d3b2e3a-51b4-4045-b9c1-2c3d0398f9e1.png)

                                      Figure.5. UVM severity method output


* In the above code snippet, observe that in first method, we didn't use file and line, so in the output there is no filename and line number.  
* In the second method, there is a presence of file and line macro . So in the output there is a filename and line number.  
* In remaining method we used file and line, so we'll get filename and line number.  
* And for error, warning and fatal method, we can use any verbosity.   

**NOTE**

The main difference between severities and its method is, in output, i.e in severities we'll get filename and line number without mentioning its macros, but in case of function we'll not get without using macros.   

# UVM_Verbosity  
In UVM there are multiple levels of verbosity. such as UVM_NONE, UVM_LOW, UVM_MEDIUM (Default), UVM_HIGH, UVM_FULL, UVM_DEBUG. The default Verbosity is UVM_MEDIUM.In case of default Verbosity level i.e. UVM_MEDIUM, any messages with UVM_HIGH or above are filtered out.  

|SL.NO | verbosity_level | Verbosity_default_value | Description |
|---|----|--|----|
|1.| UVM_NONE | 0 |The Verbosity configuration is always be printed, it cannot be disabled|
|2.| UVM_LOW | 100 | The Verbosity configuration is printed if it is UVM_LOW and above i.e UVM_NONE|
|3.| UVM_MEDIUM | 200 | The Verbosity configuration is printed if it is UVM_MEDIUM and above i.e UVM_NONE, UVM_LOW |
|4.| UVM_HIGH | 300 | The Verbosity configuration is printed if it is UVM_HIGH and above i.e UVM_NONE, UVM_LOW, UVM_MEDIUM|
|5.| UVM_FULL | 400 | The Verbosity configuration is printed if it is UVM_FULL and above i.e all above Verbose level  |
|6.| UVM_DEBUG | 500 | The Verbosity configuration is printed if it is UVM_DEBUG and above i.e all above verbose level  |

                                  Table1: UVM VERBOSITY LEVEL
                       
Example1: In this example we use simple module with verbosity level including the uvm macros and importing uvm_pkg i.e all uvm class.  

**code snippet:**

         //Access to all uvm macros
         `include "uvm_macros.svh"
         //Access to all uvm pkg i.e all uvm class
         import uvm_pkg::*;

          module top;
           initial begin:B1
            //UVM_NONE is LOWER THEN UVM_DEFAULT IT IS PRINTED 
           `uvm_info("TOP", "verbosity level is uvm none i.e 0", UVM_NONE); 
             #5;  
            //UVM_NONE is LOWER THEN UVM_DEFAULT IT IS PRINTED 
           `uvm_info("TOP", "verbosity level is uvm low i.e 100", UVM_LOW);  
             #5;  
            //UVM_MEDIUM is LOWER THEN UVM_DEFAULT IT IS PRINTED
           `uvm_info("TOP", "verbosity level is uvm medium i.e 200", UVM_MEDIUM);  
             #5; 
            //UVM_LOW is LOWER THEN UVM_DEFAULT IT IS PRINTED 
           `uvm_info("TOP", "verbosity level is uvm low i.e 100", UVM_LOW);  
             #5;  
            //UVM_LOW is LOWER THEN UVM_DEFAULT IT IS PRINTED
           `uvm_info("TOP", "verbosity level is uvm low i.e 100", UVM_LOW);
             #5; 
             //UVM_LOW is LOWER THEN UVM_DEFAULT IT IS PRINTED 
           `uvm_info("TOP", "verbosity level is uvm none i.e 0", UVM_NONE);  
            end:B1  
            endmodule      

**OUTPUT:**  
Here in the below figure shows the output for the different verbosity level

![Example1 uvm verbosity](https://user-images.githubusercontent.com/110412474/198015174-0e3ca2d2-16af-4ef3-a20a-aa21d4773bf8.JPG)


                                   Fig.1: output of verbosity level using simple module block



**Github lab link:**

**Github Output link:**

-----

Example2: In this example we use simple module with Verbosity values, including the uvm macros and importing uvm_pkg i.e all uvm class.  

**code snippet:**

         //Access to all uvm macros
         `include "uvm_macros.svh"
         //Access to all uvm pkg i.e all uvm class
         import uvm_pkg::*;

          module top;
           initial begin:B1
            //UVM_NONE is LOWER THEN UVM_DEFAULT IT IS PRINTED
           `uvm_info("TOP", "verbosity level is uvm none i.e 0", 0);  
             #5;  
            //UVM_NONE is LOWER THEN UVM_DEFAULT IT IS PRINTED
           `uvm_info("TOP", "verbosity level is uvm low i.e 100", 100);
             #5; 
             //UVM_MEDIUM is LOWER THEN UVM_DEFAULT IT IS PRINTED  
           `uvm_info("TOP", "verbosity level is uvm medium i.e 200", 200); 
             #5; 
             //UVM_LOW is LOWER THEN UVM_DEFAULT IT IS PRINTED  
           `uvm_info("TOP", "verbosity level is uvm low i.e 100", 100); 
             #5;
             //UVM_LOW is LOWER THEN UVM_DEFAULT IT IS PRINTED   
           `uvm_info("TOP", "verbosity level is uvm low i.e 100", UVM_LOW); 
             #5;  
             //UVM_LOW is LOWER THEN UVM_DEFAULT IT IS PRINTED 
           `uvm_info("TOP", "verbosity level is uvm none i.e 0", UVM_NONE);
            end:B1  
            endmodule      

**OUTPUT:**  
Here, in this figure we know that we can also pass the default verbosity level values instead of using uvm verbosity level.

![Example2](https://user-images.githubusercontent.com/110412474/198015360-05f5d753-c901-4e54-bbb1-c0a305dcaf45.JPG)
                        
                          Fig.2: output of verbosity level values using simple module




**Github lab link:**

**Github Output link:**

-----


Important Notes:

* A message with the Verbosity level UVM_NONE cannot be disabled.
* Verbosity level cannot filter out the uvm_fatal, uvm_error & uvm_warning.    
-------
We can set the Verbosity level of a uvm_component individually or hierarchically using following commands:

command:  
`class_handle_name.set_report_verbosity_level(UVM_VERBOSITY);`  
Example:  
`env.set_report_verbosity_level(UVM_HIGH);`  

Example.3:To set the verbosity level  and print the statements. 
 **code snippet:** 
   
             //Access the uvm macros
             `include "uvm_macros.svh"
             // Access the uvm package i.e uvm class
              import uvm_pkg::*;

            //component class
            class dilip extends uvm_driver;

            rand bit[3:0] d;
           //factory registration
           `uvm_component_utils(dilip);

            //All component in the uvm base class as default constructor expecting two arguments
            function new(string name = "", uvm_component parent);
            super.new(name,parent);
            endfunction

            task display();
           //start of test sequence
           $display("");
           $display("[%0t] \t Default verbosity level of uvm is %0d[UVM_MEDIUM]",$time,UVM_MEDIUM);
           $display("");
           #1;
          //The verbosity level lower then UVM_DEFAULT VERBOSITY will be printed
         `uvm_info("DILIP", $sformatf("[UVM_NONE]value of d is %0d",d), UVM_NONE);
           $display("");
          #2;
          //The verbosity level lower then UVM_DEFAULT VERBOSITY will be printed
          `uvm_info("DILIP", $sformatf("[UVM_LOW]value of d is %0d",d), UVM_LOW);
           $display("");
           #3;
          //The verbosity level lower then or equal UVM_DEFAULT VERBOSITY will be printed
          `uvm_info("DILIP", $sformatf("[UVM_MEDIUM]value of d is %0d", d),UVM_MEDIUM);
           $display("");
           #4;
          //The verbosity level higher then the UVM_DEFAULT VERBOSITY then it will not printed
          `uvm_info("DILIP", $sformatf("[UVM_HIGH]value of d is %0d",d), UVM_HIGH);
           $display("");
           #5;
         //The verbosity level higher then the UVM_DEFAULT VERBOSITY then it will not printed
         `uvm_info("DILIP", $sformatf("[UVM_FULL]value of d is %0d",d), UVM_FULL);
          $display("");
         #6;
         //The verbosity level higher then the UVM_DEFAULT VERBOSITY then it will not printed
         `uvm_info("DILIP", $sformatf("[UVM_DEBUG]value of d is %0d",d), UVM_DEBUG);
         $display("");

     //end of test sequence
       endtask
       endclass

      module tb;

     //class handle 
       dilip dk;

      initial begin:B1
                   
      //Here we creating the object, using factory overriding
      dk = dilip::type_id::create("dk",null);

      //TO SET THE UVM VEROSITY LEVEL
      dk.set_report_verbosity_level(UVM_DEBUG);
     //object.randomize();
      void'(dk.randomize());
     //object.method
      dk.display();
     end:B1

     endmodule:tb

**output:**  

Here in the given below figure shows the output for setting the versobity level. The verbosity level is set by using set_report_verbosity_level(UVM_DEBUG). so that all verbosity level are displayed. the verbosity level is only used for `uvm_info severity.  

![example7](https://user-images.githubusercontent.com/110412474/198115928-d0bf0a51-3101-4c2c-9357-8a73341aac9a.JPG)
       
                                            Fig.3: shows the output of verbosite level
  
github code link:

github output link:

-------
Example.4: To set the verbosity level of uvm_component and print the statements

            //Access the all uvm macros
            `include "uvm_macros.svh"
           //Access the uvm package i.e uvm class
            import uvm_pkg::*;
   
            //component class
           class driver extends uvm_driver;

           //factory registration
           `uvm_component_utils(driver); 

          //All component in the uvm base class as default constructor expecting two arguments
          function new(string name = "", uvm_component parent);
          super.new(name,parent);
           endfunction

        //Build phase responsible for building all the lower level components, execute in bottom-up manner
         virtual function void build_phase(uvm_phase phase);
         super.build_phase(phase);
         endfunction 
  
        //run phase execute in the parallel run phase comes under task
        task run_phase(uvm_phase phase);
        super.run_phase(phase);
   
       //start of test sequence
       phase.raise_objection(this);
  
       #1;
       //The verbosity level lower then UVM_DEFAULT VERBOSITY will be printed
      `uvm_info("DRV", "verbosity level is uvm none i.e 0", UVM_NONE); 
       #2;
        //The verbosity level lower then UVM_DEFAULT VERBOSITY will be printed
       `uvm_info("DRV", "verbosity level is uvm low i.e 100", UVM_LOW); 
       #3;
       //The verbosity level lower then or equal UVM_DEFAULT VERBOSITY will be printed
      `uvm_info("DRV", "verbosity level is uvm medium i.e 200", UVM_MEDIUM);  
       #4;
       //higher the verbosity value then that of UVM_DEFAULT VERBOSITY will not be printed
      `uvm_info("DRV", "verbosity level is uvm high i.e 300", UVM_HIGH); 
      #5;
      //higher the verbosity value  then that of UVM_DEFAULT VERBOSITY will not be printed
     `uvm_info("DRV", "verbosity level is uvm full i.e 400", UVM_FULL); 
      #6;
      //higher the verbosity value  then that of UVM_DEFAULT VERBOSITY will not be printed
      `uvm_info("DRV", "verbosity level is uvm  Debug i.e 500", UVM_DEBUG); 

        //end of test sequence
       phase.drop_objection(this);
       endtask 
       endclass

      module tb;
     //class handle
      driver drv;
     
     initial begin

    //Here we creating the object, using factory overriding
     drv = driver::type_id::create("drv",null);

     //TO SET THE UVM VERBOSITY LEVEL 
    drv.set_report_verbosity_level(UVM_DEBUG);
    run_test();
    end
    endmodule

**OUTPUT:**  
Here, in the below figure shows the output for verbosity level where we set the level of verbosity, the run_test(); will give the UVM_report about severity, the verbosity level is used only for `uvm_info. if we do not set verbosity level it will by default execute the statement which is equal to UVM_MEDIUM and above verbosity levels 

![Example3](https://user-images.githubusercontent.com/110412474/198015622-525020d5-e973-47ca-8c0b-552e8d42d3ba.JPG)

                                       Fig.4: Shows the output for setting the verbosity level

**Github lab code link:**

**Github output link:**

--------
To Know the default value of the UVM_verbosity_level we use the below command   
Command:  
`class_handle.get_report_verbosity_level()`  
Example4:    
`drv.get_report_verbosity_level()`  

Example.5: To get the UVM Default verbosity level of uvm_component and print the statements

            //Access the all uvm macros
            `include "uvm_macros.svh"
           //Access the uvm package i.e uvm class
            import uvm_pkg::*;
   
            //component class
           class driver extends uvm_driver;

           //factory registration
           `uvm_component_utils(driver); 

          //All component in the uvm base class as default constructor expecting two arguments
          function new(string name = "", uvm_component parent);
          super.new(name,parent);
           endfunction

        //Build phase responsible for building all the lower level components, execute in bottom-up manner
         virtual function void build_phase(uvm_phase phase);
         super.build_phase(phase);
         endfunction 
  
        //run phase execute in the parallel run phase comes under task
        task run_phase(uvm_phase phase);
        super.run_phase(phase);
   
       //start of test sequence
       phase.raise_objection(this);
       
       $display("[%0t] \t Default verbosity level of uvm is %0d",$time,UVM_MEDIUM); 
       #1;
       //The verbosity level lower then UVM_DEFAULT VERBOSITY will be printed
      `uvm_info("DRV", "verbosity level is uvm none i.e 100", UVM_NONE); 
       #3;
       //The verbosity level lower then UVM_DEFAULT VERBOSITY will be printed
       `uvm_info("DRV", "verbosity level is uvm low i.e 200", UVM_LOW); 
       #3;
       //The verbosity level lower then or equal UVM_DEFAULT VERBOSITY will be printed
      `uvm_info("DRV", "verbosity level is uvm medium i.e 300", UVM_MEDIUM); 
       #4;
       //higher the verbosity value  then that of UVM_DEFAULT VERBOSITY will not be printed
     `uvm_info("DRV", "verbosity level is uvm high i.e 400", UVM_HIGH); 
      #6;
      //higher the verbosity value  then that of UVM_DEFAULT VERBOSITY will not be printed
     `uvm_info("DRV", "verbosity level is uvm full i.e 500", UVM_FULL); 
      #6;
       //higher the verbosity value  then that of UVM_DEFAULT VERBOSITY will not be printed
      `uvm_info("DRV", "verbosity level is uvm debug i.e 600", UVM_DEBUG); 

        //end of test sequence
       phase.drop_objection(this);
       endtask 
       endclass

      module tb;
     //class handle
      driver drv;
    initial begin

    //Here we creating the object, using factory overriding
     drv = driver::type_id::create("drv",null);
  
    //To Know the UVM_DEFAULT_VERBOSITE VALUE
    void'(drv.get_report_verbosity_level());
     
      run_test();
      end
      endmodule

**OUTPUT:**  
Here, in the below figure shows the output for default verbosity level of uvm. it will print or gives the information about the statement whose verbosity level is equal to or less than UVM_MEDIUM. To know the default verbosity in the uvm will use a command `drv.get_report_verbosity_level()`. The run_test() will give the UVM_REPORT details.

![Example4](https://user-images.githubusercontent.com/110412474/198015719-f54753fa-3593-4f18-a2ec-337d689a0e96.JPG)

                                      Fig.5: Shows the output for getting the default verbosity level

**Github lab code link:**

**Github output link:**

--------


