ghqc package version: 0.0.0.9005

ghqcLauncher package version: 0.0.0.9001

### Setting up the environment
Note: This step need to only be done once per user at the beginning of set-up.

1. In .Renviron, which should be found in your home directory, add\
`GITHUB_API_URL=https://ghe-gsk-prod.metworx.com/api/v3`

2. To load in these values, either reset R session or run in the console\
`readRenviron("<path to .Renviron file>")`

3. Run `gitcreds::gitcreds_get()` in the terminal to check values are correctly loaded after

This should give back, if you are correctly logged into github, with some variation of\
`Logged in to <github.com> as <username on github> (<location of github configs>)`

`gitcreds::gitcreds_get()$password` will display the full token and this should match what is in your .Renviron file

4. If this is a new workflow, user might have to re-set their credentials:\
`gitcreds::gitcreds_set("https://ghe-gsk-prod.metworx.com/api/v3")`

## Installing dependencies
Note: This step need to only be done once per user at the beginning of set-up.

There will be two tar.gz files provided:

1. ghqc_0.0.0.9005.tar.gz

2. ghqcLauncher_0.0.0.9001.tar.gz

The package dependencies of ghqc may be different from the packages required by a scientist to reproduce results. These commands will set up the user’s environment to download the correct package versions for ghqc upon installation and run the app using these versions. Follow these steps to install ghqc:

1. Restart R

2. Upload the both files to your home directory ( `setwd("~")` )

3. In terminal, run:\
`cd ~`
`git clone [insert https ghqc-rpkgs git repo here]`

4. In a R script (this can be done outside of a Rproj) or in your console, run these commands:
```
# create a directory to install packages dependencies for devtools and ghqc
pkg_dir <- "~/ghqc-rpkgs"
if (!dir.exists(pkg_dir)) {
  dir.create(pkg_dir)
}

# set library paths to the created directory
.libPaths(pkg_dir)

devtools::install_local("~/ghqc_0.0.0.9005.tar.gz")
```

5. Open the .Rproj of the repo where the QC will be done

## Running the tools
Note: This step needs to be done every time a user wants to use the package.

The user should be opened to the .Rproj of their QC repo at this stage.

1. Install ghqcLauncher
`install.packages("~/ghqcLauncher_0.0.0.9001.tar.gz", repos = NULL, type = "source")`

2. The following are the the available functions for the package and some notes about their functionality:

- For the create app, the files allowed for selection will be grabbed at the time of opening the app (i.e., if user creates file.R after opening the app, the user must restart the app to select that file)

- For the update app, the issues allowed for selection will grabbed at the time of opening the app (i.e., the issue/milestones must exist on github prior to opening the app)

```
library(ghqcLauncher)

# when the author initiates a qc issue on github:
run_ghqc_create_app()

# when the author responds to qc comments with file/commit updates:
run_ghqc_update_app()
```

3. When QC is finished and a pdf needs to be generated for record-keeping:

Note: this will install the package dependencies into your environment 
```
pkg_dir <- "~/ghqc-rpkgs"
if (!dir.exists(pkg_dir)) {
  stop("Directory does not exist, please follow 'Installing dependencies' before proceeding.")
} 
# set library paths to the created directory
.libPaths(pkg_dir)
library(ghqc)
ghqc_report() # for user guided inputs
ghqc_report(milestone_names = "name of milestone")
ghqc_report(milestone_names = "name of milestone", just_tables = TRUE) # for only the summary table
```

## Installing new versions of the package
Note: This step needs to be done every time a user receives a new package version.

For each new version of the package, upload the new version in the home directory as previously done. To make sure all the dependencies and the package itself is up to date:
```
pkg_dir <- "~/ghqc-rpkgs"
if (!dir.exists(pkg_dir)) {
  stop("Directory does not exist, please follow 'Installing dependencies' before proceeding.")
} 
# set library paths to the created directory
.libPaths(pkg_dir)
# install ghqc at the beginning of set up
devtools::install_local("~/ghqc_{version number}.tar.gz") # update to the given version number 
# install ghqcLauncher within the project repo 
install.packages("~/ghqcLauncher_{version number}.tar.gz", repos = NULL, type = "sourc
```