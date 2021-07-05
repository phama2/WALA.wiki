Prerequisites: Ensure that you have docker setup correctly and installed on the operating system of your choice. In my case, I'm using docker installed on my WSL2 Ubuntu instance. Also, have some form of VNC viewer downloaded and ready to use. In my case, I used VNC Viewer found here https://www.realvnc.com/en/connect/download/viewer/.

1. In a command line that has docker started, run the following command: 
$ docker run -v <some dir with the test files>:/input -v <where to write output>:/output -p 5901:5901 -t julianwindows/wala:walacodenetdev
In my case, I had to use an absolute path for this command to correctly work.

2. Connect to VNC to view the development environment. Do this by connecting the VNC to display 1, port 5901 of your machine. (i.e. localhost:1)\

3. In the environment test run the analysis. Do this by opening a terminal through the bottom right icon -> system tools -> terminal. Run the analysis using the following code:
java -cp /home/wala/AnalysisCodeGenerator/target/AnalysisGraphGenerator-0.0.1-SNAPSHOT.jar -DoutputDir=/output -DSDG=true com.ibm.wala.codeNet.WalaToGNNFiles /input/<one of the test files>

Note: Version may change in the future. Also, test files should be provided from the external lead.
