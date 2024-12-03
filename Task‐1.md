## Task 1: Working with STL Algorithms

### Goal: Practice commonly used STL algorithms in the context of managing HMI control states (e.g., button visibility, slider values).
**Scenario:**
Imagine an HMI dashboard with buttons and sliders. Each control has a unique ID and a state (visible, invisible, disabled).

**Steps:**
* Define the data structure:
* * Create a struct Control:
     
codestruct Control {    
          int id;               // Unique ID    
          std::string type;     // "button" or "slider"    
          std::string state;    // "visible", "invisible", "disabled"
     }; 

**1. Initialize the container:**
Create a std::vector<Control> and populate it with sample controls (5 buttons and 5 sliders).

**2. Use the following algorithms:** 

std::for_each: Iterate through all controls and print their details.

std::find: Find a control with a specific ID.

std::find_if: Find the first invisible control.

std::adjacent_find: Check for consecutive controls with the same state.

std::count: Count the number of visible controls.

std::count_if: Count sliders that are disabled.

std::equal: Compare two subranges of controls to check if they are identical.

**3. Implementation Example:**

codeauto invisibleControl = std::find_if(controls.begin(), controls.end(),    [](const Control& ctrl) { return ctrl.state == "invisible"; }); 

**Output Results:**

Print the results of each algorithm in a user-friendly format.