## Task 5: Implementing Design Patterns in HMI

### **Goal: Implement and understand the Singleton, Factory, Observer, and Strategy design patterns.**

_**Steps:**_

**Singleton:**

Implement a singleton class HMISystem to manage the overall HMI state.

**Factory:**

Create a factory to instantiate different types of controls (Button, Slider, etc.).

**Observer:**

Implement an observer to notify widgets when the system switches modes (e.g., Day/Night mode).

**Strategy:**

Use the strategy pattern to define different rendering behaviors (e.g., 2D vs. 3D).
Implementation Example (Observer Pattern):
 


codeclass ModeObserver {public:    virtual void update(const std::string& mode) = 0;};class Button : public ModeObserver {    void update(const std::string& mode) override {        if (mode == "Night") {            // Adjust visibility        }    }}; 