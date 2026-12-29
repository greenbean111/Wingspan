# Wingspan
A history timeline tracker designed for casual chains and logical understanding. Designed in June 2026 as a solution to the problem of visualizing history.
 
Individually, history follows a linear timeline, with the events happening in a causal sequential order. However, these timelines frequently overlap and influence each other. Individually, for example, new math gave way for greater scientific discovery, and that scientific discovery may have in turn developed another mode of science. However, the progress of science is not separate from world events at the time. Atomic research was hastened by the coming WW2, and countless other innovations have been shaped by other timelines. Thus, events cannot be simply looked at in isolation, but within their own timelines and cross timeilines.

As various subjects are taught separately in school (such as chemistry and history, for example) students should have a way to keep track of the causal event flows both in subject-specific matters as well as in cross-subject situations. This includes both as-you-go learning, so events cataloged as they are learnt, and entire timelines (from a ciriculum).

The issue is that there were no platforms which facilitated such event adding and organization for a history perspective. Initially designed for APUSH, Wingspan includes these unique features:

**- Fully offline**

**- Automatically sync edits directly to disk**

**- Export the full workspace or only selected paths, and import/merge .json files back in**

**- Free Pan & Zoom**

**- Minimap for scale, as well as markers**

-------------
**Wingspan provides:**

**Infinite Timeline Canvas**
- Free Pan and Zoom (via scrolling or buttons).
- Dynamic Scale Grid (automatically adjusts epoch labels and gridlines on zoom).
- Displays the exact year at the center line and lists any events or duration spans intersecting it.
- Jumps directly to a custom start/end bound (Snap Focus Bounds) or auto-fits the view to all active events (Re-Center View).
- Plots event density ticks across the active range with a "minimap" bar; can be resized and docked either along the bottom or vertically on the right.

**Orgnization**
- Toggle between stacked individual swimlanes or a single unified timeline combining all active tracks.
- Show/hide individual tracks from the Visible Timeline Paths dropdown (automatically refits the view).
- Create new tracks with various color choices, rename or recolor existing tracks, reorder tracks, and nest tracks under different parent catagories.

**Editing and Inspection**
- Collapsible top-left panel for fast event entry.
- Command center (+ button) which does the following two points:
- Live-filter events by title, track, notes, or year; pressing Enter on a date/year jumps straight to that point on the timeline.
- Browse events by track, edit titles/dates/context notes, add or delete events, rename/recolor tracks, or delete an entire track.
- Click any event to read its full notes, focus/zoom the camera onto it, or temporarily hide/show it.

**Customization**
- 6 Background presets
- Undo / Redo: 50-step history stack with UI buttons and keyboard shortcuts
- JSON Import / Export: Export the full workspace or only selected paths to .json, and import/merge .json files back in.
- Auto-Save & Cross-Tab Sync: Persists state in localStorage and syncs across open tabs.
- Live File System Sync: Link a local .json file (via the browser's File System Access API) to automatically sync edits directly to disk.
