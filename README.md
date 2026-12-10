# Dylan Dog Citation LODLAM Project

[![Live Demo](https://img.shields.io/badge/Live%20Website-GitHub%20Pages-blue)](https://alessandro-rocchi.github.io/project_InformationScienceandCH/)

A **Knowledge Organization / Cultural Heritage (LODLAM)** project modeling literary, cinematic, and cultural citations and inspirations in *Dylan Dog* as **Linked Open Data**, developed within the *Information Science and Cultural Heritage* course (Digital Humanities and Digital Knowledge, University of Bologna).

**Live project & documentation:** [alessandro-rocchi.github.io/project_InformationScienceandCH](https://alessandro-rocchi.github.io/project_InformationScienceandCH/)

![Dylan Dog Conceptual Model](images/DDConceptualModel.png)

---

## Overview & Semantic Pipeline

The project covers the end-to-end transformation from unstructured encyclopedic text to a validated RDF dataset and web presentation:

1. **Source Text & TEI-XML Encoding (`xml/dylanDog_TEI.xml`)**  
   Annotated domain entities (real and fictional people, places, organizations, bibliographic works) reconciled against authority files (**VIAF, OPAC SBN, GeoNames, Wikidata**).
2. **Conceptual Modeling & Custom OWL Ontology (`ontology/DDOntology.ttl`)**  
   Theoretical and Graffoo/yED conceptual models (`yED_files/`, `images/`) formalized into an OWL 2 ontology (via Protégé / OWL API and validated with Pellet), reusing **CIDOC-CRM, FRBRoo, Comic Book Ontology (`cbo`), PROV-O, Schema.org, Dublin Core Terms, FOAF,** and **DBpedia Ontology**.
   - Generated ontology documentation (LODE): `html/Dylan Dog Ontology.html`
3. **Transformation & Linked Data Generation (`python_scripts/`, `xslt/`)**  
   - **Python (`lxml`, `rdflib`)**: transforms the TEI-XML source into an HTML view (`html/dylanDog_py.html`) and an RDF/Turtle dataset (`rdf_dataset/dataset_dylandog.ttl`).
   - **XSLT 1.0**: renders the annotated text and dynamically populates the entities table in the browser (`script/script.js`, `xslt/dd_entities_XSLT.xslt`).
4. **Web Interface (`index.html`)**  
   Static site (HTML5, Bootstrap 5, custom CSS theme, client-side XSLT rendering) deployed via GitHub Actions to GitHub Pages.

---

## Repository Structure

- `index.html` — Main project website documenting the domain analysis, modeling choices, and entities table
- `xml/` — Source TEI-XML dataset (`dylanDog_TEI.xml`)
- `ontology/` — Custom OWL ontology in Turtle (`DDOntology.ttl`)
- `rdf_dataset/` — Generated RDF dataset in Turtle (`dataset_dylandog.ttl`)
- `python_scripts/` — Python scripts for HTML (`xml_to_html_python.py`) and RDF/Turtle (`xml_to_rdf.py`) generation
- `xslt/` — XSLT stylesheets (`dd_XSLT.xslt`, `dd_entities_XSLT.xslt`)
- `html/` — Generated HTML artifacts, LODE ontology docs, and diagram viewer
- `script/` & `style/` — Client-side JavaScript (`XSLTProcessor`) and custom CSS theme
- `yED_files/` & `images/` — Theoretical/conceptual `.graphml` models and exported PNG diagrams
- `data/` — Raw Wikipedia source text (`dylan dog_wikipedia.txt`)

---

## Local Setup & Usage

### Requirements
- Python 3.11+ (core scripts use `lxml` and `rdflib`; see `pyproject.toml`)

Install the core dependencies:
```bash
pip install lxml rdflib
```

### Run the website locally
Because the browser dynamically loads XML/XSLT files, serve the repository through a local HTTP server from the root directory:
```bash
python -m http.server 8000
```
Then open `http://localhost:8000/index.html`.

### Regenerate HTML and RDF outputs
```bash
# Generate annotated HTML from TEI-XML
python python_scripts/xml_to_html_python.py

# Generate RDF/Turtle dataset from TEI-XML
python python_scripts/xml_to_rdf.py
```
Outputs are written to `html/dylanDog_py.html` and `rdf_dataset/dataset_dylandog.ttl`.
