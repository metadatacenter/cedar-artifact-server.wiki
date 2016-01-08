    yum install java-1.8.0-openjdk-headless

Verify:

    java -version

Switch java version

    alternatives --display java
    sudo alternatives --config java
    Select number for java 1.8



    sudo vi /etc/profile.d/java.sh

    export JAVA_HOME=/usr/lib/jvm/java

    source /etc/profile.d/java.sh

    env

    mvn -version

rpm -qa | grep java
rpm -ql java-1.8.0-openjdk
rpm -qf file_path