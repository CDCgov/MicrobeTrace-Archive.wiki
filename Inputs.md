There are essentially three types of inputs: 

* [FASTA Files](https://github.com/CDCgov/MicrobeTRACE/wiki/FASTA)
* [Edge CSVs](https://github.com/CDCgov/MicrobeTRACE/wiki/Edge-CSV), and
* [Node CSVs](https://github.com/CDCgov/MicrobeTRACE/wiki/Node-CSV)

In order to construct a network, you *must* provide *either* a FASTA file or an Edge CSV. In either case, a Node CSV is optional.

Possible Input Combinations:

| Optional \ Mandatory | Edge CSV |  FASTA   |
| -------------------- | :------: | :------: |
| *(None)*             | &#x2714; | &#x2714; |
| *Node CSV*           | &#x2714; | &#x2714; |
