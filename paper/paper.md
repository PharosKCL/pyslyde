---
title: 'PySlyde: A Lightweight, Open-Source Toolkit for Pathology Preprocessing'
tags:
  - Python
  - computational pathology
  - whole-slide images
  - digital pathology
  - image preprocessing
  - foundation models
authors:
  - name: Chima Eke
    orcid: 0000-0002-3095-357X
    equal-contrib: true
    affiliation: 1
  - name: Anthony Baptista
    orcid: 0000-0002-8514-0250
    equal-contrib: true
    affiliation: "1, 2"
  - name: Holly Rafique
    orcid: 0000-0003-3828-4371
    equal-contrib: true
    affiliation: 1
  - name: Elizabeth Ing-Simmons
    orcid: 0000-0002-0394-2429
    equal-contrib: true
    affiliation: "3, 4"
  - name: Enrico Parisini
    orcid: 0000-0001-9908-6315
    affiliation: "1, 4"
  - name: Mengyuan Li
    orcid: 0000-0001-5526-3228
    affiliation: "1, 4"
  - name: Fathima Mohamed
    orcid: 0009-0008-8434-2943
    affiliation: 1
  - name: Ananya Bhalla
    affiliation: "1, 5"
  - name: Lucy Ryan
    orcid: 0009-0000-5392-159X
    affiliation: 1
  - name: Michael Pitcher
    orcid: 0000-0002-1935-2968
    affiliation: "1, 4"
  - name: Concetta Piazzese
    orcid: 0000-0002-3605-1809
    affiliation: "4, 6"
  - name: Fan Zhang
    orcid: 0000-0003-2520-7166
    affiliation: "4, 7"
  - name: James Graham
    orcid: 0000-0001-5217-3104
    affiliation: "3, 4"
  - name: Dinis Pedro Calado
    orcid: 0000-0001-8239-7184
    affiliation: 5
  - name: Christopher R.S. Banerji
    orcid: 0000-0002-4373-7657
    affiliation: "1, 2"
  - name: Anita Grigoriadis
    orcid: 0000-0003-3434-201X
    corresponding: true
    affiliation: "1, 4"
  - name: Gregory Verghese
    orcid: 0009-0006-7638-6431
    equal-contrib: true
    corresponding: true
    affiliation: "1, 4"
affiliations:
  - name: School of Cancer and Pharmaceutical Sciences, Faculty of Life Sciences and Medicine, King's College London, London, UK
    index: 1
  - name: The Alan Turing Institute, The British Library, London, UK
    index: 2
  - name: eResearch, King's College London, London, UK
    index: 3
  - name: PharosAI, London, UK
    index: 4
  - name: The Francis Crick Institute, London, UK
    index: 5
  - name: Barts Life Sciences, Barts Health NHS Trust, London, UK
    index: 6
  - name: Department of Applied Mathematics and Theoretical Physics, University of Cambridge, Cambridge, UK
    index: 7
date: 27 October 2026
bibliography: paper.bib
---

# Summary

Artificial intelligence (AI) represents a transformative opportunity for precision medicine, with the potential to radically improve patient outcomes [@Verghese2023ComputationalPI; @Song2023ArtificialIF]. Advances in computational pathology are enabling the analysis of complex histopathological data at unprecedented scale and depth. By combining modern computer vision, machine learning, and pathology, researchers can predict molecular biomarkers [@Dey2025GeneratingCG], detect morphological and tissue patterns [@chen_normal_2026], and develop predictive models for diagnostics, prognosis [@Verghese2023MultiscaleDL; @Verghese2026TowardTA] and treatment response to complement human expertise [@vanderLaak2021DeepLI].

Whole slide images (WSIs), resulting from the digitisation of histopathology slides, offer valuable spatial and morphological insights that can deepen our understanding of cancer biology. However, their size (gigapixel-scale), complexity, and variability introduce significant computational and standardisation challenges for downstream tasks [@mcgenity_artificial_2024]. Preprocessing WSIs, including tissue detection, tessellation (splitting into smaller tiled images), stain normalisation [@Vahadane2016StructurePreservingCN; @Macenko2009AMF], and annotation parsing are essential steps before any downstream AI analysis [@Pocock2022TIAToolboxAA]. Building robust and reproducible pipelines for WSI preprocessing is fundamental to computational pathology research. However, existing workflows often rely on ad hoc proprietary scripts, fragmented tools, and inconsistent formats, making standardisation and reproducibility difficult.

PySlyde is a lightweight, open-source Python toolkit built on top of OpenSlide [@GOODE201327], designed to address this gap and provide an intuitive approach to quickly preprocess WSIs. It provides a simple API to perform WSI loading, annotation handling, tissue detection, tile generation, and feature extraction with support for the latest histopathology foundation models. PySlyde aims to lower the entry barrier for computational pathology researchers, standardise preprocessing workflows, and accelerate the development of AI-ready datasets for computational pathology research, enabling researchers to focus on model development and other downstream tasks.

![Schematic overview of the WSI processing workflow supported by PySlyde, illustrating the core functionalities across the main classes and modules `Slide`, `WSIParser`, `FeatureGenerator`, and `IO`. Top row, from left to right: (i) WSI loading using compatible formats through OpenSlide; (ii) annotation mask generation with support for QuPath or ImageJ formats; and (iii) preprocessing steps such as tissue detection. Bottom row, from left to right: (iv) tessellation of WSIs into tissue tiles using the `WSIParser` class; (v) feature extraction from tiles with support for pretrained encoders such as Virchow2, H-optimus-0, H-optimus-1, Prov-gigapath, or UNI; and (vi) structured storage of tile embeddings and metadata using RocksDB (via Rocksdict), NumPy, or LMDB.\label{fig:workflow}](fig1.png){ width=100% }

# Statement of Need

WSI preprocessing is a foundational but time-consuming step in computational pathology. Common tasks, such as annotation parsing, binary and annotation mask generation, stain normalisation, and tessellation often involve custom scripts, multiple packages and ad hoc pipelines built for a single dataset or project. This fragmentation hinders reproducibility, increases technical debt, and slows down integration of AI into diagnostic pathology [@bilal2025foundationmodelscomputationalpathology].

While powerful frameworks exist for model training and inference, few provide a simple, consistent interface for preparing WSIs at scale. In particular there is limited capability, within existing pathology packages, to integrate contributions from clinicians (such as pathologist annotations) into the computational pathology research preprocessing pipeline. PySlyde directly addresses this unmet need by providing a modular, well-documented, and extensible preprocessing toolkit that integrates seamlessly with existing ecosystems, including OpenSlide, PyTorch, and modern foundation models enabling researchers to build reproducible, scalable pipelines with minimal code.

# State of the Field

Several open-source tools support WSI analysis in computational pathology. At the foundational level, OpenSlide [@GOODE201327] provides low-level image access and metadata retrieval across vendor-specific formats, underpinning higher-level preprocessing libraries. TIAToolbox [@Pocock2022TIAToolboxAA] provides a broad collection of tissue image analysis tools, including WSI reading, tissue masking, patch extraction, stain normalisation, model inference, and visualisation. It supports annotation, storage, and GeoJSON import, and foundation model feature extraction. PathML [@Rosenthal2022; @Omar2025] supports diverse pathology imaging formats and modular preprocessing pipelines, including tissue detection, stain normalisation, tile masks, metadata and parallel processing. Slideflow [@Dolezal2024] combines WSI preprocessing with model training, multiple-instance learning, and feature extraction using seven documented pathology-specific pretrained encoders. PySlyde provides capability for additional encoders to be incorporated as the state of the art evolves. Specialised tools address distinct stages of this workflow: TRIDENT [@zhang2025standardizing] focuses on large-scale tissue segmentation, patch extraction, and foundation-model embeddings, while HistoQC [@Janowczyk2019HistoQCAO] provides tissue quality assessment, artefact masks, and cohort-level quality review.

In contrast, PySlyde's contribution is a focused, modular workflow combining annotation-aware preprocessing, configurable tiling, feature extraction, and storage (\autoref{fig:workflow}). It supports annotations from QuPath [@Bankhead2017QuPathOS] and ImageJ [@Schneider2012NIHIT], together with externally generated masks from tools such as HistoQC, allowing labelled regions to guide mask generation and tile selection. Slide-level spatial coordinates enable interoperability with geospatial libraries such as GeoPandas and Shapely, facilitating spatial analysis workflows that extend beyond traditional image processing pipelines. Extensible encoder interfaces incorporate pathology foundation models such as Virchow2 [@Zimmermann2024Virchow2SS], H-optimus-0 [@hoptimus2024], and UNI [@Chen2024TowardsAG], while file outputs, LMDB [@lmdb] and RocksDB [@rocksdb], accommodate different downstream access patterns. PySlyde addresses a specific gap in the current ecosystem: providing a minimal, modular preprocessing backbone that integrates complex histopathology, WSI annotation handling, geospatial representations, foundation model feature extraction, and efficient storage within a single lightweight framework.

# Software Design

## Architecture

PySlyde is a lightweight and modular WSI preprocessing framework that enables researchers to integrate specific preprocessing stages into existing machine learning workflows, rather than providing a tightly coupled end-to-end pipeline.

The `Slide` class represents a single WSI with its annotations and metadata, providing spatial masking and region extraction. It inherits directly from OpenSlide, avoiding reimplementation of vendor-specific readers; format support depends on the installed OpenSlide version. The `Annotations` class parses supported annotation formats into labelled coordinate sequences for mask generation.

The `WSIParser` class manages spatial partitioning, tile selection and extraction. Separating sampling from slide representation allows a slide to be processed using different boundaries, tile dimensions, strides and pyramid levels, enabling gigapixel images to be processed efficiently under different region-selection and magnification strategies.

The `FeatureGenerator` class encapsulates model construction, checkpoint loading, image transforms, and embedding generation behind a common encoder interface. `WSIParser` coordinates feature extraction through this interface, keeping model-specific operations outside the tiling logic.

The `IO` module provides persistence through file-based outputs and key–value stores, including LMDB [@lmdb] and RocksDB [@rocksdb]. Storage-specific operations are delegated to writer components, allowing extraction outputs to be directed to different backends.

## Data Flow

A typical processing workflow begins with a WSI and optional annotations or externally generated label masks (\autoref{fig:workflow}). Annotations can be rasterised into masks, while annotation boundaries, tissue detection, or user-specified regions define the processing area. The `pyslyde.masks` interface provides access to rasterised masks stored at full or reduced resolution through a common level-0 coordinate system. Within the selected area, `WSIParser` first generates and stores tile coordinates according to the sampling configuration. These locations can be filtered using mask-label coverage or reduced by random sampling. Alternatively, `WSIParser.filter_by_func` reads candidate tiles and applies a user-supplied rejection function, for example, to exclude tiles with entropy below a threshold or mean pixel intensity above a threshold. The parser retains the selected coordinates rather than caching the images.

Following selection, `WSIParser.extract_tiles` reads the retained image regions on demand at the configured resolution and yields each RGB tile with its coordinates. Optional preprocessing includes tile-level masking and stain normalisation. `WSIParser.extract_masks` separately yields the corresponding regions from a supplied mask. For feature extraction, `WSIParser.extract_features` reads each retained tile and passes it to `FeatureGenerator`, which applies encoder-specific image transforms, runs inference, and validates the resulting embedding. Each embedding is yielded with its source coordinates. These methods yield tiles, masks, and embeddings through separate generators with a shared coordinate–array output structure. Storage writers consume these pairs incrementally, saving images or arrays to the selected backend without first collecting all tiles or embeddings in memory. Optional embedding postprocessing is provided by `pyslyde.util.pca`, which supports incremental principal component analysis (PCA) fitting in batches from generated or stored embeddings. The utility returns a fitted PCA model, which the user can then apply to reduce embedding dimensionality and save the resulting vectors. `Stitching` enables users to reconstruct a processed slide region from saved image or mask patches using their spatial coordinates. This optional utility supports visual inspection, with configurable overlap handling and output resizing.

## Design choices and trade-offs

Several architectural trade-offs guided this design. PySlyde prioritises modularity over a monolithic pipeline structure. While tightly integrated frameworks simplify end-to-end workflows, they constrain researchers to predefined processing stages. PySlyde separates spatial sampling, encoder inference and persistence to allow these stages to be configured independently. PySlyde builds on OpenSlide [@GOODE201327] for WSI access. This reduces maintenance overhead and improves interoperability with existing pathology infrastructure. Annotation parsers convert supported inputs into a common representation of labelled coordinate sequences. This allows downstream mask generation and region selection to operate independently of the annotation source, enabling collaboration with a diverse clinical team; however, each format requires a maintained parser and explicit handling of its coordinate conventions and geometry types. PySlyde supports both file-based outputs and key-value storage through LMDB and RocksDB, accommodating different downstream access patterns but introducing backend dependencies and maintenance requirements. The core installation has a small dependency set, while deep-learning and storage backends (PyTorch, TensorFlow, RocksDB) are optional extras installed only when needed.

# Research Impact Statement

PySlyde has been used in multiple ongoing computational pathology projects within the [Cancer Bioinformatics Team](https://www.kcl.ac.uk/research/cancer-bioinformatics) at King's College London (London, UK), including multimodal outcome prediction studies in breast, head and neck, and pan-cancer cohorts, with several manuscripts currently under review or in preparation [@Verghese2023MultiscaleDL; @Verghese2026TowardTA]. It is also used within the PharosAI Research Ventures Catalyst programme for large-scale histopathology and spatial transcriptomics data curation across collaborating institutions including Guy's and St Thomas' NHS Foundation Trust, Queen Mary University of London, Barts Health NHS Trust, and King's College London. These applications, alongside a poster at the [*ESMO AI Congress, Berlin 2025*](https://www.esmorwd.org/article/S2949-8201(25)00483-7/fulltext), demonstrate its immediate research utility and support expectations for wider adoption within computational pathology workflows.

# AI Usage Disclosure

AI-assisted development tools (e.g., Cursor [@cursor]) were used to support limited refactoring and code maintenance tasks. AI-assisted changes were reviewed through standard code review and Continuous Integration/Continuous Delivery (CI/CD) validation processes on GitHub to ensure correctness and reliability. OpenAI Codex [@codex] was used to assist with generating and debugging code for the core mathematical operations of the Macenko and Vahadane stain normalisation methods. Claude Sonnet 5.5 was used to assist code refactoring as part of the review process. The authors reviewed, modified, and tested the generated code and take responsibility for the final implementation and results. GPT-5.1 and GPT-5.2 were also used to support the writing, reviewing, and editing of this manuscript, with all final content verified and edited by the authors. We take responsibility for the final content of this work, including text, code, claims or artefacts produced with the aid of generative AI.

# Maintenance and Availability

PySlyde is actively maintained by contributors from PharosAI, King's College London, The Alan Turing Institute, The Francis Crick Institute, and Barts Health NHS Trust. The project is hosted on GitHub under an MIT license and follows open development practices, including community issue tracking and pull request review. Continuous integration is implemented via GitHub Actions, with automated testing across supported Python versions to ensure reliability and stability. The codebase includes unit tests and example workflows to support reproducibility and long-term maintainability. Source code, installation instructions, and documentation are freely available at [https://github.com/PharosKCL/pyslyde](https://github.com/PharosKCL/pyslyde). Users and contributors are encouraged to submit issues, propose enhancements, and extend the toolkit to support emerging pathology and biomedical imaging analysis.

# Author Contributions

G.\ V. developed the original PySlyde framework and initial codebase. C.\ E. subsequently undertook substantial architectural refactoring and extension of the software, including slide-processing and masking components, annotation and data I/O functionality, feature-extraction and model-loading infrastructure, input validation, stitching and error handling, and associated unit and integration testing. A.\ Baptista, H.\ R., E.\ P., M.\ L., A.\ Bhalla, F.\ M., and M.\ P. extended the functionality through annotation handling, preprocessing, stain normalisation, encoder integration, error handling, testing and documentation. M.\ P., E.\ P., and C.\ P. developed and executed the unit tests. E.\ I.-S., C.\ P., J.\ G., and F.\ Z. assisted with troubleshooting and software review. L.\ R. provided pathologist insight. G.\ V., A.\ Baptista, C.\ E., and H.\ R. wrote the manuscript, and A.\ G., C.\ R.\ S.\ B., and D.\ P.\ C. reviewed it.

# Acknowledgements

We thank members of the King's College London Cancer Bioinformatics Team, the PharosAI Programme, and collaborators at The Alan Turing Institute, The Francis Crick Institute and Barts Life Sciences for feedback, testing, and support. Holly Rafique, Pre-Doctoral Fellow NIHR303406, is funded by the NIHR, Anita Grigoriadis, Gregory Verghese, Mengyuan Li, Elizabeth Ing-Simmons, Concetta Piazzese, Fan Zhang, and Enrico Parisini are funded by the UK government, Research Ventures Catalyst Programme, Department for Science, Innovation and Technology, and the Guy's Cancer Charity under PharosAI for this research project. Anthony Baptista, Chima Eke, and Anita Grigoriadis acknowledge support from the CRUK City of London Centre Award [CTRQQR-2021/100004]. Christopher R.S. Banerji is supported by a King's College London AI+ Fellowship. Dinis Pedro Calado acknowledges support from The Francis Crick Institute, which receives core funding from Cancer Research UK (CC2078), the UK Medical Research Council (CC2078), and the Wellcome Trust (CC2078). Dinis Pedro Calado and Anita Grigoriadis acknowledge support from the UK Medical Research Council (MR/W025221/1). Lucy Ryan is funded by the Pathological Society of Great Britain and Ireland and the Jean Shanks Foundation (JSPS CPF 1023 05). The views expressed in this publication are those of the author(s) and not necessarily those of the NIHR.

# References
