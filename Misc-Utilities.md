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
Footer
© 2022 GitHub, Inc.
Footer navigation
Terms
Privacy
[Security](https://github.com/muneeb-mbytes/UVM_Course/security)
Status
Docs
Contact GitHub
Pricing
API
Training
[Blog](https://github.blog/)
[About](https://github.com/about)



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


