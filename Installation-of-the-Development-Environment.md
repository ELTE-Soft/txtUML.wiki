As of November 23, 2015

1. Download **"Eclipse Modeling Tools"** (Eclipse 4.5.1 Mars).
    * http://www.eclipse.org/mars/
1. Install required Eclipse plugins (_"Help"_ => _"Install new software"_)
  * **"m2e - Maven Integration for Eclipse"**
  * **"Xtext Complete SDK"**
  * **"Papyrus UML"**
1. After restarting Eclipse Check for Updates (_"Help"_ => _"Check for Updates"_)
  * You may need to enable some extra update sites (e.g. because of Xtext)
  * Update and Restart
1. Install **"Papyrus Moka Model Execution Tool"** (_"Help"_ => _"Install Papyrus Additional Components"_)
1. In _"Window/Preferences/Maven/Discovery/Open catalog"_ get
  * **"buildhelper"**
  * **"Tycho Configurator"** 
1. Install **powermock-osgi** bundle from http://powermock-osgi.googlecode.com/svn/updateSite/1.5.6.0
1. Check out repository and import all the feature, plugin and test projects of txtUML into the workspace
1. Set Target Platform
  * Open **"mirrors.target"** _(faster)_ or **"release.target"** _(original)_ in project _"hu.elte.txtuml.target"_
  * Wait until all defined plugins are loaded
  * Click **"Set as Target Platform"** at the top right corner of the tab
1. Generate language infrastructure by clicking on the _"Debug As"_ or _"Run As"_ toolbar icon and run _"Generate Language Infrastructure (hu.elte.txtuml.xtxtuml)"_ launch configuration (can be found under _"Mwe2 Launch"_ group in debug/release configurations on first start)
1. Now all projects should build without a problem
1. Start a guest Eclipse (_"Debug/Run"_ => _"Launch Runtime Eclipse"_ launch configuration (can be found under _"Eclipse Application"_ group in debug/release configurations on first start))
1. Import the desired txtUML projects (e.g. examples)
1. Run models as Java applications or use the txtUML menu to export them

Alternatively you can do a [full build in maven](https://github.com/ELTE-Soft/txtUML/wiki/Doing-a-Full-Build) which will take care of all the steps done manually in Eclipse (setting target platform, generating all language infrastructure files and such).