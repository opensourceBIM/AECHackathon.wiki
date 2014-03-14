The AEC Hackathon just announced an 'open source BIM' category.  
On this page we'll try to explain as much as possible about our tools.  
### Most of our tools are listed on https://github.com/opensourceBIM/  

If you can't find your answers, feel free to search the forum: http://support.opensourcebim.org/   
There won't be many answers in a weekend, but maybe your question is already answered before...   

We develop in Eclipse. Most of the tools work best in eclipse. Read the wiki page from BIMserver how to setup your workspace:  https://github.com/opensourceBIM/BIMserver/wiki/Eclipse Read it till the end please... on the end of the page is also valuable information. 
  
# BIMserver  
Database for IFC data. Our most known product. Well documented on http://wiki.bimserver.org and www.bimserver.org  
On the break of the AEC Hackathon 1.1 we created a RC5 build. You can find it here: https://github.com/opensourceBIM/BIMserver/releases/tag/1.3.0-RC6-2014-03-14
It is the latest, but not very well tested, so bare with us. We really do advice to use the source when you start hacking though. 

What you should know about BIMserver when you start a hackathon:   
- find the API on http://yourbimserverlocation/admin/console.html. 
- more info about the Interface(s) is available on https://github.com/opensourceBIM/BIMserver/wiki/Service-Interfaces 
- It does not have a GUI (use bimvie.ws for that our build your own)  
- It is based on plug-ins. Import/export/merging/compare/etc. are all plugins. Put the .jar file from the plugin in the 'plugins' directory and restart.  
- Make sure you read the system requirements. You need 64bit java, enough RAM memory and when you run tomcat one of the latest versions that support websockets: https://github.com/opensourceBIM/BIMserver/wiki/Requirements-1.3  

Tip: The easiest way to create something cool is to write an 'internal service' plugin in BIMserver. Internal services can be configured to be 'triggered' every time a new revision is checked into bimserver. They are just java code so very flexible. There are some examples under ['Tools' in our codebase](https://github.com/opensourceBIM/BIMserver/tree/master/Tools) but also projects like [IfcValidator](https://github.com/opensourceBIM/IfcValidator) and [statsbygg validator](https://github.com/opensourceBIM/StatsbyggValidator) are internal plugins (although the last two are not maintained for months so might nog work :S)
  
# BIM Surfer
WebGL viewer in javascript, based on SceneJS.  
Used to be a single application, but is recently rewritten to act as a module in your own application. The API is not very well documented yet and there is only one example so far. However, if you understand javascript you can probably understand the interface. 
The BCF forum also used BIM Surfer, so you can use their implementation as a cheat sheet: https://github.com/opensourceBIM/BimConsiderationForum-BcfServer/blob/master/consideration-forum/js/bimsurfer.js
- When you run bimserver and this tool on localhost, beware of the security issues when trying to connect.  
- don't spend too much time on improving panning, zooming, etc. The SceneJS team (Lindsay Kay) is dedicated to that part. 

# IfcOpenShell
IfcOpenShell uses Open CASCADE (the Open CASCADE Community Edition) internally to convert the implicit geometry in IFC files into explicit geometry that any software CAD or modelling package can understand. It is a plugin in BIMserver to render triangles (that are stored in the BIMserver database).
The sourcecode from IfcOpenShell is not on github, but on https://svn.code.sf.net/p/ifcopenshell/svn/trunk  
Find the .jar plugin for BIMserver on www.ifcopenshell.org. Put the jar file in the 'plugins' directory of your BIMserver system (you might want to restart BIMserver just to be sure).
    
# BCF server and forum
## BCF server
BCF server is a [wordpress](http://wordpress.org) plugin. When you install wordpress you can use this plugin to turn your installation into a BCF server. Based on the BCF 2.0 standard.  
BCF topics will be stored in the wordpress database.  Under wp-admin you can configure the 'extensions.xsd' options. Viewing op topics and uploading zip files are supported, but complex operations are not yet implemented.  
This project only started a couple of weeks ago so is not stable yet.  
## Forum
The forum is a html/javascript application that connects to the BCF server. It uses BIM Surfer and BIMserver on the background. 
This project started even less then a couple of weeks ago so is not stable yet.
  
# bimvie.ws
GUI for BIMserver (actually for BIMSie compliant services).  
Created in html and javascript but also available as .jar plugin to use as plugin in BIMserver.
When you run bimserver and this tool on localhost, beware of the security issues when trying to connect. 
When you want to use it as a plugin for BIMserver, download the .jar file from https://github.com/opensourceBIM/bimvie.ws/releases and put the jar file in the bimserver 'plugins' folder (you might want to restart BIMserver just to be sure).

# COBie plugins
Plugin for BIMserver to import/export from and to COBie. 

# Other
See https://github.com/opensourceBIM/ for all other projects. Some are experimental, some are deprecated. Feel free to swing them back alive again...
 