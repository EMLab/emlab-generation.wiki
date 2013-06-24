After setting up your machine (see https://github.com/EMLab/emlab-generation/wiki/EMLab-and-Github), you can run EMLab-generation from within SpringSource or from a terminal. The basics are the same: the model is run using maven. SpringSource helps you to execute the necessary maven commands and view the output in the embedded console. The model is operated through the web browser either way.

### From a terminal:

*Setup and compile*

1. Open a terminal.
1. *Optional* For fast runs you can use a ramdisk (`mkdir /tmp/ramdisk` and then `sudo mount -t tmpfs -o size=512M tmpfs /tmp/ramdisk/`). For Mac:
<code>
    export MAVEN_OPTS="-d64 -server -Xmx2048m"
    diskutil erasevolume HFS+ "ramdisk" `hdiutil attach -nomount ram://1165430`
    ln -s /Volumes/ramdisk /tmp/ramdisk
</code>

1. Go into the emlab-generation folder. We assume the location is in the home folder. (`cd ~/emlab-generation`).
1. Compile and install AgentSpring (`cd  ~/emlab-generation/AgentSpring` and `mvn clean install`). You only have to do this once.
1. Compile the model (`cd ~/emlab-generation` and `mvn clean install`).

*Running*

1. Start the model (`cd  ~/emlab-generation/emlab-generation` and `mvn exec:java`). You should see a warning with the location to work with the model in your browser, which is http://localhost:8080/agentspring-face/ 
1. Open a second terminal
1. Run AgentSpring's interface (`cd ~/emlab-generation/AgentSpring/agentspring-face` and `mvn jetty:run`). You only have to do this again after restarting the computer. Leave this terminal running in the background.
1. Open your browser at http://localhost:8080/agentspring-face/ and have fun!
1. You can stop the model by pressing CTRL C (breaking the process) in the *first terminal.* Afterwards you can restart it there with `mvn exec:java`.


### From within SpringSource:

Essentially, you need to start the same two processes as in the description above: one for the model and one for AgentSpring. I suggest to use SpringSource to run the model and a terminal to run AgentSpring and wrote the description accordingly.

*Setup*

1. Open a terminal.
1. *Optional* For fast runs you can use a ramdisk (`mkdir /tmp/ramdisk` and then `sudo mount -t tmpfs -o size=512M tmpfs /tmp/ramdisk/`)
1. Go into the emlab-generation folder. We assume the location is in the home folder. (`cd ~/emlab-generation`).
1. Compile and install AgentSpring (`cd  ~/emlab-generation/AgentSpring` and `mvn clean install`). You only have to do this once.

*Compile and run the model*

1. Start SpringSource
1. Right-click on the EMLab-generation project in the project explorer, Run as, Maven build...
1. In Goals, type: `clean install exec:java`.
1. *Optional* once everything runs fine, you can select offline and skip tests to speed up the process. 
1. *Optional* if you did not make changes to the code, you can omit the goals clean install to speed up the process even further. When doing the maven build, in Goals, type: `exec:java`.
1. You can break the process with the red stop button.

*Run AgentSpring*

1. Open a terminal
1. Run AgentSpring's interface (`cd ~/emlab-generation/AgentSpring/agentspring-face` and `mvn jetty:run`). You only have to do this again after restarting the computer. Leave this terminal running in the background.
1. Open your browser at http://localhost:8080/agentspring-face/ and have fun!