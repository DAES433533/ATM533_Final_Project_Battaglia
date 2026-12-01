# The 2026 Wilton EF1, A Case Study

<img src="images/WiltonEF1.png" alt="thumbnail" width="700"/>

[![nightly-build](https://github.com/ProjectPythia/cookbook-template/actions/workflows/nightly-build.yaml/badge.svg)](https://github.com/ProjectPythia/cookbook-template/actions/workflows/nightly-build.yaml)
[![Binder](https://binder.projectpythia.org/badge_logo.svg)](https://binder.projectpythia.org/v2/gh/ProjectPythia/cookbook-template/main?labpath=notebooks)
[![DOI](https://zenodo.org/badge/475509405.svg)](https://zenodo.org/badge/latestdoi/475509405)

## Motivation

This notebook will explore the extraction of atmospheric and topography features that could influence the progression
of a supercell and tornado using HRRR, DEM and NCEI Data. A brief case study of one tornado will be conducted using HRRR
data to explore the forecast and compare against observations. Additionally, a larger dataset will be constructed of 
numerous tornado cases across the Northeast US to perform a k-Nearest Neighbor algorithm to demonstrate potential
signifcance of terrain based features. 

## Authors

[Erin Battaglia](https://github.com/noreasterresearch)



## Structure

### Section 1: Extracting Features from HRRR, DEM's, and NCEI Storm Events Database

---

<p style="font-family: 'Times New Roman', monospace; font-size: 20px;">- Storm Events Data from NCEI</p>
<p style="font-family: 'Times New Roman', monospace; font-size: 20px;">- Digital Elevation Model Extraction</p>
<p style="font-family: 'Times New Roman', monospace; font-size: 20px;">- Using Herbie + Feature Constructions using HRRR and DEM Data</p>
<p style="font-family: 'Times New Roman', monospace; font-size: 20px;">- Zenodo Data Access </p>

---

### Section 2: Wilton EF1, A Case Study

---

<p style="font-family: 'Times New Roman', monospace; font-size: 20px;">- The Forecast + Setting up the Herbie Datasets </p>
<p style="font-family: 'Times New Roman', monospace; font-size: 20px;">-  Upper Level Trough </p>
<p style="font-family: 'Times New Roman', monospace; font-size: 20px;">-  Wind Barb Terrain Plot </p>
<p style="font-family: 'Times New Roman', monospace; font-size: 20px;">-  Hodographs </p>
<p style="font-family: 'Times New Roman', monospace; font-size: 20px;">-  Moisture </p>
<p style="font-family: 'Times New Roman', monospace; font-size: 20px;">-  Virtual Potential Temperature + Wind Cross Terrain Plot </p>
<p style="font-family: 'Times New Roman', monospace; font-size: 20px;">-  Discussion on potential Terrain Influence </p>

---

### Section 3: Terrain Features Machine Learning

---

<p style="font-family: 'Times New Roman', monospace; font-size: 20px;">- Machine Learning using k - Nearest Neighbors on terrain and HRRR features</p>

---

## Running the Notebooks

You can either run the notebook using [Binder](https://binder.projectpythia.org/) or on your local machine.

### Running on Binder

The simplest way to interact with a Jupyter Notebook is through
[Binder](https://binder.projectpythia.org/), which enables the execution of a
[Jupyter Book](https://jupyterbook.org) in the cloud. The details of how this works are not
important for now. All you need to know is how to launch a Pythia
Cookbooks chapter via Binder. Simply navigate your mouse to
the top right corner of the book chapter you are viewing and click
on the rocket ship icon, (see figure below), and be sure to select
“launch Binder”. After a moment you should be presented with a
notebook that you can interact with. I.e. you’ll be able to execute
and even change the example programs. You’ll see that the code cells
have no output at first, until you execute them by pressing
{kbd}`Shift`\+{kbd}`Enter`. Complete details on how to interact with
a live Jupyter notebook are described in [Getting Started with
Jupyter](https://foundations.projectpythia.org/foundations/getting-started-jupyter).

Note, not all Cookbook chapters are executable. If you do not see
the rocket ship icon, such as on this page, you are not viewing an
executable book chapter.


### Running on Your Own Machine

If you are interested in running this material locally on your computer, you will need to follow this workflow:

(Replace "cookbook-example" with the title of your cookbooks)

1. Clone the `https://github.com/ProjectPythia/cookbook-example` repository:

   ```bash
    git clone https://github.com/ProjectPythia/cookbook-example.git
   ```

1. Move into the `cookbook-example` directory
   ```bash
   cd cookbook-example
   ```
1. Create and activate your conda environment from the `environment.yml` file
   ```bash
   conda env create -f environment.yml
   conda activate cookbook-example
   ```
1. Move into the `notebooks` directory and start up Jupyterlab
   ```bash
   cd notebooks/
   jupyter lab
   ```
