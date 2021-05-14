This tutorial walks through the source code in this repository. This tutorial is for you if you want to learn
how to extend cTAKES with your own custom components or types. It is not for you if you are simply interested
in how to use the cTAKES binaries from its download page. See the user tutorial for that. 

After completing this tutorial, you will know how to
- Run cTAKES from a development environment (intellij)
- Configure Log4j logging for cTAKES
- Create custom UIMA components (CR, AE, and CC) and plug them into cTAKES
- Create a custom UMLS type and merge it into the cTAKES TypeSystem
- Integrate a custom UMLS dictionary into cTAKES
- Visualize XMI annotation files using the UIMA Annotation Viewer
- Package your UIMA components for use with the CTAKES_HOME/bin binaries and piper files
- Package cTAKES into your an uber jar with your own components and run its Main methods

# Table of Contents
- [Setup](#setup)
- [Run the Default Clinical Pipeline](#run-the-default-clinical-pipeline)
  - [Create Main Executable for Default Clinical Pipeline](#create-main-executable-for-default-clinical-pipeline)
  - [Use a Custom Dictionary (optional)](#use-a-custom-dictionary-optional)
  - [Interpreting XMI Output from the Default Clinical Pipeline](#interpreting-xmi-output-from-the-default-clinical-pipeline)
    - [Review of UIMA Pipelines](#review-of-uima-pipelines)
    - [The TypeSystem Types in the XMI Tags](#the-typesystem-types-in-the-xmi-tags)
    - [Visualizing XMIs with the Annotation Viewer](#visualizing-xmis-with-the-annotation-viewer)
- [Create a CR](#create-a-cr)
  - [Create a CR Main File](#create-a-cr-main-file)
  - [Create a Piper File that uses our Custom CR](#create-a-piper-file-that-uses-our-custom-cr)
  - [Create The Line Reader CR](#create-the-line-reader-cr)
  - [Log4j Logging](#log4j-logging)
  - [Add Unit Tests for our LineReader CR](#add-unit-tests-for-our-linereader-cr)
- [Create an AE](#create-an-ae)
  - [Create a Piper File for our Custom AE](#create-a-piper-file-for-our-custom-ae)
  - [Create a Main file for our custom AE](#create-a-main-file-for-our-custom-ae)
  - [Create a New UIMA Type For our AE](#create-a-new-uima-type-for-our-ae)
  - [Create the RegexAnnotator AE](#create-the-regexannotator-ae)
  - [Run our AE Pipeline](#run-our-ae-pipeline)
  - [Add Unit Tests for our RegexAnnotator AE](#add-unit-tests-for-our-regexannotator-ae)
- [Create a CC](#create-a-cc)
  - [Create a Piper File for our Custom CC](#create-a-piper-file-for-our-custom-cc)
  - [Create a Main for our MedicationMentionWriter CC](#create-a-main-for-our-medicationmentionwriter-cc)
  - [Import Third Party Library](#import-third-party-library)
  - [Create the MedicationMentionWriter](#create-the-medicationmentionwriter)
  - [Run the pipeline with our custom CC](#run-the-pipeline-with-our-custom-cc)
  - [Add Unit Tests for our MedicationMentionWriter CC](#add-unit-tests-for-our-medicationmentionwriter-cc)
- [Package your Components](#package-your-components)
  - [Use Package with cTAKES Binaries](#use-package-with-ctakes-binaries)
  - [Run Main in Jar Package](#run-main-in-jar-package)

In this example, we will walk through the full process of creating an NLP pipeline using UIMA and cTAKES. We will define our own UIMA components and make use of existing ones provided by cTAKES. 
## Setup
- Download the community version of intellij [here](https://www.jetbrains.com/idea/download/#section=windows). We will use this as our IDE.
- Download java 8 [here](https://www.oracle.com/java/technologies/javase/javase-jdk8-downloads.html). I've had issues using newer versions of Java with cTAKES so use them at your own risk. I also used this for your JAVA_HOME. 
- Open intellij and create a "Maven" project and choose "1.8 java version '1.8.0_261'" as the Project SDK. 
- Name the project something simple like 'simple-example'
- You should now see a project hierarchy with a Maven pom.xml file that we can use to load in cTAKES, UIMA, and other dependencies. 
![](images/project-structure.png)
- Add cTAKES dependencies to pom.xml
  - Go to [Maven Central](https://mvnrepository.com/repos/central)
  - Search for "cTAKES" and you will see a bunch of the cTAKES modules. Basically, each one of these is one of the jars in CTAKES_HOME/lib
  and you will a subset of them to develop locally within intellij.
  - You can click on one of these modules and then select the latest version of cTAKES and copy and copy and paste 
  the maven XML into the &lt;dependencies&gt; section of pom.xml. I just use CTAKES CoReference Resolver because that will get me most
  of the modules I usually need since it has dependencies on almost everything. Thus, maven will bring in the other modules it depends on
  automatically for you. If you need more, you can bring in other modules using this same method. 
  - I recommend setting the [dependency scope](http://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html#Dependency_Scope) 
  for all cTAKES modules you bring in to privided **if** you merely intend to integrate them into a ctakes installation.
  This means that when you package your project and its dependencies into a single jar file using maven-shade-plugin, it WILL NOT be included. We don't want
  it included because it is already in CTAKES_HOME/lib so we don't need it when we run it using the CTAKES_HOME/bin binaries. However, it probably wouldn't cause
  a problem if it were included unless we created our own custom type (which we will do later in this tutorial) because then the ctakes typesystem may
  override our custom one rather than merging with it. If you set the scope to provided, make sure you add ctakes to your classpath in intellij
  so it can find the ctakes binaries. See the second informative note below.
- Install ctakes. Follow the [user install guide](https://cwiki.apache.org/confluence/display/CTAKES/cTAKES+4.0+User+Install+Guide#cTAKES4.0UserInstallGuide-ProcessdocumentsusingcTAKES).
Make sure you set CTAKES_HOME to the installation directory. Also, make sure you install the separately bundled resources to CTAKES_HOME.

**Informative Note**: cTAKES depends on uimaFIT. This is why you will see the uimaFIT jar in CTAKES_HOME/lib. However, you do not need to explicitly list
  it as a dependency. Maven will automatically download cTAKES and all of its dependencies for you. Also, if you did decide to bring in uimaFIT, you would
  have to use version 2.x.x. cTAKES will not work with uimaFIT version 3.x.x.

**Informative Note**: You can add cTAKES to your classpath in intellij rather than bring into your local maven repository. This is necessary if you
are using ctakes from Intellij but have the ctakes scope set to provided in pom.xml.
You will notice that the runPiperFile binary in CTAKES_HOME/bin does exactly this using the -cp (classpath) argument. This file basically wraps a 
java command which sets the classpath and executes the main() method in PiperFileRunner.java. A lot of the code in this first example is taken from there.
To similarly set the classpath in intellij:
- Right-click the project name "ctakes-example" -> Open Module Settings -> click on the "+" button -> Jars or directories
- Navigate to CTAKES_HOME/lib and click "OK". If prompted to choose categories of selected files, select "Classes"
- Repeat these steps for the following other locations:
  - CTAKES_HOME/desc
  - CTAKES_HOME/resources

Your pom should now look something like this. Note that we have a few extra plugins and dependencies in our final pom that we will need later.
These will be explained later. You can choose to exclude them for now if you wish.
<details>
<summary>pom.xml</summary>
<p>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>org.example</groupId>
    <artifactId>ctakes-example</artifactId>
    <version>1.0</version>
    <properties>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>
    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <configuration>
                    <source>8</source>
                    <target>8</target>
                </configuration>
            </plugin>

            <!-- jcasgen -->
            <plugin>
                <groupId>org.apache.uima</groupId>
                <artifactId>jcasgen-maven-plugin</artifactId>
                <version>2.9.0</version>  <!-- change this to the latest version -->
                <executions>
                    <execution>
                        <goals><goal>generate</goal></goals>  <!-- this is the only goal -->
                        <!-- runs in phase process-resources by default -->
                        <configuration>

                            <!-- REQUIRED -->
                            <typeSystemIncludes>
                                <!-- one or more ant-like file patterns
                                     identifying top level descriptors -->
                                <typeSystemInclude>src/main/resources/tutorial/TypeSystem.xml
                                </typeSystemInclude>
                            </typeSystemIncludes>

                            <!-- OPTIONAL -->
                            <!-- a sequence of ant-like file patterns
                                 to exclude from the above include list -->
                            <typeSystemExcludes>
                            </typeSystemExcludes>

                            <!-- OPTIONAL -->
                            <!-- where the generated files go -->
                            <!-- default value:
                                 ${project.build.directory}/generated-sources/jcasgen" -->
                            <outputDirectory>
                            </outputDirectory>

                            <!-- true or false, default = false -->
                            <!-- if true, then although the complete merged type system
                                 will be created internally, only those types whose
                                 definition is contained within this maven project will be
                                 generated.  The others will be presumed to be
                                 available via other projects. -->
                            <!-- OPTIONAL -->
                            <limitToProject>false</limitToProject>
                        </configuration>
                    </execution>
                </executions>
            </plugin>

            <!-- Package all jars together -->
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-shade-plugin</artifactId>
                <version>3.2.4</version>
                <executions>
                    <execution>
                        <phase>package</phase>
                        <goals>
                            <goal>shade</goal>
                        </goals>
                        <configuration>
                            <filters>
                                <filter>
                                    <artifact>*:*</artifact>
                                    <excludes>
                                        <exclude>META-INF/*.SF</exclude>
                                        <exclude>META-INF/*.DSA</exclude>
                                        <exclude>META-INF/*.RSA</exclude>
                                    </excludes>
                                </filter>
                            </filters>
                            <transformers>
                                <transformer implementation="org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
                                    <manifestEntries>
                                        <Main-Class>tutorial.CreateAEDescriptorMain</Main-Class>
                                    </manifestEntries>
                                </transformer>
                            </transformers>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>

    <dependencies>
        <dependency>
            <groupId>com.opencsv</groupId>
            <artifactId>opencsv</artifactId>
            <version>5.3</version>
        </dependency>
        <dependency>
            <groupId>org.apache.ctakes</groupId>
            <artifactId>ctakes-coreference</artifactId>
            <version>4.0.0.1</version>
            <!-- Exclude dependency from shaded jar if you want since CTAKES_HOME/lib already has this -->
            <!--<scope>provided</scope>-->
        </dependency>
    </dependencies>

</project>
```
</p>
</details>

To actually download the dependencies, click the refresh button on the [Maven Tool Window](https://www.jetbrains.com/help/idea/maven-projects-tool-window.html)

[Download cTAKES source](https://cwiki.apache.org/confluence/display/CTAKES/cTAKES+4.0+Developer+Install+Guide) (optional)
- You do not actually need the cTAKES source to develop new UIMA components for cTAKES, but it can be useful for reference
- Look in ctakes-core for the source of most of the ctakes UIMA components
- I recommend using the intellij install guide, not eclipse

## Run the Default Clinical Pipeline
In cTAKES, we usually use piper files to define our NLP pipeline. To see how this works, let's just do a quick run of 
the default clinical pipeline from within intellij.

First, lets create an input directory with some test clinical notes and an output directory where cTAKES can
write the results. A good convention to follow would be:
```
root/
  notes/
    patient-1/
      note-1.txt
      note-2.txt
      ...
    patient-2/
      note-1.txt
      note-2.txt
    ...
  annotations/
```
The 'notes' directory is your input directory with the notes for each patient. Note that we also created a directory within 'notes' 
for each patient. This is not required, but I decided to do it this way just to show you that cTAKES can handle it. The cTAKES FileTreeXmiWriter CC will 
write the annotations for each note to an output directory, 'annotations' in this structure. It will have the same structure as the notes directory,
but will have xmi files rather than txt files that contain the annotations in an xmi format. 

For our example, lets just do two patients with one note each to keep things simple. Let's create our notes using the above convention in
ctakes-example/references/default-clinical-pipeline. 

**note-1.txt for patient 1**:
```
The patient says they took 325 mg aspirin for knee pain.
```
**note-1.txt for patient 2**:
```
Patient is doing fine but probably taking too many fictional drugs. Cholesterol is acceptable. Heartrate is elevated.
```

### Create Main Executable for Default Clinical Pipeline
Now let's create a DefaultClinicalPipelineMain.java class to serve as your entry point into the program.
**Note**: You must have set the classpath in intellij to the rest of cTAKES in order for you to be able to run
this from intellij, as mentioned above. 
- right-click on src/main/java -> New -> package and call it "tutorial"
- right-click on the tutorial package -> New -> Java class and call it "DefaultClinicalPipelineMain"
- Copy the following content:

<details>
<summary>DefaultClinicalPipelineMain.java</summary>
<p>

```java
package tutorial;

import org.apache.ctakes.core.config.ConfigParameterConstants;
import org.apache.ctakes.core.pipeline.PipelineBuilder;
import org.apache.ctakes.core.pipeline.PiperFileReader;
import org.apache.ctakes.dictionary.lookup2.util.UmlsUserApprover;

public class DefaultClinicalPipelineMain {
    // CHANGE THESE VALUES FOR YOUR ENVIRONMENT!!!
    public static final String PIPER_FILE = System.getenv("CTAKES_HOME") + "/resources/org/apache/ctakes/clinical/pipeline/DefaultFastPipeline.piper";
    public static final String INPUT_DIR = "references/default-clinical-pipeline/notes/";
    public static final String OUTPUT_DIR = "references/default-clinical-pipeline/annotations/";
    public static final String UMLS_KEY = Util.getProperty("umls.key");

    public static void main(String[] args) throws Exception {
        PiperFileReader piperReader = new PiperFileReader();
        PipelineBuilder builder = piperReader.getBuilder();

        // Set the parameters. You could alternatively set these in the piper file using the "set" command.
        builder.set(UmlsUserApprover.KEY_PARAM, UMLS_KEY);
        builder.set(ConfigParameterConstants.PARAM_INPUTDIR, INPUT_DIR);
        builder.set(ConfigParameterConstants.PARAM_OUTPUTDIR, OUTPUT_DIR);
        // Optional: Use a custom dictionary that you created using CTAKES_HOME/bin/runDictionaryCreator
        //builder.set(ConfigParameterConstants.PARAM_LOOKUP_XML, "path/to/lookup/xml");

        // Add the default CR and CC
        builder.readFiles(INPUT_DIR);
        builder.writeXMIs(OUTPUT_DIR);

        // Load the piper file line by line
        piperReader.loadPipelineFile(PIPER_FILE);

        builder.run();
    }
}

```
</p>
</details>
Now you should be able to right-click your Main.java file and select "Run" or "Debug" if you want to step through it. This will run the default clinical pipeline
on your notes right from intellij using the notes from INPUT_DIR and writing the output to OUTPUT_DIR. 

A few interesting notes:
- You will notice the DefaultFastPipeline.piper does not specify a CR. A CR is mandatory so, since it is not specified in the .piper file,
we had to add it by calling builder.readFiles(INPUT_DIR). This is basically the same thing as adding "reader FileTreeReader InputDirectory=C:/path/to/input/dir" as
the first line in the piper file. If you did that, then you wouldn't need to call readFiles().
- DefaultFastPipeline.piper also does not have a CC. A CC is not actually mandatory so failing to add one will not cause an error. However, that would be pretty pointless, so we
added it using builder.writeXMIs(OUTPUT_DIR). This is basically the same thing as adding "add FileTreeXmiWriter OutputDirectory=C:/path/to/output/dir" as the
last line in the file. If you did that, then you wouldn't need to call writeXMIs(). 
- You will notice we are setting the InputDirectory and OutputDirectory parameters. These are configuration parameters for the FileTreeReader and FileTreeWriter.
It is necessary set these programmatically since we do not have lines in the .piper file for the CR and CC, as described above. 
I think the calls to readFiles() and writeXMIs() do set these implicitly, but we will do it explicitly for demonstration and clarity.
- This is basically a simplified version of PiperFileRunner.java in the cTAKES source code. runPiperFile.bat is just a batch file that wraps a java 
command that executes the main() in that class and sets the classpath accordingly.
- Calling builder.set() is basically the same as using **set** in the piper file. 
So you could remove the calles to set() (except the the one where you set the PARAM_PIPER) with the equilivant piper commands at the top of your piper file:
```
set umlsKey=<umls-key>
set InputDirectory=<input-directory>
```
I have chosen not to do this in this case to avoid altering the piper file that came with cTAKES and for demonstration purposes. If you were
using one of the CTAKES_HOME/bin binaries like runClinicalPipeline or runPiperFile, you could alternatively specify the key using the --key
option.

### Use a Custom Dictionary (optional)
If you want to use your own custom dictionary that you created by running CTAKES_HOME/bin/runDictionaryCreator, you could uncomment the line
and specify the path to your dictionary.xml file. Otherwise, the default snomed/rxnorm dictionary will be used. The path should look something like
org/apache/ctakes/dictionary/lookup/fast/my-custom-lookup.xml. Note that this path is relative to CTAKES_HOME/resources. 

To create a custom dictionary, see the documentation [here](https://cwiki.apache.org/confluence/display/CTAKES/Dictionary+Creator+GUI). Alternatively,
you can watch the video [here](https://www.youtube.com/watch?v=4aOnafv-NQs&ab_channel=MatthewVita)

After you do that, you can uncomment the line where we set the lookup path programatically and put in the path to your dictionary. You could also
put this line at the start of your piper file
```
set LookupXml=org/apache/ctakes/dictionary/lookup/fast/my-custom-lookup.xml
```
or you could use the -l parameter option when running the runPiperFile or runClinicalPipeline binaries in CTAKES_HOME/bin

### Interpreting XMI Output from the Default Clinical Pipeline
Let's look at the output file for note for patient 1. This should be located in ctakes-example/references/default-clinical-pipeline/annotations/patient-1/note-1.txt.xmi
It should look something like this:
<details>
<summary>note-1.txt.xmi for patient 1</summary>
<p>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<xmi:XMI xmlns:xmi="http://www.omg.org/XMI" xmlns:util="http:///org/apache/ctakes/typesystem/type/util.ecore" xmlns:tcas="http:///uima/tcas.ecore" xmlns:cas="http:///uima/cas.ecore" xmlns:type10="http:///org/cleartk/syntax/constituent/type.ecore" xmlns:ne="http:///org/cleartk/type/ne.ecore" xmlns:textsem="http:///org/apache/ctakes/typesystem/type/textsem.ecore" xmlns:types2="http:///org/apache/ctakes/assertion/zoner/types.ecore" xmlns:type6="http:///org/apache/ctakes/smokingstatus/i2b2/type.ecore" xmlns:refsem="http:///org/apache/ctakes/typesystem/type/refsem.ecore" xmlns:type11="http:///org/cleartk/syntax/dependency/type.ecore" xmlns:type="http:///de/tudarmstadt/ukp/dkpro/core/api/metadata/type.ecore" xmlns:type14="http:///org/cleartk/util/type.ecore" xmlns:assertion="http:///org/apache/ctakes/typesystem/type/temporary/assertion.ecore" xmlns:type8="http:///org/cleartk/score/type.ecore" xmlns:syntax="http:///org/apache/ctakes/typesystem/type/syntax.ecore" xmlns:type9="http:///org/cleartk/srl/type.ecore" xmlns:type2="http:///org/apache/ctakes/constituency/parser/uima/type.ecore" xmlns:types="http:///org/apache/ctakes/assertion/medfacts/types.ecore" xmlns:type7="http:///org/apache/ctakes/smokingstatus/type.ecore" xmlns:relation="http:///org/apache/ctakes/typesystem/type/relation.ecore" xmlns:type12="http:///org/cleartk/timeml/type.ecore" xmlns:type5="http:///org/apache/ctakes/sideeffect/type.ecore" xmlns:type15="http:///org/cleartk/ne/type.ecore" xmlns:type13="http:///org/cleartk/token/type.ecore" xmlns:structured="http:///org/apache/ctakes/typesystem/type/structured.ecore" xmlns:textspan="http:///org/apache/ctakes/typesystem/type/textspan.ecore" xmlns:libsvm="http:///org/apache/ctakes/smokingstatus/type/libsvm.ecore" xmlns:type3="http:///org/apache/ctakes/coreference/type.ecore" xmlns:type4="http:///org/apache/ctakes/drugner/type.ecore" xmi:version="2.0">
  <cas:NULL xmi:id="0"/>
  <tcas:DocumentAnnotation xmi:id="8" sofa="1" begin="0" end="56" language="x-unspecified"/>
  <structured:DocumentID xmi:id="13" documentID="patient-1-1"/>
  <structured:DocumentIdPrefix xmi:id="15" documentIdPrefix=""/>
  <structured:DocumentPath xmi:id="17" documentPath="C:\root\vdt\icapa\nlp\apache-ctakes-4.0.0\testdata\notes\100\patient-1-1.txt"/>
  <textspan:Segment xmi:id="19" sofa="1" begin="0" end="56" id="SIMPLE_SEGMENT"/>
  <textspan:Sentence xmi:id="25" sofa="1" begin="0" end="56" sentenceNumber="0"/>
  <syntax:WordToken xmi:id="31" sofa="1" begin="0" end="3" tokenNumber="0" partOfSpeech="DT" capitalization="1" numPosition="0"/>
  <syntax:WordToken xmi:id="43" sofa="1" begin="4" end="11" tokenNumber="1" partOfSpeech="NN" capitalization="0" numPosition="0"/>
  <syntax:WordToken xmi:id="55" sofa="1" begin="12" end="16" tokenNumber="2" partOfSpeech="VBZ" capitalization="0" numPosition="0"/>
  <syntax:WordToken xmi:id="67" sofa="1" begin="17" end="21" tokenNumber="3" partOfSpeech="PRP" capitalization="0" numPosition="0"/>
  <syntax:WordToken xmi:id="79" sofa="1" begin="22" end="26" tokenNumber="4" partOfSpeech="VBD" capitalization="0" numPosition="0"/>
  <syntax:WordToken xmi:id="100" sofa="1" begin="31" end="33" tokenNumber="6" partOfSpeech="NNS" capitalization="0" numPosition="0"/>
  <syntax:WordToken xmi:id="112" sofa="1" begin="34" end="41" tokenNumber="7" partOfSpeech="NN" capitalization="0" numPosition="0"/>
  <syntax:WordToken xmi:id="124" sofa="1" begin="42" end="45" tokenNumber="8" partOfSpeech="IN" capitalization="0" numPosition="0"/>
  <syntax:WordToken xmi:id="136" sofa="1" begin="46" end="50" tokenNumber="9" partOfSpeech="NN" capitalization="0" numPosition="0"/>
  <syntax:WordToken xmi:id="148" sofa="1" begin="51" end="55" tokenNumber="10" partOfSpeech="NN" capitalization="0" numPosition="0"/>
  <syntax:NumToken xmi:id="91" sofa="1" begin="27" end="30" tokenNumber="5" partOfSpeech="CD" numType="1"/>
  <syntax:PunctuationToken xmi:id="160" sofa="1" begin="55" end="56" tokenNumber="11" partOfSpeech="."/>
  <textsem:MeasurementAnnotation xmi:id="168" sofa="1" begin="27" end="33" id="0" typeID="0" discoveryTechnique="0" confidence="0.0" polarity="0" uncertainty="0" conditional="false" generic="false" historyOf="0"/>
  <syntax:Chunk xmi:id="186" sofa="1" begin="0" end="11" chunkType="NP"/>
  <syntax:Chunk xmi:id="191" sofa="1" begin="12" end="16" chunkType="VP"/>
  <syntax:Chunk xmi:id="196" sofa="1" begin="17" end="21" chunkType="NP"/>
  <syntax:Chunk xmi:id="201" sofa="1" begin="22" end="26" chunkType="VP"/>
  <syntax:Chunk xmi:id="206" sofa="1" begin="27" end="41" chunkType="NP"/>
  <syntax:Chunk xmi:id="211" sofa="1" begin="34" end="55" chunkType="NP"/>
  <syntax:Chunk xmi:id="216" sofa="1" begin="42" end="45" chunkType="PP"/>
  <syntax:Chunk xmi:id="221" sofa="1" begin="46" end="55" chunkType="NP"/>
  <textsem:MedicationMention xmi:id="294" sofa="1" begin="34" end="41" id="0" ontologyConceptArr="256 226 276 246 266 236" typeID="1" discoveryTechnique="1" confidence="0.0" polarity="1" uncertainty="0" conditional="false" generic="false" subject="patient" historyOf="0"/>
  <textsem:SignSymptomMention xmi:id="337" sofa="1" begin="46" end="55" id="0" ontologyConceptArr="324" typeID="3" discoveryTechnique="1" confidence="0.0" polarity="1" uncertainty="0" conditional="false" generic="false" subject="patient" historyOf="0"/>
  <textsem:SignSymptomMention xmi:id="380" sofa="1" begin="51" end="55" id="0" ontologyConceptArr="367" typeID="3" discoveryTechnique="1" confidence="0.0" polarity="1" uncertainty="0" conditional="false" generic="false" subject="patient" historyOf="0"/>
  <textsem:ProcedureMention xmi:id="423" sofa="1" begin="46" end="50" id="0" ontologyConceptArr="410" typeID="5" discoveryTechnique="1" confidence="0.0" polarity="1" uncertainty="0" conditional="false" generic="false" subject="patient" historyOf="0"/>
  <textsem:AnatomicalSiteMention xmi:id="464" sofa="1" begin="46" end="50" id="0" ontologyConceptArr="451" typeID="6" discoveryTechnique="1" confidence="0.0" polarity="1" uncertainty="0" conditional="false" generic="false" subject="patient" historyOf="0"/>
  <syntax:ConllDependencyNode xmi:id="485" sofa="1" begin="0" end="56" id="0"/>
  <syntax:ConllDependencyNode xmi:id="499" sofa="1" begin="0" end="3" id="1" form="The" lemma="the" cpostag="DT" postag="DT" feats="_" head="513" deprel="det" pdeprel="_"/>
  <syntax:ConllDependencyNode xmi:id="513" sofa="1" begin="4" end="11" id="2" form="patient" lemma="patient" cpostag="NN" postag="NN" feats="_" head="527" deprel="nsubj" pdeprel="_"/>
  <syntax:ConllDependencyNode xmi:id="527" sofa="1" begin="12" end="16" id="3" form="says" lemma="say" cpostag="VBZ" postag="VBZ" feats="_" head="485" deprel="root" pdeprel="_"/>
  <syntax:ConllDependencyNode xmi:id="541" sofa="1" begin="17" end="21" id="4" form="they" lemma="they" cpostag="PRP" postag="PRP" feats="_" head="555" deprel="nsubj" pdeprel="_"/>
  <syntax:ConllDependencyNode xmi:id="555" sofa="1" begin="22" end="26" id="5" form="took" lemma="take" cpostag="VBD" postag="VBD" feats="_" head="527" deprel="ccomp" pdeprel="_"/>
  <syntax:ConllDependencyNode xmi:id="569" sofa="1" begin="27" end="30" id="6" form="325" lemma="0" cpostag="CD" postag="CD" feats="_" head="583" deprel="num" pdeprel="_"/>
  <syntax:ConllDependencyNode xmi:id="583" sofa="1" begin="31" end="33" id="7" form="mg" lemma="mg" cpostag="NNS" postag="NNS" feats="_" head="555" deprel="dobj" pdeprel="_"/>
  <syntax:ConllDependencyNode xmi:id="597" sofa="1" begin="34" end="41" id="8" form="aspirin" lemma="aspirin" cpostag="NN" postag="NN" feats="_" head="555" deprel="npadvmod" pdeprel="_"/>
  <syntax:ConllDependencyNode xmi:id="611" sofa="1" begin="42" end="45" id="9" form="for" lemma="for" cpostag="IN" postag="IN" feats="_" head="555" deprel="prep" pdeprel="_"/>
  <syntax:ConllDependencyNode xmi:id="625" sofa="1" begin="46" end="50" id="10" form="knee" lemma="knee" cpostag="NN" postag="NN" feats="_" head="639" deprel="nn" pdeprel="_"/>
  <syntax:ConllDependencyNode xmi:id="639" sofa="1" begin="51" end="55" id="11" form="pain" lemma="pain" cpostag="NN" postag="NN" feats="_" head="611" deprel="pobj" pdeprel="_"/>
  <syntax:ConllDependencyNode xmi:id="653" sofa="1" begin="55" end="56" id="12" form="." lemma="." cpostag="." postag="." feats="_" head="527" deprel="punct" pdeprel="_"/>
  <textsem:Predicate xmi:id="667" sofa="1" begin="12" end="16" relations="770 780" frameSet="say.01"/>
  <textsem:Predicate xmi:id="674" sofa="1" begin="22" end="26" relations="717 727 737 747" frameSet="take.01"/>
  <textsem:SemanticArgument xmi:id="681" sofa="1" begin="4" end="11" relation="770" label="A0"/>
  <textsem:SemanticArgument xmi:id="687" sofa="1" begin="17" end="21" relation="717" label="A0"/>
  <textsem:SemanticArgument xmi:id="693" sofa="1" begin="22" end="26" relation="780" label="A1"/>
  <textsem:SemanticArgument xmi:id="699" sofa="1" begin="31" end="33" relation="727" label="A1"/>
  <textsem:SemanticArgument xmi:id="705" sofa="1" begin="34" end="41" relation="737" label="AM-TMP"/>
  <textsem:SemanticArgument xmi:id="711" sofa="1" begin="42" end="45" relation="747" label="AM-PRP"/>
  <textsem:SemanticRoleRelation xmi:id="717" id="0" category="A0" discoveryTechnique="0" confidence="0.0" polarity="0" uncertainty="0" conditional="false" predicate="674" argument="687"/>
  <textsem:SemanticRoleRelation xmi:id="727" id="0" category="A1" discoveryTechnique="0" confidence="0.0" polarity="0" uncertainty="0" conditional="false" predicate="674" argument="699"/>
  <textsem:SemanticRoleRelation xmi:id="737" id="0" category="AM-TMP" discoveryTechnique="0" confidence="0.0" polarity="0" uncertainty="0" conditional="false" predicate="674" argument="705"/>
  <textsem:SemanticRoleRelation xmi:id="747" id="0" category="AM-PRP" discoveryTechnique="0" confidence="0.0" polarity="0" uncertainty="0" conditional="false" predicate="674" argument="711"/>
  <textsem:SemanticRoleRelation xmi:id="770" id="0" category="A0" discoveryTechnique="0" confidence="0.0" polarity="0" uncertainty="0" conditional="false" predicate="667" argument="681"/>
  <textsem:SemanticRoleRelation xmi:id="780" id="0" category="A1" discoveryTechnique="0" confidence="0.0" polarity="0" uncertainty="0" conditional="false" predicate="667" argument="693"/>
  <cas:NonEmptyFSList xmi:id="757" head="717" tail="760"/>
  <cas:NonEmptyFSList xmi:id="760" head="727" tail="763"/>
  <cas:NonEmptyFSList xmi:id="763" head="737" tail="766"/>
  <cas:NonEmptyFSList xmi:id="766" head="747" tail="769"/>
  <cas:NonEmptyFSList xmi:id="790" head="770" tail="793"/>
  <cas:NonEmptyFSList xmi:id="793" head="780" tail="796"/>
  <cas:Sofa xmi:id="1" sofaNum="1" sofaID="_InitialView" mimeType="text" sofaString="The patient says they took 325 mg aspirin for knee pain."/>
  <refsem:UmlsConcept xmi:id="256" codingScheme="RXNORM" code="1191" score="0.0" disambiguated="false" cui="C0004057" tui="T121" preferredText="Aspirin"/>
  <refsem:UmlsConcept xmi:id="226" codingScheme="RXNORM" code="1191" score="0.0" disambiguated="false" cui="C0004057" tui="T109" preferredText="Aspirin"/>
  <refsem:UmlsConcept xmi:id="276" codingScheme="SNOMEDCT_US" code="7947003" score="0.0" disambiguated="false" cui="C0004057" tui="T121" preferredText="Aspirin"/>
  <refsem:UmlsConcept xmi:id="246" codingScheme="SNOMEDCT_US" code="7947003" score="0.0" disambiguated="false" cui="C0004057" tui="T109" preferredText="Aspirin"/>
  <refsem:UmlsConcept xmi:id="266" codingScheme="SNOMEDCT_US" code="387458008" score="0.0" disambiguated="false" cui="C0004057" tui="T121" preferredText="Aspirin"/>
  <refsem:UmlsConcept xmi:id="236" codingScheme="SNOMEDCT_US" code="387458008" score="0.0" disambiguated="false" cui="C0004057" tui="T109" preferredText="Aspirin"/>
  <refsem:UmlsConcept xmi:id="324" codingScheme="SNOMEDCT_US" code="30989003" score="0.0" disambiguated="false" cui="C0231749" tui="T033" preferredText="Knee pain"/>
  <refsem:UmlsConcept xmi:id="367" codingScheme="SNOMEDCT_US" code="22253000" score="0.0" disambiguated="false" cui="C0030193" tui="T184" preferredText="Pain"/>
  <refsem:UmlsConcept xmi:id="410" codingScheme="SNOMEDCT_US" code="284401004" score="0.0" disambiguated="false" cui="C0562271" tui="T060" preferredText="Joint Examination, Knee"/>
  <refsem:UmlsConcept xmi:id="451" codingScheme="SNOMEDCT_US" code="304679005" score="0.0" disambiguated="false" cui="C0022742" tui="T023" preferredText="Knee"/>
  <cas:EmptyFSList xmi:id="769"/>
  <cas:EmptyFSList xmi:id="796"/>
  <cas:View sofa="1" members="8 13 15 17 19 25 31 43 55 67 79 100 112 124 136 148 91 160 168 186 191 196 201 206 211 216 221 294 337 380 423 464 485 499 513 527 541 555 569 583 597 611 625 639 653 667 674 681 687 693 699 705 711 717 727 737 747 770 780 757 760 763 766 790 793"/>
</xmi:XMI>
```
</p>
</details>

That is not very helpful but let's try to understand what just happened. Let's walk through the full pipeline. Here is a visual showing
the full pipeline defined by DefaultFastPipeline.piper:
![](images/default-fast-pipeline.png)

#### Review of UIMA Pipelines

Recall that we added the FileTreeReader CR to the beginning of the pipeline programatically. We also added the FileTreeXmiWriter CC to the end of
the pipeline programitically. In between are a series of Analysis Engines (AEs) that are added with the 'add' keyword. In short, our pipeline looks 
something like this: CR reads document -> AEs processes document -> CCs writes results. Note there is ONE CR and it is MANDATORY but there can be 
MANY AEs and CCs.

CRs, AEs, and CCs are **UIMA components** that define our NLP pipeline. They are implemented as java classes and you will understand them more
concretely later when we implement our own. But for now it is sufficient to understand that, for each document, a data structure
(also implemented as a java class) called the **Common Analysis Structure (CAS)** is passed down through the pipeline. 
It starts out empty and then the CR sets the document text and then it gets populated with **UIMA types** (also java classes) 
by the components. Thus, the order of your pipeline matters because components later in the pipeline can go into the CAS 
and analyze the types that were put into it by previous components. In psuedocode, the process looks something like this:
```
instantiate empty CAS
while the CR says there are still documents to process:
  - CR sets the document text for the CAS and optionally adds types
  - AEs optionally add types to CAS
  - CCs optionally add types to CAS and serializes it somehow to an output location
  - empty the cas for the next document (this is done automatically by the UIMA framework)
```

**Interesting Note**: Notice that the CAS is merely emptied at the end of the document, not reinstantiated. Creating the CAS is expensive so 
it would be inefficient to create a separate one for each document. You shouldn't have to worry about this though since it is handled by
the **UIMA Framework**.

So, in our case, The FileTreeReader CR sets the document text in the CAS, the subsequent AEs add types to it, and the FileTreeXmiWriter CC serializes the
CAS to an XMI string and writes it to a file. So the XMI file above represents the state of the CAS after the note has been fully processed by
the UIMA components in the default clinical pipeline.

#### The TypeSystem Types in the XMI Tags
By examining the XMI, we can see the types that were added to the CAS. Each tag represents one of the types defined in the cTAKES 
**type system** (the type system is part of the UIMA framework and cTAKES simply is one implementation of it), which you can find in
```
CTAKES_HOME\resources\org\apache\ctakes\typesystem\types\TypeSystem.xml
```
Each type added to the CAS MUST be in this file or some other TypeSystem.xml file(s) that get merged with it (we will go over how to do that later).
But most of the cTAKES types are in the above TypeSystem.xml file.
TypeSystem files define the types and the corresponding java classes that are implemented in one of the cTAKES
jars. You can usually just google the name of the java class representing the type to find a definition of it and its attributes. If not,
you can look in the TypeSystem.xml file or you may need to dig through the source code. A few notes about the type system:
- ALL types implement [**FeatureStructure**](https://uima.apache.org/d/uimaj-current/apidocs/org/apache/uima/cas/FeatureStructure.html), 
including [**TOP**](https://uima.apache.org/d/uimaj-current/apidocs/org/apache/uima/jcas/cas/TOP.html), which all types in (at least in cTAKES) extend. 
The important thing to understand is that all types are FeatureStructures. 
- Generally, all properties of a type are one of the following:
  - a UIMA primitive type such as an uima.cas.Integer, uima.cas.Float, or uima.cas.String
  - a FeatureStructure
  - an [FSArray](https://uima.apache.org/d/uimaj-current/apidocs/org/apache/uima/jcas/cas/FSArray.html) of one of the above

Let's look at the tag with xmi:id 294 in our example. The xmi:id is the unique **address** for a particular annotation type in the CAS. 
```
<textsem:MedicationMention xmi:id="294" sofa="1" begin="34" end="41" id="0" ontologyConceptArr="256 226 276 246 266 236" typeID="1" discoveryTechnique="1" confidence="0.0" polarity="1" uncertainty="0" conditional="false" generic="false" subject="patient" historyOf="0"/>
```
This particular tag represents a MedicationMention type. The MedicationMention inherits attributes from other types such as IdentifiedAnnotation.
begin and end specify the begin and end index (34 and 41 respectively) of the annotation. So, if you go into the text file and extract the 
text between characters 34 and 41 (inclusive with the first character starting at 0), then you will get the string "aspirin", which is indeed a
medication mention. The other attributes tell us that the mention's subject is the patient and it is not used generically or in relation to 
the patient's history. 

You can refer to the TypeSystem.xml file for information on the other attributes, but it is worth going over 
ontologyConceptArr since this is not generally explained well. The MedicationMention inherits this property from IdentifiedAnnotation. In TypeSystem.xml,
it looks like this
```
<featureDescription>
  <name>ontologyConceptArr</name>
  <description/>
  <rangeTypeName>uima.cas.FSArray</rangeTypeName>
  <elementType>org.apache.ctakes.typesystem.type.refsem.OntologyConcept</elementType>
</featureDescription>
```
Generally, the rangeTypeName is a primitave type like an int or a String, which is simple enough. But here it is an FSArray of the OntologyConcept 
FeatureStructure (recall all types are FeatureStructures). In the XMI, you will see that the ontologyConceptArr contains a space separated list of
numbers. These numbers are the xmi:id **address** of the corresponding OntologyConcept that occurs later in the file. 

Also, notice how there is cas:Sofa element. While most tags represent a type from the type system, some do not, including this one. In UIMA, SOFA
stands for **Subject of Analysis**. In our case, the SOFA is the text document. There is an attribute on this element called the sofaString, which
contains the document text, probably set by the CR.

#### Visualizing XMIs with the Annotation Viewer
You might be wondering what you do now with this XMI file. Well, you should be able to gain some knowledge of it now that you understand the
basics of how to read it. Also, you can develop other applications to parse it out for a more user-friendly experience. UIMA actually has
such an application called the annotation viewer. Here is how you do that:
- Download the latest official release of UIMA [here](https://uima.apache.org/downloads.cgi)
- Open a command prompt and execute bin/annotationViewer.bat
- For the InputDirectory, browse to the directory where the XMI file is located
- For the TypeSystem, browse to the TypeSystem.xml file for cTAKES
- Click "View"
- Double click the XMI file you want to view

Now you should see the text with all the annotations highlighted. You can select "Deselect All" and then check only "MedicationMention" to view the mention
we've been looking at. You will see "aspirin" highlighted in the text. Click that and you will see its attributes apprear in the annotations tree on the right.
It will look something like this
![](images/annotation-viewer.png)

So now you should have a pretty good understanding of an NLP pipeline in UIMA. In short, a CR reads documents in and sets the document text on the CAS
and the subsequent AEs add types to it and the CC serializes it somewhere. 

## Create a CR
Now we will add our own custom CR to the pipeline rather than use one provided by cTAKES. Let's create a CR that reads in documents from a 
single file where each document is a line in the file. So let's create a cr directory to work with under ctakes-example/references/. 
Inside cr, create a document called documents.txt, which will contain our documents, one per line. Paste in the following content
<details>
<summary>documents.txt</summary>
<p>

```
The patient says they took 325 mg aspirin for knee pain.
The patient has traumatic brain injury and has been experiencing loss of consciousness.
```
</p>
</details>

### Create a CR Main File
We will start by creating a new file called CRMain.java in the same manner as before. Copy this into that file:

<details>
<summary>CRMain.java</summary>
<p>

```java
package tutorial;

import org.apache.ctakes.core.pipeline.PipelineBuilder;
import org.apache.ctakes.core.pipeline.PiperFileReader;
import org.apache.ctakes.dictionary.lookup2.util.UmlsUserApprover;

public class CRMain {
    // CHANGE THESE VALUE TO MATCH YOUR ENVIRONMENT!!!
    public static final String PIPER_FILE = "references/cr/cr.piper";
    public static final String UMLS_KEY = Util.getProperty("umls.key");

    public static void main(String[] args) throws Exception {
        PiperFileReader piperReader = new PiperFileReader();
        PipelineBuilder builder = piperReader.getBuilder();

        // Set the parameters. You could alternatively set these in the piper file using the "set" command.
        builder.set(UmlsUserApprover.KEY_PARAM, UMLS_KEY);
        // Optional: Use a custom dictionary that you created using CTAKES_HOME/bin/runDictionaryCreator
        //builder.set(ConfigParameterConstants.PARAM_LOOKUP_XML, "path/to/lookup/xml");

        // Load the piper file line by line
        piperReader.loadPipelineFile(PIPER_FILE);

        builder.run();
    }
}
```
</p>
</details>

Note that we remove the INPUT_DIR and the portion of the code that added the CR. We will be defining our own CR and setting its
parameters within the piper file instead. We will do the same for the xmi writer.
Let's do that now. 

### Create a Piper File that uses our Custom CR
We will use our own CR as the reader, load the default clinical
pipeline piper file, and then specify the FileXmiWriter within the piper file this time. Put this file in ctakes-example/references/cr/
<details>
<summary>cr.piper</summary>
<p>

```
// Our custom CR
reader tutorial.LineReader InputFile=references/cr/documents.txt

// Default Clinical Pipeline
load ./resources/org/apache/ctakes/clinical/pipeline/DefaultFastPipeline.piper

// FileTreeXmiWriter provided by cTAKES
add org.apache.ctakes.core.cc.FileTreeXmiWriter OutputDirectory=references/cr/annotations
```
</p>
</details>

### Create The Line Reader CR
We have not created our LineReader CR yet so let's do that. Create a LineReader.java file in the tutorial package and
paste in the code from the LineReader.java file in the source code.
<details>
<summary>LineReader.java</summary>
<p>

```java
package tutorial;

import org.apache.ctakes.typesystem.type.structured.DocumentID;
import org.apache.log4j.Logger;
import org.apache.uima.UimaContext;
import org.apache.uima.collection.CollectionException;
import org.apache.uima.fit.component.JCasCollectionReader_ImplBase;
import org.apache.uima.fit.descriptor.ConfigurationParameter;
import org.apache.uima.fit.util.JCasUtil;
import org.apache.uima.jcas.JCas;
import org.apache.uima.resource.ResourceInitializationException;
import org.apache.uima.util.Progress;
import org.apache.uima.util.ProgressImpl;

import java.io.BufferedReader;
import java.io.FileInputStream;
import java.io.IOException;
import java.io.InputStreamReader;


/**
 * This is a collection reader so we are extending JCasCollectionReader_ImplBase
 * */
public class LineReader extends JCasCollectionReader_ImplBase {
    public static final Logger LOGGER = Logger.getLogger(LineReader.class.getName());

    // Use UIMA-FIT to specify ConfigurationParameters. You can set these values by name in the piper file.
    // If mandatory, the user must set it. Otherwise, the defaultValue will be used.
    public static final String PARAM_INPUT_FILE = "InputFile";
    @ConfigurationParameter(
        name = PARAM_INPUT_FILE,
        description = "The path to the input file containing the documents",
        mandatory = true,
        defaultValue = "*"
    )
    private String _inputFile;

    // The reader that we will use to read in files line by line
    private BufferedReader _reader;
    // The documentText for the current document. Set in hasNext()
    private String _documentText;
    // The number of documents processed so far
    private int _nDocumentsProcessed = 0;
    // The number of documents total. Used for implementing getProgress()
    private int _nDocumentsTotal = 0;

    /**
     * By the time you hit initialize, your configuration parameters WILL be set. So _inputFile WILL have
     * the value specified in the piper file. We will use this to set our reader so we can read the
     * input file in line by line.
     * */
    @Override
    public void initialize(UimaContext context) throws ResourceInitializationException {
        super.initialize(context);
        LOGGER.info("Initializing line reader with this input file: " + _inputFile);
        try {
            FileInputStream fileInputStream = new FileInputStream(_inputFile);
            _reader = new BufferedReader(new InputStreamReader(fileInputStream));
            setNDocumentsTotal();
        } catch (IOException e) {
            LOGGER.error("Error loading file " + _inputFile, e);
        }
    }

    private void setNDocumentsTotal() {
        try {
            FileInputStream fileInputStream = new FileInputStream(_inputFile);
            BufferedReader reader = new BufferedReader(new InputStreamReader(fileInputStream));
            while (reader.readLine() != null) {
                ++_nDocumentsTotal;
            }
        } catch (Exception e) {
            LOGGER.error("Error loading file " + _inputFile, e);
        }
    }

    /**
     * This gets called AFTER initialize() and BEFORE getNext(). It returns true if there are more documents to
     * read and false otherwise. If it is about to return false then you should cleanup your resources. There is
     * a close() and destroy() method but I'm not sure they ever actually get called.
     * */
    @Override
    public boolean hasNext() throws IOException, CollectionException {
        LOGGER.info("Checking for next document");
        // Each line in our _inputFile is a separate document
        _documentText = _reader.readLine();
        // If there are no lines left to read, then we are done and hasNext returns false.
        boolean result = _documentText != null;

        if (!result) {
            LOGGER.info("No more documents left, cleaning up now");
            // Clean up if no more documents left to process
            _reader.close();
        } else {
            LOGGER.info("Found more documents in file, continuing to process");
        }

        return result;
    }

    /**
     * This gets called AFTER hasNext() returns TRUE. The UIMA framework will provide you with the jCas and you
     * can do whatever you want with it here. In a CR, you mainly want to
     *  - set the document text
     *  - add a DocumentID annotation
     * */
    @Override
    public void getNext(JCas jCas) {
        ++_nDocumentsProcessed; // Increment number of documents we have processed so far
        LOGGER.info("Processing document number " + _nDocumentsProcessed);
        jCas.setDocumentText(_documentText);
        addDocumentIdAnnotation(jCas);
    }

    private void addDocumentIdAnnotation(JCas jCas) {
        // We are just going to use the current document number as the document Id

        // Instantiate the DocumentID type. This is one of the FeatureStructures defined in the cTAKES type system
        DocumentID documentId = new DocumentID(jCas);
        // Set its properties
        documentId.setDocumentID(String.valueOf(_nDocumentsProcessed));
        // DO NOT forget to add it to the indexes. This makes it retrievable from other UIMA components later in
        // the pipeline. For example, you could call JCasUtil.select(jCas, DocumentID.class) from a subsequent
        // component and get this DocumentID. So you will usually want to addToIndexes. The exception is when
        // you have a type that contains another type.
        //
        // For example, a MedicationMention can have an array of UmlsConcepts and you may only want the
        // MedicationMention to be retrievable using JCasUtil.select(jCas, MedicationMention.class). In this case,
        // you would add the MedicationMention to the index but not the UmlsConcepts. So this would mean that
        // JCasUtil.select(jCas, MedicationMention.class) would get you a collection of MedicationMentions. But
        // JCasUtil.select(jCas, UmlsConcept.class) wouldn't get you anything since they were not added to the index.
        // If you wanted those UmlsConcepts, you would have to get the MedicationMentions and get the UmlsConcepts
        // from them instead.
        documentId.addToIndexes();
    }

    // I usually just ignore this, but I've implemented it for illustration It is used to track the percent of
    // documents you have completed, probably used in UIMA tools that show a progress bar or something.
    // See https://uima.apache.org/d/uimaj-current/tutorials_and_users_guides.html#ugr.tug.cpe.collection_reader.developing
    @Override
    public Progress[] getProgress() {
        // This is how I would normally just ignore it
        //return new Progress[0];
        return new Progress[] {
            new ProgressImpl(_nDocumentsProcessed, _nDocumentsTotal, Progress.ENTITIES)
        };
    }

    // I'm not sure if this or destroy() actually ever get called. If I set a breakpoint and run, it never hits it.
    // So I just put all cleanup logic in hasNext() if it is about to right before it returns false.
    @Override
    public void close() throws IOException {
        super.close();
    }
}

```
</p>
</details>

Check the comments and code for a detailed description of everything. To summaraize the key takeaways:
- A CR should extend JCasCollectionReader_ImplBase
- Specify ConfigurationParameters if necessary
- Implement the following methods
  - initialize(): Called once when the CR is first created
  - hasNext(): Called after initialize() and before readNext(). Returns true if there are more documents to process.
  You should clean up resources here before returning false.
  - getNext(): Called after readNext() returns true. The main things you want to do here are
    - set the document text on the CAS
    - optionally add the DocumentID annotation to the CAS

Now you should be able to run this program and have the output show up in the OutputDirectory defined in the piper file
on the FileTreeXmiWriter CC provided by cTAKES. The file names should be &lt;document-id&gt;.xmi

### Log4j Logging
You will notice that we are using a LOGGER to log information and errors. 
Like most java applications, cTAKES uses Log4j to log information so it is worth getting familiar with. 
I will not give a full log4j tutorial but you can click [here](https://www.youtube.com/watch?v=-GkRuFU_sUg&t=310s&ab_channel=BrandanJones) for a 
good video tutorial. 

Usually, you should use the -Dlog4j.configuration=path/to/log4j.xml
argument to configure the logging. In the case of cTAKES, this configuration can be found in CTAKES_HOME/config/log4j.xml and you will notice
that this argument is being used in the cTAKES binaries. 
The main part of interest to you will be this section.
```xml
<root>
    <level value="INFO"/>
    <appender-ref ref="consoleAppender" />
    <!-- <appender-ref ref="fileAppender" /> -->
</root>
```

Here you can change the logging level, which determins what stuff to log (errors, info, warnings, etc.) 
and whether or not you want to persist the logs to a file or if merely displaying in the console is sufficient. 

You probably should not include a log4j configuration file in your project resources since you do not want it
to get bundled up into your jar and isn't necessary anyway. Again, it is up to the user to set the -Dlog4j.configuration argument or else
the default configuration will be used. 

### Add Unit Tests for our LineReader CR
If you want, you can add unit tests for our LineReader to ensure that, if you make changes later, it doesn't break everything.
I will just illustrate a very simple test for this class but in reality may want to be more comprehensive.

If you have not done so already, add junit to your pom
```xml
<dependency>
    <groupId>junit</groupId>
    <artifactId>junit</artifactId>
    <version>4.12</version>
    <scope>test</scope>
</dependency>
```

Now you want your src/test directory to mirror src/main. So create a tutorial package and a resources directory. Let's put
a copy of our documents.txt file in src/test/resources. We will use this for our tests.
<details>
<summary>documents.txt</summary>

<p>
```
The patient says they took 325 mg aspirin for knee pain.
The patient has traumatic brain injury and has been experiencing loss of consciousness.
```
</p>
</details>

Now create a LineReaderTests class in the src/test/tutorial package and paste the following content

<details>
<summary>LineReaderTests.java</summary>
<p>

```java
package tutorial;

import org.apache.uima.analysis_engine.AnalysisEngineDescription;
import org.apache.uima.collection.CollectionReader;
import org.apache.uima.fit.factory.CollectionReaderFactory;
import org.apache.uima.fit.pipeline.SimplePipeline;
import org.apache.uima.util.Progress;
import org.junit.Test;

import java.io.BufferedReader;
import java.io.FileInputStream;
import java.io.InputStreamReader;

import static org.junit.Assert.assertEquals;

public class LineReaderTests {
    public static final String DOCUMENT_FILE = "documents.txt";

    @Test
    public void readsOneDocumentPerLine() throws Exception {
        // Arrange: Setup our LineReader with documents.txt
        String inputFilePath = getClass().getClassLoader().getResource(DOCUMENT_FILE).getPath();
        CollectionReader collectionReader = CollectionReaderFactory.createReader(
            LineReader.class,
            LineReader.PARAM_INPUT_FILE, inputFilePath
        );

        // Act: Run the pipeline with just the CR (no AEs)
        AnalysisEngineDescription[] emptyAnalysisEngineArray = new AnalysisEngineDescription[]{};
        // Note: We don't even need a CAS to run a pipeline!
        SimplePipeline.runPipeline(collectionReader, emptyAnalysisEngineArray);

        // Assert: The LineReader CR read one document per line
        Progress[] progressArr = collectionReader.getProgress();
        Progress entitiesProgress = progressArr[0];
        int expectedNumberOfDocumentsProcessed = getNLinesInFile(inputFilePath);
        long actualNumberOfDocumentsProcessed = entitiesProgress.getCompleted();
        assertEquals(expectedNumberOfDocumentsProcessed, actualNumberOfDocumentsProcessed);
        assertEquals(entitiesProgress.getUnit(), Progress.ENTITIES);
    }

    private int getNLinesInFile(String path) throws Exception {
        int nLines = 0;
        FileInputStream fileInputStream = new FileInputStream(path);
        BufferedReader reader = new BufferedReader(new InputStreamReader(fileInputStream));
        while (reader.readLine() != null) {
            ++nLines;
        }
        return nLines;
    }
}

```
</p>
</details>

In short, what we are doing here is reading in documents.txt, counting the number of lines in the file, and
checking to make sure our LineReader processed that many lines using the getProgress method we implemented. 
In our case, there should be two documents processed. 

Also, notice that we ran our pipeline using SimplePipeline.runPipeline() and we didn't even need a CAS! 
This is an alternative way to run a pipeline and I use it mainly for tests. Note that runPipeline()
is an overloaded method so you could provide a CAS if you wanted to. We will do this in subsequent
tests later in this tutorial.

## Create an AE
Now we will create our own AE to process our notes. Specificially, we will create a RegexAnnotator that finds
patterns for a given regular expression in the text. While we are at it, we will create a new type for our
annotator to add to the CAS, thereby extending the cTAKES type system. 

So let's create an ae directory to work with under
ctakes-example/references/ae. Let's put a copy of documents.txt from the CR tutorial in there.

<details>
<summary>documents.txt</summary>
<p>

```
The patient says they took 325 mg aspirin for knee pain.
The patient has traumatic brain injury and has been experiencing loss of consciousness.
```
</p>
</details>

### Create a Piper File for our Custom AE
Let's create our piper file in our new ae directory. 

Our pipeline will be as follows:
- LineReader CR reads in documents
- DefaultClinicalPipeline AEs process document, adding Types to the CAS
- Our custom AE further processes the document by
  - finding mentions of "trauma" and "loss of consciousness" by setting the Regex configuration parameter
  - adding the Text type to the CAS for each mention that is found
- FileTreeXmiWriter CC writes output to our OutputDirectory

Copy these contents into ae.piper
<details>
<summary>ae.piper</summary>
<p>

```
// Our custom CR
reader tutorial.LineReader InputFile=references/cr/documents.txt

// Default Clinical Pipeline
load ./resources/org/apache/ctakes/clinical/pipeline/DefaultFastPipeline.piper

// Our custom AE
add tutorial.RegexAnnotator Regex="trauma|loss of consciousness"

// FileTreeXmiWriter provided by cTAKES
add org.apache.ctakes.core.cc.FileTreeXmiWriter OutputDirectory=references/ae/annotations
```
</p>
</details>

### Create a Main file for our custom AE
Now let's create an AEMain.java file. This is the same as CRMain.java except we are using a different
PIPER_FILE.

<details>
<summary>AEMain.java</summary>
<p>

```java
package tutorial;

import org.apache.ctakes.core.pipeline.PipelineBuilder;
import org.apache.ctakes.core.pipeline.PiperFileReader;
import org.apache.ctakes.dictionary.lookup2.util.UmlsUserApprover;

public class AEMain {
    // CHANGE THESE VALUE TO MATCH YOUR ENVIRONMENT!!!
    public static final String PIPER_FILE = "references/ae/ae.piper";
    public static final String UMLS_KEY = Util.getProperty("umls.key");

    public static void main(String[] args) throws Exception {
        PiperFileReader piperReader = new PiperFileReader();
        PipelineBuilder builder = piperReader.getBuilder();

        // Set the parameters. You could alternatively set these in the piper file using the "set" command.
        builder.set(UmlsUserApprover.KEY_PARAM, UMLS_KEY);
        // Optional: Use a custom dictionary that you created using CTAKES_HOME/bin/runDictionaryCreator
        //builder.set(ConfigParameterConstants.PARAM_LOOKUP_XML, "path/to/lookup/xml");

        // Load the piper file line by line
        piperReader.loadPipelineFile(PIPER_FILE);

        builder.run();
    }
}
```
</p>
</details>

### Create a New UIMA Type For our AE
Now, let's create a new type for our AE to add to the CAS. Note that we could just use types provided by
cTAKES in its TypeSystem.xml files, however, for illustration purposes, we will create our own.

We do not want to mess with the cTAKES TypeSystem.xml files. Rather, we want to create our own
type system and merge it with the cTAKES type system. 

First, we will create our own TypeSystem.xml file and define our Text type. Go into ctakes-example/src/main/resources and 
create a "tutorial" directory. Create a new TypeSystem.xml file in the new directory. We will define our
type here using xml. For simplicity, we only define one type (the Text type), but you could define more.

<details>
<summary>TypeSystem.xml</summary>
<p>

```xml
<typeSystemDescription xmlns="http://uima.apache.org/resourceSpecifier">
    <name>tutorial.TypeSystem</name>
    <description/>
    <version>1.0</version>
    <vendor/>
    <types>
        <typeDescription>
            <name>tutorial.types.Text</name>
            <description/>
            <supertypeName>uima.tcas.Annotation</supertypeName>
            <features>
                <featureDescription>
                    <name>text</name>
                    <description/>
                    <rangeTypeName>uima.cas.String</rangeTypeName>
                </featureDescription>
                <featureDescription>
                    <name>size</name>
                    <description/>
                    <rangeTypeName>uima.cas.Integer</rangeTypeName>
                </featureDescription>
            </features>
        </typeDescription>
    </types>
</typeSystemDescription>
```
</p>
</details>

Notice that our supertypeName is uima.tcas.Annotation. Thus, our Text class will inherit the properties of that
class (namely, the begin and end properties). We have also added a text feature to store the text of the annotation 
and a size property to store the length of the text. Note that the data types are uima.cas.Integer and
uima.cas.String types rather than simply Integer and String. Also note that, in addition to these primitives,
your type can contain other FeatureStructures (types) as features. You can also use the FSArray so your type could have
an array of a FeatureStructures, as described [above](#The-TypeSystem-Types-in-the-XMI-Tags)

In order for the UIMA FIT framework to find our TypeSystem and merge it with cTAKES, we need to add
some metadata to our project:
- Create a directory under src/main/resources called "META-INF"
- Create a directory under "META-INF" called "org.apache.uima.fit" (yes, the directory name contains periods)
- Within the org.apache.uima.fit directory, create a file called "types.txt" and paste this content
```
classpath*:tutorial/TypeSystem.xml
```
Notice how the path matches the path to our TypeSystem.xml file relative to the resources directory

We are going to use the jcasgen maven plugin to generate this type for us. You do not want to do it yourself.
If you have not done so already, add this plugin to your pom.xml.
```xml
<plugin>
  <groupId>org.apache.uima</groupId>
  <artifactId>jcasgen-maven-plugin</artifactId>
  <version>2.9.0</version>  <!-- change this to the latest version -->
  <executions>
      <execution>
          <goals><goal>generate</goal></goals>  <!-- this is the only goal -->
          <!-- runs in phase process-resources by default -->
          <configuration>

              <!-- REQUIRED -->
              <typeSystemIncludes>
                  <!-- one or more ant-like file patterns
                        identifying top level descriptors -->
                  <typeSystemInclude>src/main/resources/tutorial/TypeSystem.xml
                  </typeSystemInclude>
              </typeSystemIncludes>

              <!-- OPTIONAL -->
              <!-- a sequence of ant-like file patterns
                    to exclude from the above include list -->
              <typeSystemExcludes>
              </typeSystemExcludes>

              <!-- OPTIONAL -->
              <!-- where the generated files go -->
              <!-- default value:
                    ${project.build.directory}/generated-sources/jcasgen" -->
              <outputDirectory>
              </outputDirectory>

              <!-- true or false, default = false -->
              <!-- if true, then although the complete merged type system
                    will be created internally, only those types whose
                    definition is contained within this maven project will be
                    generated.  The others will be presumed to be
                    available via other projects. -->
              <!-- OPTIONAL -->
              <limitToProject>true</limitToProject>
          </configuration>
      </execution>
  </executions>
</plugin>
```
Once you do that, go to the maven window and clean and then package your project. 
This should automatically generate your types under target/classes/tutorial/types
(as defined by the name of the typeDescription name in your TypeSystem.xml file). 
There you should see Text.class and Text_Type.class. You do not need to worry about 
the implementation of these classes. But now that they are generated, our UIMA
components can make use of them. Whenever you need jcasgen to regenerate your types, I recommend first cleaning and then
packaging. It is a bit finicky.

#### Types with FSArray Features
You can use the FSArray type if you want your type to contain an array of other FeatureStructures (types). We
didn't do that in this example, but the process it pretty simple. 

### Create the RegexAnnotator AE
Now we are ready to use this type with our annotator. Let's create our RegexAnnotator class as below
<details>
<summary>RegexAnnotator.java</summary>
<p>

```java
package tutorial;

import org.apache.log4j.Logger;
import org.apache.uima.UimaContext;
import org.apache.uima.fit.component.JCasAnnotator_ImplBase;
import org.apache.uima.fit.descriptor.ConfigurationParameter;
import org.apache.uima.jcas.JCas;
import org.apache.uima.resource.ResourceInitializationException;
import tutorial.types.Text;

import java.util.regex.Matcher;
import java.util.regex.Pattern;

/**
 * This is a an analysis engine so we are extending JCasAnnotator_ImplBase
 * */
public class RegexAnnotator extends JCasAnnotator_ImplBase {
    public static final Logger LOGGER = Logger.getLogger(RegexAnnotator.class.getName());

    public static final String PARAM_REGEX = "Regex";
    @ConfigurationParameter(
        name = PARAM_REGEX,
        description = "The regular expression pattern to match",
        mandatory = true,
        defaultValue = ""
    )
    private String _regex;

    private Pattern _pattern;

    @Override
    public void initialize(UimaContext context) throws ResourceInitializationException {
        super.initialize(context);
        LOGGER.info("Initializing AE with Regex=" + _regex);
        _pattern = Pattern.compile(_regex);
    }

    @Override
    public void process(JCas jCas) {
        LOGGER.info("Processing");

        Matcher matcher = _pattern.matcher(jCas.getDocumentText());
        while (matcher.find()) {
            LOGGER.info("Found match. Adding Text type to CAS");

            // Create type
            Text text = new Text(jCas);

            // Set properties
            text.setBegin(matcher.start());
            text.setEnd(matcher.end());
            text.setSize(matcher.end() - matcher.start());
            String subStr = jCas.getDocumentText().substring(matcher.start(), matcher.end());
            text.setText(subStr);

            // Add to CAS index
            text.addToIndexes();
        }
    }

    @Override
    public void destroy() {
        super.destroy();
        LOGGER.info("Destroying");
    }
}
```
</p>
</details>

You will notice that this is very similar to our CR implementation, except we are extending a 
different base class so are implementing different methods. The most important things to note are
- An AE should extend JCasAnnotator_ImplBase
- Specify ConfigurationParameters if necessary, just as with a CR
- Implement the following methods
  - initialize(): Called once when the AE is first created
  - process(): Called after initalize() and once for each document processed. This is where 
  you should do things with the CAS like add types or analyze the types that have been added
  by previous UIMA components.
  - destroy(): Called once when the AE is about to be destroyed since there are no more 
  documents left to process. You should clean up resources here (close streams and connections, etc.)
  if necessary. 

### Run our AE Pipeline
We should now be able to run our piperline. Run AEMain and you should see the output in the OUTPUT_DIR that you specified in AEMain. 
Have a look at 2.xmi (the annotations for the second document). You should be able to find these elements
```xml
<types3:Text xmi:id="854" sofa="1" begin="16" end="22" text="trauma" size="6"/>
<types3:Text xmi:id="860" sofa="1" begin="65" end="86" text="loss of consciousness" size="21"/>
```
Great. Now you have learned to both extend the TypeSystem and create a custom AE. 

### Add Unit Tests for our RegexAnnotator AE
Let's create a unit test for our AE just like we did for our CR. Create a RegexAnnotatorTests class in the tutorial package under src/test.

<details>
<summary>RegexAnnotatorTests.java</summary>
<p>

```java
package tutorial;

import org.apache.uima.analysis_engine.AnalysisEngineDescription;
import org.apache.uima.fit.factory.AggregateBuilder;
import org.apache.uima.fit.factory.AnalysisEngineFactory;
import org.apache.uima.fit.factory.JCasFactory;
import org.apache.uima.fit.pipeline.SimplePipeline;
import org.apache.uima.fit.util.JCasUtil;
import org.apache.uima.jcas.JCas;
import org.junit.Test;
import tutorial.types.Text;

import java.util.Collection;

import static org.junit.Assert.assertEquals;
import static org.junit.Assert.assertTrue;

public class RegexAnnotatorTests {
    public static final String TEST_NOTE = "The patient has traumatic brain injury and has been experiencing loss of consciousness.";

    @Test
    public void addsTextAnnotationsWhenFound() throws Exception {
        // Arrange: Set document text on the CAS to our note and create RegexAnnotator AE that looks
        // for for mentions of trauma and loss of consciousness in note
        JCas jCas = JCasFactory.createJCas();
        jCas.setDocumentText(TEST_NOTE);
        AggregateBuilder aggregateBuilder = new AggregateBuilder();
        AnalysisEngineDescription aeDescription = AnalysisEngineFactory.createEngineDescription(
            RegexAnnotator.class,
            RegexAnnotator.PARAM_REGEX,
            "trauma|loss of consciousness"
        );
        aggregateBuilder.add(aeDescription);

        // Act: Run the pipeline
        // Note: CRs are usually mandatory, but you can actually run a SimplePipeline programmatically with just a jCas as we do
        //       here. If you do that, it will just run the pipeline on one document: the one you set by calling jCas.setDocumentText().
        //       We really only do this for testing purposes.
        SimplePipeline.runPipeline(jCas, aggregateBuilder.createAggregateDescription());

        // Assert: The RegexAnnotator should have found two text mentions for trauma|loss of consciousness
        int expectedSize = 2;
        Collection<Text> texts = JCasUtil.select(jCas, Text.class);
        assertEquals(expectedSize, texts.size());
        for (Text text : texts) {
            String actualText = TEST_NOTE.substring(text.getBegin(), text.getEnd());
            String expectedText = text.getText();
            assertEquals(expectedText, actualText);
            assertTrue(actualText.equals("trauma") || actualText.equals("loss of consciousness"));
        }
    }
}
```
</p>
</details>

So here we are testing that our RegexAnnotator is able to find Text annotations for trauma and loss of consciousness when that Regex is provided.
Note how we are creating our own JCas and instantiating our AE from static Factory methods. Also, we are running our pipeline without a CR,
which isn't mandatory in this case since we are just running on one document that we have set on the CAS ourselves. 

## Create a CC
Now, let's create our own CC. Let's say we are only interested in MedicationMentions and we want to write them out to a CSV file. 
In the process of doing this, you will learn
- how to create a CC
- how to integrate a third party library
- how to analyze the CAS

Let's have a look at the MedicationMention from a previous example
```xmi
<textsem:MedicationMention xmi:id="294" sofa="1" begin="34" end="41" id="0" ontologyConceptArr="256 226 276 246 266 236" typeID="1" discoveryTechnique="1" confidence="0.0" polarity="1" uncertainty="0" conditional="false" generic="false" subject="patient" historyOf="0"/>
```
All these properties are pretty straight forward except ontologyConceptArr. Recall that the space separated values in ontologyConceptArr are the ids of
OntologyConcept types (in our case, they are UmlsConcepts that inherit from OntologyConcept) that occur elsewhere in the CAS. Let's have a look at them

```xml
<refsem:UmlsConcept xmi:id="256" codingScheme="RXNORM" code="1191" score="0.0" disambiguated="false" cui="C0004057" tui="T121" preferredText="Aspirin"/>
<refsem:UmlsConcept xmi:id="226" codingScheme="RXNORM" code="1191" score="0.0" disambiguated="false" cui="C0004057" tui="T109" preferredText="Aspirin"/>
<refsem:UmlsConcept xmi:id="276" codingScheme="SNOMEDCT_US" code="7947003" score="0.0" disambiguated="false" cui="C0004057" tui="T121" preferredText="Aspirin"/>
<refsem:UmlsConcept xmi:id="246" codingScheme="SNOMEDCT_US" code="7947003" score="0.0" disambiguated="false" cui="C0004057" tui="T109" preferredText="Aspirin"/>
<refsem:UmlsConcept xmi:id="266" codingScheme="SNOMEDCT_US" code="387458008" score="0.0" disambiguated="false" cui="C0004057" tui="T121" preferredText="Aspirin"/>
<refsem:UmlsConcept xmi:id="236" codingScheme="SNOMEDCT_US" code="387458008" score="0.0" disambiguated="false" cui="C0004057" tui="T109" preferredText="Aspirin"/>
```
So let's say that we want our output CSV to contain of all UmlsConcepts within all MedicationMentions. In this case, our output would look something like
```
medication_mention_address,begin,end,umls_concept_address,coding_scheme,code,cui,tui,preferredText
294,34,41,256,RXNORM,1191,C0004057,T121,Aspirin
294,34,41,226,RXNORM,1191,C0004057,T109,Aspirin
294,34,41,276,SNOMEDCT_US,7947003,C0004057,T121,Aspirin
294,34,41,246,SNOMEDCT_US,7947003,C0004057,T109,Aspirin
294,34,41,266,SNOMEDCT_US,387458008,C0004057,T121,Aspirin
294,34,41,236,SNOMEDCT_US,387458008,C0004057,T109,Aspirin
```
There are six rows because there are six UmlsConcepts. The medication_mention_address, begin, and end columns all come from MedicationMention. In our case,
they will be the same for each UmlsConcept because they are all inherited from the same MedicationMention. If we had more MedicationMentions, then UmlsConcepts
from different MedicationMentions would have different values for those properties. The rest of the properties come from UmlsConcept. 

Now that we have our desired output clearly defined, let's define our piper file. As usual, create a cc directory under ctakes-example/references

### Create a Piper File for our Custom CC
Our pipeline will read in the notes using the FileTreeReader, send them through the default clinical pipeline, and then write the medication mentions
using our custom CC. So, our piper file will look like this
<details>
<summary>cc.piper</summary>
<p>

```
// FileTreeReader provided by cTAKES
reader org.apache.ctakes.core.cr.FileTreeReader InputDirectory=references/cc/notes
// Default Clinical Pipeline
load ./resources/org/apache/ctakes/clinical/pipeline/DefaultFastPipeline.piper
// Our custom CC
add tutorial.MedicationMentionWriter OutputFile=references/cc/medication-mentions.csv
```
</p>
</details>

Note that we added the FileTreeReader in the piper file rather than hard coding it in the main(). Thus, our CCMain.java file can remain the same
as our AE and CR Main with just the updated paths.

### Create a Main for our MedicationMentionWriter CC
Create a new CCMain java class and copy the following content into it. 
<details>
<summary>CCMain.java</summary>
<p>

```java
package tutorial;

import org.apache.ctakes.core.pipeline.PipelineBuilder;
import org.apache.ctakes.core.pipeline.PiperFileReader;
import org.apache.ctakes.dictionary.lookup2.util.UmlsUserApprover;

public class CCMain {
    // CHANGE THESE VALUE TO MATCH YOUR ENVIRONMENT!!!
    public static final String PIPER_FILE = "references/cc/cc.piper";
    public static final String UMLS_KEY = Util.getProperty("umls.key");

    public static void main(String[] args) throws Exception {
        PiperFileReader piperReader = new PiperFileReader();
        PipelineBuilder builder = piperReader.getBuilder();

        // Set the parameters. You could alternatively set these in the piper file using the "set" command.
        builder.set(UmlsUserApprover.KEY_PARAM, UMLS_KEY);
        // Optional: Use a custom dictionary that you created using CTAKES_HOME/bin/runDictionaryCreator
        //builder.set(ConfigParameterConstants.PARAM_LOOKUP_XML, "path/to/lookup/xml");

        // Load the piper file line by line
        piperReader.loadPipelineFile(PIPER_FILE);

        builder.run();
    }
}
```
</p>
</details>

### Import Third Party Library
We are going to make use of a third party library to write our CSV. Add this dependency to your pom.xml if you have not done so already
and refresh your maven dependencies.
```
<dependency>
    <groupId>com.opencsv</groupId>
    <artifactId>opencsv</artifactId>
    <version>5.3</version>
</dependency>
```

### Create the MedicationMentionWriter
Now we need to create our CC that will use Open CSV. Create a new class called MedicationMentionWriter and copy the following content
<details>
<summary>MedicationMentionWriter.java</summary>
<p>

```java
package tutorial;

import com.opencsv.CSVWriterBuilder;
import com.opencsv.ICSVWriter;
import org.apache.ctakes.typesystem.type.refsem.UmlsConcept;
import org.apache.ctakes.typesystem.type.textsem.MedicationMention;
import org.apache.log4j.Logger;
import org.apache.uima.UimaContext;
import org.apache.uima.cas.FeatureStructure;
import org.apache.uima.fit.component.JCasConsumer_ImplBase;
import org.apache.uima.fit.descriptor.ConfigurationParameter;
import org.apache.uima.fit.util.JCasUtil;
import org.apache.uima.jcas.JCas;
import org.apache.uima.jcas.cas.FSArray;
import org.apache.uima.resource.ResourceInitializationException;

import java.io.File;
import java.io.FileWriter;
import java.io.IOException;
import java.util.Arrays;
import java.util.Collection;

public class MedicationMentionWriter extends JCasConsumer_ImplBase {
    public static final Logger LOGGER = Logger.getLogger(MedicationMentionWriter.class.getName());

    public static final String PARAM_OUTPUT_FILE = "OutputFile";
    @ConfigurationParameter(
        name = PARAM_OUTPUT_FILE,
        description = "The path to the file to write the output to",
        mandatory = true,
        defaultValue = ""
    )
    private String _outputFile;

    public static final String PARAM_DOUBLE_QUOTES = "DoubleQuotes";
    @ConfigurationParameter(
        name = PARAM_DOUBLE_QUOTES,
        description = "Wheather we want the attributes to be wrapped in double quotes. For example, " +
        "do you want your row to be like \"123\",\"RXNORM\" or 123,RXNORM",
        mandatory = false,
        defaultValue = "false"
    )
    private boolean _doubleQuotes;

    private ICSVWriter _writer;
    private String[] _headers = {
        "medication_mention_address",
        "begin",
        "end",
        "umls_concept_address",
        "coding_scheme_code",
        "cui",
        "tui",
        "preferredText"
    };

    @Override
    public void initialize(UimaContext context) throws ResourceInitializationException {
        super.initialize(context);
        LOGGER.info("Initializing CC with OutputFile=" + _outputFile);
        setWriter();
        // Write the header row
        _writer.writeNext(_headers, _doubleQuotes);
    }

    private void setWriter() {
        try {
            File file = new File(_outputFile);
            // Set append to false so that, if the file exists, we will override it rather than append to it.
            boolean append = false;
            FileWriter fileWriter = new FileWriter(file, append);
            _writer = new CSVWriterBuilder(fileWriter).withSeparator(',').build();
        } catch (IOException e) {
            LOGGER.error("Error creating csv writer with OutputFile=" + _outputFile, e);
        }
    }

    @Override
    public void process(JCas jCas) {
        LOGGER.info("Processing");

        // Get all MedicationMentions that have been put in the jCas by previous UIMA components
        Collection<MedicationMention> medicationMentions = JCasUtil.select(jCas, MedicationMention.class);

        // Add all UmlsConcepts from within each MedicationMention to the CSV file
        medicationMentions.forEach(medicationMention -> {
            // Get properties off the medication mention
            int medicationMentionAddress = medicationMention.getAddress();
            int begin = medicationMention.getBegin();
            int end = medicationMention.getEnd();

            // Now we are going to get all the OntologyConcepts referenced by this MedicationMention
            FSArray ontologyConceptArr = medicationMention.getOntologyConceptArr();

            if (ontologyConceptArr != null) {
                // We have found some ontology concepts, so check to ensure they are UmlsConcepts and write them to
                // the CSV file

                // Convert the FSArray to an array of FeatureStructures so you can iterate over them
                FeatureStructure[] ontologyConceptFeatureStructures = ontologyConceptArr.toArray();
                Arrays.stream(ontologyConceptFeatureStructures).forEach(ontologyConceptFeatureStructure -> {
                    if (ontologyConceptFeatureStructure instanceof UmlsConcept) {
                        // This feature structure is a UmlsConcept, so cast it to one and extract its features
                        UmlsConcept umlsConcept = (UmlsConcept)ontologyConceptFeatureStructure;
                        int umlsConceptAddress = umlsConcept.getAddress();
                        String codingScheme = umlsConcept.getCodingScheme();
                        String code = umlsConcept.getCode();
                        String cui = umlsConcept.getCui();
                        String tui = umlsConcept.getTui();
                        String preferredText = umlsConcept.getPreferredText();

                        // Write the row to the writer. Note order is important here. This order must be the
                        // same as the headers
                        String[] row = {
                            String.valueOf(medicationMentionAddress),
                            String.valueOf(begin),
                            String.valueOf(end),
                            String.valueOf(umlsConceptAddress),
                            codingScheme,
                            code,
                            cui,
                            tui,
                            preferredText
                        };
                        _writer.writeNext(row, _doubleQuotes);
                    }
                });
            }
        });
    }

    @Override
    public void destroy() {
        super.destroy();
        LOGGER.info("Destroying");
        // Clean up writer. Note, this is a very important step. If you do not close the writer
        // then it may not write stuff still in the buffer. So make sure you flush and close it!
        try {
            _writer.flush();
            _writer.close();
        } catch (IOException e) {
            LOGGER.error("Error closing writer", e);
        }
    }
}
```
</p>
</details>

The most important things to notice:
- An CC should extend JCasCasConsumer_ImplBase
- Specify ConfigurationParameters if necessary, just as with a CR and AE
- Implement the following methods
  - initialize(): Called once when the CC is first created
  - process(): Called after initalize() and once for each document processed. This is where 
  you should do things with the CAS like add types or analyze the types that have been added
  by previous UIMA components.
  - destroy(): Called once when the CC is about to be destroyed since there are no more 
  documents left to process. You should clean up resources here (close streams and connections, etc.)
  if necessary. 

Note that there really isn't much difference between CCs and AEs in terms of the methods you implement. In fact, JCasCasConsumer_ImplBase
is just an extension of JCasAnnotator_ImplBase. Additionally, if you look at the source code of a lot of the CCs provided by cTAKES,
most of them actually extend JCasAnnotator_ImplBase instead of JCasCasConsumer_ImplBase. I'm actually not sure what the purpose of having
a separate base class for CCs is and usually just exend the JCasAnnotator_ImplBase instead just because that is what you will
see in the cTAKES source. But, for the sake of this example, we will extend JCasCasConsumer_ImplBase.

### Run the pipeline with our custom CC
Now you should be able to run the CCMain pipeline using your new CC and have the output written to the OutputFile you specified in your
piper file. So now you have learned not only how to write a CC, but also how to analyze the CAS and integrate third party libraries.

### Add Unit Tests for our MedicationMentionWriter CC
Let's create a unit test for our CC just as we have done for our previous components. Create a class for MedicationMentionWriterTests unter
the tutorial package of src/test and add the following
<details>
<summary>MedicationMentionWriterTests.java</summary>
<p>

```java
package tutorial;

import org.apache.ctakes.typesystem.type.refsem.UmlsConcept;
import org.apache.ctakes.typesystem.type.textsem.MedicationMention;
import org.apache.uima.analysis_engine.AnalysisEngineDescription;
import org.apache.uima.fit.factory.AggregateBuilder;
import org.apache.uima.fit.factory.AnalysisEngineFactory;
import org.apache.uima.fit.factory.JCasFactory;
import org.apache.uima.fit.pipeline.SimplePipeline;
import org.apache.uima.jcas.JCas;
import org.apache.uima.jcas.cas.FSArray;
import org.junit.Rule;
import org.junit.Test;
import org.junit.rules.TemporaryFolder;

import java.io.BufferedReader;
import java.io.FileInputStream;
import java.io.InputStreamReader;

import static org.junit.Assert.assertEquals;

public class MedicationMentionWriterTests {
    @Rule
    public TemporaryFolder temporaryFolder = new TemporaryFolder();

    @Test
    public void writesMedicationCurrectly() throws Exception {
        // Arrange: Add a test medication mention with a UMLS concept to the cas and create
        // MedicationMentionWriter.
        JCas jCas = JCasFactory.createJCas();
        UmlsConcept umlsConcept = getTestUmlsConcept(jCas);
        MedicationMention medicationMention = getTestMedicationMention(jCas, umlsConcept);
        medicationMention.addToIndexes();
        AggregateBuilder aggregateBuilder = new AggregateBuilder();
        // Create temp file to write to. This will be destroyed after the test completes
        String outputFile = temporaryFolder.newFile("temp-medication-mentions.csv").toString();
        AnalysisEngineDescription aeDescription = AnalysisEngineFactory.createEngineDescription(
            MedicationMentionWriter.class,
            MedicationMentionWriter.PARAM_DOUBLE_QUOTES, false,
            MedicationMentionWriter.PARAM_OUTPUT_FILE, outputFile
        );
        aggregateBuilder.add(aeDescription);

        // Act: Run the pipeline with the MedicationMentionWriter
        SimplePipeline.runPipeline(jCas, aggregateBuilder.createAggregateDescription());

        // Assert: Make sure that the writer wrote our test medication mention correctly
        FileInputStream fileInputStream = new FileInputStream(outputFile);
        BufferedReader reader = new BufferedReader(new InputStreamReader(fileInputStream));
        String expectedFirstLine = "medication_mention_address,begin,end,umls_concept_address,coding_scheme,code,cui,tui,preferredText";
        String actualFirstLine = reader.readLine();
        assertEquals(expectedFirstLine, actualFirstLine);
        String expectedSecondLine = medicationMention.getAddress() + "," +
            medicationMention.getBegin() + "," +
            medicationMention.getEnd() + "," +
            umlsConcept.getAddress() + "," +
            umlsConcept.getCodingScheme() + "," +
            umlsConcept.getCode() + "," +
            umlsConcept.getCui() + "," +
            umlsConcept.getTui() + "," +
            umlsConcept.getPreferredText();
        String actualSecondLine = reader.readLine();
        assertEquals(expectedSecondLine, actualSecondLine);
    }

    private UmlsConcept getTestUmlsConcept(JCas jCas) {
        UmlsConcept umlsConcept = new UmlsConcept(jCas);
        umlsConcept.setCui("C0004057");
        umlsConcept.setTui("T121");
        umlsConcept.setPreferredText("Aspirin");
        umlsConcept.setCode("1191");
        umlsConcept.setCodingScheme("RXNORM");
        return umlsConcept;
    }

    private MedicationMention getTestMedicationMention(JCas jCas, UmlsConcept umlsConcept) {
        MedicationMention medicationMention = new MedicationMention(jCas);
        medicationMention.setBegin(34);
        medicationMention.setEnd(41);
        medicationMention.getOntologyConceptArr();
        int fsArraySize = 1;
        FSArray ontologyConceptArr = new FSArray(jCas, fsArraySize);
        ontologyConceptArr.set(0, umlsConcept);
        medicationMention.setOntologyConceptArr(ontologyConceptArr);
        return medicationMention;
    }
}
```
</p>
</details>

This test is ensuring that, when we add a MedicationMention to our CAS and write it with our CC, it gets correctly written in the format
we specified. To do this, we create a CAS and add a MedicationMention manually. Then our CC will write it to a temporary location and then
we read it to ensure it was written correctly. 

Also, notice that we only added the MedicationMention to the index, not the UmlsConcept. Thus, in order to get the UmlsConcept, we
had to select the MedicationMention because JCasUtil.select(jCas, UmlsConcept.class) wouldn't have worked. Also, notice
how we are creating the ontologyConceptArr FSArray, adding a umlsConcept to it, and then setting the ontologyConceptArr
on the medicationMention. This illustrates how you go about using the FSArray in the UIMA type system. 

## Package your Components
Now you are ready to package your components so they can be used from the command line just like any other cTAKES component
rather than from your Main files. Running programatically from a Main is mainly for developers to create and debug their components. But
when you are done, you want to be able to run it using the .bat and .sh scripts in CTAKES_HOME/bin. So let's do that.

To do this, you will need to put all your component and dependency (external library) jars in CTAKES_HOME/lib. If you have no dependencies,
you can simply do "mvn package" from your project root or using the maven tool window. That will create a jar file in the "target" directory
that you can put in CTAKES_HOME/lib. However, if you have dependencies, you will need to copy all your dependant jar files into CTAKES_HOME/lib
as well. Alternatively, you can package all your components and dependencies together into a single jar file. Since the CC we created above
depends on OpenCSV, we will need to either copy our jar and OpenCSV's jar into CTAKES_HOME/lib or bundle them both together. Let's do the
latter using the [Maven Shade Plugin](http://maven.apache.org/plugins/maven-shade-plugin/). Add this to your POM if you
have not done so already.
```xml
<!-- Package all jars together -->
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-shade-plugin</artifactId>
    <version>3.2.4</version>
    <executions>
        <execution>
            <phase>package</phase>
            <goals>
                <goal>shade</goal>
            </goals>
            <configuration>
                <filters>
                    <filter>
                        <artifact>*:*</artifact>
                        <excludes>
                            <exclude>META-INF/*.SF</exclude>
                            <exclude>META-INF/*.DSA</exclude>
                            <exclude>META-INF/*.RSA</exclude>
                        </excludes>
                    </filter>
                </filters>
                <transformers>
                    <transformer implementation="org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
                        <manifestEntries>
                            <Main-Class>tutorial.CreateAEDescriptorMain</Main-Class>
                        </manifestEntries>
                    </transformer>
                </transformers>
            </configuration>
        </execution>
    </executions>
</plugin>
```
This tells maven to package all your java class files and dependencies together into a single jar during the package phase. So run mvn package
or click "Package" from the Maven tool window and you should find that you get two jars in your target directory:
- **original-ctakes-example-1.0.jar**: The regular jar with just your class files.
- **ctakes-example-1.0.jar**: The jar with all the dependencies in your pom.xml file

Now you can add this jar package to the cTAKES library under CTAKES_HOME/lib 
if all you want to do is be able to use your custom components in piper files that you run with runPiperFile.bat. 
However, if you want to run the Main methods you created, you can execute the jar directly. We will go over each of
these options below.

Take the jar with dependencies and put it in CTAKES_HOME/lib. This should include your custom UIMA components as well as all the dependencies,
namely OpenCSV. 

### Use Package with cTAKES Binaries
If you want to run your custom components in piper files that you run with runPiperFile.bat, you need to take the
jar with dependencies created above and put it in CTAKES_HOME/lib. This "uber jar" should 
include your custom UIMA components as well as all the
dependencies, namely OpenCSV. However, you do not need to include the ctakes dependencies since they are already
under CTAKES_HOME/lib, though it shouldn't hurt if you do as long as the versions are compatible. You would exclude 
the ctakes dependency by setting its scope to private in your pom.xml and then re-running "mvn package"

```xml
<dependency>
    <groupId>org.apache.ctakes</groupId>
    <artifactId>ctakes-coreference</artifactId>
    <version>4.0.0.1</version>
    <!-- Exclude dependency from shaded jar if you want since CTAKES_HOME/lib already has this -->
    <scope>provided</scope>
</dependency>
```

Now that you have your custom components and dependencies in CTAKES_HOME/lib, you are ready to run them with the cTAKES binaries
rather than from a main() method. 

Before you do this, you may need to replace any relative paths in your piper file with absolute paths or paths relative
to CTAKES_HOME, which will be your current working directory.

Open up a command prompt and navigate (cd) to CTAKES_HOME. With CTAKES_HOME as your current working directory, execute
```
bin\runPiperFile.bat --key <umls-key> -p C:\path\to\piper\file
```
This will run your piper file just as you did before from main(). Note that we are using the --key parameter to specity your
umls key. You could also have done this in your piper file if you wanted by adding
```
set umlsKey=<umls-keys>
```
to your piper file.

Also note that runPiperFile.bat will run using CTAKES_HOME as the current working directory. So if you use the same piper
files that we have been using in this tutorial, you may need to replace the relative file paths with absolute file paths.
Alternatively, just copy and paste the references directory over to CTAKES_HOME.

### Run Main in Jar Package
If you want to run the Main methods you created, you can execute the jar directly rather than copy it over
into CTAKES_HOME/lib. To do this, you will need to ensure that the path values in your main are set correctly. 
For example, in AEMain, we have a relative PIPER_FILE path that points to references/ae/ae.piper. This path is
relative to your **current working directory**.  Also, you will need to ensure that the scope of the ctakes dependency
in pom.xml is set to compile (the default) unless you indend to put it on your java classpath when you run it. 
It is also worth noting that the CTAKES_HOME environment variable should still be set because cTAKES will load
some files from there. If you are unable to set it due to security restrictions, try placing the jar in CTAKES_HOME
and running it from there.

Each jar can only have one Main method specified in its **manifest**. In your pom, you can set this Main by updating the Main-Class
in the maven shade plugin in pom.xml and repackaging with "mvn package". Then you can simply run
```
java -jar ctakes-example-1.0.jar
```
to execute that main method.

If you do not want to have to keep repackaging every time you run a different Main method, you can use this command instead
```
java -cp ./ctakes-example-1.0.jar tutorial.AEMain
```
This will set the java classpath to your jar and run the tutorial.AEMain method. Recall that it will look for a piper file relative to your current working
directory so make sure you have one there. 