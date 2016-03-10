## Other Files Used by TR
1. inputs\t0\IntraCityTransitFares.csv - district to district transit fares 
2. inputs\parameters\losInfo.csv - Local Transit Function (LTF) transit service area level-of-service definition file.
3. inputs\parameters\transitSkimMatrixNames.csv - names of the transit skims that are export to ZMX for use by PT and other models.  This does not need to be changed.
4. inputs\parameters\linkFieldNames.csv - names of link fields saved to AllLinks.csv for input into the VIZ database.

# Assignment Settings
There are various assignment and skimming settings, including:

transferEqMin = 10
ivtPeakIntraSkimNum = 39
ivtOffpeakIntraSkimNum = 47
ivtPeakInterSkimNum = 25
ivtOffpeakInterSkimNum = 32

#highway skim matrix names
timeMatNames = ['pkautotime', 'opautotime']#'pmautotime','ntautotime']
distMatNames = ['pkautodist', 'opautodist']#,'pmautodist','ntautodist']

#LTF settings
ivtParameters = [[2.8921, -0.0174, 0.0057],[2.7813, -0.0029, 0.0046]] #peak, offpeak
ovtParameters = [[3.2197,  0.0061,-0.0167],[3.0879,  0.0072,-0.0076]]
ivtFileNames = ['pkwltfivt', 'opwltfivt']
ovtFileNames = ['pkwltfovt', 'opwltfovt']
ivtMatNums = [21,22] #pk,op
ovtMatNums = [23,24] #pk,op
ivt_coeff = 1
ovt_coeff = 2
maxLOS = 300
maxAutoTimeForLTF = 100
NA = 999999
numTransitConnectors = 2
walkSpeed = 3

#intercity transit fare function
intercityTransitFareFuncParams = [1.969,-0.4994]