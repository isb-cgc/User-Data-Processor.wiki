Welcome to the User-Data-Processor wiki!

# Installing dependencies in Jenkins slave node
In your Google Cloud Project, go to Cloud Launcher. Find Jenkins

wget http://yourserver:port/jnlpJars/slave.jar
sudo apt-get install git
sudo apt-get install openjdk-7-jre
sudo apt-get install python-pip
sudo apt-get install mysql-client-core-5.6
sudo apt-get install python-mysqldb
sudo apt-get install python-numpy
sudo apt-get install python-pandas

sudo java -jar slave.jar -jnlpUrl http://yourserver/jenkins/computer/cloud-dev-python/slave-agent.jnlp -
secret 5851991da00a8ae178d7581abfa4ce29cc1231a758450d85eec204100d1ba425 &