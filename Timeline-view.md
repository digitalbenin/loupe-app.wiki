**Timeline view** brings the histories of several objects onto a shared time axis. You can compare when events took place, look for objects connected to the same actor or type of event, and open individual events to review the evidence behind them. The examples below use Loupe's provenance research sample project.

## Open Timeline view

Open a project and select **Timeline view** in the left sidebar. If you are on a populated project's **Overview**, you can also select **Explore the timeline**. Each lane belongs to an object. Its card on the left shows a media preview when available, the owner or **No owner**, the inventory number when present, and the number of events shown for that object. The event marks line up against the time axis across the top.

![Project timeline with several sample objects, event marks, counts and navigation controls](images/loupe-timeline-overview.png)

The counts above the chart describe the current result. The object count includes objects with matching linked events. The event count counts distinct event records, so one event linked to several objects can appear in several lanes while counting once at the top. The button on an individual object card counts that object's displayed events. Scroll down through the lanes to load more results as you approach the bottom.

If a new project has no objects, the timeline offers shortcuts to create one or import objects from CSV. To put an object on the timeline, connect it to at least one [provenance event](Provenance-events). The object record also has its own [provenance timeline](Objects#view-linked-provenance-events) for reviewing that object's history on its own.

## Search and filter objects

### Search across object and event records

Type in **Search** above the chart. Loupe looks for the text in object fields such as title, inventory number, link and custom data, and in linked event fields such as title, description, notes and locations. For example, enter `100654` to find a specific inventory number, or search for a place mentioned in an event. A matching event can bring its object into the results even if the search term is absent from the object's own record.

The main search selects matching objects and can show their other events too. To limit the events displayed within each lane, use structured filters such as **Event type**, **Event dates**, or **Event actors**. To reset the search and all filters together, select **Clear all filters**.

### Combine the filters

Select **Filters** to open the filter bar. Use the search field or arrow in each filter to find options. Selected values appear as removable labels. The number beside **Filters** shows how many selections are active. Closing the bar hides the controls while keeping the filters applied.

![Open filter bar with Event type, Event dates, Event actors, Objects and Object ownership](images/loupe-project-timeline-filters.png)

| Filter | How to use it |
| --- | --- |
| **Event type** | Select one or more event types to keep events in those categories. For example, select **Purchase** to compare when documented purchases took place. |
| **Event dates** | Enter a **From** date, a **To** date, or both. Select **Apply**. Loupe checks whether the comparable event bounds overlap the requested range. Use **Clear** in the dropdown to remove the date filter. |
| **Event actors** | Search for a person or institution and select their name or a specific role. This checks the actor assignments on the object–event connection. |
| **Objects** | Select one or more specific objects to compare their lanes directly. This is useful when you know the set of objects you want to review. |
| **Object ownership** | Select one or more owners to match the **Owner** field on the object record. To find a museum or person who appears in historical transfers, use **Event actors** instead. |

Filters in different categories work together. For example, choose an owner and **Purchase** to see purchase events for objects whose **Owner** field matches that owner. Adding a date range narrows those events further. If **No objects match the selected filters** appears, remove a selection or clear the search and filters to widen the results.

### Find events in a date range

Open **Event dates**, enter the bounds, and select **Apply**. For example, enter 1 January 1975 in **From** and 31 December 1975 in **To** to look for events whose calculated bounds overlap that year. A period can match even if it starts before the **From** date, as long as it extends into the requested range.

![Event dates dropdown with separate From and To fields and Apply and Clear buttons](images/loupe-timeline-date-filter.png)

Date filtering depends on the comparable bounds Loupe can calculate. A masked year can be visible in the chart and still lack a filterable bound. Open or unknown endpoints also lack a comparable bound on that side. See [Dates and uncertainty](Dates-and-uncertainty#check-the-timeline-and-date-filters) for the differences between plotting a date and filtering by it.

### Find events involving actors or roles

In **Event actors**, select the checkbox beside an actor's name to match their involvement in any role. To match a specific role, select one of the **source**, **target** or **intermediary** badges beneath that actor. The numbers help you see how many objects match an actor or role under the current filter context.

![Event actors dropdown showing actor checkboxes and source, target and intermediary badges](images/loupe-timeline-actor-filter.png)

By default, selecting several actors matches events involving any of them. Use the overlapping-circles button beside **Event actors** to require all selected actors on the same object–event connection. For example, select one party as **source** and another as **target**, then turn on this mode to look for connections that record both roles together. Selecting multiple role badges for the same actor matches any of those roles.

## Use the legend and zoom controls

### Read event marks and uncertainty

Open **Legend** above the chart. The legend explains the shapes for a single date and an interval, the styling for date uncertainty, and the colors assigned to categories of events. A color can cover multiple event types. Read the type label next to a mark or hover over the mark to see its type and date.

![Timeline legend explaining event shapes, date qualifiers and event colors](images/loupe-timeline-legend.png)

- A **single date** occupies the precision you recorded. A date entered as a year can cover that year on the axis. A day or a short span can look like a narrow mark when you are zoomed out.
- A **period** places its known start and end on the axis. The chart connects the bounds where there is enough space to draw the interval.
- **Approximate, uncertain and unspecified dates** can share a lighter treatment in the timeline. Open the event and check its date to see the recorded qualification.
- An **unknown end or start** can appear as a fading tail. An **open end or start** can appear as a pointed tail. The tail indicates the direction of the missing limit. Its length on screen does not measure how long the event lasted.
- A **?** marker means the chart has no plottable date for that event. Select it to inspect the event details. Its position is not a date.

Gaps between marks show where the current view has no plotted events. Check the active filters before interpreting a gap, and consult the object's full record and sources before drawing a conclusion about its history.

### Move through time

The magnifying-glass buttons at the top of the chart zoom in and out. Zoom in when several events are close together or their marks are too narrow to inspect. Select **Reset** to restore the fitted time scale. Reset affects the scale. **Clear all filters** resets the results.

Use the left and right arrow buttons next to the zoom controls to pan across the axis. You can also scroll horizontally within the chart. The object cards stay at the left as you move through time. If a small arrow appears at the edge of an event row, select it to scroll directly to that event.

![Zoomed timeline with small arrows pointing to events outside the visible date range](images/loupe-timeline-zoom.png)

## Inspect events and their sources

### Review one object's events

Select the **events** count on an object card to open **Events of object**. This lists the events shown for that object in the current timeline results. You can read their dates and titles, or the event descriptions generated from the recorded data where a title is absent. To open the editable object record, use the icon next to its inventory number on the object card.

![Events of object dialog showing the event list for one object](images/loupe-timeline-object-events.png)

### Open an individual event

1. Hover over an event mark to identify its type and date. Select the mark to open the event preview.
2. Select **Show details**. In **Event info**, review the object and event summary, the event type, and any description, locations and actors recorded for that event. Actor names open their records.
3. Use **Previous event** or **Next event** when available to move through the displayed events for the same object. Select **Close** to return to the chart, then use the × on the preview to dismiss it.

![Event preview on the timeline with the Show details action](images/loupe-timeline-event-preview.png)

![Event info dialog with the selected object, event information and navigation to the next or previous event](images/loupe-timeline-event-details.png)

### Check references and make corrections

Open **References** in the event details to see sources cited on that object's connection. Select a title to open the reference in Loupe. When a reference has a URL, the external-link icon opens it in a new tab. A reference can also show a media preview if files are attached. If the tab displays **No references available**, there are no references listed for that connection.

In the example below, an exhibition catalogue was added to the sample object's connection to illustrate how a saved citation appears.

![References tab showing an example catalogue linked to an exhibition event for the selected object](images/loupe-timeline-references.png)

To revise a title, date or location, open the event record in [Provenance events](Provenance-events). To correct a citation or an actor's role for just one object, edit that object's connection. See [Sources](Sources#cite-a-source-on-an-objectevent-link) for the citation workflow.
