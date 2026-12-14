# Synthetic samples

All records are original fictional data encoded in code page 37, with space padding and no line separators or block headers.

| File | Records | LRECL | Bytes |
|---|---:|---:|---:|
| SAMPLE-FB80.ebc | 339 | 80 | 27120 |
| SAMPLE-FBA133.ebc | 67 | 133 | 8911 |

FB record 210 contains deliberate control bytes at columns 1 (11), 4 (28), 18 (0A), and 56 (0A), in hexadecimal. FBA records 1 and 55 have ASA `1`; other records have ASA space. Reference hashes are in SHA256SUMS.txt. These are not real system records.
