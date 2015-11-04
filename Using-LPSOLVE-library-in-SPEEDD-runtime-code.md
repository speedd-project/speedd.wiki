In order to call LPSOLVE library from Java code, specifically from SPEEDD runtime code that is a based on STORM, use the following instructions.

1. Download the lpsolve binary package that corresponds to your OS and processor architecture (e.g. Windows 32/64 bit, Unix).
  + [Windows 64 bit](http://sourceforge.net/projects/lpsolve/files/lpsolve/5.5.2.0/lp_solve_5.5.2.0_dev_win64.zip/download)
  + [Windows 32 bit] (http://sourceforge.net/projects/lpsolve/files/lpsolve/5.5.2.0/lp_solve_5.5.2.0_dev_win32.zip/download)
  + [OSX 32 bit](http://sourceforge.net/projects/lpsolve/files/lpsolve/5.5.2.0/lp_solve_5.5.2.0_dev_osx32.tar.gz/download)
  + [Linux/Unix 64 bit](http://sourceforge.net/projects/lpsolve/files/lpsolve/5.5.2.0/lp_solve_5.5.2.0_dev_ux64.tar.gz/download)
  + [Linux/Unix32 bit](http://sourceforge.net/projects/lpsolve/files/lpsolve/5.5.2.0/lp_solve_5.5.2.0_dev_ux32.tar.gz/download)
2. Copy shared libraries from the archives into the corresponding directory where the OS will look them up.
  + on Windows machine copy the file lpsolve55.dll into Windows\system32 
  + on Linux copy the file liblpsolve55.so into /usr/local/lib
3. Download java API [archive](http://sourceforge.net/projects/lpsolve/files/lpsolve/5.5.2.0/lp_solve_5.5.2.0_java.zip/download)
4. Copy the shared libary file for the java API into the corresponding directory on the machine
  + on Windows copy lib\win64\lpsolve55j.dll into Windows\system32
  + on Linux copy lib/ux64/liblpsolve55j.so into /usr/local/lib
5. Modify your project's maven pom.xml file to declare dependency on the lpsolve. Add the following snippets:
  + under repositories:
 ```
    <repository>
       <id>speedd-mvn-repo</id>
       <url>https://raw.github.com/speedd-project/speedd/master/mvn-repo/</url>
       <snapshots>
         <enabled>true</enabled>
         <updatePolicy>always</updatePolicy>
       </snapshots>
    </repository>
```
  + under dependencies:
  ```
    <dependency>
      <groupId>lpsolve</groupId>
      <artifactId>lpsolve</artifactId>
      <version>5.5.2.0</version>
    </dependency>
  ```
For API reference and additional information see [lpsolve official documentation](http://lpsolve.sourceforge.net/5.5/index.htm). 