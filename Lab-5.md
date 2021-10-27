## Part 1
14. Unlike java projects we have worked on, the Maven project contains src/main and src/test, and also contains Maven Dependencies, a pom.xml, and target folder. 
15. - project
    - properties
    - build
    - plugins
    - dependencies
## Part 2
2. 
- a)
[INFO] Scanning for projects...
[INFO] 
[INFO] ------------------------< edu.studio:maven-lab >------------------------
[INFO] Building maven-lab 0.0.1-SNAPSHOT
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] Downloading from : https://repo.maven.apache.org/maven2/org/apache/maven/plugins/maven-clean-plugin/2.5/maven-clean-plugin-2.5.pom
[INFO] Downloaded from : https://repo.maven.apache.org/maven2/org/apache/maven/plugins/maven-clean-plugin/2.5/maven-clean-plugin-2.5.pom (3.9 kB at 7.3 kB/s)
[INFO] 
[INFO] --- maven-clean-plugin:2.5:clean (default-clean) @ maven-lab ---
[INFO] Deleting /Users/elizaclimo/software-studio/lab5-maven-5930-f21-elizaclimo/target
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  1.104 s
[INFO] Finished at: 2021-10-26T13:32:57-04:00
[INFO] ------------------------------------------------------------------------
3. 
- a) yes
- b) target/classes
- c) 1 complied source class and 0 compiled test classes. This is exactly what I was expecting because it is what was said in the console output.
- d) 
[INFO] Scanning for projects...
[INFO] 
[INFO] ------------------------< edu.studio:maven-lab >------------------------
[INFO] Building maven-lab 0.0.1-SNAPSHOT
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- maven-clean-plugin:2.5:clean (default-clean) @ maven-lab ---
[INFO] Deleting /Users/elizaclimo/software-studio/lab5-maven-5930-f21-elizaclimo/target
[INFO] 
[INFO] --- maven-resources-plugin:2.6:resources (default-resources) @ maven-lab ---
[INFO] Using 'UTF-8' encoding to copy filtered resources.
[INFO] skip non existing resourceDirectory /Users/elizaclimo/software-studio/lab5-maven-5930-f21-elizaclimo/src/main/resources
[INFO] 
[INFO] --- maven-compiler-plugin:3.1:compile (default-compile) @ maven-lab ---
[INFO] Changes detected - recompiling the module!
[INFO] Compiling 1 source file to /Users/elizaclimo/software-studio/lab5-maven-5930-f21-elizaclimo/target/classes
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  1.339 s
[INFO] Finished at: 2021-10-26T13:38:57-04:00
[INFO] ------------------------------------------------------------------------
4. there are no classes in the folder.
5. 
- a) Yes. target/classes and target/test-classes
- b) yes.
- c) 1 test, edu.studio.sample.SampleTest
- d) 
     - maven-resources-plugin
     - maven-compiler-plugin
     - maven-surefire-plugin
6. 
- a) Building jar: /Users/elizaclimo/software-studio/lab5-maven-5930-f21-elizaclimo/target/maven-lab-0.0.1-SNAPSHOT-jar-with-dependencies.jar
- b) maven-clean-plugin
7. 
- b) Error: Could not find or load main class dependencies.jar
Caused by: java.lang.ClassNotFoundException: dependencies.jar
