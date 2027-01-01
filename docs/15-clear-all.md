# 15. Clear all

Clear all is on the entry point, because it is for all features. It does its steps in the sequence that follows. If the sequence is different, data from before clear all can come back.

1. **Stop the requests and the sync.** Cancel the network tasks and the sync tasks that operate. Wait until they stop.
2. **Erase the database** through the single writer, as one action.
3. **Erase the data in other storage** (key-value store and files). The HTTP client stops the session, and this document does not tell how. In the key-value store, erase the user keys. You can keep the device keys ([section 4.6](04-layers/06-key-value-store.md)).
4. **Discard all paginators.** This includes the paginators in memory for online features and all responses in the cache. Then send a "cleared" event.

![Clear all stops the requests before it erases data](diagrams/clear-all.svg)

*clear all · 4 steps in their sequence*

**Step 1 must be first.** The app can receive a network response after the database is empty. Then its action saves it and puts data from before clear all into the empty database. The single writer does writes in the sequence in which it receives them. Thus, a write that is in the queue after the write that erases the database also occurs. To prevent this, stop the requests and the sync before you erase the database.
