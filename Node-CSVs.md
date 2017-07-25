A Node CSV is a list that represents attribute data related to an
individual. File extension must be ".csv" One of the headers must be "id"
(Note that it is lower case), and the contents of that column must match the
ids of the FASTA file or the contents of the `source` and `target` columns from
the Edge CSV.

While node attribute tables are not necessary, node attributes are a vital
component to network exploration. To associate with the edge list properly, the
node's ID in the attribute table should exactly match its corresponding ID in
the edge list provided. All metadata associated with specific nodes (individuals
or sequences) should be appended as additional columns that follow the node ID
column.