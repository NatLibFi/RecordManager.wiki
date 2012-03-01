RecordManager uses a custom algorithm for deduplication. The algorithm is based on decisions. 
Deduplication will process, one by one, all records that are marked as needing update. The deduplication process will find a single duplicate for each processed record. If a duplicate is found, it is also marked as processed. When all records are processed, their duplicates will be found incrementally.

This is the flow for finding a duplicate for a record:

1. Find candidates for deduplication using ISBNs first and title keys then if no match is found with ISBN.
2. Discard if record is from the same source
3. Positive match if a matching ISBN is found
4. Discard if formats don't match
5. Discard if publication years don't match
