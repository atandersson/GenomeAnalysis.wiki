| Deadline  | Analysis                | Software    | Run time                                               | # cores | Status      |
|-----------|-------------------------|-------------|--------------------------------------------------------|---------|-------------|
| April 4   | Reads Quality Control   | FastQC      | ~3 min                                                 | 1       | Completed |
| April 4   | Reads Preprocessing     | Trimmomatic | ~1-10 min/file                                         | 2       | Completed |
| April 12  | DNA Assembly            | SOAPdenovo  | ~1.5 h                                                 | 4       | Completed |
| April 12  | GapCloser            | SOAPdenovo  | ~26 h                                                 | 4       | Completed |
| April 12  | DNA Assembly            | SPAdes      | ~13 h                                                 | 12      | Completed |
| April 16  | DNA Assembly Validation | MUMmerplot  | ~1 h                                                   | 2       | Not started |
| April 24  | RNA Assembly            | Trinity     | ~1.5 h                                                 | 2       | Not started |
| May 2     | RNA Assembly Validation | BCFtools    | ~1 h                                                   | 2       | Not started |
| May 2     | Annotation              | Maker2      | First round: ~3.5 h </br> Following rounds: ~30-60 min | 4       | Not started |
| May 6     | Aligner                 | BWA         | WGS: ~1.5 h <br> ChIP: ~1-2 min/file                   | 2       | Not started |
| May 7     | Differential Expression | HTSeq       | <5 min                                                 | 1       | Not started |
| May 14    | Additional Analyses     | N/A         | N/A                                                    | N/A     | Not started |