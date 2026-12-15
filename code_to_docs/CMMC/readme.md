## Autogenerating Regulatory Compliance Templates

As a technical writer, I was tasked with writing compliance documentation for each requirement in the [CMMC Assessment Guide Level 2](https://dodcio.defense.gov/Portals/0/Documents/CMMC/AssessmentGuideL2v2.pdf).  The guide was published in PDF format with detailed security requirements.  For example, here's a partial list of Access Controls from the Table of Contents.

<img src="access_control.jpg" width="600" alt="CMMC Access Controls">

When I read it, I realized that each security requirement had a section header with requirement number, name, and a statement defining the requirement.  Each security requirement also had assessment objectives, potential assessment methods and objects, a discussion from NIST SP 800-171 plus further discussion topics that included examples.  Finally, each section ended with a list of references.  Here is a snap shot of the key security requirements for Access Controls.  

<img src="access_control_sec_req.jpg" width="600" alt="Sample of CMMC Access Controls security requirements">

This format made it possible for me to write a python script to parse the content from the guide and generate templates in HTML format. Not only did this save hours of re-typing, it ensured accuracy and completeness.

<img src="cmmc_circle.png" width="600" alt="CMMC User Interface">

About the same time, I was working on another project called "Gearing up for Compliance".  Graphics of wheels and gears inspired this easy-to-read user interface that provides quick access to each template.  Users click on a piece of the "CMMC pie" to drill down to a list of templates, then, click on a link to select a template.

<img src="access_control.png" width="600" alt="CMMC Access Controls">

<img src="ac_template.png" width="600" alt="CMMC Access Control Template">

Because the template contained precise verbiage from the guide, the team did not have to flip back and forth to the guide when questions arose about requirements.

*CMMC 2.0 was scheduled to begin in November 2026, but it has been suspended while a comprehensive review of the program is undertaken [1].* 

---

References


[1] [About CMMC](https://dodcio.defense.gov/cmmc/About/)
