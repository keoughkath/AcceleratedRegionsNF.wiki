Get a list of species in a Newick-formatted tree, using the [20way UCSC tree](https://hgdownload.soe.ucsc.edu/goldenPath/hg38/multiz20way/) as an example:

`sed 's/[()]//g' hg38.20way.nh | sed 's/ //g' | sed 's/:.*$//' > 20way_species_list.txt`
