# Steps to create a runnable jar of WeBattalia
1. Export the java project as a executable .jar file. This should create a jar that is runnable by itself (Eclipse makes this easy.)
2. **On Windows**, it is easiest to create a .bat file using notepad. You want the .bat file to live on the same level as webattalia.jar and in it you want the following command:
`java -jar webattalia.jar`
**On Linux**, it is easiest to create a .sh file that runs the command above.
3. Confirm that the jar is running by examining the console output.
4. In a web browser, navigate to [http://localhost:4567/](http://localhost:4567/).
5. Done! You should see the WIP interface for WeBattalia.