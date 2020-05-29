# Best Practices
### Use Material Components when Available
* `MaterialTextView`
* `MaterialCardView`
* `MaterialButton`
* `SwitchMaterial`

### Padding/Margins
As a rule of thumb:
* Outer margins of a main view (ex. Card, Page): **16 dp** (`@dimen/major_100`)
* Vertical margin/padding between sections in a view: **12 dp** (`@dimen/major_75`)
* Horizontal margin/padding between elements in a view: **8 dp** (`@dimen/minor_100`)
* Vertical margin/padding between elements in a view: **4 dp** (`@dimen/minor_50`)
	* Sometimes if stacking text elements you don’t need to add this padding. Depends on the type (title, body, etc).

### Dividers
We use two different types of dividers in this app and there is a style definition for both. Below are examples of how they are used:

**Regular Divider**
```
<!— Divider —>
<View
    android:id=“@+id/paymentInfo_total-paid_divider”
    style=“@style/Woo.Divider”
    android:layout_marginStart=“@dimen/major_100”
    android:layout_marginEnd=“@dimen/minor_00”/>

```

**Title-aligned Divider**

```
<View style=“@style/Woo.Divider.TitleAligned”/>
```

### Settings
There are several custom widgets for handling the main types of options offered in the settings/prefs views. These custom widgets have their styles already applied so there is no need to worry about configuring them for light/dark mode. Here are the widgets:
* `WCSettingsCategoryHeaderView` - Header view for each setting section
* `WCSettingsOptionValueView` - Setting that displays the setting option and an optional current value or a description below it.
* `WCSettingsToggleOptionView` - Toggled setting capable of optionally displaying an icon and description.

[[images/best-practices-settings.png]]
￼
### When in doubt
* When in doubt, reference an existing view. Great examples:
	* List-type fragment styling: l`ayout/fragment_order_list.xml`
	* List Item styling: `layout/order_list_item.xml`
	* Detail-type fragment styling: `layout/fragment_order_detail.xml`
	* Card contents styling: `layout/order_detail_customer_info.xml`
	* Settings option: `layout/fragment_settings_main.xml`
* Prefer resource files over defining/implementing styles in code.

