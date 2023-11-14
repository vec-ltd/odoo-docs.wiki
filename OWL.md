# Patch Existing OWL Component

## What is Patching?
Patching is a way to modify the behavior of an existing method without overriding it completely. In OWL, patching can be achieved using the "patch" method provided by the framework. The patch method takes three arguments:

* The object or class to be patched

* The name of the method to be patched

* An object containing the new method or properties to be added

**patch(obj, patchName, patchValue, options)** Using this method, we can modify the existing behavior of the method or add new properties to the object or class. 

In this document, we will try to inherit Odoo's ErrorDialog, add a custom button inside the dialog and incorporate a custom function for our custom button using OWL's patch method.

## Patching an ErrorDialog component

We will be adding the custom button under "Copy the full error to clipboard" button.

![image](https://github.com/vec-ltd/odoo-docs/assets/37857886/b1f69f23-94b6-4745-9576-ebab2e45ae0e)

### Template Inheritance
First we will inherit the template of the ErrorDialog by creating an xml file under your /custom_module/static/src/xml directory. 

In the xml file create a custom template and set the following:

* Name of the custom template (t-name="it_support.ErrorDialogBodyInherit") - it is best to use this format custom_module.TemplateName
* Inherit the parent Template (t-inherit="web.ErrorDialogBody")
* Set inherit mode to extension (t-inherit-mode="extension")
* Set owl to 1 (owl="1")

Then incorporate your custom button with xpath tags, xpr="(point the desired element from the parent template)" and position="(add your desired position for your custom button)".


