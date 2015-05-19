# Getting Started for Developers #

## Getting the source ##

  * Download **[Oomph](https://wiki.eclipse.org/Eclipse_Oomph_Installer)** and run it
  * Product
    * Select **Eclipse DSL Tools**
    * Product Version: Luna
  * Projects
    * Add project to catalog with resource URI `https://raw.githubusercontent.com/thSoft/elysium/master/Elysium.setup`
    * Double-click project **Elysium**
  * Variables
    * Installation location: an arbitrary directory
    * LilyPond executable location: full path of LilyPond binary on your system
    * Target Platform: Luna

## Running ##

### Application ###

  * Run the **Elysium** launch configuration

### Tests ###

  * Run the **Elysium Tests** launch configuration
    * Some of the integration tests are known to fail until [#49](https://github.com/thSoft/elysium/issues/49) is resolved

### Debugging ###

  * To visualize the semantic & node model, I recommend the excellent **Xtext tools**, installable from http://xtexttools.olibutzki.cloudbees.net

## Contributing ##

  * [Fork the repository](https://help.github.com/articles/fork-a-repo)
  * [Add it as a remote and check it out](https://help.github.com/articles/configuring-a-remote-for-a-fork/)
  * [Keep your fork always in sync](https://help.github.com/articles/syncing-a-fork)
    * If there are compile errors after a merge, restart Eclipse to have the Oomph setup run again
  * [Propose your changes](https://help.github.com/articles/creating-a-pull-request)
