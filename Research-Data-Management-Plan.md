> [[Home]] ▸ **Research Data Management Plan**

---

### Data Collection

#### What data will you collect or create?

The data used in this project will be collected entirely from EPSRC’s Grants on the Web (GoW) service. The service comprises on a collection of web pages documenting EPSRC’s grant data from a number of different perspectives such as: research areas and topics, industrial sector, scheme, socio-economic scheme, themes, region and so on.

Both past and current data will be collected:

* Current data will collected through the Grant Portfolio page;
* Past data will be collected using the Past Grant Portfolio page;

The Grant Portfolio and Past Grant Portfolio pages are nearly identical, however still hold some differences. The Past Grant Portfolio page allows provides the ability to select a start or end date or a start and end date and will provides grants accordingly. This project uses the Past Grant Portfolio page to collect grant information between two periods: 1990-2000 and 2000-2010. In contrast, the Grant Portfolio page has a more tree-like layout which allows a categorised access to the grants by different entities such as research areas and topics, industrial sector, scheme etc. This Project uses the Grant Portfolio to collect current grant information.

Each grant page consists of the researchers working on that project and the GoW service provides links to each researcher. This project also uses the researcher data from each current and past grant.

Using the collected data from EPSRC, a number of networks will be created for analysis and visualisation purposes. Files consisting of the statistics and visualisation of the networks will also be created.

I anticipate that the data produced will amount to approximately 360 MB.

#### How will the data be collected or created?

The data is provided in the form of web content on a web page. This means that a web scraper will be developed in order to scrape the data from the EPSRC’s GoW service. A web-scraper navigates to web pages and extracts data that lies under the specified HTML tags. The web scraper will be developed in the Python programming language.

The collected data will be formatted into a suitable network format which and a number of networks will be created using Gephi, a graph visualisation software. Other derivations of the networks will also be created programmatically in Python and using the Jetbrains PyCharm IDE. The networks will initially be stored as .tsv file and as the analysis progresses they will also be stored as .gephi and .graphml files. The statistics of each network will be stored as .txt files, while the visualisation of each network will be stored as .png files.

### Documentation and Metadata

#### What documentation and metadata will accompany the data?

The data will be accompanied by the following contextual documentation:

* GitHub Wiki documenting the entire project including the data collected;
* text files detailing the statistics of each network;
* graphics showcasing the process undertaken in creating the networks;

Files and folders will be named according to a pre-agreed naming convention. The final dataset as stored on GitHub will also be accompanied by a README file listing the contents of the other files and outlining the file-naming convention used.

### Ethics and Legal Compliance

#### How will you manage any ethical issues?

There are no ethical issues regarding the generation of results in this project. There is no human subject or samples involved.

#### How will you manage copyright and Intellectual Property Rights (IPR) issues?

This project is being carried out as part of a Masters Degree in Web Science and Big Data Analytics at University College London. The intellectual property rights are set out by the University.

### Storage and Backup

#### How will the data be stored and backed up during the research?

The data will be stored in a private GitHub repository. Once the project is considered complete, the repository will be made public.

#### How will you manage access and security?

The data will be stored in a GitHub repository. GitHub’s security information can be found at the following web address: [https://help.github.com/articles/github-security/](https://help.github.com/articles/github-security/).

### Selection and Preservation

#### Which data are of long-term value and should be retained, shared, and/or preserved?

Any data from this research which would contribute to the potential future work will be considered to be of long-term value and will be retained and preserved.

#### What is the long-term preservation plan for the dataset?

The data from this research which would contribute to the potential future work will be stored in a repository on GitHub which will be made public once the project is considered complete. Where possible files will be stored in open archival formats e.g. word files converted to .txt files and excel files converted to .csv. Where this is not possible information on software used and version number will be included.

### Data Sharing

#### How will you share the data?

The data will be shared with UCL and the supervisor of this project when the project will be submitted for marking. Additionally, this project including the data collected will be made available within a public GitHub repository, once the project is considered complete. Other users will be able to download and fork the project’s source code and data and potentially contribute to future work.

#### Are any restrictions on data sharing required?

There will be no restrictions on data sharing.

### Responsibilities and Resources

#### Who will be responsible for data management?

The researcher will be responsible for:

* data capture;
* data management;
* metadata production;
* storage and backup;
* data archiving;
* data sharing;

#### What resources will you require to deliver your plan?

The researcher already has the required software to implement the data collection plan.