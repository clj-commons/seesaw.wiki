
## 1.0.7 (June 20, 2011)

* Much improved API (paintable) for custom painting on widgets
* Cursor support, e.g. (flow-panel :cursor :hand) to use the "hand" cursor on a panel.
* Breaking change: Mig support is now in its own namespace, not in core. So you'll have to use/require seesaw.mig from now on.
* Proportional :divider-location now works on split panels, use a double or ratio.
* Other cleanup and tests.