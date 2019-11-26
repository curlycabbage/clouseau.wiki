_from CouchDb slack, Sat Nov 24, 2019_

**peter [1:47 PM](https://couchdb.slack.com/archives/C49LEE7NW/p1574621260345300)**

I am also looking for recommendations on how best to deploy and run clouseau with systemd.

Last week I got clouseau running with Java 6 on a x64 box (yay!) following the 2017 instructions in the cloudant-labs/dreyfus repo wiki. Now I would like to run it as a service from systemd. Assuming clouseau needs to start after couchdb, and restart with couchdb, I have created this, and it works well enough, but also seems a bit janky:


```
[Unit]
Description=Cloudant Clousaeu
PartOf=couchdb.service 
After=couchdb.service
[Service]
User=clouseau
Group=clouseau
WorkingDirectory=/path/to/clouseau/source/dir
ExecStart=/bin/bash -c 'mvn scala:run -Dlauncher=clouseau1'  
Restart=always
[Install]
WantedBy=multi-user.target
```


It seems janky because a) it spawns two java processes, one for maven one for clouseau, b) to customize options like the erlang cookie I have to edit the launcher section of pom.xml, and c) running from source feels wrong.

In the cloudant-labs/clouseau README, I see reference to a chef role that might have more details on deployment, but that's off in a private repo and inaccessible. I also see references to /opt/clouseau/etc/clouseau.ini, but I am unsure what commands to issue to generate files which I can copy to /opt/clouseau. I tried path/to/clouseau/repo/mvn with no args, and that built some output in ./target, but the jar was not executable from java. Maybe I should use sbt instead?
I am not familiar with the java build & deploy ecosystem, but I imagine there is probably a better way to go about this than what I have done above. Any help would be greatly appreciated. @rnewson, do you have any suggestions? Thank you! 

**Will Holley [2:57 AM](https://couchdb.slack.com/archives/C49LEE7NW/p1574668655358900)**

@peter https://github.com/kocolosk/clouseau-docker might be useful as an example of running clouseau. You should just be able to launch it directly as a java app. Also note you can run clouseau using Java 8 - you just can’t compile it

**rnewson [5:11 AM](https://couchdb.slack.com/archives/C49LEE7NW/p1574676662359600)**

@peter clouseau runs independently of couchdb, it can start before it and doesn't need restarting if couchdb restarts.

and you definitely do not want to run it through maven
I don't have a systemd version of it, but for runit we use `exec java -cp <path to clouseau.jar>:<and dependencies>`
