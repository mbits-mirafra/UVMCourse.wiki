# HDL access routines
UVM provides the backdoor access sub-routines for force/release or read/deposit some vale on any hierarchical path provided in the argument. These functions acts as an interface between SystemVerilog and C code to perform various operations. These functions can not only be used for backdoor accesses, but also for forcing some value in any RTL modules.  

Following is a list of API’s(Application programming interface) that are provided by UVM to perform various things. We can directly call these functions from the testbench and provide proper string based path as an input argument. This will automatically invoke the DPI-C(Direct programming interface) code in UVM BCL(Base class library).    
The HDL access routine function are,
  
**1. uvm_hdl_check_path**  

Checks that the given HDL path exists are not.  

`import "DPI-C" function int uvm_hdl_check(string path);`  

In the Example shown below, the uvm_hdl_check_path function will check the given path exist are not in below code the path top.Ripple.A is exist, so it return the uvm_info as path exit, otherwise it will return the else condition.  
```
if(uvm_hdl_check_path("top.Ripple.A")) begin
`uvm_info("checking",$sformatf(" 1.check the path exist top.Ripple.A = %0d",top.Ripple.A),UVM_LOW)
end
else begin
`uvm_info("checking",$sformatf(" 1.The path does not exist top.Ripple.A = %0d",top.Ripple.A),UVM_LOW)
end
```
**2. uvm_hdl_deposit**

 Sets the given HDL path to the specified value.
```
import "DPI-C" function int uvm_hdl_deposit(string path, uvm_hdl_data_t value);
```
The Example shown below, the uvm_hdl_deposit function will set the given HDL path to the specified value, in below code the path **uvm_hdl_deposit("top.Ripple.B",2)** is set to the specified value 2 it is deposited in the HDL path, otherwise it will return the else condition.  
```
if(uvm_hdl_deposit("top.Ripple.B",2)) begin
`uvm_info("checking",$sformatf(" After Deposit of specified value top.Ripple.B = %0d",top.Ripple.B),UVM_LOW)
end  else begin
`uvm_info("checking",$sformatf(" Value is not Deposited to the Specified path top.Ripple.B = %0d",top.Ripple.B),UVM_LOW)   
end
```
**3. uvm_hdl_force**

 Forces the value on the given path. 
 ```               
 import "DPI-C" function int uvm_hdl_force(string path, uvm_hdl_data_t value);
```
**force** preserves the value on the signal until we explicitly call **release**. The Example shown below, the uvm_hdl_force function it will force the value on the given path. here the path is **uvm_hdl_force("top.Ripple.B",7)** it will force value '7' to the path **top.Ripple.B**. if path does not exist it will return the else statement.
```
         if(uvm_hdl_force("top.Ripple.B",7)) begin
          `uvm_info("checking",$sformatf(" Forced value of the specified path top.Ripple.B= %0d",top.Ripple.B),UVM_LOW)
           end
           else begin       
           `uvm_info("checking",$sformatf("value is not forced to the specified path top.Ripple.B= %0d",top.Ripple.B),UVM_LOW)
           end
```
**4. uvm_hdl_release**

 Release a value previously set with uvm_hdl_force. 
                
              import "DPI-C" function int uvm_hdl_release(string path);

Release used to help come out from the previous set forced value. The Example shown below, the uvm_hdl_release function it will release the previously forced value to the HDL specified path. here the path is **uvm_hdl_release("top.Ripple.B")** it will release the forced value '7' and take the assigned value of that particular path. if path does not exist it will return the else statement.
```
         if(uvm_hdl_release("top.Ripple.B"))begin
          `uvm_info("checking",$sformatf("After release the previous forced value it is able to take other values top.Ripple.B = 
           %0d",top.Ripple.B),UVM_LOW)
         end
         else begin
         `uvm_info("checking",$sformatf("forced value not released top.Ripple.B = %0d",top.Ripple.B),UVM_LOW)
```

**5. uvm_hdl_read**

 Gets the value at the given path. 
  ```              
             import "DPI-C" function int uvm_hdl_read(string path, output uvm_hdl_data_t value);
```
Gets the value at the specified  path. The Example shown below, the uvm_hdl_read function it will read the value in the specified path and display the   value of given path. here the path is **uvm_hdl_read("top.Ripple.C0",val)** it will read the value in path **top.Ripple.C0** and gives the value of that path. 
```
         uvm_hdl_read("top.Ripple.c0",val);
       `uvm_info("checking",$sformatf(" Reading the value in the specified path top.Ripple.C0 = %0d",val),UVM_LOW)
```
**Example:code snippet:**
```
          //-------------------------------------------------------
          // module 1-bit full adder
         //-------------------------------------------------------
          module fulladder(a,b,c,sum,carry);
         //-------------------------------------------------------
         // Declaration of input and output signals
         // of 1-bit full adder
        //-------------------------------------------------------
            input a;
            input b;
            input c;
            output sum;
            output carry;

        //continuous assignment statement
         assign sum = a^b^c;
         assign carry = (a&b) | (b&c) | (c&a);
         endmodule:fulladder

         //-------------------------------------------------------
           //module 4-bit Ripple carry adder using the 1-bit Fulladder
         //-------------------------------------------------------
         module bit4adder(input [3:0]A,
         //-------------------------------------------------------
         //Decalration of input and output signals
         //of 4-bit Ripple carry adder
        //-------------------------------------------------------
           input [3:0]B,
               input C0,
           output [3:0]S,
              output C4);

        //To connect between two 1-bit full adder
          wire C1,C2,C3;

        fulladder fa0(.a(A[0]),.b(B[0]),.c(C0),.sum(S[0]),.carry(C1));
        fulladder fa1(.a(A[1]),.b(B[1]),.c(C1),.sum(S[1]),.carry(C2));
        fulladder fa2(.a(A[2]),.b(B[2]),.c(C2),.sum(S[2]),.carry(C3));
        fulladder fa3(.a(A[3]),.b(B[3]),.c(C3),.sum(S[3]),.carry(C4));

        endmodule:bit4adder

           //Access for class uvm package
           import uvm_pkg::*;
      
           //Acess for uvm_macros
           `include "uvm_macros.svh"


        //-------------------------------------------------------
        // Interface module
         //-------------------------------------------------------
         interface inter();
          logic [3:0]A;
          logic [3:0]B;
          logic C0;
          logic [3:0]S;
          logic C4;

          endinterface

 
        //class test
        class test extends uvm_test;

          `uvm_component_utils(test)
           logic [3:0]val;

       function new(string name="test",uvm_component parent);
        super.new(name,parent);
       endfunction

        function void build_phase(uvm_phase phase);
         super.build_phase(phase);
        endfunction

        task run_phase(uvm_phase phase);
        super.run_phase(phase);

        phase.raise_objection(this);

        //Check specified HDL path exist
        if(uvm_hdl_check_path("top.Ripple.A")) begin
       `uvm_info("checking",$sformatf(" 1.check the path exist top.Ripple.intf.A = %0d",top.Ripple.A),UVM_LOW)
       end
       else begin
       `uvm_info("checking",$sformatf(" 1.The path does not exist top.Ripple.A = %0d",top.Ripple.A),UVM_LOW)
       end
      $display("");
      #15;


      `uvm_info("checking",$sformatf(" Before Depositing a specified value top.Ripple.B = %0d",top.Ripple.B),UVM_LOW)
      //set the given HDL path to a specified value
      if(uvm_hdl_deposit("top.Ripple.B",2)) begin
      `uvm_info("checking",$sformatf(" After Deposit of specified value top.Ripple.B = %0d",top.Ripple.B),UVM_LOW)
      end  else begin
      `uvm_info("checking",$sformatf(" Value is not Deposited to the Specified path top.Ripple.B = %0d",top.Ripple.B),UVM_LOW)
      end
      $display("");
      #15;  //30ns

      //get the value in the given path
      uvm_hdl_read("top.Ripple.B",val);
      `uvm_info("checking",$sformatf(" Reading the value in the specified path top.Ripple.B = %0d",val),UVM_LOW)
      $display("");
      #15;  //45ns

      //force the value to the specified path
      if(uvm_hdl_force("top.Ripple.B",7)) begin
      `uvm_info("checking",$sformatf(" Forced value of the specified path top.Ripple.B= %0d",top.Ripple.B),UVM_LOW)
      end
      else begin
      `uvm_info("checking",$sformatf("value is not forced to the specified path top.Ripple.B= %0d",top.Ripple.B),UVM_LOW)
      end
      $display("");
      #15;  //60ns

      //Release the value previous set by uvm_hdl_force
      if(uvm_hdl_release("top.Ripple.B"))begin
      `uvm_info("checking",$sformatf("After release the previous forced value it is able to take other values top.Ripple.B = %0d",top.Ripple.B),UVM_LOW)
      end
      else begin
      `uvm_info("checking",$sformatf("forced value not released top.Ripple.B = %0d",top.Ripple.B),UVM_LOW)
      end
      $display("");
      #5;  //65ns

      //Read the value from specified HDL path
      uvm_hdl_read("top.Ripple.A",val);
      `uvm_info("checking",$sformatf(" Reading the value in the specified path top.Ripple.A = %0d",val),UVM_LOW)
      $display("");

      #75 $finish;

      phase.drop_objection(this);

      endtask

      endclass

       //-------------------------------------------------------
       // Top Module
      //-------------------------------------------------------


     //run the test
     initial run_test("test");

     //instantiation of interface
     inter intf();

     //instatiation of 4bit Ripple carry adder  
     bit4adder Ripple(.A(intf.A), .B(intf.B), .C0(intf.C0), .S(intf.S), .C4(intf.C4));

    initial begin
    intf.A = 6;
    intf.B = 5;
    intf.C0 = 1;

    #15
    intf.A=9;
    intf.C0=1;


    #15  //30ns
    intf.A = 1;
    intf.B = 3;

    #15; //45ns
    intf.A =4;

    #10; //55ns
     intf.B=5;
     intf.A=2;

    #10; //65ns
    intf.B =3;
    intf.A=1;

    #1; //66ns
    `uvm_info("checking","Ending Simualtion now........",UVM_LOW)
    end

    endmodule:top
```


**Transcript output:**  

Initially at 0ns it will check the path exist are not. if path exist it will give the path value **top.Ripple.A = 6**. Now at #10ns, checking the value of B is 5, After at 15ns the value of 'B' is deposited using  function **uvm_hdl_deposit** this function deposit the value, which we are given in the path **uvm_hdl_deposit("top.Ripple.B",2)**. At 30ns we use a function **uvm_hdl_read("top.Ripple.B")** it is to read the value of the path so it 30ns it will read value of 'B' is 2. then At 45ns, we force the value by using the function **uvm_hdl_force("top.Ripple.B", 7)** it will force the value '7' to the path it will remain same through the path until we call for function **uvm_hdl_release("top.Ripple.B")**.At 60ns, It will release previous value which we are forced. then the variable 'B' updated with the other values which we are passing through top module, then at 65ns, we use the function **uvm_hdl_read("top.Ripple.A")** to read the value of the path.

 ![hdl_7_11](https://user-images.githubusercontent.com/110412474/200256468-bbba2114-5e6c-455a-8267-189134a512df.JPG)

                               Fig: Trancript output

**output waveform**

![hdl_7](https://user-images.githubusercontent.com/110412474/200480094-cc246f83-c131-45e9-ba1a-82df68150098.JPG)
 
                                Fig:output waveform of 4-bit Ripple carry adder
 




# UVM Pool 


The uvm_pool is a parameterized class that implements a pool data structure same as System Verilog associative array and it can be allocated based on demand. The items in the pool can be shared across different verification components as pass by reference. On copying the uvm_pool object, it copies the class handle instead of copying an entire associative array.

![POOL](https://user-images.githubusercontent.com/110443214/199667161-dc3065cc-28a9-4cbb-8bae-ccb27bd8e365.png)

                                 Figure.1.uvm_pool hierarchy


**uvm_pool class declaration:**

`class uvm_pool # (type KEY = int, T = uvm_void) extends uvm_object`


## uvm_pool methods

Method | Function | Description
-- | -- | --
**new** | function new (string name = "") | Creates a new pool with the given name
**get_global_pool** | static function this_type get_global_pool () | Returns the singleton global pool for the item type, T
**get_global** | static function T get_global (KEY key) | Returns the specified item instance from global pool
**get** | virtual function T get (KEY key) | Returns item with the given key if one exists, else a new item will be created and returned
**add** | virtual function void add (KEY key, T item) | Adds the given key value pair to the pool if key does not exist, else it will be overwritten
**num** | virtual function int num() | Returns the number of keys stored in the pool
**delete** | virtual function void delete (KEY key) | Removes the item with the given key from the pool
**exists** | virtual function int exists (KEY key) | Returns 1 if an item with the given key already exists in the pool, else returns 0
**first** | virtual function int first (ref KEY key) | Returns the key of the first item in the pool via ref argument
**last** | virtual function int last (ref KEY key) | Returns key of the last item in the pool via ref argument
**next** | virtual function int next (ref KEY key) | Returns key of the next item in the pool via ref argument
**prev** | virtual function int prev (ref KEY key) | Removes key of the previous item in the pool via ref argument

                               Tabular column.2.uvm_pool methods

**Code snippet**  

      class pool extends uvm_test;
      `uvm_component_utils(pool);

      /uvm_pool declaration
      uvm_pool #(string, int) pool_name; 
      string team;
      int T;

      //Default constructor
      function new(string name="pool",uvm_component parent=null);
      super.new(name,parent);
      endfunction

      virtual function void build_phase(uvm_phase phase);
      super.build_phase(phase);
      pool_name = new("id");
      endfunction

      virtual task run_phase(uvm_phase phase);

      // add method
      pool_name.add("BJT",1);
      pool_name.add("kachori", 2);
      pool_name.add("silicon_crew", 3);

      $display("BJT:1 , kachori:2 , silicon_crew:3");

      //Exists
      `uvm_info("test", $sformatf("team kachori is present = %0d",pool_name.exists("kachori")), UVM_LOW);
      `uvm_info("test", $sformatf("team five is not present = %0d",pool_name.exists("five")), UVM_LOW);


      //num method
      `uvm_info("test", $sformatf("Number of teams = %0d",pool_name.num()), UVM_LOW);

     //get method
     `uvm_info("test", $sformatf("ID for silicon_crew = %0d",pool_name.get("silicon_crew")), UVM_LOW);


     // prev method
     team= "silicon_crew";
     assert(pool_name.prev(team));
     `uvm_info("test", $sformatf("previous team of silicon_crew = %s", team), UVM_LOW);

     //next method
     team= "kachori";
     assert(pool_name.next(team));
     `uvm_info("test", $sformatf("next team after kachori  = %s", team), UVM_LOW);

      // first method
      assert(pool_name.first(team));
      `uvm_info("test", $sformatf("first team = %s", team), UVM_LOW);

      //last method
      assert(pool_name.last(team));
      `uvm_info("test", $sformatf("last team = %s", team), UVM_LOW);                                                                                                         
     //get 
      `uvm_info("test", $sformatf("get: pool_name[\"kachori\"] = %0d", pool_name.get("kachori")), UVM_LOW);                            

     //num
     `uvm_info("test", $sformatf("Number of entries in pool_name = %0d", pool_name.num()), UVM_LOW);

     // delete
     pool_name.delete("kachori");
     `uvm_info("test", $sformatf("After delete method: Number of entries in pool_name = %0d", pool_name.num()), UVM_LOW);
     endtask
     endclass


     module top;
     initial begin
     run_test("pool");
     end
     endmodule



Below figure shows the output of uvm_pool methods.  

![uvm_pool1](https://user-images.githubusercontent.com/110443214/199717582-c87093f0-d025-4969-9ca4-a825efd5c71d.png)

                                 Figure.2.Output of uvm_pool methods

* Items created in pool is BJT:1 , kachori:2 , silicon_crew:3.

* uvm_pool name given here is pool_name.

* pool_name.exists("kachori"), this will return 1 because kachori is there in pool.

* pool_name.exists("five"), this will return 0 because five is not there in pool

* pool_name.num(), this gives the number of items in pool, i.e 3.

* pool_name.get("silicon_crew"), this gives the id we're giving i.e 3.

* pool_name.prev(team), here the output is kachori, because before we've set team to silicon_crew, previous team of silicon_crew is kachori.

* pool_name.next(team), here the output is silicon_crew, because before we've set team to kachori , next team of kachori is silicon_crew.

* pool_name.first(team), this gives first item in pool, i.e BJT.

* pool_name.last(team), this gives last item in pool, i.e silicon_crew.

* pool_name.delete("kachori"), this will delete kachori from the pool.


**Github lab link:** https://github.com/muneeb-mbytes/UVM_Course/blob/b7_team_kachori/uvm_pool/pool_method/pool_method.sv  

**Github log file link:** https://github.com/muneeb-mbytes/UVM_Course/blob/b7_team_kachori/uvm_pool/pool_method/pool_method.log

---

# uvm_event

The uvm_event class is an extension of the uvm_event_base class. The uvm_event_base class is a wrapper class around the SystemVerilog event construct. uvm_event_base class is an abstract class.

Events are static objects useful for synchronization between the process. Event operations are of two staged processes in which one process will trigger the event, and the other processes will wait for an event to be triggered.  

![event1](https://user-images.githubusercontent.com/110443214/199667079-714bf152-02b2-4b1e-9f7a-f781620c928b.png)
                                            
                                 Figure.3.uvm_event hierarchy

**UVM Event Syntax**

       uvm_event event_name; // Event declaration

       event_name = new(); // Creating an event

       event_name.trigger();  // Triggering event

       event_name.wait_trigger(); // Waiting for event trigger  


<html>
<body>
<!--StartFragment--><div class="application-main " data-commit-hovercards-enabled="" data-discussion-hovercards-enabled="" data-issue-and-pr-hovercards-enabled="" style="box-sizing: border-box;"><div itemscope="" itemtype="http://schema.org/SoftwareSourceCode" class="" style="box-sizing: border-box;"><main id="js-repo-pjax-container" style="box-sizing: border-box; display: block;"><turbo-frame id="repo-content-turbo-frame" target="_top" data-turbo-action="advance" class="" style="box-sizing: border-box; display: block;"><div id="repo-content-pjax-container" class="repository-content " style="box-sizing: border-box;"><div class="clearfix container-xl px-3 px-md-4 px-lg-5 mt-4 page" id="wiki-wrapper" style="box-sizing: border-box; max-width: 1280px; margin-right: auto; margin-left: auto; margin-top: 24px !important; padding-right: 32px !important; padding-left: 32px !important;"><div id="wiki-content" class="mt-4" style="box-sizing: border-box; margin-top: 24px !important;"><div data-view-component="true" class="Layout Layout--flowRow-until-md Layout--sidebarPosition-end Layout--sidebarPosition-flowRow-end" style="box-sizing: border-box; display: grid; --Layout-sidebar-width: 296px; --Layout-gutter: 24px; grid-auto-flow: column; grid-template-columns: minmax(0, calc(100% - var(--Layout-sidebar-width) - var(--Layout-gutter))) 0 auto; grid-gap: var(--Layout-gutter);"><div data-view-component="true" class="Layout-main" style="box-sizing: border-box; min-width: 0px; grid-column: 1 / auto;"><div id="wiki-body" class="gollum-markdown-content" style="box-sizing: border-box;"><div class="markdown-body" style="box-sizing: border-box; font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; line-height: 1.5; overflow-wrap: break-word;"><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px;"><br class="Apple-interchange-newline">The uvm_pool is a parameterized class that implements a pool data structure same as System Verilog associative array and it can be allocated based on demand. The items in the pool can be shared across different verification components as pass by reference. On copying the uvm_pool object, it copies the class handle instead of copying an entire associative array.</p><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px;"><img src="https://user-images.githubusercontent.com/110443214/199667161-dc3065cc-28a9-4cbb-8bae-ccb27bd8e365.png" alt="POOL" style="box-sizing: content-box; border-style: none; max-width: 100%; background-color: var(--color-canvas-default);"></p><div class="snippet-clipboard-content notranslate position-relative overflow-auto" style="box-sizing: border-box; position: relative !important; overflow: auto !important;"><pre class="notranslate" style="box-sizing: border-box; font-family: ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; margin-top: 0px; margin-bottom: 16px; overflow-wrap: normal; padding: 16px; overflow: auto; line-height: 1.45; background-color: var(--color-canvas-subtle); border-radius: 6px;"><code style="box-sizing: border-box; font-family: ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; padding: 0px; margin: 0px; background: transparent; border-radius: 6px; word-break: normal; white-space: pre; border: 0px; display: inline; overflow: visible; line-height: inherit; overflow-wrap: normal;">                             Figure.1.uvm_pool hierarchy
</code></pre></div><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px;"><strong style="box-sizing: border-box; font-weight: 600;">uvm_pool class declaration:</strong></p><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px;"><code style="box-sizing: border-box; font-family: ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; padding: 0.2em 0.4em; margin: 0px; background-color: var(--color-neutral-muted); border-radius: 6px;">class uvm_pool # (type KEY = int, T = uvm_void) extends uvm_object</code></p><h2 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.5em; font-weight: 600; line-height: 1.25; padding-bottom: 0.3em; border-bottom: 1px solid var(--color-border-muted);"><a id="user-content-uvm_pool-methods" class="anchor" aria-hidden="true" href="https://github.com/mounakumar/experiment/wiki/UVM-Pool#uvm_pool-methods" style="box-sizing: border-box; background-color: transparent; color: var(--color-accent-fg); text-decoration: none; float: left; padding-right: 4px; margin-left: -20px; line-height: 1;"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>uvm_pool methods</h2>

Method | Function | Description
-- | -- | --
new | function new (string name = "") | Creates a new pool with the given name
get_global_pool | static function this_type get_global_pool () | Returns the singleton global pool for the item type, T
get_global | static function T get_global (KEY key) | Returns the specified item instance from global pool
get | virtual function T get (KEY key) | Returns item with the given key if one exists, else a new item will be created and returned
add | virtual function void add (KEY key, T item) | Adds the given key value pair to the pool if key does not exist, else it will be overwritten
num | virtual function int num() | Returns the number of keys stored in the pool
delete | virtual function void delete (KEY key) | Removes the item with the given key from the pool
exists | virtual function int exists (KEY key) | Returns 1 if an item with the given key already exists in the pool, else returns 0
first | virtual function int first (ref KEY key) | Returns the key of the first item in the pool via ref argument
last | virtual function int last (ref KEY key) | Returns key of the last item in the pool via ref argument
next | virtual function int next (ref KEY key) | Returns key of the next item in the pool via ref argument
prev | virtual function int prev (ref KEY key) | Removes key of the previous item in the pool via ref argument

<div class="snippet-clipboard-content notranslate position-relative overflow-auto" style="box-sizing: border-box; position: relative !important; overflow: auto !important;"><pre class="notranslate" style="box-sizing: border-box; font-family: ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; margin-top: 0px; margin-bottom: 16px; overflow-wrap: normal; padding: 16px; overflow: auto; line-height: 1.45; background-color: var(--color-canvas-subtle); border-radius: 6px;"><code style="box-sizing: border-box; font-family: ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; padding: 0px; margin: 0px; background: transparent; border-radius: 6px; word-break: normal; white-space: pre; border: 0px; display: inline; overflow: visible; line-height: inherit; overflow-wrap: normal;">                           Tabular column.2.uvm_pool methods
</code></pre></div><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px;">Below figure shows the output of uvm_pool methods.</p><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px;"><img src="https://user-images.githubusercontent.com/110443214/199717582-c87093f0-d025-4969-9ca4-a825efd5c71d.png" alt="uvm_pool1" style="box-sizing: content-box; border-style: none; max-width: 100%; background-color: var(--color-canvas-default);"></p><div class="snippet-clipboard-content notranslate position-relative overflow-auto" style="box-sizing: border-box; position: relative !important; overflow: auto !important;"><pre class="notranslate" style="box-sizing: border-box; font-family: ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; margin-top: 0px; margin-bottom: 16px; overflow-wrap: normal; padding: 16px; overflow: auto; line-height: 1.45; background-color: var(--color-canvas-subtle); border-radius: 6px;"><code style="box-sizing: border-box; font-family: ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; padding: 0px; margin: 0px; background: transparent; border-radius: 6px; word-break: normal; white-space: pre; border: 0px; display: inline; overflow: visible; line-height: inherit; overflow-wrap: normal;">                             Figure.2.Output of uvm_pool methods
</code></pre></div><ul style="box-sizing: border-box; padding-left: 2em; margin-top: 0px; margin-bottom: 16px;"><li style="box-sizing: border-box;"><p style="box-sizing: border-box; margin-top: 16px; margin-bottom: 16px;">Items created in pool is BJT:1 , kachori:2 , silicon_crew:3.</p></li><li style="box-sizing: border-box; margin-top: 0.25em;"><p style="box-sizing: border-box; margin-top: 16px; margin-bottom: 16px;">uvm_pool name given here is pool_name.</p></li><li style="box-sizing: border-box; margin-top: 0.25em;"><p style="box-sizing: border-box; margin-top: 16px; margin-bottom: 16px;">pool_name.exists("kachori"), this will return 1 because kachori is there in pool.</p></li><li style="box-sizing: border-box; margin-top: 0.25em;"><p style="box-sizing: border-box; margin-top: 16px; margin-bottom: 16px;">pool_name.exists("five"), this will return 0 because five is not there in pool</p></li><li style="box-sizing: border-box; margin-top: 0.25em;"><p style="box-sizing: border-box; margin-top: 16px; margin-bottom: 16px;">pool_name.num(), this gives the number of items in pool, i.e 3.</p></li><li style="box-sizing: border-box; margin-top: 0.25em;"><p style="box-sizing: border-box; margin-top: 16px; margin-bottom: 16px;">pool_name.get("silicon_crew"), this gives the id we're giving i.e 3.</p></li><li style="box-sizing: border-box; margin-top: 0.25em;"><p style="box-sizing: border-box; margin-top: 16px; margin-bottom: 16px;">pool_name.prev(team), here the output is kachori, because before we've set team to silicon_crew, previous team of silicon_crew is kachori.</p></li><li style="box-sizing: border-box; margin-top: 0.25em;"><p style="box-sizing: border-box; margin-top: 16px; margin-bottom: 16px;">pool_name.next(team), here the output is silicon_crew, because before we've set team to kachori , next team of kachori is silicon_crew.</p></li><li style="box-sizing: border-box; margin-top: 0.25em;"><p style="box-sizing: border-box; margin-top: 16px; margin-bottom: 16px;">pool_name.first(team), this gives first item in pool, i.e BJT.</p></li><li style="box-sizing: border-box; margin-top: 0.25em;"><p style="box-sizing: border-box; margin-top: 16px; margin-bottom: 16px;">pool_name.last(team), this gives last item in pool, i.e silicon_crew.</p></li><li style="box-sizing: border-box; margin-top: 0.25em;"><p style="box-sizing: border-box; margin-top: 16px; margin-bottom: 16px;">pool_name.delete("kachori"), this will delete kachori from the pool.</p></li></ul><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px;"><strong style="box-sizing: border-box; font-weight: 600;">Github lab link:</strong><span> </span><a href="https://github.com/muneeb-mbytes/UVM_Course/blob/b7_team_kachori/uvm_pool/pool_method/pool_method.sv" style="box-sizing: border-box; background-color: transparent; color: var(--color-accent-fg); text-decoration: none;">https://github.com/muneeb-mbytes/UVM_Course/blob/b7_team_kachori/uvm_pool/pool_method/pool_method.sv</a></p><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px;"><strong style="box-sizing: border-box; font-weight: 600;">Github log file link:</strong><span> </span><a href="https://github.com/muneeb-mbytes/UVM_Course/blob/b7_team_kachori/uvm_pool/pool_method/pool_method.log" style="box-sizing: border-box; background-color: transparent; color: var(--color-accent-fg); text-decoration: none;">https://github.com/muneeb-mbytes/UVM_Course/blob/b7_team_kachori/uvm_pool/pool_method/pool_method.log</a></p><hr style="box-sizing: content-box; height: 0.25em; overflow: hidden; margin: 24px 0px; background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial; background-color: var(--color-border-default); border: 0px; padding: 0px;"><h1 style="box-sizing: border-box; font-size: 2em; margin: 24px 0px 16px; font-weight: 600; line-height: 1.25; padding-bottom: 0.3em; border-bottom: 1px solid var(--color-border-muted);"><a id="user-content-uvm_event" class="anchor" aria-hidden="true" href="https://github.com/mounakumar/experiment/wiki/UVM-Pool#uvm_event" style="box-sizing: border-box; background-color: transparent; color: var(--color-accent-fg); text-decoration: none; float: left; padding-right: 4px; margin-left: -20px; line-height: 1;"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>uvm_event</h1><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px;">The uvm_event class is an extension of the uvm_event_base class. The uvm_event_base class is a wrapper class around the SystemVerilog event construct. uvm_event_base class is an abstract class.</p><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px;">Events are static objects useful for synchronization between the process. Event operations are of two staged processes in which one process will trigger the event, and the other processes will wait for an event to be triggered.</p><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px;"><img src="https://user-images.githubusercontent.com/110443214/199667079-714bf152-02b2-4b1e-9f7a-f781620c928b.png" alt="event1" style="box-sizing: content-box; border-style: none; max-width: 100%; background-color: var(--color-canvas-default);"></p><div class="snippet-clipboard-content notranslate position-relative overflow-auto" style="box-sizing: border-box; position: relative !important; overflow: auto !important;"><pre class="notranslate" style="box-sizing: border-box; font-family: ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; margin-top: 0px; margin-bottom: 16px; overflow-wrap: normal; padding: 16px; overflow: auto; line-height: 1.45; background-color: var(--color-canvas-subtle); border-radius: 6px;"><code style="box-sizing: border-box; font-family: ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; padding: 0px; margin: 0px; background: transparent; border-radius: 6px; word-break: normal; white-space: pre; border: 0px; display: inline; overflow: visible; line-height: inherit; overflow-wrap: normal;">                             Figure.3.uvm_event hierarchy
</code></pre></div><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px;"><strong style="box-sizing: border-box; font-weight: 600;">UVM Event Syntax</strong></p><div class="snippet-clipboard-content notranslate position-relative overflow-auto" style="box-sizing: border-box; position: relative !important; overflow: auto !important; margin-bottom: 0px !important;"><pre class="notranslate" style="box-sizing: border-box; font-family: ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; margin-top: 0px; margin-bottom: 16px; overflow-wrap: normal; padding: 16px; overflow: auto; line-height: 1.45; background-color: var(--color-canvas-subtle); border-radius: 6px;"><code style="box-sizing: border-box; font-family: ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; padding: 0px; margin: 0px; background: transparent; border-radius: 6px; word-break: normal; white-space: pre; border: 0px; display: inline; overflow: visible; line-height: inherit; overflow-wrap: normal;">   uvm_event event_name; // Event declaration

   event_name = new(); // Creating an event

   event_name.trigger();  // Triggering event

   event_name.wait_trigger(); // Waiting for event trigger
</code></pre></div></div></div></div></div></div></div></div></turbo-frame></main></div></div><footer class="footer width-full container-xl p-responsive" style="box-sizing: border-box; display: block; max-width: 1280px; margin-right: auto; margin-left: auto; width: 1279.99px; padding-right: 16px !important; padding-left: 16px !important;"><h2 class="sr-only" style="box-sizing: border-box; margin-top: 0px; margin-bottom: 0px; font-size: 24px; font-weight: 600; position: absolute; width: 1px; height: 1px; padding: 0px; overflow: hidden; clip: rect(0px, 0px, 0px, 0px); overflow-wrap: normal; border: 0px;">Footer</h2><div class="position-relative d-flex flex-items-center pb-2 f6 color-fg-muted border-top color-border-muted flex-column-reverse flex-lg-row flex-wrap flex-lg-nowrap mt-6 pt-6" style="box-sizing: border-box; border-top-width:  !important; border-top-style:  !important; border-color: var(--color-border-muted)  !important; color: var(--color-fg-muted)  !important; flex-flow: row nowrap !important; align-items: center !important; position: relative !important; margin-top: 40px !important; padding-bottom: 8px !important; padding-top: 40px !important; font-size: 12px !important; display: flex !important;"><div class="list-style-none d-flex flex-wrap col-0 col-lg-2 flex-justify-start flex-lg-justify-between mb-2 mb-lg-0" style="box-sizing: border-box; width: 207.994px; flex-wrap: wrap !important; justify-content: space-between !important; margin-bottom: 0px !important; list-style: none !important; display: flex !important;"><div class="mt-2 mt-lg-0 d-flex flex-items-center" style="box-sizing: border-box; align-items: center !important; margin-top: 0px !important; display: flex !important;"><a aria-label="Homepage" title="GitHub" class="footer-octicon mr-2" href="https://github.com/" style="box-sizing: border-box; background-color: transparent; color: var(--color-fg-subtle); text-decoration: none; margin-right: 8px !important;"><svg aria-hidden="true" height="24" viewBox="0 0 16 16" version="1.1" width="24" data-view-component="true" class="octicon octicon-mark-github"><path fill-rule="evenodd" d="M8 0C3.58 0 0 3.58 0 8c0 3.54 2.29 6.53 5.47 7.59.4.07.55-.17.55-.38 0-.19-.01-.82-.01-1.49-2.01.37-2.53-.49-2.69-.94-.09-.23-.48-.94-.82-1.13-.28-.15-.68-.52-.01-.53.63-.01 1.08.58 1.23.82.72 1.21 1.87.87 2.33.66.07-.52.28-.87.51-1.07-1.78-.2-3.64-.89-3.64-3.95 0-.87.31-1.59.82-2.15-.08-.2-.36-1.02.08-2.12 0 0 .67-.21 2.2.82.64-.18 1.32-.27 2-.27.68 0 1.36.09 2 .27 1.53-1.04 2.2-.82 2.2-.82.44 1.1.16 1.92.08 2.12.51.56.82 1.27.82 2.15 0 3.07-1.87 3.75-3.65 3.95.29.25.54.73.54 1.48 0 1.07-.01 1.93-.01 2.2 0 .21.15.46.55.38A8.013 8.013 0 0016 8c0-4.42-3.58-8-8-8z"></path></svg></a><span style="box-sizing: border-box;">© 2022 GitHub, Inc.</span></div></div><nav aria-label="footer" class="col-12 col-lg-8" style="box-sizing: border-box; display: block; width: 831.994px;"><h3 class="sr-only" id="sr-footer-heading" style="box-sizing: border-box; margin-top: 0px; margin-bottom: 0px; font-size: 20px; font-weight: 600; position: absolute; width: 1px; height: 1px; padding: 0px; overflow: hidden; clip: rect(0px, 0px, 0px, 0px); overflow-wrap: normal; border: 0px;">Footer navigation</h3><ul class="list-style-none d-flex flex-wrap col-12 flex-justify-center flex-lg-justify-between mb-2 mb-lg-0" aria-labelledby="sr-footer-heading" style="box-sizing: border-box; padding-left: 0px; margin-top: 0px; margin-bottom: 0px !important; width: 831.994px; flex-wrap: wrap !important; justify-content: space-between !important; list-style: none !important; display: flex !important;"><li class="mr-3 mr-lg-0" style="box-sizing: border-box; margin-right: 0px !important; color: rgb(87, 96, 106); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 12px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><a href="https://docs.github.com/en/github/site-policy/github-terms-of-service" data-analytics-event="{&quot;category&quot;:&quot;Footer&quot;,&quot;action&quot;:&quot;go to terms&quot;,&quot;label&quot;:&quot;text:terms&quot;}" style="box-sizing: border-box; background-color: transparent; color: var(--color-accent-fg); text-decoration: none;">Terms</a></li><li class="mr-3 mr-lg-0" style="box-sizing: border-box; margin-right: 0px !important; color: rgb(87, 96, 106); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 12px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><a href="https://docs.github.com/en/github/site-policy/github-privacy-statement" data-analytics-event="{&quot;category&quot;:&quot;Footer&quot;,&quot;action&quot;:&quot;go to privacy&quot;,&quot;label&quot;:&quot;text:privacy&quot;}" style="box-sizing: border-box; background-color: transparent; color: var(--color-accent-fg); text-decoration: none;">Privacy</a></li><li class="mr-3 mr-lg-0" style="box-sizing: border-box; margin-right: 0px !important; color: rgb(87, 96, 106); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 12px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><a data-analytics-event="{&quot;category&quot;:&quot;Footer&quot;,&quot;action&quot;:&quot;go to security&quot;,&quot;label&quot;:&quot;text:security&quot;}" href="https://github.com/security" style="box-sizing: border-box; background-color: transparent; color: var(--color-accent-fg); text-decoration: none;">Security</a></li><li class="mr-3 mr-lg-0" style="box-sizing: border-box; margin-right: 0px !important; color: rgb(87, 96, 106); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 12px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><a href="https://www.githubstatus.com/" data-analytics-event="{&quot;category&quot;:&quot;Footer&quot;,&quot;action&quot;:&quot;go to status&quot;,&quot;label&quot;:&quot;text:status&quot;}" style="box-sizing: border-box; background-color: transparent; color: var(--color-accent-fg); text-decoration: none;">Status</a></li><br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>The uvm_pool is a parameterized class that implements a pool data structure same as System Verilog associative array and it can be allocated based on demand. The items in the pool can be shared across different verification components as pass by reference. On copying the uvm_pool object, it copies the class handle instead of copying an entire associative array.

POOL

                             Figure.1.uvm_pool hierarchy
uvm_pool class declaration:

class uvm_pool # (type KEY = int, T = uvm_void) extends uvm_object

uvm_pool methods
Method	Function	Description
new	function new (string name = "")	Creates a new pool with the given name
get_global_pool	static function this_type get_global_pool ()	Returns the singleton global pool for the item type, T
get_global	static function T get_global (KEY key)	Returns the specified item instance from global pool
get	virtual function T get (KEY key)	Returns item with the given key if one exists, else a new item will be created and returned
add	virtual function void add (KEY key, T item)	Adds the given key value pair to the pool if key does not exist, else it will be overwritten
num	virtual function int num()	Returns the number of keys stored in the pool
delete	virtual function void delete (KEY key)	Removes the item with the given key from the pool
exists	virtual function int exists (KEY key)	Returns 1 if an item with the given key already exists in the pool, else returns 0
first	virtual function int first (ref KEY key)	Returns the key of the first item in the pool via ref argument
last	virtual function int last (ref KEY key)	Returns key of the last item in the pool via ref argument
next	virtual function int next (ref KEY key)	Returns key of the next item in the pool via ref argument
prev	virtual function int prev (ref KEY key)	Removes key of the previous item in the pool via ref argument
                           Tabular column.2.uvm_pool methods
Below figure shows the output of uvm_pool methods.

uvm_pool1

                             Figure.2.Output of uvm_pool methods
Items created in pool is BJT:1 , kachori:2 , silicon_crew:3.

uvm_pool name given here is pool_name.

pool_name.exists("kachori"), this will return 1 because kachori is there in pool.

pool_name.exists("five"), this will return 0 because five is not there in pool

pool_name.num(), this gives the number of items in pool, i.e 3.

pool_name.get("silicon_crew"), this gives the id we're giving i.e 3.

pool_name.prev(team), here the output is kachori, because before we've set team to silicon_crew, previous team of silicon_crew is kachori.

pool_name.next(team), here the output is silicon_crew, because before we've set team to kachori , next team of kachori is silicon_crew.

pool_name.first(team), this gives first item in pool, i.e BJT.

pool_name.last(team), this gives last item in pool, i.e silicon_crew.

pool_name.delete("kachori"), this will delete kachori from the pool.

Github lab link: https://github.com/muneeb-mbytes/UVM_Course/blob/b7_team_kachori/uvm_pool/pool_method/pool_method.sv

Github log file link: https://github.com/muneeb-mbytes/UVM_Course/blob/b7_team_kachori/uvm_pool/pool_method/pool_method.log

uvm_event
The uvm_event class is an extension of the uvm_event_base class. The uvm_event_base class is a wrapper class around the SystemVerilog event construct. uvm_event_base class is an abstract class.

Events are static objects useful for synchronization between the process. Event operations are of two staged processes in which one process will trigger the event, and the other processes will wait for an event to be triggered.

event1

                             Figure.3.uvm_event hierarchy
UVM Event Syntax

   uvm_event event_name; // Event declaration

   event_name = new(); // Creating an event

   event_name.trigger();  // Triggering event

   event_name.wait_trigger(); // Waiting for event trigger
Footer
© 2022 GitHub, Inc.
Footer navigation
[Terms](https://docs.github.com/en/github/site-policy/github-terms-of-service)
[Privacy](https://docs.github.com/en/github/site-policy/github-privacy-statement)
[Security](https://github.com/security)
[Status](https://www.githubstatus.com/)