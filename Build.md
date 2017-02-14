# Building TLUMIP

TLUMIP makes use of Java, R, and Python software.  The required Java, R, and Python distribution used by TLUMIP 
is included in the `root/model/lib/` directory.  All required third-party packages are included as well 
(i.e. have already been installed in the distribution).  The three libraries are zipped together in the 
`root/model/lib/dependencies_64.zip` to save space in the repository.

## How To Build tlumip.jar
The core TLUMIP modules are written in Java and compiled into 
[`tlumip.jar`](https:github.com/pbsag/tlumip/tree/root/scenario/model/code/tlumip.jar).
This bundle of Java programs depends on multiple third-party libraries, including 
[passat_swim](https://github.com/pbsag/pasaat_swim), which includes the PT (person transport) module.

### Dependencies
The TLUMIP dependencies are:

  - [pasaat_swim](https://github.com/pbsag/pasaat_swim)
  - [CMF (common base)](https://github.com/pbsag/cmf) (this is a private repo)
  - [censusdata](https://github.com/pbsag/censusdata) (this is a private repo)
  - [pecas](https://github.com/pbsag/pecas) (this is a private repo, and is old required code that is separate from AA*)
  - [reference](https://github.com/pbsag/reference) (this is a private repo)
  - [synpop](https://github.com/pbsag/synpop) (this is a private repo)
  - [utils](https://github.com/pbsag/utils) (this is a private repo)
  - log4j
  
Both pasaat_swim and tlumip include copies of the dependent jars since the souce code is private.  

*Note that the AA model uses its own pecas jar that is stored here 
[tlumip/tree/master/root/scenario/model/code/aa](https://github.com/pbsag/tlumip/tree/master/root/scenario/model/code/aa)

### Build Instructions
1. Download Eclipse Luna
2. If changes to PT are required, then modify and build [passat_swim](https://github.com/pbsag/pasaat_swim) and copy pasaat.jar to the tlumip project's src folder
3. If changes to PECAS are required, then modify and build pecas and 
3. Import tlumip as an Eclipse project
4. Update .classpath references to the external required jars stored in the src folder
5. Build with Ant
  1. Right click on build.xml and select Run As and then Ant Build.  This should fail, but will setup a default Ant Build configuration
  2. Right click on build.xml and select Run As and then External tools configurations
  2. Go to the Targets tab and check "release"
  3. Click Run to build 
6. tlumip.jar in the release folder is the release version
7. Copy tlumip.jar to tlumip\root\scenario\model\code before running the model

### Java Version
SWIM uses Java Runtime Environment 7 release 4 build 22. Make sure to compile the source code with Java 7.
This version of Java has been deprecated by Oracle; you will need to join the Oracle developers program 
to download the JDK.

There are a number of ways to configure which version of Java you are using:
  - One way is to set your `JAVA_HOME` environment variable to the appropriate JDK, i.e. `C:\Program Files\Java\jdk1.7.0_04`
  - An alternative is to set the installed JRE in Eclipse via Window + Preferences + Java + Installed JREs and then set Java 7 as the default.
  - You may also need to set the version of Java to use for Ant within Eclipse, via Right click on build.xml and select Run As and then External tools configurations then
JRE tab + Separate JRE.  
  - Another possible Windows location for specifying which version of Java you are using is the C:\ProgramData\Oracle\Java\javapath entry in your system PATH.  

If you run into `java.lang.UnsupportedClassVersionError: com/pb/tlumip/ao/ModelEntry : Unsupported major.minor version 52.0`
then you have compiled your jar with Java 8 and you are trying to run it with the Java 7 distribution 
included with TLUMIP.