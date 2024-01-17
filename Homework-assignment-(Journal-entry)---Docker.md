Made basic Dockerfile by adding the line for installing packages after loading from base image (with arm64, since I'm using M1) \
After docker run, the image created was `bcb420-deseq-image:latest`, and can be loaded with the following command: \
`docker run -e PASSWORD=changeit -v "$(PWD)":/home/rstudio/projects -p 8787:8787 bcb420-deseq-image:latest`

  
Within my R notebook, hardest part was to compute the fold change. Achieved this with a basic for loop but there is hard-coding involved.