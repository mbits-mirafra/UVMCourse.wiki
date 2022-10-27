#UVM object compare

`uvm_object` is a base_class which have many common functions like **print**,**copy** and **compare** in it. These functions are available to all the child classes of uvm_object base_class.
Deep compares members of this data object with those of the object provided in the ~rhs~ (right-hand side) argument, returning 1 on a match, 0 othewise.
The compare method is not virtual and should not be overloaded in derived classes. To compare the fields of a derived class, that class should override the <do_compare> method.
The optional `comparer` argument specifies the comparison policy. It allows you to control some aspects of the comparison operation. It also stores the results of the comparison, such as field-by-field miscompare information and the total number of miscompares.
If a compare policy is not provided, then the global `uvm_default_comparer` policy is used. 

**Syntax**:
extern function bit compare (uvm_object rhs, uvm_comparer comparer=null);

 