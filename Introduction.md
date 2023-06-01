# Terms and Abbreviations
All these terms will be described in more detail later in the document. However, it is useful to define them upfront since they are used so frequently throughout the online documentation that it is basically a prerequisite and often assumed that you know what it means beforehand. You will learn more concretely about these concepts as we step through a very simple example to demonstrate how everything fits together. 

- **Natural Language Processing (NLP)**: The process of using software to analyze free text or speech.
- **Unified Medical Language System (UMLS)**: System developed by the National Library of Medicine (NLM) that integrates disparate medical vocablaries into 
the **[Metathesaurus](https://uts.nlm.nih.gov/uts/umls/home)**. The metathesaurus uses **concept unique identifiers (CUIs)** to uniquely identify a medical concept that may be represented in various
ways in different medical vocabularies (ICD, SNOMED, etc.). For example, the CUI [C0018681](https://uts.nlm.nih.gov/uts/umls/concept/C0018681) is used to represent the concept of "headache",
which consists of a set of **Atom Unique Identifiers (AUIs)** for each medical vocabulary that has one or more code(s) for headache. See [here](https://www.nlm.nih.gov/research/umls/new_users/online_learning/Meta_005.html) for a description of the identifiers in the Metathesaurus. Ctakes will label medical concepts
using UMLS CUIs and map them to the medical vocabularies defined in the dictionary you specify using the AUIs. 
- **Unstructured Information Management Architecture (UIMA)**: A general purpose java framework (set of tools and libraries) for NLP. "Unstructured Information" refers to data that does not conform to a tabular structure. An example of structured information would be a patient. You could represent a patients in a table by having each row represent a particular patient and each column represent his or her attributes (age, ethnicity, gender, etc.). An example of unstructured information would be things that do not nicely fit into this format such as text documents, video, and audio. Since it is usually text that we are analyzing, sometimes this unstructured information is just referred to as "documents" or, more properly, the **subject of analysis** (SOFA). "Management Architecture" refers to the design strategy used to read, process, and write unstructured information using **UIMA components** (see below). 
- **UIMA Type**: A java class that is used to create model objects to store information about the analysis of unstructured information. For example, the [OntologyConcept](http://ctakes.apache.org/apidocs/4.0.0/org/apache/ctakes/typesystem/type/refsem/OntologyConcept.html) is used to store information related to medical ontologies (codes, coding schemes, etc.)
- **Cas**: A java class that serves as a container for storing UIMA types
- **Jcas**: A java class that extends the CAS interface. The purpose of this class is to make it easier to interface with UIMA types generated using the **jcasgen** tool.
- **UIMA Component**: A component of the NLP pipeline in the **UIMA Framework**. Different component types have different purposes. All components are implemented
as java classes. Traditionally, each component would also have a descriptor XML file, but these have largely been replaced by **uimaFIT**, which allows you
to specify descriptions such as configuration parameters using java annotations. 
  - **Collection Reader (CR)**: Responsible for reading documents into the NLP pipeline.
  - **Analysis Engine (AE)**: Responsible for processing document texts and populating the CAS with UIMA Types
  - **Cas Consumer (CC)**: Responsible for writing the populated CAS somewhere. 
- **cTAKES Pipeline**: The series of UIMA components that you piece together to define your NLP pipeline. These are typically defined in **piper files**.

# UIMA Overview
A UIMA NLP pipeline for a **single** document can be visualized by the image below.

![](images/uima-pipeline.png)

The steps involved are 
- CR reads in the document. 
  - The UIMA framework provides the CAS to the CR
  - The CR will usually set the document text on the CAS
  - The CR is free to add UIMA Types to the CAS
- AEs process the document
  - The UIMA framework provides the same CAS to the AEs
  - The AEs are free to analyze the CAS by viewing the types that have been added so far
  - The AEs are also free to add new types to the CAS
- CCs write the CAS somewhere
  - The UIMA framework provides the same CAS to the CCs
  - The CCs are also free to analyze and add types to the CAS
  - The CCs usually serialize the CAS and the types somewhere such as a file or a database

After everything is complete, the UIMA framework will empty the CAS for the next document.
This process will be repeated until the CR deterimines that there are no longer any documents left to process.
