Welcome to the User-Data-Processor wiki!

# Installing dependencies in Jenkins slave node
In your Google Cloud Project, go to Cloud Launcher. Find Jenkins

- wget http://<yourserver:port>/jnlpJars/slave.jar
- sudo apt-get install git
- sudo apt-get install openjdk-7-jre
- sudo apt-get install python-pip
- sudo apt-get install mysql-client-core-5.6
- sudo apt-get install python-mysqldb
- sudo apt-get install python-numpy
- sudo apt-get install python-pandas
- git clone <repo>
- sudo pip install -r requirements.txt

sudo java -jar slave.jar -jnlpUrl http://<yourserver>/jenkins/computer/cloud-dev-python/slave-agent.jnlp -
secret <secret> &

* Create new network rules for your cloud VM to allow jenkins port
* Be sure to create VM with proper API permissions