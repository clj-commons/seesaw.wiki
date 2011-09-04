Seesaw has a bunch of functions for constructing "widgets". Widgets are user interface components that are displayed on the screen. They're called widgets for no good reason other than the name is shorter than "component" and it might help people forget that Swing lives under Seesaw :)

That said, a Seesaw widget is just a Swing component with some additional metadata attached to make things like [[Selectors]] work and to generally make them more pleasant to work with. In fact, most Seesaw functions that take a "widget" as an argument can take any old Swing component as well. 

### Widget Construction with MakeWidget
_Note that `(seesaw.core/make-widget)` is usually called automatically by Seesaw when appropriate so you rarely need to call it yourself._

Seesaw includes a protocol (`MakeWidget`) for constructing widgets from arbitrary objects. This is usually invoked on the values of the `:items` and other "member" options for containers. It allows for a hopefully more natural UI construction process. For example, to make a label (`(label)` in Seesaw, or just `JLabel` in Swing), just pass a String:

    (vertical-panel :items ["This" "is" "a" "vertical" "stack of" "JLabels"])

The following table outlines the widget coercions that are provided in Seesaw out of the box. If you feel like it, you can provide coercions for your own types. See the [make-widget] (https://github.com/daveray/seesaw/blob/master/src/seesaw/examples/make_widget.clj) example for details. See `(seesaw.core/make-widget)`.

Without further ado, here are the coercions:

<table>
  <tr><td>Input</td><td>Result</td></tr>
  <tr><td>java.awt.Component</td><td>return argument unchanged</td></tr>
  <tr><td>java.util.EventObject (for example in an event handler)</td><td>return the event source</td></tr>
  <tr><td>java.awt.Dimension</td><td>return Box/createRigidArea</td></tr>
  <tr><td>java.swing.Action</td><td>return a button using the action</td></tr>
  <tr><td>:fill-h</td><td>Box/createHorizontalGlue</td></tr>
  <tr><td>:fill-v</td><td>Box/createVerticalGlue</td></tr>
  <tr><td>[:fill-h n], e.g. <code>[:fill-h 99]<code></td><td>Box/createHorizontalStrut with width n</td></tr>
  <tr><td>[:fill-v n]</td><td>Box/createVerticalStrut with height n</td></tr>
  <tr><td>[width :by height]</td><td>create rigid area with given dimensions</td></tr>
  <tr><td>A URL</td><td>a label with the image located at the url</td></tr>
  <tr><td>A non-url string</td><td>a label with the given text</td></tr>
</table>

Most of Seesaw's container functions (`flow-panel`, `grid-panel`, etc) take an `:items` property which is a list of these widget-able values. For example:

    (let [choose (fn [e] (alert "I should open a file chooser"))]
      (flow-panel
        :items ["File"                                 [:fill-h 5] 
                (text (System/getProperty "user.dir")) [:fill-h 5] 
                (action :handler choose :name "...")]))

creates a panel with a "File" label, a text entry field initialized to the current working directory and a button that doesn't do much. Each component is separated by 5 pixel padding.

New coercions can be added by extending the `MakeWidget` protocol. See the `make-widget` example.

### Widget Conversion with ToWidget
_Note that `(seesaw.core/to-widget)` is usually called automatically by Seesaw when appropriate so you rarely need to call it yourself._

Additionally, there is a protocol, `(ToWidget)`, which performs conversion of objects to existing widgets, i.e. no new widgets are constructed. This is used in most cases where you have something that indirectly refers to a widget (like an event object) and you'd like to pass it to widget manipulation functions as if it were the widget itself. Out of the box, the following conversions are provided:

<table>
  <tr><td>Input</td><td>Result</td></tr>
  <tr><td>nil</td><td>nil</td>
  <tr><td>java.awt.Component</td><td>return argument unchanged</td></tr>
  <tr><td>java.util.EventObject (for example in an event handler)</td><td>return the event source</td></tr>
</table>

New conversions can be added by extending the `ToWidget` protocol.

### Default Properties
_See [[Resource bundles and i18n]] for details on localizing properties_

All of Seesaw's widget creation functions (`label`, `text`, `horizontal-panel`, etc) support a base set of properties:

<table>
  <tr><td>Property</td><td>Description</td></tr>
  <tr><td><code>:id</code></td><td>A unique id for the widget for use with `(select)` (see below).</td></tr>
  <tr><td><code>:class</code></td><td>A logical class (or set of classes) for the widget for use with `(select)` (see below). Equivalent to the `class` attribute in html.</td></tr>
  <tr><td><code>:opaque?</code></td><td>(boolean) Set whether the background of the widget is opaque.</td></tr>
  <tr><td><code>:focusable?</code></td><td>(boolean) Set whether the widget can receive keyboard focus.</td></tr>
  <tr><td><code>:background</code></td><td>Background color by coercing into a Color (see below)</td></tr>
  <tr><td><code>:foreground</code></td><td>Foreground color by coercing into a Color (see below)</td></tr>
  <tr><td><code>:border</code></td><td>Set the border of the widget by coercing into a Border. See below.</td></tr>
  <tr><td><code>:font</code></td><td>Set the font of the widget by coercing into a Font. See below.</td></tr>
  <tr><td><code>:enabled?</code></td><td>Whether the widget is enabled or not.</td></tr>
  <tr><td><code>:minimum-size</code></td><td>Minimum size of component, set with a `java.awt.Dimension` or a vector of the form `[width :by height]`, for example `[50 :by 50]`. Note that in Swing, some containers don't honor minimum size.</td></tr>
  <tr><td><code>:maximum-size</code></td><td>Same as `:minimum-size`, but maximum. Note that in Swing, some containers don't honor maximum size.</td></tr>
  <tr><td><code>:preferred-size</code></td><td>Same as `:minimum-size`, but preferred size.</td></tr>
  <tr><td><code>:size</code></td><td>Set `:minimum-size`, `:maximum-size`, and `:preferred-size` all at once.</td></tr>
  <tr><td><code>:location</code></td><td>Set the location of the widget with a `[x y]` vector or a `java.awt.Point`. _Note this is only useful when there is no layout on the container._</td></tr>
  <tr><td><code>:bounds</code></td><td>Set the bounds (location and size) of the widget with a `[x y width height]` vector or a `java.awt.Rectangle`. _Note this is only useful when there is no layout on the container._</td></tr>
  <tr><td><code>:listen</code></td><td>List of event listeners with same format as args to `(listen)` function (see below).</td></tr>
  <tr><td><code>:popup</code></td><td>A JPopupMenu or function that generates the items of a popup menu to display. In this case, Seesaw ensures that the popup is shown on the correct mouse event for the platform. See `src/seesaw/examples/popup.clj`</td></tr>
</table>

... *and many more. See docstrings, code and tests for details.*

Note that these properties can also generally be manipulated with the `(seesaw.core/config!)` function which applies them to an existing widget or widgets:

    (config! (select root [:#my-widget]) :enabled? false :text "I'm disabled.")

`(config!)` can be applied to a single widget, or list of widgets, or things that can be turned into widgets.
 The current value of a property can be retrieved with `(seesaw.core/config)`:

    (config (select root [:#my-widget]) :enabled?)
    => false

Note that implementation for all properties is incomplete. If you ask for a property that hasn't been implemented yet, you'll get an exception about "no getter defined for property X". File an issue and it will be fixed shortly.

Also, `(config)` usually returns the low-level java value for a property. For example, although you can set `:foreground` with a string color name, when you retrieve it, you'll get a `java.awt.Color` object back.

### Scrolling

Use the `(scrollable)` function to make a widget scrollable:

    (scrollable (text :multi-line? true))

Note that this returns a `JScrollPane` object, not the widget passed in.

To programatically scroll a widget which has been wrapped with `(scrollable)` a unified set of scroll functions are provided in the `(seesaw.scroll)` namespace. They cover common cases that are awkward in Swing, e.g. scroll to top, bottom, cell in a table, line in a text area, etc.

### Splitters

Use the `(top-bottom-split)` or `(left-right-split)` functions to make a splitter each takes two widget args:

    (top-bottom-split "Top" "Bottom")
    (left-right-split "Top" "Bottom")

Seesaw has some basic support for Java2D drawing, using the `(canvas)` function to create a paintable panel. See `src/seesaw/graphics.clj` and `src/seesaw/examples/canvas.clj`.

# Integrating Custom Widgets
_Note that though sub-classing is very common in Swing tutorials, it's actually often not as necessary as you'd think._

If you're using custom widgets, either sub-classes of your own, or from another toolkit like [SwingX](http://java.net/projects/swingx/), you can still take advantage of Seesaw, even for constructing the widgets. The `(seesaw.core/with-widget)' macro let's you use a custom sub-class with an existing Seesaw widget construction function. For example:

    (with-widget org.jdesktop.swingx.JXList
        (listbox :id :my-jxlist ... other listbox options ...))

This will return `JXList` rather than just `JList`. If the given class isn't a sub-class of whatever the construction function creates, `IllegalArgumentException` is thrown.

See the docs for the `(seesaw.core/with-widget)` macro for more info.
