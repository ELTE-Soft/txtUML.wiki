As of November 2, 2015

1. Download **"Eclipse Modeling Tools"** (Eclipse 4.4.2 Luna).
    * http://www.eclipse.org/luna/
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
1. Import all the plugins of txtUML into the workspace (do not need to be copied inside the workspace)
1. Start a guest Eclipse (_"!Debug/Run"_ => _"Launch runtime eclipse"_)
1. Import the desired txtUML projects (e.g. examples)
1. Run models as Java applications or use the txtUML menu to export them
