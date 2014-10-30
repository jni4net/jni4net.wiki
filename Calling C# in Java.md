# Requirements

Java IDE of your choice. For example, [Eclipse](https://www.eclipse.org/).

Your .NET-compiled library (DLL), generated proxies and dependencies, and Jni4Net dependencies. See the [[Generating Proxies guide | Generating Proxies]] and checklist these resources.

# Eclipse

Create a new Java Project. For example, we will call the project `Jni4NetTest`.  

Set up your project explorer as follows:  
![example Eclipse project explorer setup for Jni4Net](https://dl.dropboxusercontent.com/u/88958783/jni4net/wiki/jni4net_wiki_csharpinjava_0.png)  

*_Your proxies and dependencies should be in your project's root folder. You may experiment by moving these files, and report back._  

***

Create your `main` type as follows:  
```java
package com.skipper.test;

import java.io.File;
import java.io.IOException;

import testlib.Test;
import net.sf.jni4net.Bridge;

public class Program {

	public static void main(String[] args) {
		
		try {
			
			Bridge.setVerbose(true);
			Bridge.init();
			
			Bridge.LoadAndRegisterAssemblyFrom(new File("testlib.j4n.dll"));
			
		} catch (IOException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
		
		Test test = new Test();
		test.Hello();
		test.Repeat("It works!");
		
	}
}
```  

***

`Build` and `Run As > Java Application`. Your console should appear like this:  
```
loading core from C:/Users/Loc/Documents/_Java/Jni4NetTest/jni4net.n-0.8.8.0.dll
loading jni4net.n-0.8.8.0, Version=0.8.8.0, Culture=neutral, PublicKeyToken=134a23405600bab4 from C:\Users\Loc\Documents\_Java\Jni4NetTest\jni4net.n-0.8.8.0.dll
loaded jni4net.n-0.8.8.0, Version=0.8.8.0, Culture=neutral, PublicKeyToken=134a23405600bab4 from C:\Users\Loc\Documents\_Java\Jni4NetTest\jni4net.n-0.8.8.0.dll
Initialized jni4net core
core loaded from C:/Users/Loc/Documents/_Java/Jni4NetTest/jni4net.n-0.8.8.0.dll
clr.version         :v4.0.30319
clr.arch            :32bit
java.home           :C:\Program Files (x86)\Java\jre7
java.version        :1.7.0_65
sun.arch.data.model :32
loading testlib.j4n, Version=0.0.0.0, Culture=neutral, PublicKeyToken=null from C:\Users\Loc\Documents\_Java\Jni4NetTest\testlib.j4n.dll
loaded testlib.j4n, Version=0.0.0.0, Culture=neutral, PublicKeyToken=null from C:\Users\Loc\Documents\_Java\Jni4NetTest\testlib.j4n.dll
Hello Java, from .NET!
It works!
```  
