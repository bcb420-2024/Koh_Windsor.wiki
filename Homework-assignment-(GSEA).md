## problems
I faced a huge problem when trying to get the gsea file path. I was using the local path directory, when I should actually be using the path directory through the Docker port (the terminal window of Rstudio in Docker). 

I also have the error below:
`openjdk version "11.0.20.1" 2023-08-24`
`OpenJDK Runtime Environment (build 11.0.20.1+1-post-Ubuntu-0ubuntu122.04)`
`OpenJDK 64-Bit Server VM (build 11.0.20.1+1-post-Ubuntu-0ubuntu122.04, mixed mode)`
`WARNING: package com.apple.laf not in java.desktop`
`WARNING: package com.sun.java.swing.plaf.windows not in java.desktop`
`WARNING: package sun.awt.windows not in java.desktop`
`java.lang.IllegalArgumentException: protocol = https host = null`
	`at java.base/sun.net.spi.DefaultProxySelector.select(DefaultProxySelector.java:192)`
	`at java.base/sun.net.www.protocol.http.HttpURLConnection.plainConnect0(HttpURLConnection.java:1181)`
	`at java.base/sun.net.www.protocol.http.HttpURLConnection.plainConnect(HttpURLConnection.java:1081)`
	`at java.base/sun.net.www.protocol.https.AbstractDelegateHttpsURLConnection.connect(AbstractDelegateHttpsURLConnection.java:193)`
	`at java.base/sun.net.www.protocol.http.HttpURLConnection.getInputStream0(HttpURLConnection.java:1592)`
	`at java.base/sun.net.www.protocol.http.HttpURLConnection.getInputStream(HttpURLConnection.java:1520)`
	`at java.base/sun.net.www.protocol.https.HttpsURLConnectionImpl.getInputStream(HttpsURLConnectionImpl.java:250)`
	`at java.base/java.net.URL.openStream(URL.java:1165)`
	`at org.gsea_msigdb.gsea/edu.mit.broad.genome.parsers.ParserFactory.createInputStream(ParserFactory.java:1084)`
	`at org.gsea_msigdb.gsea/edu.mit.broad.genome.parsers.ParserFactory.createInputStream(ParserFactory.java:1049)`
	`at org.gsea_msigdb.gsea/edu.mit.broad.genome.parsers.ParserFactory.read(ParserFactory.java:812)`
	`at org.gsea_msigdb.gsea/edu.mit.broad.genome.parsers.ParserFactory.read(ParserFactory.java:800)`
	`at org.gsea_msigdb.gsea/xtools.api.param.GeneSetMatrixMultiChooserParam._getObjects(GeneSetMatrixMultiChooserParam.java:100)`
	`at org.gsea_msigdb.gsea/xtools.api.param.GeneSetMatrixMultiChooserParam._getGeneSets(GeneSetMatrixMultiChooserParam.java:167)`
	`at org.gsea_msigdb.gsea/xtools.api.param.GeneSetMatrixMultiChooserParam.getGeneSetMatrixCombo(GeneSetMatrixMultiChooserParam.java:44)`
	`at org.gsea_msigdb.gsea/xtools.gsea.GseaPreranked.execute(GseaPreranked.java:95)`
	`at org.gsea_msigdb.gsea/xtools.api.AbstractTool.module_main(AbstractTool.java:401)`
	`at org.gsea_msigdb.gsea/org.genepattern.modules.GseaPrerankedWrapper.main(GseaPrerankedWrapper.java:245)`
	`at org.gsea_msigdb.gsea/xapps.gsea.CLI.main(CLI.java:31)`

## License
[![CC BY 4.0](https://licensebuttons.net/l/by/4.0/88x31.png)](https://creativecommons.org/licenses/by/4.0/)