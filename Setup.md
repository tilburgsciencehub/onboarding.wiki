The following are the core tools we use in our projects. Individual GitHub repositories document their own requirements, including specific modules or libraries as well as software not listed here.

We recommend that anyone who will be working on our projects take the time to become familiar with GitHub and Git, as well as any of the other tools they will be using actively. We expect RAs to be proficient in all of the core tools.

### GitHub & Git

We store our project repositories on GitHub. We use the Git version control system to organize our code and data. We use issues on GitHub to manage tasks and structure communication around projects. We use GitHub wikis (like this one!) to store supplemental information related to our projects.

Anyone who is new to Git / GitHub should start by reading the following GitHub guides:
- [Get Started with Using Git and GitHub](https://tilburgsciencehub.com/learn/versioning)
- [The Most Important Git Commands You Should Know](https://tilburgsciencehub.com/use/git-bash)

Other valuable guides:
* [Git Handbook](https://guides.github.com/introduction/git-handbook/)
* [Understanding the GitHub Flow](https://guides.github.com/introduction/flow/)
* [Mastering Issues](https://guides.github.com/features/issues/)
* [Mastering Markdown](https://guides.github.com/features/mastering-markdown/)

The book [Pro Git](https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control) is a standard source of more detailed documentation. It provides a good practical reference for how to execute specific tasks. It is freely available online.

For deeper understanding, we recommend chapters 4-9 of the book [Version Control with Git](https://www.amazon.com/Version-Control-Git-collaborative-development-ebook/dp/B008Y4OR3A/ref=mt_kindle?_encoding=UTF8&me=&qid=1531951134). It provides a more detailed ground up explanation of how Git works and why. Many aspects of Git are confusing to newcomers, and understanding the underlying structure will make your work more efficient (and less frustrating!).

**Setup Steps:** [Create a GitHub account and install the Git desktop / command line clients](https://help.github.com/articles/set-up-git/) and follow [these instructions](https://tilburgsciencehub.com/get/git) if you have troubles. Give your GitHub ID to a team member who can give you permissions to the appropriate repositories.

### Git Large File Storage (LFS)

Git LFS is a separate piece of software that allows Git to handle large files. We require everyone running one of our repositories to have Git LFS installed because inadvertently committing large files directly can cause bad things to happen.

You can read more on [how to work with large files on GitHub here](https://tilburgsciencehub.com/use/git-lfs).

**Setup Steps:** [Install Git LFS](https://git-lfs.github.com/). Note that you only need to do step 1 under "Getting Started" at this point.

### Research Drive

We use [Research Drive](https://www.surf.nl/en/research-drive-securely-and-easily-store-and-share-research-data), a data storage service bu SURF, to store files that are too big for GitHub (even with LFS), files that need to be shared across multiple projects, archives from pre-GitHub projects, and other kinds of files that don't have a natural home in repositories (e.g., raw data). Think of it as a sort of Dropbox.

**Setup Steps:** If you are an employee at Tilburg University, you can request access to Research Drive by contacting the [Research Data Office](https://www.tilburguniversity.edu/intranet/research-support-portal/rdm/advice). Ask then a a member of your team to give you access to the appropriate directories you will need for your project(s).


### `rclone`

Use `rclone` to selectively access, download, upload, move and delete data on Research Drive. This will save you disk space - you won't need to download the entire project directory on your local disk.

**Setup Steps:** On your personal machine, run the command `brew install rclone` or download from [rclone.org](https://rclone.org/downloads/). On computing services and research clusters, make sure that `module load rclone` is in your `./bash_profile`. In either case, follow these [instructions to access Research Drive via `rclone`](https://wiki.surfnet.nl/display/RDRIVE/4.+Access+Research+Drive+via+Rclone).

### Python

We use Python to control the running of code and for many other data building and analysis tasks. We compiled a list of [resources to get you started learning Python](https://tilburgsciencehub.com/learn/python). There are also many other excellent online introductions to Python, including [this one](http://swcarpentry.github.io/python-novice-inflammation/) from Software Carpentry. The book [Learning Python](https://www.amazon.com/Learning-Python-5th-Mark-Lutz/dp/1449355730/ref=sr_1_3?ie=UTF8&qid=1531952469&sr=8-3&keywords=learning+python) by Mark Lutz is a definitive manual. [Datacamp](https://www.datacamp.com/) is a very useful set of interactive courses focusing specifically on data analysis; several introductory courses are free, while more advanced courses require a subscription.

Python currently exists in two different development streams, Python 2 (versions numbered 2.X) and Python 3 (versions numbered 3.X). We use Python 3 for our projects and you should make sure you have this version installed.

**Setup Steps:** All Mac / Linux machines and many Windows machines come with Python installed. You can confirm whether it is by going to a terminal / bash window and typing `python`. If it is installed, you should see a welcome message indicating the version of Python (you can type `quit()` to exit). If it is not installed, or if you only have the 2.X version, you can [follow these installation instructions](https://tilburgsciencehub.com/get/python).

### LyX

We use LyX as our front end LaTeX editor for most projects. Documentation is on the main page [here](https://www.lyx.org/). Note that you will need to install a TeX system such as MiKTeX on Windows or MacTex on Mac OS before installing the LyX software itself. Instructions for this are on the LyX download page.

**Setup Steps:** [Install LyX](https://tilburgsciencehub.com/get/latex)

### R and RStudio

[R](https://www.r-project.org/) is one of the main statistical packages we use. Here are some of [our tips on how to learn R](https://tilburgsciencehub.com/learn/r). Some other good resources for learning R are the [Analysis](http://swcarpentry.github.io/r-novice-gapminder/) and [Programming](http://swcarpentry.github.io/r-novice-inflammation/) tutorials from Software Carpentry. [R4DS](https://r4ds.had.co.nz/) is a great introduction to all stages of the data analysis pipeline. [Datacamp](https://www.datacamp.com/) is a very useful set of interactive courses covering a wide range of topics; several introductory courses are free, while more advanced courses require a subscription.

**Setup Steps:** [Install R and RStudio](https://tilburgsciencehub.com/get/r/).

### Stata

[Stata](https://www.stata.com/) is the other main statistical package we use. Some resources for learning Stata are the [UNC Population Center Tutorial](http://www.cpc.unc.edu/research/tools/data_analysis/statatutorial) and Christopher Baum's lecture [A Little Bit of Stata Programming Goes a Long Way](http://www.stata.com/meeting/11uk/baum.pdf).

**Setup Steps:** [Install Stata](https://tilburgsciencehub.com/get/stata).


### Blade and other Research Clusters

Sometimes it would take too long to run an analysis on your own PC. Or maybe it's not powerful enough to withstand it at all. In such cases, you should use one of the many research clusters or compute services available at Tilburg University, like Blade. In the Appendices, you can find a guide on [how to set up Blade](https://github.com/tilburgsciencehub/onboard/wiki/Research-Clusters).

### Make and other optional tools

Some other tools may be needed depending on your project needs and level of automation. For instance, some workflows can be automated using [Make](https://tilburgsciencehub.com/get/make). If you're interested in pipeline automation using Make, we suggest you to read [this tutorial](https://tilburgsciencehub.com/practice/pipeline-automation).
