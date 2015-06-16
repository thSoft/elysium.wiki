# Getting Started for Developers #

## Get the source ##

  * Download **[Oomph](https://wiki.eclipse.org/Eclipse_Oomph_Installer)** and run it in advanced mode
  * Product
    * Select **Eclipse DSL Tools**
    * Product Version: Luna
  * Projects
    * Add project to catalog **Github.com** with resource URI `https://raw.githubusercontent.com/thSoft/elysium/master/Elysium.setup`
    * Double-click project **Elysium**
  * Variables
    * Installation location: an arbitrary directory
    * LilyPond executable location: full path of LilyPond binary on your system
    * Target Platform: Luna
  * Note: if Git cloning fails with [this error message](https://bugs.openjdk.java.net/browse/JDK-8046686), run the installed Eclipse as administrator
  * In the installed Eclipse:
    * Wait for the setup to finish
    * Run `GenerateLilyPond.mwe2` as MWE2 workflow

## Run ##

### Application ###

  * Run the **Elysium** launch configuration

### Tests ###

  * Run the **Elysium Tests** launch configuration
    * Some of the integration tests are known to fail until [#49](https://github.com/thSoft/elysium/issues/49) is resolved

### Debug ###

  * To visualize the semantic & node model, use the Semantic/Node Model Outline views [(more info)](https://github.com/OLibutzki/xtext.tools)

## Contribute ##

  * Follow the [GitHub instructions for collaboration](https://help.github.com/articles/fork-a-repo)
  * If there are compile errors after a merge, restart Eclipse to have the Oomph setup run again
  * If `LilyPond.xtext` or `GenerateLilyPond.mwe2` changed, regenerate the language infrastructure

## Release ##

  * Export > Deployable features
    * select all features
    * directory: directory of update site project
  * Commit and push update site project