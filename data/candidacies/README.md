# Party Affiliation Data, 1997–2026

Data on Bahamian political parties and the candidates who ran under them in general elections from 1997 to 2026.

## Files

| File | Description |
|---|---|
| `bahamas_candidacies_master_nodes.csv` | One row per node (party or candidate) and its attributes |
| `bahamas_candidacies_master_edges.csv` | One row per link between a candidate and a party they ran under |

### Nodes
| Column | Description |
|---|---|
| `id` | Unique node ID |
| `label` | Party code or candidate name |
| `bipartite` | Node type: `0` = candidate, `1` = party |

### Edges
| Column | Description |
|---|---|
| ... | ... |

## Data Sources & Limitations

You might be wondering where are other parties such as the Bahamian Democratic Party (BDP), the United Bahamian Party (UBP) (if you look hard enough, you'll find them), the Social Democratic Party, and many others. Unfortunately, all of the data sources are from the internet and I could only find data as early as 1997. Of course, we have election results dating back earlier than that; however, to expand the timeframe requires disaggregated information about every candidate in every constituency which I currently do not have. Whenever I can get my hands on more data beyond this timeframe I will update the network.

I'm sure that everything here is not correct, I'm limited to online sources and other secondary information that provides some context. For instance, a common issue I ran into was that some records often listed certain candidates as "Independent" while they would consider themselves to be affiliated with a party. If you see any mistakes please email me at taytemadderley@gmail.com and I will fix it. 