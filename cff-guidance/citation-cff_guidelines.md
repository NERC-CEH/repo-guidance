# Guidelines on making methods more discoverable: making use of `CITATION.cff` files

Last updated: 21/08/2025

Contributors: [Helen Rawsthorne](https://www.ceh.ac.uk/staff/helen-rawsthorne), [Jeremy Carter](https://www.ceh.ac.uk/staff/jeremy-carter), [Robin Long](https://www.ceh.ac.uk/staff/robin-long)

## Table of Contents <!-- omit in toc -->

- [What we mean by _methods_](#what-we-mean-by-methods)
- [Why these guidelines exist](#why-these-guidelines-exist)
- [What's in it for you](#whats-in-it-for-you)
- [The Citation File Format (CFF)](#the-citation-file-format-cff)

## What we mean by _methods_

When we talk about methods, we're talking about a wide range of research outputs that take the form of digital assets/objects/resources including but not limited to computational workflows, code, software, algorithms, models and computational notebooks.

## Why these guidelines exist

Methods developed at UKCEH are currently difficult to discover. At the moment they are stored in a distributed manner, in locations such as the method author's local computer storage, an internal server or a remote source code repository. As there is no single dedicated and specialised place for them to be stored with appropriate and standardised metadata, their discoverability is heterogeneous and often limited.

The best first step to making UKCEH methods more discoverable is to ask authors of methods to store their methods in a source code repository on a platform such as [GitHub](https://github.com/), [GitLab](https://about.gitlab.com/) or [Bitbucket](https://bitbucket.org/) (which is already widely done), and to include a standardised set of metadata in their repositories to properly describe their method. This makes it easier for the method to be correctly cited and subsequently discovered by others.

💡 **GitHub preferred** We recommend storing methods under the [NERC-CEH GitHub organisation](https://github.com/NERC-CEH), not under personal accounts. This ensures better visibility, sustainability, and institutional support. Contact IT support if you need access.

🔭 **Scope** Which methods should be included? We ask for these guidelines to be followed for any method that:

- Supports a published research paper, data product, or report
- May reasonably be reused (for replication, validation, or adaptation)
- May need to be reviewed or audited in the future

⏩ **In short** If it supports a publication or could be reused, it should have a public repository with proper metadata.

To achieve this goal, rather than creating our own metadata template from scratch, we have chosen to ask authors of methods to use an existing metadata template, the [Citation File Format (CFF)](https://github.com/citation-file-format/citation-file-format), and to complete it in line with the [UKCEH guidelines below](#ukceh-guidelines-on-producing-citationcff-files). The CFF template is already widely-used and supported by the research/academic software/code community, and its use is considered to be part of community best practice. The file, which contains core metadata and citation information, should be stored in the root of a repository, on the default branch. This metadata template is human-readable _and_ machine-readable, which means that methods and their metadata can be automatically exchanged across repositories, platforms and organisations. This in turn improves the discoverability of methods, as they can be integrated into other catalogues such as the EIDC with minimal effort.

## What's in it for you

Publishing your method openly and with rich metadata isn’t just good for the community — it’s a powerful way to amplify your impact, increase visibility, and future-proof your work. Here's how it pays off:

✅ **Boost your professional profile**. A complete, polished repository signals quality, transparency, and credibility — traits that elevate your reputation as a serious, thoughtful researcher. GitHub even highlights your work with a "Cite this repository" button when you include a `CITATION.cff` file:

![CFF citation button on GitHub](citation-cff-button.png)

✅ **Be FAIR**. A [Findable, Accessible, Interoperable and Reusable (FAIR)](https://www.go-fair.org/fair-principles/) method can be achieved with structured and standardised metadata.

✅ **Get more (and better) citations**. Rich metadata ensures your method is cited correctly, increasing your citation count and making it easier for others to give you proper credit.

✅ **Save time later**. Structured metadata makes it quick and painless to add your method to platforms like Zenodo and the EIDC to generate a DOI — no scrambling for details when someone asks for it.

✅ **Invite collaboration and feedback**. A well-documented method is more discoverable and usable, sparking engagement from others who can improve, apply, or build on your work.

✅ **Showcase your broader research**. Your method becomes a gateway to the papers, datasets, and tools it supports — a central hub that highlights your full contribution.

✅ **Build trust through reproducibility**. Openness and clarity make your research more replicable and robust, enhancing its credibility and long-term impact.

## The Citation File Format (CFF)

### What is a `CITATION.cff` file?

A `CITATION.cff` file is a plain text file formatted with the Citation File Format (CFF). It contains citation information for software and datasets that is both human-readable and machine-readable. The content must adhere to the CFF schema. By creating a `CITATION.cff` file for your method and adding it to your repository, others can easily and correctly cite your method. This leads to your method being discovered more widely. It also ensures the presence of core metadata in your repository, making your method more likely to be discovered.

`CITATION.cff` files are supported by:

- [GitHub](https://github.com/) for rendered citation information in your repository
- [Zenodo](https://zenodo.org/) for the automatic transfer of metadata when publishing
- [Zotero](https://www.zotero.org/) for the automatic collection of citation information via the browser plugin

### How to create and store a `CITATION.cff` file

You can use the online tool [cffinit](https://citation-file-format.github.io/cff-initializer-javascript/#/) to quickly and easily generate a `CITATION.cff` file by answering a few simple questions. [More tools](https://github.com/citation-file-format/citation-file-format/blob/main/README.md#tools-to-work-with-citationcff-files-wrench) also exist to generate and manipulate `CITATION.cff` files in other ways. If you do use a tool to automatically generate a CFF file, please check through it manually to ensure correctness and completeness in accordance with the [UKCEH guidelines below](#ukceh-guidelines-on-producing-citationcff-files).

Save the file in the root of your repository, in the default branch, as `CITATION.cff` (case sentisive).

🔧 **Recommended tools** to automatically generate `CITATION.cff` files, tried and tested by UKCEH staff:

- Easy and accessible online tool: [cffinit](https://citation-file-format.github.io/cff-initializer-javascript/#/)
- For R packages/prjects: [`cffr`](https://cran.r-project.org/package=cffr) (pay particular attention when checking the `authors` and `repository` fields)

### UKCEH guidelines on producing `CITATION.cff` files

This section explains which fields in a `CITATION.cff` file must be filled in to comply with UKCEH guidelines. In the table below, the **key** column gives all the possible fields in a `CITATION.cff` file. The **requirement** column indicates whether the key is:

- required by the CFF schema,
- required in UKCEH guidelines (from the moment a repository is created),
- required in UKCEH guidelines if the author wishes to deposit their method in the UKCEH catalogue,
- required in UKCEH guidelines after the method has been deposited in any catalogue,
- optional.

The **description** column describes the information that should be given in that field. Many of the descriptions are taken from [CFF's Schema Guide](https://github.com/citation-file-format/citation-file-format/blob/main/schema-guide.md). Beneath the table is an example of what the `CITATION.cff` file of a method published in the EIDC catalogue would look like.

These guidelines are based on the [Citation File Format schema version 1.2.0](https://github.com/citation-file-format/citation-file-format/blob/main/schema-guide.md#guide-to-citation-file-format-schema-version-120). The order of the rows follows the ordering of the fields to complete in the online tool [cffinit](https://citation-file-format.github.io/cff-initializer-javascript/#/).

| key | requirement | description |
| --- | --- | --- |
| `cff-version` | required (CFF) | The Citation File Format schema version that the `CITATION.cff` file adheres to for providing the citation metadata. |
| `type` | required (UKCEH) | The type of the work that is being described by this `CITATION.cff` file. The two possible values are `dataset` and `software`. |
| `title` | required (CFF) | The name of the software or dataset. |
| `message` | required (CFF) | A message to the human reader of the `CITATION.cff` file to let them know what to do with the citation metadata. The default message is in the example. Many CFF generation tools will fill this in automatically with the default message. |
| `authors`<br>`- given-names`<br>`- family-names`<br>OR<br>`authors`<br>`- name`<br>(at least one of either option) | required (CFF) | Names of the authors of the software or dataset, which can be either people (each with a `given-names` and a `family-names`) or groups/organisations (each with just a `name`). |
| `authors`<br>`- affiliation`<br>`- orcid`<br>(when the authors are people)<br>`- email` | required (UKCEH) | More details about the human authors of the software or dataset. |
| `authors`<br>`- address`<br>`- alias`<br>`- city`<br>`- country`<br>`- email`<br>`- fax`<br>`- name-particle`<br>`- name-suffix`<br>`- post-code`<br>`- region`<br>`- tel`<br>`- website` | optional | More details about the authors of the software or dataset, which can be either people or groups/organisations. |
| `doi` | required (UKCEH) after deposit | The DOI of the software or dataset. |
| `identifiers`<br>`- description`<br>`- type`<br>`- value` | optional | The identifiers of the software or dataset, which can be of type `doi`, `url`, `swh` (for [Software Heritage Identifiers](https://docs.softwareheritage.org/devel/swh-model/persistent-identifiers.html)) or `other`. |
| `repository-code` | optional | The URL of the software or dataset in a source code repository. |
| `url` | optional | The URL of a landing page/website for the software or dataset. |
| `repository` | required (UKCEH) after deposit | The URL of the software or dataset in a repository/archive (when the repository is neither a source code repository nor a build artifact repository). |
| `repository-artifact` | optional | The URL of the software in a build artifact/binary repository (only for software). |
| `abstract` | required (UKCEH) | A description of the software or dataset. |
| `keywords` | required (UKCEH) before desposit | The URLs of keywords that describe the software or dataset. |
| `license`<br>OR<br>`license-url`<br>(at least one of either option) | required (UKCEH) | The [SPDX license identifier(s)](https://spdx.dev/ids/) for the license(s) under which the software or dataset is made available, or the URL of the license text(s) under which the software or dataset is licensed (only for non-standard licenses not included in the [SPDX License List](https://github.com/citation-file-format/citation-file-format/blob/main/schema-guide.md#definitionslicense-enum)). When there are multiple licenses, it is assumed their relationship is OR, not AND. |
| `commit` | optional | The commit hash or revision number of the software or dataset version. |
| `version` | required (UKCEH) before desposit | The version of the software (use of [Semantic Versionning](https://semver.org/) recommended) or of the dataset. |
| `date-released` | required (UKCEH) after deposit | The date on which the software or dataset was released. Format is 4-digit year, 2-digit month, 2-digit day of month, separated by dashes. |
| `contact`<br>`- given-names`<br>`- family-names`<br>`- email`<br>`- affiliation`<br>`- orcid`<br>OR<br>`contact`<br>`- name`<br>`- email`<br>(at least one of either option) | required (UKCEH) before desposit | The contact person or group/organisation for the software or dataset. |
| `contact`<br>`- address`<br>`- alias`<br>`- city`<br>`- country`<br>`- fax`<br>`- name-particle`<br>`- name-suffix`<br>`- post-code`<br>`- region`<br>`- tel`<br>`- website` | optional | The contact person or group/organisation for the software or dataset. |
| `preferred-citation` | optional | A reference to another piece of work that should be cited instead of the software or dataset itself. Note that the principles of [software citation](https://doi.org/10.7717/peerj-cs.86) and [data citation](https://doi.org/10.25490/a97f-egyk) require that software should be cited on the same basis as any other research output such as a publication or a book. Adding a different preferred citation may result in a violation of the respective primary principle, "Importance", when others cite this work. |
| `references` | optional | Reference(s) to other work. Similar to a list of references in a publication, references of the software or dataset may include other software (dependencies), or other research outputs that the software or dataset builds on, but not work describing the software or dataset. |

### Example `CITATION.cff` file

```yaml
# An example CITATION.cff file

cff-version: 1.2.0
title: "My Marvellous Method as a Software Package"
message: "If you use this software, please cite it using the metadata from this file."
type: software
authors:
  - given-names: "Helen Mair"
    family-names: Rawsthorne
    orcid: "https://orcid.org/0000-0002-6540-8547"
    affiliation: "UK Centre for Ecology & Hydrology"
    city: Lancaster
  - name: "Our Brilliant Project Collective"
    country: Wales
doi: "10.5285/a1b2c3d4-e5f6-g7h8-a1b2-c3d4e5f6g7h8"
repository-code: "https://github.com/NERC-CEH/marvellous-method"
repository: "https://catalogue.ceh.ac.uk/documents/a1b2c3d4-e5f6-g7h8-a1b2-c3d4e5f6g7h8"
abstract: "This is a marvellous method that does lots of thrilling things. It takes input data of type X and generates output data of type Y. The Brilliant Project Collective packaged up this marvellous method as a software package."
keywords:
  - "http://onto.nerc.ac.uk/vocab/marvellous"
  - "http://onto.nerc.ac.uk/vocab/method"
  - "http://onto.nerc.ac.uk/vocab/software"
  - "http://onto.nerc.ac.uk/vocab/package"
license: OGL-UK-3.0
version: 3.0.1
date-released: "2025-05-21"
contact:
  - given-names: "Helen Mair"
    family-names: Rawsthorne
    email: helraw@ceh.ac.uk
    affiliation: "UK Centre for Ecology & Hydrology"
    orcid: "https://orcid.org/0000-0002-6540-8547"
```
