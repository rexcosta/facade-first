# 4.3 Repository action

**Function.** Do one write (add, change, or erase) as one transaction. The database saves all of the write or none of it. Actions are necessary because repositories become large. When the writes are in actions, each repository is easier to read.

Actions are the command side of a small version of CQRS. Reads stay as methods of the repository. Writes become small command objects. "Repository action" is a name from this team. Some types of clean architecture have "worker" objects that are almost the same. Command objects are also almost the same.

**Can use:** the database interface (its transaction method), the event hub, and the data that the repository gives to it. This data can include a network result that the repository got before it called the action.

**Do**

- Put steps that must occur together into one action (for example, erase all rows and then add the new rows).
- Select the steps that go into the transaction.
- If the last write must not always replace the data, compare timestamps or versions in the transaction.
- Send events only after the commit of the transaction.

**Do not**

- Make network calls. In a sync, the repository gets the data first. Then it gives the result to an action that saves it.
- Use locks. The database controls the sequence of the writes.
- Let other parts call it. Only its repository calls an action.
