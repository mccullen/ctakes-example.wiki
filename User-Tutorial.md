This tutorial is a general overview of how to use cTAKES after you download it. It is for people
who want to work with cTAKES but does not go over how to extend or develop cTAKES. See the developer tutorial
for that.

After completing this tutorial, you will learn how to
- use the binary files under CTAKES_HOME/bin
- configure the log4j logger for ctakes

Mainly, you will get a greater understanding of what is contained in each of the directories within the ctakes download.

# cTAKES User Tutorial
Follow the [User Install Guide](https://cwiki.apache.org/confluence/display/CTAKES/cTAKES+4.0+User+Install+Guide#cTAKES4.0UserInstallGuide-ProcessdocumentsusingcTAKES) to 
install cTAKES. Make sure you set CTAKES_HOME to the installation directory. Also, make sure you download the separately bundled resources to CTAKES_HOME, as per
the instructions on the user install guide.
Most likely, you will want to start with [running the default clinical pipeline](#runClinicalPipeline), but there are other binaries that cTAKES contains
and the main ones are described below. 

**IMORTANT NOTE**: You will need to create a UMLS account and make note of your UMLS key. cTAKES will use this behind the scenes. Until recently, you
would use your UMLS username and password rather than a key. This is why the current documentation has you setting parameters like umls.user or --user and
umls.pass and --pass in various places. This is now an obselete practice and will not work. You must use the umls key parameter instead. See 
[here](https://cwiki.apache.org/confluence/display/CTAKES/cTAKES+4.0.0.1) for more details. 
## bin
The bin (short for binary) directory contains the batch/shell scripts that you use to run different cTAKES applications. The most important ones are described below.
### runClinicalPipeline
Runs the [Default Clinical Pipeline](https://cwiki.apache.org/confluence/display/CTAKES/Default+Clinical+Pipeline). Note that the --user and --pass parameters
are obselete so you will need to update the execute command. See [here](https://cwiki.apache.org/confluence/display/CTAKES/cTAKES+4.0.0.1).

To run the default clinical pipeline use this command
```
bin/runClinicalPipeline -i <input-dir> --xmiOut <output-dir> --key <umls-key>
```
where
- **input-dir**: The directory with the .txt files of clinical notes. There should be one file per note. Note that 
you can nest directories inside this directory. For example, you could have your directory structure be
```
input-dir/
  patient-1/
    note-1.txt
    note-2.txt
  patient-2/
    note-1.txt
    note-2.txt
```
rather than
```
  input-dir/
    note-1.txt
    note-2.txt
```
if you prefer that structure.
- **output-dir**: The directory to output the ctakes XMI files containing the annotations. The resulting directory structure
will mirror the input-dir. For example, if your input directory tree looked like
```
input-dir/
  patient-1/
    note-1.txt
    note-2.txt
  patient-2/
    note-1.txt
    note-2.txt
```
then the output output-dir would look like
```
output-dir/
  patient-1/
    note-1.txt.xmi
    note-2.txt.xmi
  patient-2/
    note-1.txt.xmi
    note-2.txt.xmi
```
- **umls-key**: Your UMLS API key.

This script is basically a very thin wrapper over runPiperFile. The default clinical pipeline piper file can be found here
```
CTAKES_HOME/resources/org/apache/ctakes/clinical/pipeline/DefaultFastPipeline.piper
```
so you could just use runPiperFile by setting this path for the piper file command line argument, as described below.

See [here](Developer-Tutorial#interpreting-xmi-output-from-the-default-clinical-pipeline) for how to interpret the xmi output.

### runctakesCPE
Runs the UIMA Collection Processing Engine (CPE), which is a GUI where you can select the UIMA components (CRs, AEs, and CCs) to form your NLP pipeline
and run it on a collection of documents. I typically favor using runPiperFile instead since this has you selecting XML descriptor files for your 
component and I prefer to use uimaFIT and avoid XML descriptor files.
### runctakesCVD
Runs the CAS Visual Debugger (CVD), which is a GUI where you can do two primary tasks

1. Run an AE on a single document by selecting its XML descriptor file and 
pasting your document in a text box. After running your AE, the annotations in the CAS will appear in another pane in the GUI.
Again, I typically prefer not to work with XML descriptor files so I favor either runPiperFile
or running the annotator in a developer environment.
2. View information in XMI output files from the FileTreeXmiWriter (the default Cas Consumer and the one used in the default clinical pipeline). 
I recommend using the UIMA annotationViewer instead (see [here](Developer-Tutorial#visualizing-xmis-with-the-annotation-viewer)), but 
if you insist on using the CVD, follow these steps
   - Select **File** > **Read Type System File**
   - Select TypeSystem.xml in ```CTAKES_HOME/resources/org/apace/ctakes/typesystem/types```
   - Select **File** > **Read XMI CAS File**
   - Select any .xmi file in your output directory
### runDictionaryCreator
Runs a GUI tool for creating a dictionary of UIMA vocabularies that you want cTAKES to use for its annotations. The default clinical pipeline
will use the dictionary in 
```
CTAKES_HOME/resources/org/apache/ctakes/dictionary/lookup/fast/sno_rx_16ab
CTAKES_HOME/resources/org/apache/ctakes/dictionary/lookup/fast/sno_rx_16ab/sno_rx_16ab.xml
```
which is a UMLS dictionary with SNOMED and RXNORM. But if you want to use other vocabularies from UMLS, you can use this tool. 

The video [here](https://www.youtube.com/watch?v=4aOnafv-NQs&ab_channel=MatthewVita) shows you how you can do this. Then when you
runPiperFile you can set the command line option to specify your custom dictionary.
### runPiperCreator
Runs a GUI tool to create a piper file. I generally do not use this either since creating piper files is pretty simple. But it can 
be useful to get a list of all the UIMA components available, which you can also view [here](https://cwiki.apache.org/confluence/display/CTAKES/cTAKES+4.0+Component+Use+Guide).
Make special note of the component dependecies because order matters in piper files!
### runPiperFile
Runs a [piper file](https://cwiki.apache.org/confluence/display/CTAKES/Piper+Files). You just need to supply the command line arguments. For example,
you could run the default clinical pipeline using this command but specify your own custom dictionary that you created using runDictionaryCreator using
the following command
```
bin/runPiperFile --key <umls-key> --xmiOut <output-dir> -p C:/path/to/DefaultFastPipeline.piper -l C:/path/to/dictionary/lookup/xml/file
```
where the parameters are defined as follows
- **umls-key**: Your UMLS key
- **xmiOut** (optional): The directory to write output XMIs to. This adds FileTreeXmiWriter to the end of the pipeline. You will notice that
DefaultFastPipeline.piper actually does not have this CC in the piper file so this will add FileTreeXmiWriter to the pipeline. You could also just
add
```
org.apache.ctakes.core.cc.FileTreeXmiWriter OutputDirectory=C:/path/to/output/dir
```
to the end of the piper file and omit this parameter. Or you could use any other CC you want instead. 
## config
This directory just contains the log4j.xml file. I will not go over log4j here, but click [here](https://www.youtube.com/watch?v=-GkRuFU_sUg&ab_channel=BrandanJones) for a good video on it.

In short, cTAKES will log info, errors, and other "levels" of information to the console. The main part of this file you may want to change is here
```xml
<root>
    <level value="INFO"/>
    <appender-ref ref="consoleAppender" />
    <!--<appender-ref ref="fileAppender" />-->
</root>
```
Currently, the level value is "INFO", so any log messages with that level OR HIGHER will get logged to the console. 
See the log levels [here](https://logging.apache.org/log4j/2.x/manual/customloglevels.html). 

You will also notice that the fileAppender is commented out. I recommend uncommenting it so the errors are persisted in the
out/ctakes.log file and not merely logged to the console.
## lib
This contains **most** of the ctakes jars and dependencies. I usually just use this location to drop off my own custom jar files
to add my own UIMA components to cTAKES so I can use them with runPiperFile.
## out
This is where ctakes.log will get added and persist the logs of your latest run IF you have added the fileAppender in the config/log4j.xml file.