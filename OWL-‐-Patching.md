# Patch Existing OWL Component

## What is Patching?

Patching is a way to modify the behavior of an existing method without overriding it completely. 

### In OWL / Odoo Web Client

Patching can be achieved using the "patch" method provided by the framework. The patch method takes three arguments:

* The object or class to be patched

* The name of the method to be patched

* An object containing the new method or properties to be added

**patch(obj, patchName, patchValue, options)** Using this method, we can modify the existing behavior of the method or add new properties to the object or class. 

### XML Templates

We can also override, update or extend existing XML templates.  You just have to create your own template, with a unique ID, then use the inherit_id property to match on the template you want to update, then you can supply an xpath expression to match the part of the template you want to alter.

Your options for position are then:

* inside 
* after 
* before 
* replace 
* attributes

For example, to add something to a list, do this:

```xml
<template id="my_id" inherit_id="module.template_id">
  <xpath expr="//div[hasclass('class_name')]" position="after">
    <li> Something </li>
  </xpath>
</template>
```

But to completely replace the list with something else, you'd do this:

```xml
<template id="my_id" inherit_id="module.template_id">
  <xpath expr="//div[hasclass('class_name')]" position="replace">
    <ol>
      <li> Something </li>
    </ol>
  </xpath>
</template>
```

In this document, we will try to inherit Odoo's ErrorDialog, add a custom button inside the dialog and incorporate a custom function for our custom button using OWL's patch method.


## Patching an ErrorDialog component

We will be adding the custom button under "Copy the full error to clipboard" button.

![image](https://github.com/vec-ltd/odoo-docs/assets/37857886/b1f69f23-94b6-4745-9576-ebab2e45ae0e)


### Template Inheritance (XML)
First we will inherit the template of the ErrorDialog by creating an xml file under your /custom_module/static/src/xml directory. 

In the xml file create a custom template and set the following:

* Name of the custom template (t-name="it_support.ErrorDialogBodyInherit") - it is best to use this format custom_module.TemplateName
* Inherit the parent Template (t-inherit="web.ErrorDialogBody")
* Set inherit mode to extension (t-inherit-mode="extension")
* Set owl to 1 (owl="1")

Then

Add your custom button inside the xpath tags:

* xpr="//div[@role='alert']//div//button" ("Copy to clipboard" button's position in the parent template), 
* position="after" (since we want our custom button to be placed after the "Copy to clipboard" button).

Once everything is all set our xml file will look like this. 

**Note that we added t-on-click="onClickTicket" in our button this will be our button's custom function but more of that later.**

![image](https://github.com/vec-ltd/odoo-docs/assets/37857886/a8c0fb98-de2b-4737-9b4f-8424226072af)

### manifest.py (assets_qweb)
After completing your template inheritance don't forget to add your xml file in custom module's manifest file under assets web.assets_qweb.

![image](https://github.com/vec-ltd/odoo-docs/assets/37857886/5a80a822-a400-46fe-bedf-5f03eaccce38)

Try to upgrade your custom module and generate an error. The new ErrorDialog should look like this.

![image](https://github.com/vec-ltd/odoo-docs/assets/37857886/eaee202c-92fd-4ff2-ac10-76174d03f15c)


### Patching and Button Function (JS)
Next we need to create a js file to add our OWL patching process and the custom function for our button. Create a js file under your /custom_module/static/src/js directory. 

* set /** @odoo-module */ at the top of your js file so that odoo will know we will be using owl functionalities for this js file.
* import the error_dialogs js from the web module so that we can access ErrorDialog class.
* import the patch js from the web module so that we can access patch function.

![image](https://github.com/vec-ltd/odoo-docs/assets/37857886/88ae899e-a808-448c-ad26-64fb34d25c83)

* use the OWL patch function **patch(obj, patchName, patchValue, options)**.

![image](https://github.com/vec-ltd/odoo-docs/assets/37857886/9e2ec15e-75a6-486e-a4b4-8dfb73546fb6)

_setup is run just after the component is constructed. It is a lifecycle method, very similar to the constructor, except that it does not receive any argument. It is the proper place to call hook functions. Note that one of the main reason to have the setup hook in the component lifecycle is to make it possible to monkey patch it. It is a common need in the Odoo ecosystem._ -OWL's documentation

Your completed js file should look like this.

![image](https://github.com/vec-ltd/odoo-docs/assets/37857886/56ad884e-e580-4a1b-bbc4-8e281e7d670b)

### manifest.py (assets_backend)
After completing your patching process and adding of custom function don't forget to add your js file in custom module's manifest file under assets web.assets_backend.

![image](https://github.com/vec-ltd/odoo-docs/assets/37857886/e146867a-0e16-446c-8d33-1debc792fab0)

Try to upgrade your custom module and generate an error.

Now we will be testing the functionality of the button, upon clicking the custom button a 'Click' message should appear in the browser's console (Check the browser's console using inspect/inspect element or press f12).

It should look like this.

![image](https://github.com/vec-ltd/odoo-docs/assets/37857886/e48b3562-3fe6-43a6-ae4c-51dd2801de26)






