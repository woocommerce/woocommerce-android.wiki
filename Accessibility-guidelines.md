### Activity titles
When an Activity comes to the foreground, TalkBack announces it’s title. When the activity has no title, TalkBack announces the name of the application which might confuse the user -> **_set a title to all visible activities_**, either in `AndroidManifest` or using `Activity.setTitle()` method.

### Images
Illustrative images and images with labels should have `importantForAccessibility` set to “no” -> `android:importantForAccessibility="no"`

[[/images/Accessibility/ImportantForAccessibility.png|width=200px]]

ImageButtons with labels should have `contentDescription` set to null. _**Setting importanceForAccessibility to “no” makes them unfocusable in the accessibility mode.**_

// TODO - screenshot example

### Labels
When a UI element is just a label for another element, set the `labelFor` attribute.

// TODO audit and implement
// TODO - screenshot example

### Grouping content
If users should treat a set of elements as a single unit of information, you can group these elements in a focusable container (use android:focusable=”true”). 

// TODO audit and implement
// TODO screenshot example


### Custom Views
Make sure that custom views are accessible with both Switch Access and TalkBack. Consider implementing accessibility functionality for them using ExploreByTouchHelper.

// TODO audit and implement
