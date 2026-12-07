# Week 2 – Project Module 2
## Footprinting, Reconnaissance and Network Scanning

**Cybersecurity Internship | NetworkWalks | Batch B084**

---

## 1. Project Overview

This report documents practical cybersecurity learning activities involving the Google Hacking Database (GHDB), Google Dorking, footprinting, reconnaissance and network discovery using Zenmap.

The exercises explored how search engines index publicly available information, how Google search operators can locate documents and web resources, and how network-scanning tools can help identify devices and services within an authorised environment.

## 2. Objectives

- Understand the purpose of the Google Hacking Database.
- Learn how Google Dorks work.
- Use search operators to locate publicly indexed resources.
- Identify mathematics-related PDF documents.
- Understand potential security-camera exposures.
- Practise ethical reconnaissance.
- Explore network discovery using Zenmap in a controlled lab.

## 3. Tools and Resources

- Google Search
- Google Hacking Database (GHDB)
- Exploit Database
- Kali Linux
- Zenmap
- Nmap

---

## 4. Activities Performed

### 4.1 Task 1 – Security Camera Footprinting Using Google Dorks

**Objective:** To understand how Google Dorks can identify webpages associated with security-camera interfaces and potentially exposed resources.

The following search queries were studied during the exercise.

| No. | Google Dork | Purpose |
|---:|---|---|
| 1 | `intitle:"Webcamxp" inurl:8080` | Searches for pages with WebcamXP in the title and `8080` in the URL. |
| 2 | `intitle:"Webcam" inurl:Webcam.htm` | Searches for pages titled Webcam with `Webcam.htm` in the URL. |
| 3 | `intitle:"Webcam7"` | Searches for pages with Webcam7 in the title. |
| 4 | `intitle:"Webcam" inurl:webcam 8089` | Searches for Webcam in the title and webcam in the URL, with `8089` as an additional search term. |
| 5 | `intitle:"Webcam7" -inurl:domain html` | Excludes URLs containing the word `domain` while searching for the other terms. |
| 6 | `intitle:"Live View / - AXIS"` | Searches for pages with this phrase in the title. |
| 7 | `inurl:/view.shtml` | Searches for URLs containing `/view.shtml`. |
| 8 | `inurl:axis-cgi/jpg` | Searches for URLs containing the specified Axis-related path. |
| 9 | `intitle:"EvoCam" inurl:"webcam.html"` | Searches for pages with EvoCam in the title and `webcam.html` in the URL. |
| 10 | `allintitle:"Network Camera NetworkCamera"` | Searches for pages containing all specified terms in the title. |

**Observation**

During the reconnaissance exercise, one search result appeared to display a live camera feed belonging to an unknown third party. I did not continue accessing, testing or attempting to authenticate to the camera. The URL has been withheld to protect the privacy of the owner.

This observation is documented as a **suspected exposure, not a confirmed vulnerability**.

**Ethical considerations**

- I did not attempt unauthorised access.
- I did not attempt to bypass authentication.
- I did not save or distribute private camera footage.
- I withheld the URL of the suspected third-party exposure.
- I recognised that further testing requires explicit permission.

### 4.2 Task 2 – Finding Mathematics PDF Documents Using Google Dorks

**Objective:** To use Google search operators to identify mathematics-related PDF documents and educational resources indexed by search engines.

The following ten mathematics resources were identified during the exercise.

1. **Just the Maths**
   - Website: [mathcentre.ac.uk](https://www.mathcentre.ac.uk/)
   - PDF: [Open the PDF](https://www.mathcentre.ac.uk/resources/uploaded/hobsonajjustthemaths20021296smcetp.pdf)
   - Google Dork used: To be confirmed from original search history.
   - Username/password: Not required for the public resource.

2. **Cambridge International AS and A Level Mathematics – Statistics**
   - Website: `irp-cdn.multiscreensite.com`
   - PDF: [Open the PDF](https://irp-cdn.multiscreensite.com/721e955d/files/uploaded/Cambridge%20International%20AS%20and%20A%20Level%20Mathematics%20Statistics.pdf)
   - Google Dork used: To be confirmed from original search history.
   - Username/password: Not recorded.

3. **Introductory Statistics 2e**
   - Publisher: OpenStax
   - PDF: [Open the PDF](https://assets.openstax.org/oscms-prodcms/media/documents/Introductory_Statistics_2e_-_WEB.pdf)
   - Google Dork used: To be confirmed from original search history.
   - Username/password: Not required for the public resource.

4. **Introduction to Mathematical Statistics**
   - Website: `minerva.it.manchester.ac.uk`
   - Authors: Robert V. Hogg, Joseph W. McKean and Allen T. Craig
   - PDF: [Open the PDF](https://minerva.it.manchester.ac.uk/~saralees/statbook2.pdf)
   - Google Dork used: To be confirmed from original search history.
   - Username/password: Not recorded.

5. **Statistics and Probability – Draft**
   - Institution: Ohio Department of Education
   - Website: [education.ohio.gov](https://education.ohio.gov/)
   - PDF: [Open the PDF](https://education.ohio.gov/getattachment/Topics/Learning-in-Ohio/Mathematics/Ohio-s-Learning-Standards-in-Mathematics/SP-MATH-Standards.pdf)
   - Google Dork used: To be confirmed from original search history.
   - Username/password: Not required for the public resource.

6. **Introduction to Mathematical Statistics (Fourth Edition)**
   - Website: `faculty.ksu.edu.sa`
   - Authors: Robert V. Hogg and Allen T. Craig
   - PDF: [Open the PDF](https://faculty.ksu.edu.sa/sites/default/files/hogg_craig_-_introduction_to_mathematical_statistics_4th_edition1.pdf)
   - Google Dork used: To be confirmed from original search history.
   - Username/password: Not recorded.

7. **ST1215 – Introduction to Mathematical Statistics**
   - Institution: London School of Economics (LSE)
   - Website: [lse.ac.uk](https://www.lse.ac.uk/)
   - PDF: [Open the PDF](https://www.lse.ac.uk/asset-library/global-programmes/course-information-sheets/ST1215-Introduction-to-Mathematical-Statistics.pdf)
   - Google Dork used: To be confirmed from original search history.
   - Username/password: Not required for the public resource.

8. **MSc Bioinformatics – Mathematics, Probability and Statistics**
   - Institution: Imperial College London
   - Website: `www.ma.imperial.ac.uk`
   - PDF: [Open the PDF](https://www.ma.imperial.ac.uk/~das01/BioinformaticsMSc/Handouts/MScNotes.pdf)
   - Google Dork used: To be confirmed from original search history.
   - Username/password: Not recorded.

9. **Prerequisites for Success in Introductory Statistics**
   - Website: [ct.edu](https://www.ct.edu/)
   - Authors: Roxy Peck, Rob Gould and Jessica Utts
   - PDF: [Open the PDF](https://www.ct.edu/files/pdfs/Prerequisites%20for%20success%20in%20introductory%20statistics.pdf)
   - Google Dork used: To be confirmed from original search history.
   - Username/password: Not required for the public resource.

10. **Lecture Notes on Probability, Statistics and Linear Algebra**
    - Institution: Harvard University
    - Website: `people.math.harvard.edu`
    - PDF: [Open the PDF](https://people.math.harvard.edu/~knill/teaching/math19b_2011/handouts/chapters1-19.pdf)
    - Google Dork used: To be confirmed from original search history.
    - Username/password: Not recorded.

**Google Dorking patterns recorded during the exercise**

- `intitle:index.of "parent directory" mathematics pdf`
- `filetype:pdf mathematics`

The first query searches for indexed directory listings containing mathematics-related PDF material. The second narrows results to PDF documents related to mathematics.

**Learning outcome**

This exercise demonstrated how Google search operators can help locate educational resources, textbooks, lecture notes and other publicly indexed PDF documents. It also highlighted the importance of distinguishing between publicly accessible resources and materials that are authorised for redistribution.

### 4.3 Task 3 – Local Network Discovery Using Zenmap

**Objective:** To explore local network discovery and monitoring using Zenmap within a controlled laboratory environment.

Zenmap is the graphical user interface for Nmap. It provides a visual way to configure network scans, examine scan results and understand devices and services discovered within an authorised network.

I created a lab environment on my own laptop and used it to practise network discovery and monitoring. This provided a controlled environment for the exercise rather than scanning another person's network without permission.

**Network information supplied for the lab**

| Item | Value |
|---|---|
| Lab environment | Created on my personal laptop |
| IP address supplied | `192.168.56.1` |
| Subnet mask | `255.255.255.0` |
| CIDR notation | `/24` |
| Network address calculated from the supplied IP and mask | `192.168.56.0` |
| Broadcast address calculated from the supplied IP and mask | `192.168.56.255` |
| Number of PCs reported | 1 |

The subnet mask `255.255.255.0` corresponds to `/24`. The network and broadcast addresses above are calculated from the supplied IP address and subnet mask. The exact role of `192.168.56.1` (for example, the host-only adapter address or the scan target) should be confirmed against the lab configuration.

**Activities and concepts explored**

- Host discovery.
- Identification of active network devices.
- Open-port identification.
- Service discovery.
- Interpretation of scan results.
- Network visibility and monitoring.

**Scan evidence**

The exact Zenmap scan profile, target configuration, discovered hosts, ports and services should be documented from the saved Zenmap output or screenshots. They are not inferred in this report.

**Ethical considerations**

The scanning exercise was conducted in a lab environment created on my own laptop. I used this controlled environment to practise safely and avoid interfering with another person's network or devices. I understand that scanning systems outside my authorised environment requires explicit permission.

---

## 5. Key Technical Concepts Learned

- **Google Dorking:** The use of specialised Google search operators to locate specific information indexed by search engines.
- **`intitle`:** Searches for a word or phrase in a webpage's title.
- **`inurl`:** Searches for a word or phrase in a webpage's URL.
- **`-inurl`:** Excludes results whose URLs contain a specified term.
- **`allintitle`:** Searches for pages containing all specified terms in their titles.
- **`filetype`:** Restricts search results to a specified file type, such as PDF.
- **Zenmap:** A graphical interface for Nmap that assists with configuring scans and interpreting network-discovery results.
- **Discovery versus verification:** Finding a potentially exposed resource does not automatically confirm a vulnerability. Further testing requires appropriate authorisation.

## 6. Ethical Considerations

- All scanning must remain within an authorised scope.
- Publicly indexed information does not grant permission to access private systems.
- Private camera feeds must not be accessed, copied or distributed.
- Search findings must be documented accurately.
- Potential exposures must not be described as confirmed vulnerabilities without appropriate evidence.
- Practical testing should be performed only on systems owned by the researcher or covered by explicit permission.

## 7. Conclusion

The Week 2 exercises improved my understanding of footprinting, reconnaissance, Google Dorking and network discovery.

Through the GHDB exercise, I learned how search operators can identify publicly indexed resources, including security-camera-related webpages and mathematics PDF documents. I identified ten mathematics-related educational resources and studied different search patterns used to locate them.

The camera-footprinting exercise reinforced the importance of responsible reconnaissance and respecting the privacy of third-party systems.

The Zenmap exercise introduced me to graphical network scanning and the importance of identifying hosts, ports and services within an authorised network. Creating a lab on my own laptop provided a controlled environment in which to practise these concepts.

Overall, these activities strengthened my understanding of information gathering, network visibility, ethical security research and accurate technical documentation.
