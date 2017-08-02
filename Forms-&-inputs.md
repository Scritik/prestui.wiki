### Form

Remember to wrap your inputs into a `<form class="form-horizontal">` on PS 1.6

Examples:
``` html
<form class="form-horizontal">

	<ps-input-text name="ps_input" label="Text input" help="Need some help?" size="10" value="PrestaShop rocks" required-input="true" suffix="suffix" prefix="prefix" hint="That's right baby" fixed-width="lg"></ps-input-text>

	<ps-textarea label="TinyMCE" name="tinymce" rich-editor="true" rows="20"><h2>My title</h2></ps-textarea>

	<ps-form-group label="Custom input">
		// Your custom input
	</ps-form-group>

	<ps-switch name="switch" label="Switch" yes="Yes" no="No" active="true"></ps-switch>

	<ps-radios label="Radios">
		<ps-radio name="ps_radio" value="1">Yes</ps-radio>
		<ps-radio name="ps_radio" value="0" checked="true">No</ps-radio>
	</ps-radios>

	<ps-checkboxes label="Checkboxes">
		<ps-checkbox name="versions[]" value="1.4">1.4</ps-checkbox>
		<ps-checkbox name="versions[]" value="1.5" checked="true">1.5</ps-checkbox>
		<ps-checkbox name="versions[]" value="1.6">1.6</ps-checkbox>
	</ps-checkboxes>

	<ps-color-picker label="Color" name="color_picker"></ps-color-picker>

	<ps-date-picker id="date_picker" name="date_picker" label="My datepicker" value="03/05/2015"></ps-date-picker>

	<ps-password label="Your password"></ps-password>

	<ps-input-text-lang name="ps_input_lang" label="Text input lang" help="Need some help?" size="60" col-lg="5" active-lang="1">
		<div data-is="ps-input-text-lang-value" iso-lang="fr" id-lang="1" lang-name="French" value="Mon texte"></div>
		<div data-is="ps-input-text-lang-value" iso-lang="en" id-lang="2" lang-name="English" value="My text"></div>
	</ps-input-text-lang>

	<ps-textarea-lang name="ps_textarea_lang" label="Text input lang" help="Need some help?" col-lg="10" rows="10" cols="40" active-lang="2" rich-editor="true">
		<div data-is="ps-textarea-lang-value" iso-lang="fr" id-lang="1" lang-name="French"></div>
		<div data-is="ps-textarea-lang-value" iso-lang="en" id-lang="2" lang-name="English"><h3>My english text textarea</h3></div>
	</ps-textarea-lang>

	<ps-select label="Select input" name="ps_select" chosen='true'>
		<option value="test">test</option>
	</ps-select>

</form>
```

If you want to use TinyMCE, make sure to load all the required js files in your module. Depending on the PS version, it will use the good file.

``` php
$this->context->controller->addJS(array(
    _PS_JS_DIR_.'tiny_mce/tiny_mce.js',
    _PS_JS_DIR_.'tinymce.inc.js',
    _PS_JS_DIR_.'admin/tinymce.inc.js'
));
```


#### All the form tags (except mentioned ones) include the following attributes:

attribute|optional|value|ps version|comment
---------|--------|-----|----------|-------
label|no|text|All|
help|yes|text|All|Some help under the field
hint|yes|text|1.6+|Hidden help inside label's text
required-input|yes|true|All|Mark a field as required

If you're missing a special input, you can use `<ps-form-group>`, with the previous attributes, to wrap your custom code (a select for example).


####`<ps-radio>`

Do not have default attributes

attribute|optional|value|ps version|comment
---------|--------|-----|----------|-------
name|no|text|All|
value|no|text|All|
checked|yes|`true` / `false`|All|radio's state
content|no|text|All|radio's label


####`<ps-checkbox>`

Do not have default attributes

attribute|optional|value|ps version|comment
---------|--------|-----|----------|-------
name|no|text|All|
value|no|text|All|
checked|yes|`true` / `false`|All|checkbox's state
content|no|text|All|checkbox's label

####`<ps-input-text>`

attribute|optional|value|ps version|comment
---------|--------|-----|----------|-------
name|no|text|All|
size|yes|int|1.5
fixed-width|yes|`xs` / `sm` / `md` / `lg` / `xl` / `xxl`|1.6+
prefix|yes|text|All|
suffix|yes|text|All|
placeholder|yes|text|All|


####`<ps-input-text-lang>`

Used with `<div data-is="ps-input-text-lang-value">`.

attribute|optional|value|ps version|comment
---------|--------|-----|----------|-------
name|no|text|All|
size|yes|int|1.5|input's width
col-lg|yes|int|1.6+|input's width
active-lang|no|int|All|first lang to show

####`<div data-is="ps-input-text-lang-value">`

This tag is applied on a div because of PrestaShop's JS code that switch languages.
Use one tag per lang inside `<ps-input-text-lang>`

attribute|optional|value|ps version|comment
---------|--------|-----|----------|-------
iso-lang|no|iso|All
id-lang|no|int|All
lang-name|no|text|All

####`<ps-textarea>`

attribute|optional|value|ps version|comment
---------|--------|-----|----------|-------
name|no|text|All|
cols|yes|int|1.5
rows|yes|int|All
rich-editor|yes|`true` / `false`|All|`true` to use TinyMCE

####`<ps-textarea-lang>`

Used with `<div data-is="ps-textarea-lang-value">`.

attribute|optional|value|ps version|comment
---------|--------|-----|----------|-------
name|no|text|All|
cols|yes|int|1.5
rows|yes|int|All
col-lg|yes|int|1.6+|input's width
rich-editor|yes|`true` / `false`|All|`true` to use TinyMCE

####`<div data-is="ps-textarea-lang-value">`

This tag is applied on a div because of PrestaShop's JS code that switch languages.
Use one tag per lang inside `<ps-textarea-lang>`

attribute|optional|value|ps version|comment
---------|--------|-----|----------|-------
iso-lang|no|iso|All
id-lang|no|int|All
lang-name|no|text|All

####`<ps-switch>`

attribute|optional|value|ps version|comment
---------|--------|-----|----------|-------
name|no|text|All|
yes|no|text|All|Label for the active state
no|no|text|All|Label for the deactive state
active|yes|`true` / `false`|All|Switch's state
on-switch|yes|js function name|All|Fired when the switch state changes. The first arg of the function is the switch state.

```html
	<ps-switch on-change="logSwitch"></ps-switch>
```

```js
	function logSwitch(status) {
		if (status)
			console.log('It\'s on!');
		else
			console.log('It\'s off!');
	}

```

####`<ps-color-picker>`

Add the following code in your module to make sure jQuery's colorpicker is loaded:

```
$this->context->controller->addJqueryPlugin('colorpicker');
```

attribute|optional|value|ps version|comment
---------|--------|-----|----------|-------
name|no|text|All
color|no|hex|All|Default: #000000
size|yes|int|1.5|Default: 20
fixed-width|yes|`xs` / `sm` / `md` / `lg` / `xl` / `xxl`|1.6+

####`<ps-date-picker>`

Add the following code in your module to make sure jQuery UI is loaded:

```
$this->context->controller->addJqueryUI('ui.datepicker');
```

attribute|optional|value|ps version|comment
---------|--------|-----|----------|-------
name|no|text|All
value|no|text|All|default date
size|yes|int|1.5
fixed-width|yes|`xs` / `sm` / `md` / `lg` / `xl` / `xxl`|1.6+
  
####`<ps-password>`

attribute|optional|value|ps version|comment
---------|--------|-----|----------|-------
name|no|text|All

####`<ps-select>`

attribute|optional|value|ps version|comment
---------|--------|-----|----------|-------
name|no|text|All
chosen|yes|`true` / `false`|All|Use Chosen library
on-change|yes|js function name|All|Fired when the select value changes. The first arg of the function is the value select.

```html
	<ps-select on-change="logSelect">
		// options
	</ps-select>
```

```js
	function logSelect(value) {
		console.log(value);
	}
```