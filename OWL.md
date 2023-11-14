# Patch Existing OWL Component

## What is Patching?
Patching is a way to modify the behavior of an existing method without overriding it completely. In OWL, patching can be achieved using the "patch" method provided by the framework. The patch method takes three arguments:

* The object or class to be patched

* The name of the method to be patched

* An object containing the new method or properties to be added

**patch(obj, patchName, patchValue, options)**

Using this method, we can modify the existing behavior of the method or add new properties to the object or class.