## Task 3: Advanced STL Operations

### Goal: Perform advanced operations such as transformations and conditional modifications on HMI states.

**Scenario:**

The system needs to process HMI states based on certain conditions (e.g., hide all sliders during night mode).

_**Steps:**_

**Manipulate Control States:**

Use std::copy to create a backup of the control list.
Use std::fill to set all states to "disabled" temporarily.
Use std::generate to generate random states ("visible", "invisible", "disabled") for testing.

**Apply Transformations:**

Use std::transform to change the state of all sliders to "invisible".
Use std::replace to replace "disabled" with "enabled" for testing.
Use std::remove_if to filter out invisible controls from the list.

**Other Operations:**

Use std::reverse to reverse the control order (e.g., for a debug layout).
Use std::partition to group visible controls together.

**Output Results:**

Show intermediate results after each operation.