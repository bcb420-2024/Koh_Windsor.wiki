## problems
I was unable to run the docker image with GSEA, since I used a Macbook with M1/2 chip.

I thus tried to add GSEA locally. I faced a huge problem when trying to get the gsea file path. I was using the local path directory, when I should actually be using the path directory through the Docker port (the terminal window of Rstudio in Docker). I resolved this.

The initial regex code leaded to no outputs and thus an error. I thus tried to paste the exact link to the gmt file, but I then faced the error below:  
`openjdk version "11.0.20.1" 2023-08-24`  
`OpenJDK Runtime Environment (build 11.0.20.1+1-post-Ubuntu-0ubuntu122.04)`  
`OpenJDK 64-Bit Server VM (build 11.0.20.1+1-post-Ubuntu-0ubuntu122.04, mixed mode)`  
`WARNING: package com.apple.laf not in java.desktop`  
`WARNING: package com.sun.java.swing.plaf.windows not in java.desktop`  
`WARNING: package sun.awt.windows not in java.desktop`  
`java.lang.IllegalArgumentException: protocol = https host = null`  
	`at java.base/sun.net.spi.DefaultProxySelector.select(DefaultProxySelector.java:192)`  
	`at java.base/sun.net.www.protocol.http.HttpURLConnection.plainConnect0(HttpURLConnection.java:1181)`  

This issue got resolved once i reverted to using and correcting the regex.

## questions
### Explain the reasons for using each of the above parameters.
no IEA is selected, since IEA are electronic records that are not reviewed and may contain low quality and unchecked data. Gene set max and min are chosen to give a more stringent requirement for genesets, as only genesets with a smaller number of genes are more probable in exhibiting a certain function.

### What is the top gene set returned for the Mesenchymal sub type? What is the top gene set returned for the Immunoreactive subtype? 

mesenchymal: HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION%MSIGDB_C2%HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION  
immunoreactive: HALLMARK_INTERFERON_ALPHA_RESPONSE%MSIGDB_C2%HALLMARK_INTERFERON_ALPHA_RESPONSE

### For each of the genesets answer the below questions:
#### What is its pvalue, ES, NES and FDR associated with it.

mesenchymal: pvalue: 0.000 | ES: 0.86 | NES: 2.54 | FDR: 0.000
immunoreactive: pvalue: 0.000 | ES: -0.86 | NES: -2.86 | FDR: 0.000

#### How many genes in its leading edge?
mesenchymal: 82
immunoreactive: 58

#### What is the top gene associated with this geneset.
mesenchymal: FBN1
immunoreactive: GBP4

## License
[![CC BY 4.0](https://licensebuttons.net/l/by/4.0/88x31.png)](https://creativecommons.org/licenses/by/4.0/)
[Subramanian, A., Tamayo, P., et al. (2005, PNAS).](https://www.pnas.org/content/102/43/15545)
[Mootha, V. K., Lindgren, C. M., et al. (2003, Nature Genetics).](http://www.nature.com/ng/journal/v34/n3/abs/ng1180.html)