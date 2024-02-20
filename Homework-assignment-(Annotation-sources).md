My annotation dataset is KEGG: Kyoto Encyclopedia of Genes and Genomes, which can be accessed via  [[ https://www.genome.jp/kegg/ ]] .

It was initiated in 1995, and uses RefSeq or GenBank (only for organisms) for gene annotation. It can be accessed through the KEGG API, which is a REST-style API to access the database. It can also be accessed online through the website earlier, or KEGG FTP (but for paid subscribers only). 

The data is split into some of the following databases (not all are listed):
* KEGG PATHWAY: for pathways
* KEGG BRITE: BRITE hierarchies and tables
* KEGG ORTHOLOGY: KO functional orthologs   
* KEGG GENES: Genes and proteins   
* KEGG ENZYME: Enzyme nomenclature
* KEGG DISEASE: Human diseases
* KEGG DRUG: Drugs 

The data is updated every three months (Jan, April, July, October). The data is stored internally in KEGG Markup Language (KGML), a non-SQL XML format. It can be downloaded and obtained in a txt file. 

## License
[![CC BY 4.0](https://licensebuttons.net/l/by/4.0/88x31.png)](https://creativecommons.org/licenses/by/4.0/)