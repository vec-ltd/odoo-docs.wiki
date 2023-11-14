# Patch Existing OWL Component

## What is Patching?
Patching is a way to modify the behavior of an existing method without overriding it completely. In OWL, patching can be achieved using the "patch" method provided by the framework. The patch method takes three arguments:

* The object or class to be patched

* The name of the method to be patched

* An object containing the new method or properties to be added

**patch(obj, patchName, patchValue, options)**

Using this method, we can modify the existing behavior of the method or add new properties to the object or class. 

In this document, we will try to inherit Odoo's ErrorDialog, add a custom button inside the dialog and incorporate a custom function for our custom button using OWL's patch method.

## Patching an ErrorDialog component

In this example, we will be adding a custom button in Odoo's ErrorDialog modal specifically under "Copy the full error to clipboard" button.
![image](https://github.com/vec-ltd/odoo-docs/assets/37857886/b1f69f23-94b6-4745-9576-ebab2e45ae0e)



