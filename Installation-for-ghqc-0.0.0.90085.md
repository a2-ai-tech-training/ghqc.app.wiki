ghqc package version: 0.0.0.90085

ghqc.launcher package version: 0.0.0.9003

## Setting up the environment
Note: This step need to only be done once per user at the beginning of set-up.

1. In your .Renviron, which should be found in your home directory, add:

```
GHQC_GITHUB_PAT= [your PAT]
GIT_CLIENT_URL=https://github.com/A2-ai/ghqc.a2ai.git
```


## Installing dependencies
Note: This step need to only be done once per user at the beginning of set-up.

Download the ghqc launcher:

[ghqc.launcher_0.0.0.9003.tar.gz](https://github.com/a2-ai-tech-training/ghqc.launcher/releases/download/v0.0.0.9003/ghqc.launcher_0.0.0.9003.tar.gz)

The package dependencies of ghqc may be different from the packages required by a scientist to reproduce results. These commands will set up the user’s environment to download the correct package versions for ghqc upon installation and run the app using these versions:

1. Restart R

2. Upload the the launcher tar.gz to your home directory (`setwd("~")`)

3. In terminal, run:
```
cd ~
git clone https://github.com/a2-ai-tech-training/ghqc-rpkgs.git
```

4. In your console, run:
```
# set library paths to the ghqc package dependencies directory
.libPaths("~/ghqc-rpkgs")
```

## Running the tools
Note: This step needs to be done every time a user wants to use the package.

The user should be opened to the .Rproj of their QC repo at this stage.

1. Install `ghqc.launcher`:

```
install.packages("~/ghqc.launcher_0.0.0.9003.tar.gz", repos = NULL, type = "source")
```

2. The following are the the available functions for the package and some notes about their functionality:

- For the create app, the files allowed for selection will be grabbed at the time of opening the app (i.e., if user creates file.R after opening the app, the user must restart the app to select that file)

- For the update app, the issues allowed for selection will grabbed at the time of opening the app (i.e., the issue/milestones must exist on github prior to opening the app)

```
library(ghqc.launcher)

# when the author initiates a qc issue on github:
run_ghqc_create_app()

# when the author responds to qc comments with file/commit updates:
run_ghqc_update_app()

# When QC is finished and a pdf needs to be generated for record-keeping:
run_ghqc_report_app()
```

## Installing new versions of the package
Note: This step needs to be done every time a user receives a new package version.

For each new version of the package, upload the new version in the home directory as previously done. To make sure all the dependencies and the package itself is up to date:
```
# set library paths to the ghqc package dependencies directory
.libPaths("~/ghqc-rpkgs")

# install ghqc.launcher within the project repo 
install.packages("~/ghqc.launcher_{version number}.tar.gz", repos = NULL, type = "source"
```