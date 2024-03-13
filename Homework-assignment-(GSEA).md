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

## License
[![CC BY 4.0](https://licensebuttons.net/l/by/4.0/88x31.png)](https://creativecommons.org/licenses/by/4.0/)