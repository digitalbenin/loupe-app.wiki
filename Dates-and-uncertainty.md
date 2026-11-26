# Dates and uncertainty

Provenance records often give you a year, a range, or an estimate. Loupe uses Extended Date/Time Format (EDTF) so you can record that information without filling in a month or day the source never gave you. Loupe uses the stored value to generate a date label and, when it can parse the date for the timeline, position the event. Use notes and references to explain what the source says and how you interpreted it.

---

## Enter a date

Open a [provenance event](Provenance-events) and find **EDTF Date** in its event information. The **Guided input** switch lets you build the date using fields. Loupe shows a readable summary and the **Stored EDTF value** as you work.

1. Select **Single date** for an event that happened on one date, even if you only know the year or month.
2. Choose **Precision** according to the detail you have. The editor starts with **Day** precision. Switch to **Year** for “1897” or **Month** for “February 1897.” Use **Day** for “22 February 1897.”
3. Fill in the fields Loupe shows. Review the summary and stored value before you save the event.

| What the source gives you | Precision | Stored EDTF | Loupe date label |
| --- | --- | --- | --- |
| 1897 | Year | `1897` | 1897 |
| February 1897 | Month | `1897-02` | Feb 1897 |
| 22 February 1897 | Day | `1897-02-22` | Feb 22, 1897 |

Leave the date blank if the evidence gives you no date or usable bound. You can still save the event. Loupe shows **No EDTF value set** in the editor and describes it as “an unknown date” in the provenance narrative. If you know the decade, select **Year** and enter a masked year such as `189X`. Loupe displays it as “1890s.”

If your source gives a time of day, **Include time** is available for an exact single date with a known year, month and day. For example, entering 23:20 for 12 April 1985 stores `1985-04-12T23:20:00`. Periods use date bounds without times.

---

## Record approximate or uncertain dates

Under **Qualifier**, choose the description that matches what you know. Precision describes how much of the calendar date you know. The qualifier captures how sure you are about that date.

| Choose | Example | Stored EDTF | Loupe date label |
| --- | --- | --- | --- |
| **Exact** | The source gives 1897 without qualification. Year precision still leaves the month and day unspecified. | `1897` | 1897 |
| **Approximate** | A source says “circa 1897.” | `1897~` | 1897 (approximate) |
| **Uncertain** | An annotation suggests “1897?” | `1897?` | 1897 (uncertain) |
| **Uncertain and approximate** | A date around 1897 is suggested and the attribution of that date is itself uncertain. | `1897%` | 1897 (uncertain and approximate) |

For “circa 1897,” select **Single date**, set **Precision** to **Year**, enter `1897`, and choose **Approximate**. Check that Loupe shows `1897~`. In the event or connection notes, record the original wording if it helps someone assess the date later.

![Guided date editor showing a year of 1897 with the Approximate qualifier and stored value 1897~](images/loupe-dates-approximate.png)

---

## Record date ranges and open intervals

Choose **Period** when the evidence gives you a span or a one-sided bound. Loupe shows a **Start Bound** and an **End Bound**. You can set the precision and qualifier independently on each known end. For example, for an event from May 2007 to September 2008, use **Month** for both ends and check for `2007-05/2008-09`.

Each end also has a **Type**. Choose **Known date** when you can enter a value, **Unknown** when the endpoint is missing or unknown, or **Open** when you want to represent an interval with no specified limit on that side. The stored value uses a slash to separate the two ends. An unknown endpoint is empty and an open endpoint is written as `..`.

| Example | Start Bound | End Bound | Stored EDTF | Loupe date label |
| --- | --- | --- | --- | --- |
| Event ran from May 2007 to September 2008 | May 2007 | September 2008 | `2007-05/2008-09` | May 2007 to Sep 2008 |
| A period ended in 1930 and its actual start is unknown | Unknown | 1930 | `/1930` | unknown start to 1930 |
| The evidence gives an upper bound of 1930 and no lower bound | Open | 1930 | `../1930` | open start to 1930 |
| A period began in 1975 and has an open end | 1975 | Open | `1975/..` | 1975 to open end |

![Guided period editor with an open start, an end year of 1930, and the stored value ../1930](images/loupe-dates-open-period.png)

If the source says “before 1930” or “by 1930,” keep that wording in your notes. The one-sided range records a bound, while the original wording tells readers how to interpret it.

---

## Enter EDTF directly

Turn off **Guided input** to type or paste a value such as `1897~` or `2007-05/2008-09`. This is useful when your research data already contains EDTF. Check the summary and correct any validation message before saving. When Loupe opens a stored value that it cannot represent in the guided controls, it shows that value in raw mode. Switching on **Guided input** in this case clears the field.

---

## Check the timeline and date filters

The timeline draws a year or month as a span covering that precision. For example, `1897-02` spans February 1897. Qualifiers are carried through in the label, but Loupe uses the same calendar bounds for `1897`, `1897~`, `1897?` and `1897%`. It does not extend those dates into neighboring years. An event with no usable date has no dated marker.

The **Event dates** filter in the project’s [Timeline view](Timeline-view) uses separately calculated bounds. A **From** date checks the event’s end, while a **To** date checks its start. An open or unknown start has no comparable start for a **To** check, and an open or unknown end has no comparable end for a **From** check. A masked year such as `189X` can be drawn on the timeline, but does not supply a comparable bound for the date filter.

The current date filter can also include results beyond the end of a short month. For example, it calculates a filter end of 3 March for `1897-02`, while the timeline draws it through 28 February. Check the event label when a result appears near the edge of a filtered range.

The form and timeline also validate dates separately. For example, the form currently accepts 31 February and can accept a period with the dates reversed, but the timeline cannot plot those examples. Check the date against the source and review it on the timeline after saving.

For the notation itself, see the [Library of Congress EDTF specification](https://www.loc.gov/standards/datetime/).
