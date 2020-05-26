The goal of this document is to give an overview of how the material dark/light mode styling has been implemented in the WCAndroid app to act as a reference and introduction.

# Contents
- [Implementation Goals](#goals)
- [Styling in Android Basics](#basics)
- [WCAndroid Implementation](#implementation)

# Implementation Goals <a name="goals">
The goal is to maintain an easy to follow pattern for ensuring a consistent look and feel across the app by defining only base styles for use. All styles unless absolutely necessary should be generic enough that they can be applied anywhere in the app. There shouldn’t be a style for each area of the app (ex. Orders, Products). Each feature in the app should draw from the same pool of styles. To this end, avoid defining  properties that typically get changed frequently like `layout_margin`. 

**Important:** *Before adding a new style ask yourself why one of the existing ones will not work and ask the designer if an existing style can be used instead.*

# Styling in Android Basics <a name="basics">
### Theming Categories
Below are the basic theme-related categories for android:
* **Theme** - Tied to active context. Typically applied at the Activity level but more recent versions of Android allow some widgets to also apply a theme. Applying a theme at a view level will override the active theme for the current context on that view.
* **ThemeOverlay** - Applied to a section of the view hierarchy and will overlay the current theme.
* **Style** - Set of values used to style a **view**. Supports inheritance: Theme -> Component Style -> custom style. Can reference values from the active theme as well (ex: `?attr/selectableItemBackground`)
* **TextAppearance** - Set of values used to style **text**. 

### Theming Subsystems
Below are the theme subsystems for android:  ::link to woo designs::
* **Type** - Font/text definitions
* **Color** - Color definitions used throughout the app
* **Shape** - Edge and corner treatments for the three main shapes used in an Android app

  Small | Medium | Large
  -- | -- | --
  Button | Card | BottomSheet
  Chip | dialog | NavigationDrawer
  FAB | Menu | 
  Extended FAB | |
  Snackbar | |
  Text field | |

# WCAndroid Implementation <a name="implementation">

### Themes
#### **File**: `themes.xml`
* Theme definitions used throughout the app such as main themes, dialog, toolbar, and component themes.
* Naming convention should follow `Theme.Woo.*`
* Main themes of interest:
	* `Theme.Woo.DayNight` - the main application theme
	* `Theme.Woo.Splash` - theme used for the loading/splash screen
	* `Theme.Woo.DayNight.Zendesk` - theme used for the views provided by the Zendesk integration 

### Styles
#### File: `styles_base.xml`
* Style definitions used throughout the app
* Use the following naming convention:
	* `Woo.[component-name]`: Overrides various style properties for standard Android components (ex: `Woo.Card`).
		* Note that these styles override a component and *should not be used on views not of that component type*. So for example, `Woo.Card` would only be used on a `MaterialCardView`.
	* `Woo.[component-name].[variation]`: Variation of a standard component style of some sort (ex. `Woo.Button.Toggle`, `Woo.Button.Colored`) .
	* `Woo.TextView.[text-type]`: `TextView` styles configured with the appropriate `textAppearance` definitions to match `[text-type]` (ex. `Woo.TextView.Subtitle1`, `Woo.TextView.Body2`).
	* `Woo.[view]`: Styles covering a specific view-type, typically a view group (ex. `Woo.Divider`, `Woo.ListItem`, `Woo.ListHeader`)
	* `Woo.[view].[text-type]`: Styles for `TextView` items inside those views (ex. `Woo.ListItem.Title`)
	* `Woo.Skeleton.[*]`: Skeleton style definitions.
	* `Widget.Woo.*`: custom Woo view components. Typically these styles also have custom style attributes defined in `attrs.xml`. These style definitions should already be applied to the custom component so no need to use them directly.

#### File: `styles_login.xml`
* Overrides style definitions for the login views (WordPressLoginFlow)

## Subsystem Implementation
> For many of the resource definitions we follow Google’s lead by naming resources on a *relative* scale. This is to prevent scenarios where we have to edit values across the app due to minor changes in designs for example color palette or dimension values. Names are calculated starting with a baseline, then defined as a percentage of that baseline. The percentage doesn’t have to be exact, its main purpose is to describe the relationship of the dimension to the baseline. So in the case of dimensions 100 would be larger, and for colors the numeric labels indicate light to darker values.

### Colors

> See [Color palette](material-theme-designs#design-colors) for theme color designs
#### File: `wc_colors_base.xml`
* Contains raw color values for the WooCommerce color palette. Color definitions added here should be named very specifically to identify the color (ex. *woo_purple_30*), and should only contain hexadecimal color values. 

#### Files: `colors_base.xml` & `values-night/colors_base.xml`
* Generic theme-level color definitions such as `color_primary`, `color_on_surface`, and descriptive component-specific items such as `product_status_fg_pending`. 
* **Raw color values should not be added here**. The goal is to have a relatively small palette of colors to work with, all defined in `wc_colors_base.xml`. If absolutely necessary, first add the raw value to `wc_colors_base.xml`.

### Dimensions
#### File: `dimens.xml`
* Dimension definitions such as margins, paddings, borders, etc. 
* Uses generic names combined with a numeric value to signify a percentage of that base. Use `major` for larger definitions and `minor`  for smaller definitions. The `100` in the label signifies the baseline - most commonly used value. For example:
	* `major_100` : commonly used for margins/padding for fragments and activities (`16dp`)
	* `minor_100`: commonly used for margins/paddings between components in a view (`8dp`)

### Elevation
#### File: `elevations.xml`
* Elevation definitions for applying elevation on various components. Not heavily used, but handy none-the-less.

### Shapes
#### File: `shape.xml`
* Corner radius and edge definitions for the 3 shape styles. Changes made to these styles will be applied across the app.

### TextAppearance
> See [Typography](material-theme-designs#design-typography) for theme typography designs
#### File: `type.xml`
* Text/font style definitions that override the material `TextAppearance` styles. These definitions are all used in the main `Theme.Woo.DayNight` theme.
* It would be rare to use these directly in a view layout, but if you did, favor the theme attribute version (ex: Use `?attr/textAppearanceBody2` instead of `@style/TextAppearance.Woo.Body2`)