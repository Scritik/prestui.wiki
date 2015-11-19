### Form

Remember to wrap your inputs into a `<form class="form-horizontal">` on PS 1.6

``` html
<ps-input-text name="ps_input" label="Text input" help="Need some help?" size="10" value="PrestaShop rocks" required="true" suffix="suffix" prefix="prefix" hint="That's right baby" fixed-width="lg"></ps-input-text>

<ps-form-group name="my_select" label="Select">
	<select name="my_select">
		<option value="presta">Presta</option>
		<option value="shop">Shop</option>
	</select>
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
```

####`<ps-form-group>`, `<ps-radios>`, `<ps-checkboxes>` and all the form tags (except `ps-radio` and `ps-checkbox`) include the following attributes:

attribute|optional|value|comment
---------|--------|-----|-------
label|no|text|
help|yes|text|Some help under the field
hint|yes|text|Hidden help inside label's text
required|yes|true|Mark a field as required

You can use `<ps-form-group>` to wrap form fields, a select for exemple.

####`<ps-input-text>`

attribute|optional|value|comment
---------|--------|-----|-------
name|no|text|
size|yes|int|Input's size for PS 1.5/1.4
fixed-width|yes|xs / sm / md / lg / xl / xxl
prefix|yes|text|
suffix|yes|text|
placeholder|yes|text|

####`<ps-switch>`

attribute|optional|value|comment
---------|--------|-----|-------
name|no|text|
yes|no|text|Label for the active state
no|no|text|Label for the deactive state
active|yes|true / false|Switch's state

####`<ps-radio>`

attribute|optional|value|comment
---------|--------|-----|-------
name|no|text|
value|no|text|
checked|yes|true / false|radio's state
content|no|radio's label

####`<ps-checkbox>`

attribute|optional|value|comment
---------|--------|-----|-------
name|no|text|
value|no|text|
checked|yes|true / false|checkbox's state
content|no|checkbox's label

####`<ps-color-picker>`

attribute|optional|value|comment
---------|--------|-----|-------
name|no|text
value|no|text|HEX default color. Default: #000000
size|yes|int|Default: 20
fixed-width|yes|xs / sm / md / lg / xl / xxl

####`<ps-date-picker>`

Add the following code in your module to make sure jQuery UI is loaded:

```
if (_PS_VERSION_ < '1.5')
	includeDatepicker('');
else
	$this->context->controller->addJqueryUI('ui.datepicker');
```

attribute|optional|value|comment
---------|--------|-----|-------
name|no|text
value|no|text|default date
size|yes|int
fixed-width|yes|xs / sm / md / lg / xl / xxl

####`<ps-password>`

attribute|optional|value|comment
---------|--------|-----|-------
name|no|text