### Tabs

``` html
<ps-tabs position="left">

	<ps-tab label="Tab 1" active="true" badge="42" id="tab1" icon="icon-AdminParentModules" img="../img/t/AdminBackup.gif" fa="cogs">
		// content 1
	</ps-tab>

	<ps-tab label="Tab 2" id="tab2" icon="icon-AdminParentModules" img="../img/t/AdminBackup.gif">
		// content 2
	</ps-tab>

	<ps-tab label="Tab 3" id="tab3">
		// content 3
	</ps-tab>

</ps-tabs>
```
####`<ps-tabs>`

attribute|optional|value|ps version|comment
---------|--------|-----|---------|-------
position|no|`left` / `top`|All|

####`<ps-tab>`

Remember to load Font-Awesome in your module if you want to use it with PrestUI!

attribute|optional|value|ps version|comment
---------|--------|-----|---------|-------
active|yes|`true` / `false`|All|Use this attribute to choose the active tab
id|no|text|All|unique id
label|no|text|All|tab's name
icon|yes|text|1.6+|icon's class name.
img|yes|text|1.5|icon path (16x16) if you don't use font-awesome
fa|yes|text|1.5|icon's class name if you use font-awesome
badge|yes|text|All|
panel|yes|`true` / `false`|All|Wrap tab's content into a panel (default: `true`)


### Alerts

``` html
<ps-alert-success>Saved with success!</ps-alert-success>

<ps-alert-error>Oops, something went wrong!</ps-alert-error>

<ps-alert-hint>Remember to save after any modification</ps-alert-hint>

<ps-alert-warn>You need to update!</ps-alert-warn>
```

### Panel

Content of this tag is the panel's content

``` html
<ps-panel icon="icon-cogs" img="../img/t/AdminBackup.gif" header="My panel">

	// Some tags

	<ps-panel-divider></ps-panel-divider>

	// Some tags

	<ps-panel-footer>
		<ps-panel-footer-submit title="save" icon="process-icon-save" direction="right" name="submitPanel"></ps-panel-footer-submit>
		<ps-panel-footer-link title="Back to Google" icon="process-icon-back" href="http://google.fr" direction="left"></ps-panel-footer-link>
	</ps-panel-footer>

</ps-panel>
```

####`<ps-panel>`

Remember to load Font-Awesome in your module if you want to use it with PrestUI!

attribute|optional|value|ps version|comment
---------|--------|-----|----------|-------
icon|yes|icon's name|1.6+|icon's class name.
img|yes|text|1.5|icon path (16x16) if you don't use font-awesome
fa|yes|text|1.5|icon's class name if you use font-awesome
header|yes|text|All|Panel's title. HTML allowed.

####`<ps-panel-footer-submit>` and `<ps-panel-footer-link>`

Remember to load Font-Awesome in your module if you want to use it with PrestUI!

attribute|optional|value|ps version|comment
---------|--------|-----|----------|-------
label|no|text|All|
name|no|text|All|
direction|no|`right` / `left`|All|Button's position
title|no|text|All|Button's label
icon|no|icon's name|1.6+|
img|yes|text|1.5|icon path (16x16) if you don't use font-awesome
fa|yes|text|1.5|icon's class name if you use font-awesome

####`<ps-panel-divider>`

Separate content in a panel with a line