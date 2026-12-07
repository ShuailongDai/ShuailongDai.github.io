---
permalink: /
title: "Biography"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---
<style>
.page__title {
  color: #0066cc !important;
}
</style>




I am a power systems engineer and researcher with experience spanning academic research, industrial innovation, and practical power-system stability studies. My work has focused particularly on the stability of renewable-rich power systems, grid-connected power converters, impedance-based stability analysis, electromagnetic transient (EMT) simulation, grid-forming technologies, and interactions associated with inverter-based resources.

<br><br><br><br>




📖 Educations and Working experiences
======
- 2024.03 - Now,    Engineer,  National Energy System Operator, UK
- 2020.09 - 2024.3, Ph.D,      University Of Birmingham, UK
- 2018.09 - 2020.6, MPhil,    China Three Gorges University, China
- 2014.09 - 2018.6，Becholar  China Three Gorges University, China
<br>



<br><br>

# 🔥 News
20260805 CIGRE Workshop: Grid-coupled Power Converter-Based Renewable Energy Systems: Digitalisation and AI Applications

Title: Key Challenges and Opportunities for Stability Analysis and Tool Developments

<img width="4640" height="2608" alt="微信图片_20260809165646_278_49" src="https://github.com/user-attachments/assets/c2e9ecf1-5b5b-48ee-b575-ebfc6b28a59c" />

------

20250516 CIGRE UK B4 Technical Liaison Meeting 
Title: Frequency Scan Toolbox, a data-driven solution for impedance-based stability analysis





<br><br><br><br>
# 💡 Projects

<br><br>
 FDNE <br><br>

The increase in inverter-based resources (IBRs) introduces new challenges for electromagnetic transient (EMT) modelling and stability analysis. The traditional short-circuit strength based Thevenin equivalents are no longer sufficient, which fail to capture the frequency-dependent impedance characteristics of the network.  
  
The proposed approach fills this modelling gap by a Frequency-Dependent Network Equivalent (FDNE) for the transmission network. The FDNE is a data-driven model that accurately reproduces the network’s voltage-current behaviour across a broad range of frequencies. The aim of this 18-month project will be implemented via five work packages.  
  
The FDNE solution directly supports NESO’s objectives of improving system operability and resilience in a high-IBR future. It offers a fast, accurate, and flexible simulation toolset that streamlines compliance processes and empowers users, all while maintaining confidentiality.   

<br><br>
 Hybrid Frequency Domain Assessment for Networks with IBRs <br><br>

This project aims to evaluate and verify a hybrid frequency domain methodology for power system stability analysis, assessing its suitability for networks with high penetrations of inverter-based resources. The work involves reviewing existing impedance scanning practices, applying device level impedance scans and grid frequency sweeps using a hybrid approach, comparing results against established EMT (Electromagnetic Transient) based methods, and validating frequency domain findings through time domain simulations. The project will be delivered over a 12-month period, progressing from initial scoping and review through application, comparison, verification, and final reporting. Expected outcomes include a validated hybrid stability assessment method, comparative evidence of accuracy and efficiency, and documented results to support future stability studies. 
<br><br>
D3
------
<br><br><br><br>


# 🎖️ Professional Honors

- GELA Global Sustainability Youth Leaders (35 under 35), 2026.4
- Early graduation from master's program (the only one in the college)，2020.06
  
<br><br><br><br>

Research Interests
======

1. Impedance-based stability analysis
------
Since the OEM provides a black box model, the system operator has no way of knowing its internal controls and parameters. The measurement-based impedance stability analysis method can obtain the impedance information of the system by injecting harmonic signals, and then analyze the stability of the system according to the Nyquist stability criterion.



2. Grid-forming control
------
As new energy equipment replaces traditional generators in modern power systems, the inertia of the system decreases, and the resulting instability becomes more frequent. Although the networking control method has advantages such as black start and providing inertia for the system, its control interaction phenomenon also causes some potential unstable factors.

<br><br>



# 📝 Publications 
------
[1]  Immittance Model Estimation of Grid-connected VSCs: A Dual-linear Dependence https://www.techrxiv.org/doi/abs/10.36227/techrxiv.175877878.86417969

[2] Series-connected battery equalization system: A systematic review on variables, topologies, and modular methods. |Shuailong Dai, Feiran Zhang, Xiao Zhao |https://doi.org/10.1002/er.7053
<br><br>
[3] Analysis, design and implementation of flexible interlaced converter for lithium battery active balancing in electric vehicles

<!--
Getting started
======
1. Register a GitHub account if you don't have one and confirm your e-mail (required!)
1. Fork [this template](https://github.com/academicpages/academicpages.github.io) by clicking the "Use this template" button in the top right. 
1. Go to the repository's settings (rightmost item in the tabs that start with "Code", should be below "Unwatch"). Rename the repository "[your GitHub username].github.io", which will also be your website's URL.
1. Set site-wide configuration and create content & metadata (see below -- also see [this set of diffs](http://archive.is/3TPas) showing what files were changed to set up [an example site](https://getorg-testacct.github.io) for a user with the username "getorg-testacct")
1. Upload any files (like PDFs, .zip files, etc.) to the files/ directory. They will appear at https://[your GitHub username].github.io/files/example.pdf.  
1. Check status by going to the repository settings, in the "GitHub pages" section

Site-wide configuration
------
The main configuration file for the site is in the base directory in [_config.yml](https://github.com/academicpages/academicpages.github.io/blob/master/_config.yml), which defines the content in the sidebars and other site-wide features. You will need to replace the default variables with ones about yourself and your site's github repository. The configuration file for the top menu is in [_data/navigation.yml](https://github.com/academicpages/academicpages.github.io/blob/master/_data/navigation.yml). For example, if you don't have a portfolio or blog posts, you can remove those items from that navigation.yml file to remove them from the header. 

Create content & metadata
------
For site content, there is one markdown file for each type of content, which are stored in directories like _publications, _talks, _posts, _teaching, or _pages. For example, each talk is a markdown file in the [_talks directory](https://github.com/academicpages/academicpages.github.io/tree/master/_talks). At the top of each markdown file is structured data in YAML about the talk, which the theme will parse to do lots of cool stuff. The same structured data about a talk is used to generate the list of talks on the [Talks page](https://academicpages.github.io/talks), each [individual page](https://academicpages.github.io/talks/2012-03-01-talk-1) for specific talks, the talks section for the [CV page](https://academicpages.github.io/cv), and the [map of places you've given a talk](https://academicpages.github.io/talkmap.html) (if you run this [python file](https://github.com/academicpages/academicpages.github.io/blob/master/talkmap.py) or [Jupyter notebook](https://github.com/academicpages/academicpages.github.io/blob/master/talkmap.ipynb), which creates the HTML for the map based on the contents of the _talks directory).

**Markdown generator**

The repository includes [a set of Jupyter notebooks](https://github.com/academicpages/academicpages.github.io/tree/master/markdown_generator
) that converts a CSV containing structured data about talks or presentations into individual markdown files that will be properly formatted for the Academic Pages template. The sample CSVs in that directory are the ones I used to create my own personal website at stuartgeiger.com. My usual workflow is that I keep a spreadsheet of my publications and talks, then run the code in these notebooks to generate the markdown files, then commit and push them to the GitHub repository.

How to edit your site's GitHub repository
------
Many people use a git client to create files on their local computer and then push them to GitHub's servers. If you are not familiar with git, you can directly edit these configuration and markdown files directly in the github.com interface. Navigate to a file (like [this one](https://github.com/academicpages/academicpages.github.io/blob/master/_talks/2012-03-01-talk-1.md) and click the pencil icon in the top right of the content preview (to the right of the "Raw | Blame | History" buttons). You can delete a file by clicking the trashcan icon to the right of the pencil icon. You can also create new files or upload files by navigating to a directory and clicking the "Create new file" or "Upload files" buttons. 

Example: editing a markdown file for a talk
![Editing a markdown file for a talk](/images/editing-talk.png)

For more info
------
More info about configuring Academic Pages can be found in [the guide](https://academicpages.github.io/markdown/), the [growing wiki](https://github.com/academicpages/academicpages.github.io/wiki), and you can always [ask a question on GitHub](https://github.com/academicpages/academicpages.github.io/discussions). The [guides for the Minimal Mistakes theme](https://mmistakes.github.io/minimal-mistakes/docs/configuration/) (which this theme was forked from) might also be helpful.
-->
