# About
ProxyGen (`proxygen.exe`) is a command line executable for Jni4Net which exports Java or .NET proxies. This eliminates the use of manually-created C++ proxies. It uses the GPL.3.0 license.

# Files & Dependencies
`proxygen.exe.config`  
the tool's configuration file (in XML format),  
_*Note: As of Jni4Net version 0.8.8.0 this file does not have to be edited, but it can be to produce results._  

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
```
usage: proxygen.exe path\to\<config>.xml  
usage: proxygen.exe path\to\<library>.jar -wd work\directory -cp java\dependenci
es;comma\separated;classpath -dp .NET\dependencies;comma\separated;assemblies
usage: proxygen.exe path\to\<library>.dll -wd work\directory -cp java\dependenci
es;comma\separated;classpath -dp .NET\dependencies;comma\separated;assemblies
```

***

**Examples**

When generating Java proxies for a .NET-compiled library, enter:  
```
c:\users\you\desktop\proxygen.exe "c:\users\you\desktop\lib.dll" -wd "c:\users\you\desktop"
```  

...and when generating Java proxies for a .NET-compiled library with dependencies, enter:  
```
c:\users\you\desktop\proxygen.exe "c:\users\you\desktop\lib.dll" -wd "c:\users\you\desktop" -cp "c:\users\you\desktop\dependsA.dll","c:\users\you\desktop\dependsB.dll"
```

...keeping in mind your file paths. Using the Desktop is just arbitrary.

#Output
After the above steps, ProxyGen produces a total of four files and folders:  

`jvm\`  
A folder containing the Java source of your assembly.  

`clr\`  
A folder containing the C# source of your assembly.  

`<_yourassembly_>.proxygen.xml`  
The XML configuration file.  

`build.cmd`  
The executable Windows Command Script.

***

**Running build.cmd**  

Running this script further generates two files:  

`target\`
The target source for your assembly. Contains `.class` files.

`<_yourassembly_>.j4n.jar`  
The .NET proxy of your assembly.  

`<_yourassembly_>.j4n.dll`  
The Java proxy of your assembly. **  

***As of version 0.8.8.0 and below, `build.cmd` contains a discrepancy: Where it calls `csc`, the script fails to produce the Java proxy as _"csc is not recognized as an internal or external command"_. One solution is to add an Environment Variable and System Path entry for your .NET Framework installation. Another solution is found at the [[ProxyGen Setup guide | ProxyGen Setup]] - section two.  

`csc.exe` is (most likely) found here:
`C:\Windows\Microsoft.NET\Framework\vx.x.xxxxx\csc.exe`.

# Problems
At the present time, like the issue above, `proxygen.exe` may throw a `BadImageFormatException` and not generate the [first four](./ProxyGen#Output) files and folders. This is resolved at the [[ProxyGen Setup guide | ProxyGen Setup]]. Users can also edit the Jni4Net source and program a workaround for this exception.