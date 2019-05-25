| Deadline  | Analysis                | Software    | Run time                                               | # cores | Status      |
|-----------|-------------------------|-------------|--------------------------------------------------------|---------|-------------|
| April 4   | Reads Quality Control   | FastQC      | ~1-10 min/file                                                 | 1       | Completed |
| April 4   | Reads Preprocessing     | Trimmomatic | ~0.5 min/file                                         | 2       | Completed |
| April 12  | DNA Assembly            | SPAdes      | ~12 h                                                 | 12      | Completed |
| April 12  | DNA Assembly            | SOAPdenovo  | ~1.5 h                                                 | 4       | Completed |
| April 12  | GapCloser            | SOAPdenovo  | ~25 h                                                 | 4       | Completed |
| April 16  | DNA Assembly Validation | MUMmerplot  | SPAdes: ~3 h <br> SOAPdenovo: ~10 min                                                   | 2       | Completed |
| April 24  | RNA Assembly            | Trinity     | ~4 h                                                 | 2       | Completed |
| May 2     | Annotation              | Maker2      | First round: ~1 h <br> Following rounds after SNAP: ~30 min <br> Last round after AUGUSTUS: ~1 h | 4       | Completed |
| May 6     | Aligner                 | TopHat      | WGS: ~1 h/file                                            | 2       | Completed |
| May 7     | Differential Expression | HTSeq <br> DESeq2 | ~6 min                                                 | 1       | Completed |