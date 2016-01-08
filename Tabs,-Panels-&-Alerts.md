### Tabs

``` html
<ps-tabs>

	<ps-tab-nav>
		<li riot-tag="ps-tab-nav-item" target="tab1" class="active">Tab 1</li>
		<li riot-tag="ps-tab-nav-item" target="tab2">Tab 2</li>
	</ps-tab-nav>

	<ps-tab-content>
		<div id="tab1" class="tab-pane active">
			// Content 1
		</div>
		<div id="tab2" class="tab-pane">
			// Content 2
		</div>
	</ps-tab-content>

</ps-tabs>
```
####`<li riot-tag="ps-tab-nav-item">`

Content of this tag is the tab's name

attribute|optional|value|comment
---------|--------|-----|-------
class|yes|active|Add this attribute to choose the active tab
target|no|tab-content's id|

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

	// Your code

	<ps-panel-footer>
		<ps-panel-footer-submit title="save" icon="process-icon-save" direction="right" name="submitPanel"></ps-panel-footer-submit>
		<ps-panel-footer-link title="Back to Google" icon="process-icon-back" href="http://google.fr" direction="left"></ps-panel-footer-link>
	</ps-panel-footer>

</ps-panel>
```

####`<ps-panel>`

attribute|optional|value|comment
---------|--------|-----|-------
icon|yes|icon's name|Only for PS 1.6
img|yes|icon's path|Path. Only for PS 1.5
header|yes|text|Panel's title. HTML allowed.

####`<ps-panel-footer-submit>` and `<ps-panel-footer-link>`

attribute|optional|value|comment
---------|--------|-----|-------
label|no|text|
name|no|text|
title|no|text|Button's label
direction|no|right / left|Button's position
icon|no|icon's name|Only for PS 1.6
img|no|icon's path|Only for PS 1.5