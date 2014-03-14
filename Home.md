The AEC Hackathon just announced an 'open source BIM' category.  
On this page we'll try to explain as much as possible about our tools.  
  
If you can't find your answers, feel free to search the forum: http://support.opensourcebim.org/   
There won't be many answers in a weekend, but maybe your question is already answered before...   
  
# BIMserver  
Database for IFC data. Our most known product. Well documented on http://wiki.bimserver.org and www.bimserver.org  
What you should know about BIMserver:   
- It does not have a GUI (use bimvie.ws for that our build your own)  
- It is based on plug-ins. Import/export/merging/compare/etc. are all plugins. Put the .jar file from the plugin in the 'plugins' directory and restart.  
- Make sure you read the system requirements. You need 64bit java, enough RAM memory and when you run tomcat one of the latest versions that support websockets: https://github.com/opensourceBIM/BIMserver/wiki/Requirements-1.3  
  
# BIM Surfer
WebGL viewer in javascript, based on SceneJS.  
Used to be a single application, but is recently rewritten to act as a module in your own application. The API is not very well documented yet and there is only one example so far. However, if you understand javascript you can probably understand the interface.  
- When you run bimserver and this tool on localhost, beware of the security issues when trying to connect.  

# BCF server and forum
BCF server is a [wordpress](http://wordpress.org) plugin. When you install wordpress you can use this plugin to turn your installation into a BCF server. Based on the BCF 2.0 standard.  
BCF topics will be stored in the wordpress database.  
  
# bimvie.ws
GUI for BIMserver (actually for BIMSie compliant services).  
Created in html and javascript but also available as .jar plugin to use as plugin in BIMserver.
- When you run bimserver and this tool on localhost, beware of the security issues when trying to connect.  
