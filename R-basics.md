Putting it here in case I forget: \
I need to cd into course folder, then run: `docker run -e PASSWORD=changeit \
  -v "$(PWD)":/home/rstudio/projects -p 8787:8787 \ risserlin/bcb420-base-image:winter2024-arm64` \
Then, go to `http://localhost:8787/`

## R specific commands
Running `library()` gives me a whole list of Packages in library ‘/usr/local/lib/R/site-library’. \
Running `search()` gives me a subset that is currently loaded in the console \
Typing `<alt>-<up-arrow>` shifts a line (or selected block) up or down, while holding `<alt>` while selecting things allows you to select columns. \

I had cloned the R project from github \
I successfully installed the seqinr package that was not installed previously \
Running `seqinr::words(3, c("A", "G", "C", "U"))` gives all 3 character permutations given the alphabet list provided. \
aaindex is the list of 544 physicochemical and biological properties for the 20 amino-acids.

## License
[![CC BY 4.0](https://licensebuttons.net/l/by/4.0/88x31.png)](https://creativecommons.org/licenses/by/4.0/)
