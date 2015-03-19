File event aggregation is a core concept in PeerWasp. The idea behind file event aggregation is to consider a sequence of timely close events on the same file as a single event and, therefore, trigger a single operation when the aggregation concludes.

* [[Why we aggregate events|file-event-aggregation#why-we-aggregate-events]]

#Why we aggregate events

**There are many events**
because the user has complete control over the files synchronized with PeerWasp. It is therefore possible that a user continuously manipulates files. Imagine cases where a user for example downloads a file directly into the PeerWasp folder, or creates a continuously growing log file. In such cases, the file system tends to produce a vast amount of modify events. Without event aggregation, each of these events is eventually forwarded to Hive2Hive. Hive2Hive creates a new version of the file for each update event. Since Hive2Hive stores the complete file and not just the changes to the previous one, the network experiences a huge load for growing files. Patently, the replication of the data onto other nodes aggravates the issue additionally.

**Related events**
that form a single operation are not rare. The file system only supports the very basic events create, delete, and modify. If a user moves a file, a delete and a create are reported instead. The file event aggregation makes it possible to find such event pairs, detect a move and initiate a move in Hive2Hive. Without the file event aggregation, the delete and create events would be directly forwarded to Hive2Hive. This leads to an unnecessary file upload and, since the file is considered to be new, no previous versions are preserved.

**Real-time user experience**
is a design goal of PeerWasp to handle file events as fast as possible and prevent long delays between a user interation and the desired operation. That's the reason why we preferred to aggregate events over doing periodic recursive folder comparisons between the local file system and the network.