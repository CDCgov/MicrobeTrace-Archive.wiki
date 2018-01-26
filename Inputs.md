There are essentially three types of inputs: 

* [FASTA Files](https://github.com/CDCgov/MicrobeTRACE/wiki/FASTA-Files)
* [Edge CSVs](https://github.com/CDCgov/MicrobeTRACE/wiki/Edge-CSVs), and
* [Node CSVs](https://github.com/CDCgov/MicrobeTRACE/wiki/Node-CSVs)

[Samples of all three of these formats are available here.](https://github.com/CDCgov/MicrobeTRACE/releases/download/v0.1.5/ExampleInputFiles.zip)

In order to construct a network, you *must* provide *either* a [FASTA File](https://github.com/CDCgov/MicrobeTRACE/wiki/FASTA-Files) or an [Edge CSV](https://github.com/CDCgov/MicrobeTRACE/wiki/Edge-CSVs). In either case, a [Node CSV](https://github.com/CDCgov/MicrobeTRACE/wiki/Node-CSVs) is optional. Stated differently, the possible input combinations are:

| | An [Edge CSV](https://github.com/CDCgov/MicrobeTRACE/wiki/Edge-CSVs)... | A [FASTA file](https://github.com/CDCgov/MicrobeTRACE/wiki/FASTA-Files)... | A [Node CSV](https://github.com/CDCgov/MicrobeTRACE/wiki/Node-CSVs)... |
| ---------------------------------------------------------------------- | :------: | :------: | :------: |
| ...Alone                                                                  | &#x2714; | &#x2714; | &#x2718; |
| ...With a [Node CSV](https://github.com/CDCgov/MicrobeTRACE/wiki/Node-CSVs) | &#x2714; | &#x2714; | &#x2718; |
| ...With an [Edge CSV](https://github.com/CDCgov/MicrobeTRACE/wiki/Edge-CSVs) | &#x2718; | &#x2718; | &#x2714; |
| ...With a [FASTA File](https://github.com/CDCgov/MicrobeTRACE/wiki/FASTA-Files)  | &#x2718; | &#x2718; | &#x2714; |
