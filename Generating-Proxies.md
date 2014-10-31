# Requirements

[[Check the ProxyGen Setup guide | ProxyGen Setup]] if you haven't.  

We will also refer to [Jni4Net version 0.8.8.0](http://sourceforge.net/projects/jni4net/files/0.8.8/jni4net-0.8.8.0-bin.zip/download) for the time being.

_[The assembly of your choice]_. For this guide, we will refer to a sample .NET-assembled library called `testlib.dll`. It looks like this:  
```csharp
        // Simple method that just prints a hard-coded string.
        public void Hello()
        {
            Console.WriteLine("Hello Java, from .NET!");
        }

        // Parameterized method that accepts a string
        public void Repeat(string line)
        {
            Console.WriteLine(line);
        }
```

# Using ProxyGen
Open the Windows Command Prompt.

Enter a command to `proxygen.exe` as follows:  
`c:\users\you\desktop\proxygen.exe c:\users\you\desktop\testlib.dll -wd c:\users\you\desktop`  

Four files and folders in total will be created:  
`clr\`  
`jvm\`  
`testlib.proxygen.xml`  
`build.cmd`  

Click and run the newly generated `build.cmd` file. Your .NET and Java proxies are created:  
`testlib.j4n.dll`  
`testlib.j4n.jar`  
along with `target\`  

Ready the files to be imported into your project:  
`jni4net.j-0.8.8.0.jar`  
`jni4net.n-0.8.8.0.dll`  
`testlib.dll` _(the original)_  
`testlib.j4n.jar`  
`testlib.j4n.dll`  
`jni4net.n.w32.v40-0.8.8.0.dll`  
`target\` _(optional)_  

*_Try not to include the rest of the generated files and folders as that would just increase the size of your project explorer/pipeline._

***

**JARs - Quick Example with testjar.jar**

Running `proxygen.exe` with the command,  
`c:\users\you\desktop\proxygen.exe c:\users\you\desktop\testjar.jar -wd c:\users\you\desktop`  

generates these to your desktop:  
`clr\`  
`jvm\`  
`testjar.proxygen.xml`  
`build.cmd`  

Run `build.cmd` and receive,  
`testjar.j4n.dll`  
`testjar.j4n.jar`  
`target\`

along with all the resulting resources to be imported into your project: 
`jni4net.j-0.8.8.0.jar`  
`jni4net.n-0.8.8.0.dll`  
`testlib.dll` _(the original)_  
`testlib.j4n.jar`  
`testlib.j4n.dll`  
`jni4net.n.w32.v40-0.8.8.0.dll`  
`target\` _(optional)_  

***

**You now have all the required resources for your project and application.**

***

# Next Steps

Two simple guides to implement Jni4Net with C# or Java.  

[[Calling Java in C# | Calling Java in C#]]  

[[Calling C# in Java | Calling C# in Java]]