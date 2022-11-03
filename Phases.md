# Build phase




# Run-phase  

Run-phase is the phase that attains after the start of simulation and this is where it actually consumes time since there are tasks involved as mentioned below.

![run phase](https://user-images.githubusercontent.com/110509375/199417988-355f9f8d-07e5-45d8-bfdd-9d147058cc03.png)  

>Note: The codes written below are just for the purpose of understanding if the pre-defined methods can be overwritten and are executed automatically by _run_test_. 

**pre_reset_phase:**  

>It takes care of activities to be processed before reset.  

```
  task pre_reset_phase(uvm_phase phase);
   
    `uvm_info(get_full_name(), {" Inside pre_reset__phase ", get_full_name()}, UVM_LOW);
 
  endtask:pre_reset_phase  
```

**reset_phase:**  

```
 task reset_phase(uvm_phase phase);

    `uvm_info(get_full_name(), {" Inside reset__phase ", get_full_name()}, UVM_LOW);
     
  endtask:reset_phase
```

**post_reset_phase:**  

>It process activities that are required to be done immediately after reset.

```
 task  post_reset_phase(uvm_phase phase);

    `uvm_info(get_full_name(), {" Inside post_reset__phase ", get_full_name()}, UVM_LOW);
   
  endtask: post_reset_phase
```
**pre_configure_phase:**  
>This process is used after the reset is completed, this phase is used to prepare DUT for configuration programming.
``` 
 task  pre_configure_phase(uvm_phase phase);
   
    `uvm_info(get_full_name(), {" Inside pre_configure__phase ", get_full_name()}, UVM_LOW);
   
  endtask: pre_configure_phase
```
**configure_phase:**  

>It is used to program the design and keep it ready for the test cases to be tested on.

```
  task  configure_phase(uvm_phase phase);

    `uvm_info(get_full_name(), {" Inside configure__phase ", get_full_name()}, UVM_LOW);

  endtask: configure_phase
```
**post_configure_phase:**  
>This process is used to program the DUT and any memories in the testbench to keep it ready for the start of the test case.
```
  task  post_configure_phase(uvm_phase phase);
   
    `uvm_info(get_full_name(), {" Inside Post_configure__phase ", get_full_name()}, UVM_LOW);

  endtask: post_configure_phase

```
**pre_main_phase:**  

>It ensures if all required components are ready to start generating stimulus so that it can be applied on the design under test.

```
task  pre_main_phase(uvm_phase phase);
   
    `uvm_info(get_full_name(), {" Inside Pre_main__phase ", get_full_name()}, UVM_LOW);

  endtask: pre_main_phase
 
```
**main_phase:**  

>Here, the stimulus specified by the test case is generated and applied on the design. It completes when either all stimulus is exhausted or a timeout occurs.

```
  task main_phase(uvm_phase phase);
   
    `uvm_info(get_full_name(), {" Inside main__phase ", get_full_name()}, UVM_LOW);

  endtask: main_phase
```
**post_main_phase:**  
>This process is used to take care of any finalization of the main phase
``` 
  task post_main_phase(uvm_phase phase);
   
    `uvm_info(get_full_name(), {" Inside Post_main__phase ", get_full_name()}, UVM_LOW);

  endtask: post_main_phase
```
**pre_shutdown_phase:**  
>This phase is acts like a buffer to apply any stimulus before the shutdown phase starts.
```
task  pre_shut_down_phase(uvm_phase phase);
   
    `uvm_info(get_full_name(), {" Inside Pre_shutdown_phase ", get_full_name()}, UVM_LOW);

  endtask: pre_shut_down_phase
```
**shutdown_phase:**  
>This process drains out the resultant data which is propagated in main phase and also executes the any time-consuming sequences that read status registers.
```
   task  shut_down_phase(uvm_phase phase);
   
    `uvm_info(get_full_name(), {" Inside shutdown_phase ", get_full_name()}, UVM_LOW);

   endtask: shut_down_phase
```
**post_shutdown_phase:**   

>It performs any final activities before exiting the active simulation phases. At the end of the post_shutdown phase, the execution process starts the cleanup phase.

```
   task  Post_shut_down_phase(uvm_phase phase);
   
    `uvm_info(get_full_name(), {" Inside shutdown_phase ", get_full_name()}, UVM_LOW);

   endtask: Post_shut_down_phase
```

**GitHub Code link:**   https://github.com/muneeb-mbytes/UVM_Course/blob/b7_Team_BJT/phases/run_phases/run_phases.sv  

**GitHub log file:** https://github.com/muneeb-mbytes/UVM_Course/blob/b7_Team_BJT/phases/run_phases/run_phases.log  
 
>**Note:** We can also write a task _run_phase_ instead of writing all the methods mentioned above. In that case, all the pre-defined methods are called by default and executed in the background.
>**Points to be Remembered**:
1.UVM_phases are derived from the uvm_phase class

2.even if we write these tasks(sub_phases) randomly,automatically it will runs in the order as mentiond above.

3.However all of the sub-phses execute in serial order,we would not use the run_phase together with sub_phases.

3.The uvm_phase checks if any objections are raised by the components. The phase_done is the uvm_objection object that the uvm_phase keeps track of the number of objections with. When we called phase.raise_objection() from inside the run_phase of the jelly_bean_test class, phase_done.raise_objection() is called in the uvm_phase under the hood. 
 