RecordManager uses a custom algorithm for deduplication. The algorithm is based on decisions. 
Deduplication will process, one by one, all records that are marked as needing update. The deduplication process will find a single duplicate for each processed record. If a duplicate is found, it is also marked as processed. When all records are processed, their duplicates will be found incrementally.

Deduplicated records are marked with the same dedup key in the Mongo database. The old method of indexing these records in Solr was to index the dedup key and use Solr's field collapsing to deduplicate the results on the fly. This had some scalability issues, so the new method is to index all the deduplicated records while also creating a merged record for searching. During the Solr query the individual records are filtered out from the results, but the merged records received from Solr are replaced in the result list with individual records according to a defined priority. See the _process method in http://github.com/KDK-Alli/NDL-VuFind/blob/master/web/sys/Solr.php for our implementation of this.

## Deduplication Algorithm

This is the flow for finding a duplicate for a record (1st March 2012, subject to change):

1. Find candidates for deduplication using ISBNs first and title keys (see below) then if no match is found with ISBN.
2. Discard if record is from the same source
3. Positive match if a matching ISBN is found
4. Discard if formats don't match
5. Discard if publication years don't match
6. Continue if any series ISSN's match
7. Continue if any series numberings match
8. Discard if the normalized title for either record is empty
9. Continue if levenshtein distance between the titles is less than 10%
10. Positive match if authors match (see below) or levenshtein distance between them is less than 20%

### String Normalization

The built-in normalization algorithm works best for Finnish material. The following modifications are made to the string to be normalized:

1. Convert accented, diacritical etc. characters to the base character, except ö, ä and å
2. Remove whitespace and all punctuation
3. Convert string to lower case

### Title Keys

Keys for title-based search for deduplication candidates are created as follows:

1. Split title to words
2. Take a word starting from the beginning
3. If the word is at least 4 characters long, count it as a word
4. Repeat until there are three words or the resulting string exceeds 25 characters
5. Normalize the string

### Author matching

1. Positive match if authors match exactly
2. Discard if either author length is less than 6 characters
3. Positive match if authors match for the length of shorter one
4. Positive match if first words match and at least an initial letter matches

## Component Parts

Any separately catalogued component parts (e.g. songs belonging to a CD or articles belonging to a journal) are only marked duplicates if their host records are duplicates and ALL component parts in both host records match.