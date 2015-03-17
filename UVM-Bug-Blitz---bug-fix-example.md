In this example we'll look at how to fix a UVM issue.

# Step 0 - Setting up a Git repository

Before starting to code, we'll need to set up a Git repository with the UVM base class library. This guide assumes that you've already installed Git (if not, there are a lot of online resources on how to do this) and that you have a GitHub account.

The model we will use for implementing changes is called "fork and pull". A developer forks (creates an own copy) of the Freecellera UVM repository, makes fixes to it and notifies the bosses that there are new changes via a pull request. The bosses then decide whether to merge these changes into the Freecellera code.

The first thing we need to do is create a fork. This is done by visiting the [UVM repository](https://github.com/Freecellera/freecellera-uvm) (while logged in) and clicking on the "Fork" button. A new repository will be created under our account, for which we have read and write privileges. 
The next step is cloning the repository on our local machine. This is done using the "checkout URL" displayed on the right bar:

    > git clone https://github.com/<username>/freecellera-uvm

This will create a 'freecellera-uvm' repository in the current working directory.


# Step 1 - Choosing an issue

Issues for UVM can be found at [http://www.eda.org/svdb/view_all_bug_page.php](http://www.eda.org/svdb/view_all_bug_page.php) clumped up with issues for other standardization activities (_SystemVerilog_, _VHDL_, etc.). To make sense of it all, we can filter out only UVM issues by expanding the _Search_ widget. To do this, click on the '+':

< add image >

We will filter by 'Category'. UVM issues are spread across the following categories: 'BCL', 'Phasing', 'Registers'. Explore the open issues and find one that you are comfortable tackling.

In this tutorial we'll look at [Mantis issue 0004806](http://www.eda.org/svdb/view.php?id=4806). This entry concerns _uvm_reg_, more specifically its _do_check(...)_ method. The code for this method (in commit ID 69c55a3326379576b4946f79e133d64d69142daa) is:


    function bit uvm_reg::do_check(input uvm_reg_data_t expected,
                               input uvm_reg_data_t actual,
                               uvm_reg_map          map);
       
       uvm_reg_data_t  dc = 0;
       
       foreach(m_fields[i]) begin
          string acc = m_fields[i].get_access(map);
          acc = acc.substr(0, 1);
          if (m_fields[i].get_compare() == UVM_NO_CHECK ||
             acc == "WO") begin
             dc |= ((1 << m_fields[i].get_n_bits())-1)
                << m_fields[i].get_lsb_pos();
          end
       end

       if ((actual|dc) === (expected|dc)) return 1;
       
       uvm_error("RegModel", $sformatf("Register \"%s\" value read from DUT (0x%h) does not match mirrored value (0x%h)",
                                    get_full_name(), actual, (expected ^ ('x & dc))));
                                     
       // ...
       
       return 0;
    endfunction

We can already see that the problem stated in the issue is cause by a wrong compare mask. We could rush in to fix it, but we would run the risk breaking the existing functionality. To ensure that this doesn't happen, let's write a few unit tests for the existing behavior. Writing tests like this is great when working with other people's code, since it allows us to analyze it in bite-sized chunks.

# Step 2 - Creating a topic branch

In order to isolate fixes from each other, we'll do all development for an issue in an own Git branch. This allows the bosses to pull one fix at a time. To make it easy to spot what Mantis issue a branch relates to, branches should be named `bug_blitz__mantis_<issue_num>`, where `<issue_num>` is the issue number. The command to create a branch and switch to it is:

    > git checkout -b <branch_name>

In our case, the command would be:

    > git checkout -b bug_blitz__mantis_0004806

# Step 3 - Setting up the unit testing environment

We'll use SVUnit v3.6 as our unit testing library. If you haven't already, you can download it from [http://www.agilesoc.com/open-source-projects/svunit/](http://www.agilesoc.com/open-source-projects/svunit/). 

We'll create a `unit` directory to hold all unit tests, parallel to the existing `tests` directory:

    > mkdir unit; cd unit

We could use an SVUnit utility script to create an empty unit tests file, but I'd rather create one from scratch, as the created file is a bit verbose. We'll call the file `uvm_reg_unit_test.sv` and it will contain:

    import svunit_pkg::*;
    `include "svunit_defines.svh"
    
    
    module uvm_reg_unit_test;
      string name = "uvm_reg_ut";
      svunit_testcase svunit_ut;
    
      
      function void build();
        svunit_ut = new(name);
      endfunction
    
    
      task setup();
        svunit_ut.setup();
      endtask
    
    
      task teardown();
        svunit_ut.teardown();
      endtask
    
    
      `SVUNIT_TESTS_BEGIN
        
      `SVUNIT_TESTS_END    
    endmodule

We'll need to let SVUnit know where to compile UVM from. We do this by passing a filelist with the required simulator arguments:

    // file 'uvm.f'
    
    +define+UVM_NO_DPI
    +incdir+../distrib/src
    ../distrib/src/uvm_pkg.sv

Running is done by calling the `runSVUnit` script:

    > runSVUnit -s <simulator> -f uvm.f

The script will automatically parse all files called `<something>_unit_test.sv`.

# Step 4 - Testing existing behavior

Since _uvm_reg_ is an abstract class, we can't instantiate it directly. We'll need a mock for this:

    class uvm_reg_mock extends uvm_reg;
      function new(string name);
        super.new(name, 32, UVM_NO_COVERAGE);
      endfunction
    endclass

We can now declare an object of this class and create it in the _build()_ method:

    module uvm_reg_unit_test;
      uvm_reg_mock my_reg;
      
      function void build();
        // ...
        my_reg = new("my_reg");
      endfunction

      // ...
    endmodule

The first test we want to write will check the case when the actual value matches the expected value. Here, the function is supposed to return a _1_. We'll name our tests using the **_method__scenario__expected_** convention to make it easier to figure out what they're supposed to be doing. Our first test will look like this:

    `SVTEST(do_check__exp_matches_actual__passes)
      `FAIL_UNLESS(my_reg.do_check('hdead_beef, 'hdead_beef, null) == 1);
    `SVTEST_END

Since this behavior is already implemented, the test will pass. Now let's kick it up a notch and test the case where the value we read for a field doesn't match the value we expect. To do this we'll need to add a _uvm_reg_field_ to our mock:

    class uvm_reg_mock extends uvm_reg;
      uvm_reg_field field;
      
      virtual function void build();
        field = new("field");
        field.configure(this, 4, 0, "RW", 0, 4'h0, 1, 0, 0);
      endfunction
    endclass

This field occupies the last 4 bits of the register. In our second test we want to introduce a mismatch in these bits and expect a return value of _0_:

    `SVTEST(do_check__field_mismatch__fails)
      `FAIL_UNLESS(my_reg.do_check('hf, 'h0, null) == 0);
    `SVTEST_END

Another passing test! Now let's check that a mismatch in these last bits doesn't get flagged if the field is not supposed to be checked:

    `SVTEST(do_check__unchecked_field_mismatch__passes)
      my_reg.field.set_compare(uvm_pkg::UVM_NO_CHECK);
      `FAIL_UNLESS(my_reg.do_check('hf, 'h0, null) == 1);
    `SVTEST_END

The situation should be similar if the field is write-only:

    `SVTEST(do_check__write_only_field_mismatch__passes)
      void'(my_reg.field.set_access("WO"));
      `FAIL_UNLESS(my_reg.do_check('hf, 'h0, null) == 1);
    `SVTEST_END

So far so good. Up to now we've tested pretty much all of the execution paths of the function (the ones that work that is).

# Step 5 - Isolating the bug

Now let's write a test that exposes the bug. We'll do this by introducing a mismatch in bits 7 to 4, where there isn't any field modeled. The Mantis issue tells us that in this case we shouldn't see any error:

    `SVTEST(do_check__unmodeled_field_mismatch__passes)
      `FAIL_UNLESS(my_reg.do_check('hf0, 'h0, null) == 1);
    `SVTEST_END

If we run this now, it will fail because it exposes the bug. The compare mask isn't properly set for unmodeled fields.

# Step 6 - Fixing the bug

Now that we got the bug out, it's time to stomp it! The fix isn't complicated at all in this case:

     uvm_reg_data_t dc = '1;
     
     foreach(m_fields[i]) begin
        string acc = m_fields[i].get_access(map);
        acc = acc.substr(0, 1);
        if (m_fields[i].get_compare() == UVM_CHECK && acc != "WO") begin
           dc ^= ((1 << m_fields[i].get_n_bits())-1)
              << m_fields[i].get_lsb_pos();
        end
     end

Now the last test passes. Because the other tests also pass, we're sure that we didn't break something else while doing this fix.

# Step 7 - Committing the changes

Now that we're sure we did quality work, it's time to commit our changes. First, we'll need to clean any temporary files created by SVUnit as we don't want to add them to source control:

    > cleanSVUnit

We have to tell Git to track the `unit` directory and its contents (assuming it's the working dir):

    > git add .

We can commit our changes using:

    > git commit -a -m <commit message>

Committing our changes only updated the local repository. If we want to update our copy on the GitHub server, we'll need to push the topic branch:

    > git push origin bug_blitz__mantis_0004806

Finally, we need to notify the bug blitz bosses that we have new changes to be added to the Freecellera repository. We do this by going to our repository's [GitHub page](https://github.com/tudortimi/freecellera-uvm) (I've linked to mine here) and clicking on the 'Pull Requests' button on the right sidebar, followed by the 'New pull request' button. In the 'head fork' section, choose the topic branch from the 'compare' drop-down menu and press 'Create pull request'.

The bosses will be notified and will decide whether to merge your changes or not.