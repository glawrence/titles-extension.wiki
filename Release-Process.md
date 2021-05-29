The instructions have moved to [BUILDING.md](https://github.com/glawrence/titles-extension/blob/master/BUILDING.md) but they need merging with this as I am not refreshing screenshots.

This is a reminder to me of what I need to do when making a new release.

* Check new release works
* Run build script
* Commit all code to GitHub (with Desktop this is "Commit to master" and then "Sync")
* Update screenshots for AMO (png) and GDS (jpg)
  * Use "Take Screenshot" from Virtual Box to get PNG files
  * Crop PNG files to 1024x540
  * Export to JPEG at 80% compression and 60% size so width is 614 pixels
  * NB: currently using JPEG at 100% compression and Original Size, files are bigger but look better, still not ideal
* Make a release in GitHub and upload the updated zip file
  * Set the "Tag Version" to be the actual version number, like 2.0.0
  * The "Title" should be like this: Titles Extension - 2.0.0
  * Write a suitable description
  * Add the .zip file containing the updated extension
  * Add the standard link to AMO in the description
  * Publish the release
* Go to AMO and upload new release there
  * Do not check Android compatibility
* Update the screenshots on AMO and GDS
* Tweet the update!