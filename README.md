# GEDCOM.io website

This project contains the files for the GEDCOM.io website. It has been created using Jekyll and the Minimal Mistakes theme.

## Running the website locally

In order to run this website for development purposes, do the following on your development machine.

1. [Setup Jekyll](https://jekyllrb.com/docs/).
2. Clone this repository into desired directory.
3. From the project directory, run the following command
```bash
bundle install
```
4. Run the project
```bash
bundle exec jekyll serve -w --config _config.yml,_config.dev.yml
```

## Test files

Each GEDZIP test archive in `testfiles` has a folder beside it with the same files: e.g., `maximal71.gdz` has `maximal71/`.
The folder is there so a change can be reviewed, since GitHub can't show what changed inside an archive.

To change an archive:

1. Change the files in its folder, and the `.ged` file beside the archive (e.g., `maximal71.ged` beside `maximal71.gdz`).
2. Run `python3 testfiles/build_gdz.py` from the repository's root. It rebuilds each archive whose folder changed.
3. Commit the folder, the `.ged` file and the `.gdz` together.

If there is a conflict with another open pull request:

1. Merge all files from the other open pull request, except the `.gdz'
2. Run the script again to regenerate the `.gdz`
3. Push the changes
