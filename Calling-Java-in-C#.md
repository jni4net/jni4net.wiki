# Requirements

C# IDE of your choice. For example, [Microsoft Visual Studio](http://www.visualstudio.com/downloads/download-visual-studio-vs). This guide will use Microsoft Visual Studio 2010.

Your JAR file, generated proxies and dependencies, and Jni4Net dependencies. See the [[Generating Proxies guide | Generating Proxies]] and checklist these resources.

# Visual Studio

Create a solution. For example, we will call it `Jni4NetTest`.  

Set up your solution explorer for `Jni4NetTest` as follows:  
![solution explorer setup](https://dl.dropboxusercontent.com/u/88958783/jni4net/wiki/jni4net_wiki_javaincsharp_0.png)

*_Your proxies and dependencies should be in your project (not solution) root folder._

***

Add the following code to `Program.cs`:  

```csharp
using System;

using net.sf.jni4net;
using net.sf.jni4net.adaptors;
using com.skipper.test;

namespace Jni4NetTest
{
    class Program
    {
        static void Main(string[] args)
        {
            var setup = new BridgeSetup();
            setup.Verbose = true;
            setup.AddAllJarsClassPath("./");

            Bridge.CreateJVM(setup);
            Bridge.RegisterAssembly(typeof(Test).Assembly);

            Test test = new Test();
            test.hello();
            test.repeat("It works!");

            Console.WriteLine("\nPress any key to quit.");
            Console.ReadKey();
        }
    }
}
```

***

Also, for the following dependencies set `Copy to Output Directory` to `Always Copy`:  
![copying dependencies to output folder](https://dl.dropboxusercontent.com/u/88958783/jni4net/wiki/jni4net_wiki_javaincsharp_1.png)

***

Build and run the project. The console should appear like this:
```
...
Adding C:\Users\Loc\documents\visual studio 2010\Projects\Jni4NetTest\Jni4NetTest\bin\Debug\jni4net.j-0.8.8.0.jar
...
loaded testjar.j4n, Version=0.0.0.0, Culture=neutral, PublicKeyToken=null from c:\users\loc\desktop\testjar.j4n.dll
Hello .NET, from Java!
It works!

Press any key to quit.
```