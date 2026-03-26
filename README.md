# MultiClinAI Shared Task

v1.2.1 2026/03/20: The texts for the MultiClinNER subtask's test and background set are now included in the files; they have been divided into batches to facilitate their processing. Batch 1 contains the test set + some background files, while batch 2 is made up entirely of the remaining background set files.

## Description

The MultiClinAI (Multilingual Clinical Entity Annotation Projection and Extraction) shared task challenges participants to create systems that can automatically create multilingual versions of Gold Standard corpora from a seed language (in our case, Spanish) to six different target languages (Czech, Dutch, English, Italian, Romanian and Swedish). This is a process known as annotation projection. In parallel, participants are also challenged to create systems for clinical concept extraction in the seven languages of the task.

This repository currently includes the **Training Data** of the task, which includes part of the [DisTEMIST](https://temu.bsc.es/distemist/), [SympTEMIST](https://temu.bsc.es/symptemist/) and [MedProcNER](https://temu.bsc.es/medprocner/) corpora, as well as the [CardioCCC](https://temu.bsc.es/multicardioner/) corpus (expanded from its original use in the MultiCardioNER shared task), in the seven languages mentioned above. The Test Set (only texts) and Background Set for the MultiClinNER subtask are also included. For more information about the creation process and context of this dataset, please visit the Data section of the task's website (linked below). As a note, each dataset in each language contains a slightly different version of the text due to translation revisions made during the annotation projection process, meaning they cannot be used for multilabel approaches.

In short, the task is divided into **two subtracks**:

- Sub-task 1: MultiClinNER (Multilingual Comparable Clinical Entity Recognition). This is a common Named Entity Recognition task; using the texts in each language, try to extract the entities contained in each text.

- Sub-task 2: MultiClinCorpus (Multilingual Comparable Clinical Corpus Generation). This is an annotation projection task; starting from the original Spanish, try to obtain the annotations in the other languages.

Both tasks will be evaluated using common classification metrics: precision, recall and F-1. An official evaluation library will be released soon. Also in both sub-tasks, teams can submit results for any target language. Submitting for all languages is not mandatory. Participants are free to create their systems in any way they want (i.e. monolingual or multilingual models, word alignment or generative models, …), and the use of creative solutions is encouraged.

## File structure

The training data for each subtask follows a standardised folder structure for each language and entity type, ensuring consistency across tasks and facilitating system development, which is shown below:

MultiClinNER/
├── MultiClinNER-es/
│   ├── MultiClinNER-es-train/
│   │   ├── MultiClinNER-es-train-disease/
│   │   │   ├── MultiClinNER-es-train-disease-00001.txt
│   │   │   ├── MultiClinNER-es-train-disease-00002.txt
│   │   │   ├── MultiClinNER-es-train-disease-00003.txt
│   │   │   ├── ...
│   │   ├── MultiClinNER-es-train-symptom/
│   │   │   ├── ...
│   │   ├── MultiClinNER-es-train-procedure/
│   │   │   ├── ...
├── MultiClinNER-cz/
│   ├── MultiClinNER-cz-train/
│   │   ├── MultiClinNER-cz-train-disease/
│   │   │   ├── MultiClinNER-cz-train-disease-00001.txt
│   │   │   ├── ...
│   │   ├── MultiClinNER-cz-train-symptom/
│   │   │   ├── ...
│   │   ├── MultiClinNER-cz-train-procedure/
│   │   │   ├── ...
├── MultiClinNER-{nl,en,it,ro,sv}/ (same structure as es and cz)

MultiClinCorpus/
├── MultiClinCorpus-es/
│   ├── MultiClinCorpus-es-train/
│   │   ├── MultiClinCorpus-es-train-disease/
│   │   │   ├── MultiClinCorpus-es-train-disease-00001.txt
│   │   │   ├── MultiClinCorpus-es-train-disease-00002.txt
│   │   │   ├── MultiClinCorpus-es-train-disease-00003.txt
│   │   │   ├── ...
│   │   ├── MultiClinCorpus-es-train-symptom/
│   │   │   ├── ...
│   │   ├── MultiClinCorpus-es-train-procedure/
│   │   │   ├── ...
├── MultiClinCorpus-{cz,nl,en,it,ro,sv}/ (same structure as es)

## Important Info

**Task Website:** https://temu.bsc.es/MultiClinAI

**Contact:** Salvador Lima-López, Barcelona Supercomputing Center, Spain (salvador.limalopez@gmail.com); or Martin Krallinger (krallinger.martin@gmail.com)

**License:** This work is licensed under a Creative Commons Attribution 4.0 International License.
