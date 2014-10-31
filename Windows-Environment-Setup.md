# Requirements

Microsoft Windows (XP / 7 / 8 / 8.1) x86 or x64  
This guide is currently using Microsoft Windows 7 Professional x64 and is confirmed working. You may try other versions of Windows. Jni4Net binaries and dependencies do not support Mac/Linux.

[Microsoft Visual Studio](http://www.visualstudio.com/downloads/download-visual-studio-vs)  
Microsoft Visual Studio 2010 Ultimate will work.

[Microsoft .NET Framework 4](http://www.microsoft.com/en-ca/download/details.aspx?id=17851)  
Version 4.0.30319 will work. Minimum version is 2.0.50727. Can try later versions.

[Java SE Development Kit](http://www.oracle.com/technetwork/articles/javase/index-jsp-138363.html)  
You may follow the download links and install the 32-bit version, and the rest of this process should go smoothly.

# Setting JAVA_HOME
[Set up your JAVA_HOME environment variable](https://google.com/search?q=how+to+set+java_home).  
Simply follow the instructions found on the net.

[Add JAVA_HOME to your system Path](https://google.com/search?q=how+to+set+path+in+windows)  
by creating a new entry for JAVA_HOME, `;%JAVA_HOME%\bin;`.

Java commands can now be run from Windows Command Prompt. Remember to separate entries with semicolons (;) in between, then restart your computer.

***

**Next Step**  

[[Set up ProxyGen | ProxyGen Setup]]