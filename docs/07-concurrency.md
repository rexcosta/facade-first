# 7. Concurrency and the sequence of writes

The database layer controls the sequence of writes. It is a single writer: all writes operate one after the other, in the sequence in which the database receives them. Each write is one transaction. Writes go through the write closure of the database ([section 6](06-models-and-mappers.md)).

## Rules

- **Actions do not use locks.** An action only selects the steps that go into the transaction. The database controls the sequence.
- **Do not make a network call during a write.** Do the network part first. Then write in one step that does not stop. If a write waits for the network, other tasks can operate in the middle of the write. Then the write is not one transaction.
- **The database puts writes in sequence, but it does not examine their data.** If two parts save the same row, the database keeps the last write that it receives. If this is a problem, the action compares the timestamp of the last change or a version in its transaction. Then it ignores or rejects a write if its timestamp is before the timestamp in the database.
- **Reads do not wait behind the single writer.** If the database lets them, reads can operate at the same time.

## Correct and incorrect sync

Correct: the repository gets the data from the network first. Then it gives the result to an action that writes it in one transaction. Incorrect: a network call in the write closure. This network call breaks the transaction. The design does not let the write closure wait, thus the compiler rejects the incorrect version.

![The repository completes the network call before the transaction starts](diagrams/sequence-of-a-write.svg)

*sequence of a write · network first, then one transaction, then the event*

The repository completes the network call before the action starts its transaction. The action sends the event only after the commit.
