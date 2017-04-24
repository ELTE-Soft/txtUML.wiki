As of April 24, 2017.

1. Download **Eclipse Modeling Tools** (Eclipse Neon.2).
    * http://www.eclipse.org/downloads/packages/release/Neon/2
1. Install required Eclipse plugins (_Help_ > _Install new software_, use the update site _Neon - http://download.eclipse.org/releases/neon_)
    * **m2e - Maven Integration for Eclipse**
    * **Xtext Complete SDK**
1. After restarting Eclipse, Check for Updates (_Help_ > _Check for Updates_)
    * You may need to enable some extra update sites (e.g. because of Xtext)
    * Update and Restart
1. In _Window_ > _Preferences_ > _Maven_ > _Discovery_ > _Open catalog_ get
    * **"buildhelper"**
    * **"Tycho Configurator"** 
1. Clone the repository, check out the branch you want to work on and import all the feature, plugin and test projects of txtUML into the workspace
1. Set Target Platform
    * Open **mirrors.target** _(faster)_ or **release.target** _(original)_ in project _hu.elte.txtuml.target_
    * Wait until all defined plugins are loaded
    * Click **Set as Target Platform** at the top right corner of the tab
1. Generate language infrastructure by clicking on the _Debug As_ or _Run As_ toolbar icon and run the _Generate Language Infrastructure (hu.elte.txtuml.xtxtuml)_ launch configuration (can be found under _Mwe2 Launch_ group in debug/release configurations on first start)
1. Now all projects should build without a problem
1. Start a guest Eclipse (_Debug/Run_ > _Launch Runtime Eclipse_ launch configuration (can be found under _Eclipse Application_ group in debug/release configurations on first start))
1. Import the desired txtUML projects (e.g. examples)
1. Run models as Java applications or use the txtUML menu to export them

Alternatively, you can do a [full build in maven](https://github.com/ELTE-Soft/txtUML/wiki/Doing-a-Full-Build) which will take care of all the steps done manually in Eclipse (setting target platform, generating all language infrastructure files and such).