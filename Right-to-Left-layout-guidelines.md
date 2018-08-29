Supporting Right-to-left written scripts is quite straightforward as most issues are handled automatically by the OS or are guarded by lint.

### Animations and Drawables
TODO

### Images/Icons
Writing direction also affects time flow direction -> some asymmetric images/icons, such as `reply` or `back`, need to be mirrored.

### Text alignment
OS automatically mirrors layouts in RtL mode. In rare cases the default text alignment (which is derived from the text language) needs to be overridden to keep the UI look consistent.

Example: List of posts can contain posts in both English and Hebrew. When the title TextField width is set to wrap_content, everything is handled correctly (see img 1). But if the title TextField width is set to match_parent, the UI can become disarranged (see img 2 -> to fix the issue set the text alignment explicitly to viewStart -> ```android:textAlignment="viewStart"```).

If using `ConstraintLayout`, set the view to wrap_content, and then use `app:layout_constrainedWidth="true"` along with `app:layout_constraintHorizontal_bias="0.0"`.

[[/images/Right-to-left/TextAlignment.png|width=600px]]