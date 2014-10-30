# About
ProxyGen is a command line executable for Jni4Net which exports Java or .NET proxies. This eliminates the use of manually-created C++ proxies. It uses the GPL.3.0 license.

# Requirements

Follow the [[Windows Environment Setup | Windows Environment Setup]] guide if you haven't.

[Download Jni4Net](http://sourceforge.net/projects/jni4net/files/)  
Currently this guide uses [jni4net-0.8.8.0-bin.zip](http://sourceforge.net/projects/jni4net/files/0.8.8/jni4net-0.8.8.0-bin.zip/download).

# ProxyGen Setup
Open and extract these files to your favorite location, (the Desktop for example):  
`bin/proxygen.exe`  
`bin/proxygen.exe.config`  
`lib/jni4net.j-0.8.8.0.jar`  
`lib/jni4net.n.w32.v40-0.8.8.0.dll`  
`lib/jni4net.n-0.8.8.0.dll`  

Because proxygen.exe is causing confusion between 32-bit and 64-bit versions of Java and .NET virtual machines, the following steps are required to modify the file for easier use.

Open the Visual Studio Command Prompt. You can find it in the Start Menu via
`All Programs > Microsoft Visual Studio (*) > Visual Studio Tools`  
or simply type `Visual Studio Command Prompt`.

Once opened, enter:  
`corflags c:\users\you\desktop\proxygen.exe /32BIT+ /Force`,  (command and arguments are case-sensitive).

If the Command Prompt gives warning `CF011`, you may ignore it. The tool is ready for use in development.