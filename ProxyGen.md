# About
ProxyGen (`proxygen.exe`) is a command line executable for Jni4Net which exports Java or .NET proxies. This eliminates the use of manually-created C++ proxies. It uses the GPL.3.0 license.

# Files & Dependencies
`proxygen.exe.config`  
the tool's configuration file (in XML format),  
*Note: As of Jni4Net version 0.8.8.0 this file does not have to be edited, but it can be to produce results.  

`jni4net.j-x.x.x.x.jar`  
the Jni4Net assembly - for use with your Java IDE,  

`jni4net.n-x.x.x.x.dll`  
the Jni4Net library - for use with your .NET IDE,

and one version of
`jni4net.n.wxx.vx0-x.x.x.x.dll`  
which matches the build of your DLL or JAR of interest.

At runtime, these files should be present at your application's build/install location, (as of version 0.8.8.0 and below).

# Usage
ProxyGen can be executed via the Windows Command Line. The above files should be extracted to the same directory as `proxygen.exe`.

Its syntax goes as follows:  
`usage: proxygen.exe path\to\<config>.xml  
usage: proxygen.exe path\to\<library>.jar -wd work\directory -cp java\dependenci
es;comma\separated;classpath -dp .NET\dependencies;comma\separated;assemblies
usage: proxygen.exe path\to\<library>.dll -wd work\directory -cp java\dependenci
es;comma\separated;classpath -dp .NET\dependencies;comma\separated;assemblies`  

For example:  
`// When generating Java proxies for a .NET-compiled library, enter:  
c:\users\you\desktop\proxygen.exe "c:\users\you\desktop\lib.dll" -wd "c:\users\you\desktop"`  

..and,  
`// When generating Java proxies for a .NET-compiled library with dependencies, enter:  
c:\users\you\desktop\proxygen.exe "c:\users\you\desktop\lib.dll" -wd "c:\users\loc\desktop" -cp "c:\users\you\desktop\dependsA.dll","c:\users\you\desktop\dependsB.dll"`  

...keeping in mind your file paths. Using the Desktop is just arbitrary.