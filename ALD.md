# Aggregate Land Development

The ALD module is an R program located in /[scenario_name]/model/code/ and consists of the following programs:
  - ALD.R
  - ALD_Inputs.R
  - ALD_Functions.R

The ModelEntry ALD instance calls the com.pb.tlumip.ald.ALDModel class, which
initiates the R program as a process, redirects its console output to the
appropriate loggers, and indicates if the module finished normally or not. The
specifics of how the process commands are formed come from the following
property file keys:

| Property                  | Value                 | Description                                                       |
|---------------------------|-----------------------|-------------------------------------------------------------------|
| r.executable | @ROOT.DIR@/model/lib/R-3.1.2/bin/x64/R.exe | the full path to the R program executable    |

  
  -	ald.codePath - the path to the directory holding the ALD R program files
  -	ald.property - the path to the ALD-specific property file
  -	ald.filePath - the path to the base output directory (not including the “t” year directory)
  -	nameOfRCode - the name of the main ALD program (ALD.R)
  
  
