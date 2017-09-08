# Shallow
A plugin can use a single level of custom element.
This would work well for a dataType app and situations where simple transclusion is not useful.

# Deep
A plugin that uses a collection of dataItems would be more suited to a nested structure.
This keeps the logic of separate parts isolated.

## dataType
Describes the purpose in the element name.
Top level of data management: receives internal changes to upload and external changes to display.
On creation it will generate a pluginData element. Getters and setters will point to the pluginData element, keeping the info in just one place.

To support transclusion this needs to work as a dataItem.

## pluginData
Handles the list of data. Creates an element for each entry including transclusions.
Responds to change events. This level could also generate diffs to allow safer updates with multiple peers.

Needs to handle reordering elements. Drag and Drop, up and down buttons.
Doing it here means it knows what to ignore when diffing.

## dataItem
Represents a single piece of data. Handles changes within a dataItem, then emits an event.
This is the level to handle splitting and merging dataItems.