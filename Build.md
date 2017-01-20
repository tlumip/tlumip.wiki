# Building TLUMIP

Swim's modules run in Java, R, or Python. Distributions of each are included in
the `root/model/lib/` directory, with any required third-party packages already
installed. The three libraries are zipped together in `root/model/lib/dependencies_64.zip`.



## Java
The core TLUMIP modules are written in Java and depend on multiple Parsons Brinckerhoff and third-party libraries. TLUMIP contains an `ant` build file – [`build_tlumip.xml`](https://github.com/pbsag/tlumip/tree/build_tlumip.xml) – that can be used to compile TLUMIP and all of its dependencies into  [`tlumip.jar`](https:github.com/pbsag/tlumip/tree/root/scenario/model/code/tlumip.jar).

### Dependencies
The TLUMIP dependencies are (links direct to the source code):

  - [CMF](https://github.com/pbsag/cmf)
  - [censusdata](https://github.com/pbsag/censusdata)
  - [pasaat_swim](https://github.com/pbsag/pasaat_swim)
  - [pecas](https://github.com/pbsag/pecas)
  - [reference](https://github.com/pbsag/reference)
  - [synpop](https://github.com/pbsag/synpop)
  - [utils](https://github.com/pbsag/utils)

The `build_tlumip.xml` file points to compilation instructions in each dependency's`module_*.xml` file. It assumes that the dependency working copies are arranged according to the structure below:

```
cmf
models/
  censusdata
  pasaat_swim
  pecas
  reference
  synpop
  utils
projects/
  tlumip
```

With the dependencies in the proper location, you can run the `all` command in the `build_tlumip.xml` ant file. If you are using Eclipse, you can run this command by selecting `all` and pushing the "Run" button in the Ant window, as shown below.

![Build](images/ant_buildall.png)

### Java Version
SWIM uses Java Runtime Environment 7 release 4 build 22. Compiling the source code will require that you set your `JAVA_HOME` environment variable to the appropriate JDK, i.e. `C:\Program Files\Java\jdk1.7.0_04`. This version of Java has been deprecated by Oracle; you will need to join the Oracle developers program to download the JDK, and you should not run other Java applications while your `JAVA_HOME` variable is set to this insecure version.


## R 

SWIM includes a distribution of R 3.3.2. Dependency libraries can be installed with the following script (in R)

```r
cran_repo <- c("https://cran.rstudio.com")

# Base R packages
install.packages("tidyverse")
install.packages("doParallel", version = "1.0.8")

# Custom R packages 
install.packages("devtools")
library(devtools)
install_github("rickdonnelly/swimctr")
install_github("pbsag/swimr")


```





## Python
