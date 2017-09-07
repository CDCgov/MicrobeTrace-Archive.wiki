There are essentially three types of inputs: 

* [FASTA Files](https://github.com/CDCgov/MicrobeTRACE/wiki/FASTA-Files)
* [Edge CSVs](https://github.com/CDCgov/MicrobeTRACE/wiki/Edge-CSVs), and
* [Node CSVs](https://github.com/CDCgov/MicrobeTRACE/wiki/Node-CSVs)

[Samples of all three of these formats are available here.](https://github.com/CDCgov/MicrobeTRACE/releases/download/v0.1.5/ExampleInputFiles.zip)

In order to construct a network, you *must* provide *either* a [FASTA File](https://github.com/CDCgov/MicrobeTRACE/wiki/FASTA-Files) or an [Edge CSV](https://github.com/CDCgov/MicrobeTRACE/wiki/Edge-CSVs). In either case, a [Node CSV](https://github.com/CDCgov/MicrobeTRACE/wiki/Node-CSVs) is optional.

Possible Input Combinations:

| Optional \ Mandatory | [Edge CSV](https://github.com/CDCgov/MicrobeTRACE/wiki/Edge-CSVs) | [FASTA](https://github.com/CDCgov/MicrobeTRACE/wiki/FASTA-Files) |
| ------------------------------------------------------------------- | :------: | :------: |
| *(None)*                                                            | &#x2714; | &#x2714; |
| *[Node CSV](https://github.com/CDCgov/MicrobeTRACE/wiki/Node-CSVs)* | &#x2714; | &#x2714; |