Provenance records often give you a year, a range, or an estimate. Loupe uses Extended Date/Time Format (EDTF) so you can record that information without filling in a month or day the source never gave you. The stored date drives how Loupe places the event on a timeline. Use notes and references to explain what the source says and how you interpreted it.

## Enter a date

Open a [provenance event](Provenance-events) and find **EDTF Date** in its event information. The **Guided input** switch lets you build the date using fields. Loupe shows a readable summary and the **Stored EDTF value** as you work.

1. Select **Single date** for an event that happened on one date, even if you only know the year or month.
2. Choose **Precision** according to the detail you have. **Year** is enough for a source that says “1897.” Choose **Month** for “February 1897,” or **Day** for “22 February 1897.”
3. Fill in the fields Loupe shows. Review the summary and stored value before you save the event.

| What the source gives you | Precision | Stored EDTF |
| --- | --- | --- |
| 1897 | Year | `1897` |
| February 1897 | Month | `1897-02` |
| 22 February 1897 | Day | `1897-02-22` |

Leave the date blank if the evidence gives you no date or usable bound. You can still save the event and explain the gap in its notes. If you know the decade but only that much, a masked year such as `189X` records the 1890s.

## Record approximate or uncertain dates

Under **Qualifier**, choose the description that matches what you know. Precision describes how much of the calendar date you know. The qualifier captures how sure you are about that date.

| Choose | Example | Stored EDTF |
| --- | --- | --- |
| **Exact** | The source gives 1897 without qualification. Year precision still leaves the month and day unspecified. | `1897` |
| **Approximate** | A catalogue says “circa 1897.” | `1897~` |
| **Uncertain** | An annotation suggests “1897?” | `1897?` |
| **Uncertain and approximate** | A date around 1897 is suggested and the attribution of that date is itself uncertain. | `1897%` |

For “circa 1897,” select **Single date**, set **Precision** to **Year**, enter `1897`, and choose **Approximate**. Check that Loupe shows `1897~`. In the event or connection notes, record the original wording if it helps someone assess the date later.

![Guided date editor showing a year of 1897 with the Approximate qualifier and stored value 1897~](images/loupe-dates-approximate.png)

## Record date ranges and open intervals

Choose **Period** when the evidence gives you a span or a one-sided bound. Loupe shows a **Start Bound** and an **End Bound**. You can set the precision and qualifier independently on each known end. For example, if an exhibition ran from May 2007 to September 2008, use **Month** for both ends and check for `2007-05/2008-09`.

Each end also has a **Type**. Choose **Known date** when you can enter a value, **Unknown** when the endpoint is missing or unknown, or **Open** when you want to represent an interval with no specified limit on that side. The stored value uses a slash to separate the two ends. An unknown endpoint is empty and an open endpoint is written as `..`.

| Example | Start Bound | End Bound | Stored EDTF |
| --- | --- | --- | --- |
| Exhibition ran from May 2007 to September 2008 | May 2007 | September 2008 | `2007-05/2008-09` |
| A period ended in 1930 and its actual start is unknown | Unknown | 1930 | `/1930` |
| The evidence gives an upper bound of 1930 and no lower bound | Open | 1930 | `../1930` |
| A period began in 1975 and has an open end | 1975 | Open | `1975/..` |

![Guided period editor with an open start, an end year of 1930, and the stored value ../1930](images/loupe-dates-open-period.png)

If the source says “before 1930” or “by 1930,” keep that wording in your notes. The one-sided range records a bound, while the original wording tells readers how to interpret it.

## Enter EDTF directly

Turn off **Guided input** to type or paste a value such as `1897~` or `2007-05/2008-09`. This is useful when your research data already contains EDTF. Check the summary and correct any validation message before saving. Some values cannot be represented by the guided controls. If Loupe tells you a value stays in raw mode, keep it there to preserve that value.

After saving, review the date on the object’s timeline or in the project’s [Timeline view](Timeline-view). For the notation itself, see the [Library of Congress EDTF specification](https://www.loc.gov/standards/datetime/).
