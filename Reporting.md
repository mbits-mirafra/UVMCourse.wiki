# Reporting mechanism

The command $display is commonly used to show information and report results in a verification environment. Controlling the display statements can become difficult as design would require frequent re-compilations and hence it becomes time consuming. 

To overcome such scenarios, UVM Reporting provides a set of displaying commands and methods to change the number and types of print-messaging in any testbench without re-compiling the design.

## UVM Reporting arguments

1. uvm_severity  
2. uvm_verbosity  
3. uvm_action 


![sever](https://user-images.githubusercontent.com/110443214/198000314-6de5fb62-cd80-466e-8726-7fb37c117cfb.jpg)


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

![severity4](https://user-images.githubusercontent.com/110443214/197713151-3f824243-2e3b-464e-a839-0288f34165f9.png)  


![sev](https://user-images.githubusercontent.com/110443214/197731385-fc47e604-5205-4f49-9481-279cc79e2afc.png)  

**Note:** In place of ID, we can use get_full_name(), get_type_name(), get_name(). These are built in methods.

**Code**

       `uvm_info("TEST","inoformation severity--1 (info_none)", UVM_NONE);
       `uvm_info(get_name(),"get_name() information severity--3 (info_low)", UVM_LOW);
       `uvm_info(get_full_name(),"get_full_name() inoformation severity--1 (info_none)", UVM_NONE);
       `uvm_info(get_type_name(),"get_type_name() information severity--2 (info_medium)", UVM_MEDIUM);

**Output**

![get1](https://user-images.githubusercontent.com/110443214/197986502-be8b80dd-84ca-4b9d-ad14-5c19c4481651.png)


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

![sev1](https://user-images.githubusercontent.com/110443214/197986590-1d3b2e3a-51b4-4045-b9c1-2c3d0398f9e1.png)


* In the above code snippet, observe that in first method, we didn't use file and line, so in the output there is no filename and line number.  
* In the second method, there is a presence of file and line macro . So in the output there is a filename and line number.  
* In remaining method we used file and line, so we'll get filename and line number.  
* And for error, warning and fatal method, we can use any verbosity.   

**NOTE**

The main difference between severities and its method is, in output, i.e in severities we'll get filename and line number without mentioning its macros, but in case of function we'll not get without using macros.   