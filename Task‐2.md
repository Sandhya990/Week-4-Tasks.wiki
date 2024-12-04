## Task 2: Iterating Through Containers and Finding Elements

### Goal: Practice iterating through containers and retrieving specific elements.

**Scenario:**
You are tasked with highlighting all active widgets on the HMI screen. The HMI has two main containers:

* std::vector for dynamic widgets.
* std::set for static widgets.

**Steps:**

1.  **Populate Containers:**

* Initialize a std::vector<std::string> with dynamic widgets ("Speedometer", "Tachometer", etc.).
* Initialize a std::set<std::string> with static widgets ("Logo", "WarningLights").

**2. **Use Iterators:****

* Print all dynamic widgets using an iterator.
* Check if a specific widget (e.g., "WarningLights") is in the std::set using std::set::find.

**3. Advanced Iteration:**

Combine both containers into a std::vector<std::string> using std::copy.
Use std::find to locate a specific widget in the combined container.

**4. Output Results:**

Print the widget list dynamically and show results of widget searches.