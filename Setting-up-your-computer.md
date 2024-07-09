# Setting up your computer

The following are the core tools we use in our projects. 

We recommend that anyone who will be working on our projects take the time to become familiar with GitHub and Git, as well as any of the other tools they will be using actively. We expect RAs to be proficient in all of the core tools.

__Individual GitHub repositories document their own requirements, including specific modules or libraries as well as software not listed here.__

<img src="https://tilburgsciencehub.com/img/build%20product.svg" width="300">

## Communication

- Please install Microsoft Teams (log in with your `@tilburguniversity.edu` email address)
- Please install Zoom (log in with the domain `tilburguniversity.zoom.us`; you will then be redirected to the Tilburg University login page).

## Collaboration and Coding

### GitHub & Git

- We store our project repositories on GitHub.
- We use Git to track changes to our code, using the default "main" branch for production, and self-named development branches for new features.
- We use "Issues" on GitHub to manage tasks and structure communication around projects. 
- We use "Projects" on GitHub to brainstorm/keep track about new ideas/tasks/stuff to work on ("backlog"), and manage our current [Scrum-like sprint](https://tilburgsciencehub.com/learn/scrum) in "to do's", "in progress", and "done".

Anyone who is new to Git / GitHub should start by reading the following GitHub guides:
- [An Interactive Tutorial to using GitHub](https://github.com/skills/introduction-to-github)
- [Get Started with Using Git and GitHub](https://tilburgsciencehub.com/learn/versioning)
- [The Most Important Git Commands You Should Know](https://tilburgsciencehub.com/use/git-bash)

DataCamp Courses:
* [Introduction to Git](https://www.datacamp.com/courses/introduction-to-git)
* [Git for Data Scientists](https://www.datacamp.com/courses/introduction-to-git-for-data-science)
* [GitHub Concepts](https://www.datacamp.com/courses/github-concepts)

For premium DataCamp subscription, please check out this link: _[Premium DataCamp access](https://www.datacamp.com/groups/shared_links/98b9065e22fed54a54b1f9821a070cc9b478c96953100c874ee85765a75b3cdf)_

Other valuable guides are:
* [Git Handbook](https://guides.github.com/introduction/git-handbook/)
* [Understanding the GitHub Flow](https://guides.github.com/introduction/flow/)
* [Mastering Issues](https://guides.github.com/features/issues/)
* [Mastering Markdown](https://guides.github.com/features/mastering-markdown/)

The book [Pro Git](https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control) is a standard source of more detailed documentation. It provides a good practical reference for how to execute specific tasks. It is freely available online.

For a deeper understanding, we recommend chapters 4-9 of the book [Version Control with Git](https://www.amazon.com/Version-Control-Git-collaborative-development-ebook/dp/B008Y4OR3A/ref=mt_kindle?_encoding=UTF8&me=&qid=1531951134). It provides a more detailed ground-up explanation of how Git works and why. Many aspects of Git are confusing to newcomers, and understanding the underlying structure will make your work more efficient (and less frustrating!).

**Setup Steps:** 

[Create a GitHub account and install the Git desktop / command line clients](https://help.github.com/articles/set-up-git/) and follow [these instructions](https://tilburgsciencehub.com/get/git) if you have troubles. Give your GitHub username to a team member who can give you permissions to the appropriate repositories.

### Git Large File Storage (LFS)

Git LFS is a separate piece of software that allows Git to handle large files. We require everyone running one of our repositories to have Git LFS installed because inadvertently committing large files directly can cause bad things to happen.

You can read more on [how to work with large files on GitHub here](https://tilburgsciencehub.com/use/git-lfs).

**Setup Steps:** 

[Install Git LFS](https://git-lfs.github.com/). Note that you only need to do step 1 under "Getting Started" at this point.

### Hugo
If you want to make changes to the website and see how these would look, you need to host the website locally with Hugo. You can read how to install Hugo on [this site](https://gohugo.io/getting-started/installing/).

To see how to run the site local see our [contribute page](https://tilburgsciencehub.com/topics/collaborate-share/project-management/engage-open-science/contribute-to-tilburg-science-hub/contribute/).

Some resources for learning more about building a website with Hugo are [our tutorial on Hugo](https://tilburgsciencehub.com/topics/collaborate-share/share-your-work/content-creation/hugo-website/hugo-website-overview/) or [this article](https://kinsta.com/blog/hugo-static-site/).

### Quarto 
For some projects Quarto may be useful to publish articles, reports, presentation, websites, blogs, and books. 

See [this comprehensive guide to using Quarto and explore multiple tutorials](https://quarto.org/docs/guide/).

## Data

We use a combination of different services for storing data. Check with your colleagues on which data storage service they expect you to use.

### Research Drive

[Research Drive](https://www.surf.nl/en/research-drive-securely-and-easily-store-and-share-research-data) is a data storage service by SURF, to store files that are too big for GitHub (even with LFS), files that need to be shared across multiple projects, archives from pre-GitHub projects, and other kinds of files that don't have a natural home in repositories (e.g., raw data). Think of it as a sort of Dropbox.

**Setup Steps:** 

If you are an employee at Tilburg University, you can request access to Research Drive by contacting the [Research Data Office](https://www.tilburguniversity.edu/intranet/research-support-portal/rdm/advice). Ask then a a member of your team to give you access to the appropriate directories you will need for your project(s).

**Accessing files:**

Use `rclone` to selectively access, download, upload, move and delete data on Research Drive. This will save you disk space - you won't need to download the entire project directory on your local disk.

**Setup Steps:** 

On your personal machine, run the command `brew install rclone` or download from [rclone.org](https://rclone.org/downloads/). On computing services and research clusters, make sure that `module load rclone` is in your `./bash_profile`. In either case, follow these [instructions to access Research Drive via `rclone`](https://wiki.surfnet.nl/display/RDRIVE/4.+Access+Research+Drive+via+Rclone).

### Amazon Web Services / AWS S3

Another service frequently used is AWS S3, which can be considered a commercial version of Research Drive. To access files, you need the so-called AWS command line interface (called `awscli`). Follow [these steps to install it on your computer](https://tilburgsciencehub.com/get/awscli).

Does your project involve AWS S3? Then please approach a team member (typically your team leader) to obtain the necessary login credentials.

## Stats & Coding Software


### R and RStudio

[R](https://www.r-project.org/) is one of the main statistical packages we use. Here are some of [our tips on how to learn R](https://tilburgsciencehub.com/learn/r). Some other good resources for learning R are the [Analysis](http://swcarpentry.github.io/r-novice-gapminder/) and [Programming](http://swcarpentry.github.io/r-novice-inflammation/) tutorials from Software Carpentry. [R4DS](https://r4ds.had.co.nz/) is a great introduction to all stages of the data analysis pipeline. [Datacamp](https://www.datacamp.com/) is a very useful set of interactive courses covering a wide range of topics; several introductory courses are free, while more advanced courses require a subscription.

**Setup Steps:** [Install R and RStudio](https://tilburgsciencehub.com/get/r/).

### Stata

[Stata](https://www.stata.com/) is the other main statistical package we use. Some resources for learning Stata are the [UNC Population Center Tutorial](http://www.cpc.unc.edu/research/tools/data_analysis/statatutorial) and Christopher Baum's lecture [A Little Bit of Stata Programming Goes a Long Way](http://www.stata.com/meeting/11uk/baum.pdf).

**Setup Steps:** [Install Stata](https://tilburgsciencehub.com/get/stata).

### Python

We use Python to control the running of code and for many other data building and analysis tasks. We compiled a list of [resources to get you started learning Python](https://tilburgsciencehub.com/learn/python). There are also many other excellent online introductions to Python, including [this one](http://swcarpentry.github.io/python-novice-inflammation/) from Software Carpentry. The book [Learning Python](https://www.amazon.com/Learning-Python-5th-Mark-Lutz/dp/1449355730/ref=sr_1_3?ie=UTF8&qid=1531952469&sr=8-3&keywords=learning+python) by Mark Lutz is a definitive manual. [Datacamp](https://www.datacamp.com/) is a very useful set of interactive courses focusing specifically on data analysis; several introductory courses are free, while more advanced courses require a subscription.

Python currently exists in two different development streams, Python 2 (versions numbered 2.X) and Python 3 (versions numbered 3.X). We use Python 3 for our projects and you should make sure you have this version installed.

**Setup Steps:** 

All Mac / Linux machines and many Windows machines come with Python installed. You can confirm whether it is by going to a terminal / bash window and typing `python`. If it is installed, you should see a welcome message indicating the version of Python (you can type `quit()` to exit). If it is not installed, or if you only have the 2.X version, you can [follow these installation instructions](https://tilburgsciencehub.com/get/python).

### Latex

#### Overleaf

Many research projects make use of an online Latex editor, such as [Overleaf](https://overleaf.com). Get a login for the service, and ask your team leader to share relevant documents with you.

#### LyX

As an "offline" version of Overleaf, LyX is used by many researchers. Documentation is on the main page [here](https://www.lyx.org/). Note that you will need to install a TeX system such as MiKTeX on Windows or MacTex on Mac OS before installing the LyX software itself. Instructions for this are on the LyX download page.

**Setup Steps:** 

[Install LyX](https://tilburgsciencehub.com/get/latex)


### Visual Studio Code

Content for our website is written in Markdown files. A useful text editor for creating Markdown files is [Visual Studio Code](https://code.visualstudio.com/). To set up Visual Studio Code, you can use [this building block](https://tilburgsciencehub.com/building-blocks/configure-your-computer/statistics-and-computation/vscode/). And [this page](https://tilburgsciencehub.com/building-blocks/develop-your-research-skills/tips/texteditors/) compares multiple text editors. 

### Make and other optional tools

Some other tools may be needed depending on your project needs and level of automation. For instance, some workflows can be automated using [Make](https://tilburgsciencehub.com/get/make). If you're interested in pipeline automation using Make, we suggest you read [this tutorial](https://tilburgsciencehub.com/practice/pipeline-automation).

## Computation & Research Clusters

### Tilburg University's Blade 

Sometimes it would take too long to run an analysis on your own PC. Or maybe it's not powerful enough to withstand it at all. In such cases, you should use one of the many research clusters or compute services available at Tilburg University, like Blade. In the Appendices, you can find a guide on [how to set up Blade](https://github.com/tilburgsciencehub/onboard/wiki/Research-Clusters).

### Research Cloud

For other projects, we make use of Research Cloud. Read [here about what it is, and how to use it](https://tilburgsciencehub.com/configure/research-cloud).