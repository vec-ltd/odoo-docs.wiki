So for each ```<we-button>``` or ```<we-checkbox>```, is actually an instance of UserValueWidget.

The registry is defined in 

```
web_editor/static/src/js/editor/snippets.options.js
```

And looks like

```js
const userValueWidgetsRegistry = {
    'we-button': ButtonUserValueWidget,
    'we-checkbox': CheckboxUserValueWidget,
    'we-select': SelectUserValueWidget,
    'we-button-group': ButtonGroupUserValueWidget,
    'we-input': InputUserValueWidget,
    'we-multi': MultiUserValueWidget,
    'we-colorpicker': ColorpickerUserValueWidget,
    'we-datetimepicker': DatetimePickerUserValueWidget,
    'we-datepicker': DatePickerUserValueWidget,
    'we-list': ListUserValueWidget,
    'we-imagepicker': ImagepickerUserValueWidget,
    'we-videopicker': VideopickerUserValueWidget,
    'we-range': RangeUserValueWidget,
    'we-select-pager': SelectPagerUserValueWidget,
    'we-many2one': Many2oneUserValueWidget,
    'we-many2many': Many2manyUserValueWidget,
};
```

This html tag actually gets looked at by this code

we-customizeblock-option

```bash
web_editor/static/src/js/editor/snippets.options.js:3054
```

<img width="641" alt="image" src="https://github.com/user-attachments/assets/c1f28e78-ad98-4cf2-b639-384b6f4947ce" />


```js


```