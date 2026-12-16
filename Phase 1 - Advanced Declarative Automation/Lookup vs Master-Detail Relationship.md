## Overview

Relationships connects two objects in Salesforce. The object holding the relationship field is the **child**; the object it is pointing to is **parent**.

- **lookup** : a loose, optional link between the two objects.
- **Master-Detail** : a tight link where the child **depends** on the parent.

## Quick Comparision
| Feature | Lookup | Master-Detail |
|---|---|---|
| Parent required | No (optional by default) | Yes, always required |
| Deleting the Parent | Child Stays: lookup field is cleared (or delete is blocked depends upon settings) | Child Records are deleted too. (IMP) |
| Sharing and Security | Child has independent sharing | Child inherits parent's sharing and Security |
| Roll up Summary| Not available Natively | Available on Parent |
| Reparenting (change parent) | Always Allowed | Allowed only if 'Allow Reparenting' is checked |
| Relationships per Object | Up to 40 | Up to 2 master - detail|
| Standard object as child | Allowed | A standard object cannot be on detail Side |
| Required on Page layout | Optional | Always Required |

## When to use Which 

**Use Lookup When **
- The child can exist without the parent
- The Child needs its own owner and sharing rules.
- Linking to Standard objects like Account or Contact.

** Use Master-Detail when:**
- The child has no menaning without the parent (for ex - items of an order)
- Need Roll-up Summary fields (COUNT, SUM, MIN, MAX).
- Security and Ownership to follow the Parent.

## Lookup Delete Options
 
When creating a lookup, you can choose what happens when the parent is deleted:
 
1. **Clear the value of this field**: the default; the child remains.
2. **Don't allow deletion of the lookup record**: blocks parent deletion while children exist.

## Key Points to Remember
 
- Master-Detail = **strong** bond, Lookup = **weak** bond.
- Roll-Up Summary fields only work on the **master** side of a Master-Detail.
- A child in Master-Detail has **no Owner field**.
- Deleting a master deletes its details (cascade delete); undeleting the master restores them.
- If a child object already has records, create a **Lookup first**, populate it on every record, then **convert to Master-Detail**.
- Converting Master-Detail back to Lookup is possible only if no roll-up summary fields exist on the parent.

Interview Answers

1. What is the difference between Lookup and Master-Detail?

Both link two objects, but they differ in how tightly. A Lookup is a loose link: the parent is optional, the child has its own owner and sharing, and deleting the parent doesn't delete the child. 
A Master-Detail is a tight link: the parent is required, the child inherits the parent's owner and sharing, and deleting the parent deletes the children. 
Master-Detail also supports Roll-Up Summary fields on the parent.

2. Can a Roll-Up Summary field be created on a Lookup?

Not natively. Roll-Up Summary fields only work on the master side of a Master-Detail relationship. For a Lookup, you have three options:

Flow (a record-triggered flow that calculates and updates the parent)
Apex trigger (aggregate the child records and update the parent)
Declarative Lookup Rollup Summaries (DLRS), a free open-source tool

Also, if the lookup is to a standard object, you can sometimes work around it by converting it to Master-Detail, but only when the data allows it.

3. What happens to child records when the parent is deleted?

Lookup: the child records remain. By default the lookup field is cleared (set to blank). You can instead configure the relationship to block deletion of the parent while children exist.
Master-Detail: the child records are deleted along with the parent (cascade delete). If you undelete the parent from the Recycle Bin, the children are restored too.

4. How many Master-Detail relationships can one object have?

A maximum of 2. This limit is what makes junction objects possible. (An object can have up to 40 relationships in total, counting lookups as well.)

5. Which relationship gives the child its own Owner field?

Lookup. In a Master-Detail relationship, the child has no Owner field because ownership and sharing come from the parent.

6. What is a junction object?

A custom object with two Master-Detail relationships, used to build a many-to-many relationship between two other objects.

Example: A student can enroll in many courses, and a course has many students. Create an Enrollment__c junction object with a Master-Detail to Student__c and another to Course__c. Each Enrollment record represents one student-course pair.

## Two behaviors worth remembering:

- The first master-detail you create becomes the primary master, which determines the junction record's owner and sharing.
- If either parent is deleted, the junction records are deleted. If both parents are deleted, the junction record is permanently removed.
