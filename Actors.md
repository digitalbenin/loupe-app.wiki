An actor is a person, institution or organization involved in an object's history. Create one record for each actor you can identify, then reuse it wherever that actor appears. For example, the same museum can be the **Owner** on an object record and the **Target** in the event that records how it acquired the object.

## Create or edit an actor

Select **Actors** in the project sidebar. Search for an actor by name before creating a record, especially if you have seen the name written in several ways. The list shows the number of linked provenance events and any VIAF or Wikidata IDs entered on the record. The count is for distinct events in which the actor has a role. Selecting the actor as an object's owner does not add to that count.

![Actors list in the Loupe sample project, with linked event counts and identifier columns](images/loupe-actors-list.png)

1. Select **Create Actor**.
2. Enter a **Name** you can recognize later. This is the only required field.
3. Use **Description** to distinguish actors with similar names or record a variant spelling, occupation or institutional affiliation. Add identifiers and links if you have verified them.
4. Select **Create Actor** to save the record.

To update an actor, open its name from the list, edit the fields, then select **Save changes**. If you have an actor register in a spreadsheet, use **Import data** and follow the [CSV import workflow](Import-data).

## Add VIAF and Wikidata identifiers

Identifiers help distinguish two actors who share a name. Open the authority record first and compare the details you know, such as dates, location or affiliation.

| Field | What to enter |
| --- | --- |
| **VIAF ID** | The identifier from the matching Virtual International Authority File record. |
| **Wikidata ID** | The item identifier from the matching Wikidata record, including its leading `Q`. |
| **Links** | Full URLs for useful records such as institutional profiles, biographies or other authority entries. Use one URL per row. |

Loupe stores the VIAF and Wikidata IDs as text. Entering an ID does not look it up or fill in the actor's details. Leave a field empty if you are unsure whether the authority record describes the same actor. To remove a URL, use the trash icon on its row and save your changes.

![An actor record showing Name, Description, VIAF ID, Wikidata ID and Links](images/loupe-actors-detail.png)

## Assign source, target and intermediary roles

Assign roles on the connection between an object and a provenance event. You can give the same actor different roles on different connections. In an auction sale, the seller can be the **Source**, the buyer the **Target**, and the auction house the **Intermediary**. If the catalogue names only the auction house, record that role and leave the others empty until you have supporting evidence.

1. Open an object, go to **Provenance events**, then use **Link/add event** or open an existing event row and select **Edit**. From an event page, you can also select **Edit connection** under **Linked objects**.
2. Search for the actor in **Source actors**, **Target actors** or **Intermediary actors**. Select the matches for that role. You can add more than one actor in the same role.
3. If the actor is new, select **Create new actor** beside the role. Enter the details, then choose **Create and select**. Loupe returns to the connection with that actor selected in the role you started from.
4. Check the roles, add any supporting [sources](Sources) and notes, and select **Save**.

![The connection editor with separate selectors for source, target and intermediary actors](images/loupe-events-connection.png)

To correct a role, edit the connection, remove the actor from that role, and choose the correct one. Expand the event in the object's timeline to check the result. In the project-wide [Timeline view](Timeline-view), open **Filters** and use **Event actors** to find events involving an actor. You can narrow the filter to a specific role.

## Assign an owner or remove an actor

To associate an object with an owner, open the [object record](Objects), select the actor in **Owner**, then choose **Save changes**. Use the event connections to document past owners and transfers, with dates and supporting evidence.

To remove a role, edit the connection and remove the actor from that role. To clear an owner, change **Owner** on the object record. Both actions let you keep the actor for other records.

Use **Delete actor** on the actor page to remove the record itself, or select actors in the list and choose **Delete selected**. Review the actor's connections first. Deleting the actor clears the **Owner** field on objects that use it, but event connections can retain the missing actor's ID. Remove or replace those role assignments on the connections before deleting the actor.
