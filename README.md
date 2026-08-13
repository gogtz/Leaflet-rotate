# Leaflet Rotate (Enhanced)

A patched and enhanced version based on [Leaflet rotate](https://github.com/fnicollet/Leaflet/tree/rotate-master), designed to enable map rotation on **Leaflet.js 1.9.4**.

With minimal intrusion into Leaflet.js, it adds one Control and one Handler, fixes base component support for map rotation, and includes related performance optimizations.

---

## Modifications

### Path: `/control/`

| # | File | Description |
|---|------|-------------|
| 01 | Control.Attribution.js | Added attribution information |
| 02 | Control.Bearing.js | Added a map bearing indicator control |

### Path: `/core/`

| # | File | Description |
|---|------|-------------|
| 03 | Browser.js | Added new browser properties |
| 04 | Util.js | Added utility functions for angle calculations |

### Path: `/dom/`

| # | File | Description |
|---|------|-------------|
| 05 | DomUtil.js | Added bearing handling to `setTransform` |
| 06 | Draggable.js | Added right-click drag handling |

### Path: `/geometry/`

| # | File | Description |
|---|------|-------------|
| 07 | Point.js | Added rotation calculations for coordinate points |

### Path: `/layer/`

| # | File | Description |
|---|------|-------------|
| 08 | DivOverlay.js | Added event handling and display positioning for map rotation |
| 09 | Popup.js | Added display positioning and `autoPane` handling after map rotation |
| 10 | Tooltip.js | Added display positioning after map rotation |

### Path: `/layer/marker/`

| # | File | Description |
|---|------|-------------|
| 11 | Marker.Drag.js | Added drag handling for markers after map rotation |
| 12 | Marker.js | Added event handling and display positioning for map rotation; <br> added support for markers that do not rotate with the map |

### Path: `/layer/tile/`

| # | File | Description |
|---|------|-------------|
| 13 | GridLayer.js | Added event handling for map rotation; allows tile background color to be set to optimize tile edge artifacts |

### Path: `/layer/vector/`

| # | File | Description |
|---|------|-------------|
| 14 | Canvas.js | Added container ID to facilitate extended component handling of canvas content; <br> added touch event handling |
| 15 | Circle.js | Fixed path redraw offset during map zooming |
| 16 | CircleMarker.js | Fixed path redraw offset during map zooming |
| 17 | Polyline.js | Fixed path redraw offset during map zooming |
| 18 | Renderer.js | Added event handling for map rotation and renderer canvas position updates |
| 19 | SVG.js | Added SVG pattern fill handling |

### Path: `/map/`

| # | File | Description |
|---|------|-------------|
| 20 | Map.js | Added map rotation handling; added bearing rotation support for `flyTo`; <br> prevented `contextmenu` event from firing at the end of a drag operation; <br> added touch event listeners and forwarding |

### Path: `/map/handler/`

| # | File | Description |
|---|------|-------------|
| 21 | Map.Drag.js | Stops all map animations on mouse down |
| 22 | Map.RightDrag.js | Added right-click drag rotation and drag-to-zoom handling |
| 23 | Map.TouchZoom.js | Added rotation handling for touch gestures |

---

## Credits

Based on the original work by [fnicollet/Leaflet rotate](https://github.com/fnicollet/Leaflet/tree/rotate-master).
