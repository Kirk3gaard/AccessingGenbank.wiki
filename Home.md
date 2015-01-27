Welcome to the AccessingGenbank wiki!

The on-line databases for biological sequence data are begging to be mined, but it is infeasible to do so manually. Even downloading the files is a hopeless task going through the web interfaces. Therefore I "mined" Stackexchange for a solution.

What I was looking for was a python solution for:
* downloading a list of Genbank files (automatically)
* mining the Genbank files for a certain field (automatically)
* Reporting a list of unique entries in the field

Why would you do this? To search for e.g. habitats where a certain group of micro organisms can be found.

The Genbank files have a certain "flat" file format (http://www.ncbi.nlm.nih.gov/Sitemap/samplerecord.html) with some informations such as the sequence data, accession IDs, author and publication. 


***
    `trolll`


***


Luckily some nice people have made packages that let you search it by "field names" e.g. you can extract the "isolation_source".