#Project Overview
This project is about implementing the event counter using AVL tree. Each event has two fields: ID and count, where count is the number of active events with the given ID. The event counter stores only those ID’s whose count is > 0. Once a count drops below 1, that ID is removed. Initially, your program must build AVL tree from a sorted list of n events (i.e., n pairs (ID, count) in ascending order of ID) in O(n) time. Your counter should support the following operations in the specified time complexity.

|Command|Description|Time Complexity|
|-------|-----------|---------------|
|Increase(ID, m)| Increase the count of the event ID by m. If ID is not present, insert it. Print the count of ID after the addition | O (log n) |