The following instructions describe how to setup a server for install of PASTA.

## Setting up the Server
These instructions were written for installing PASTA on a Debian 8 (Jessie) machine.
### Create `pasta` user

```shell
adduser pasta
```

### Install Java
These instructions were adapted from [this Dockerfile](https://github.com/docker-library/openjdk/blob/445f8b8d18d7c61e2ae7fda76d8883b5d51ae0a5/8-jre/Dockerfile).

Note: these very specific instructions will result in installing OpenJDK JRE version 8u121. Alternative methods to install this JRE are also acceptable.

```shell
apt-get update
apt-get install -y --no-install-recommends ca-certificates curl wget bzip2 unzip xz-utils
export LANG=C.UTF-8

{ \
echo '#!/bin/sh'; \
echo 'set -e'; \
echo; \
echo 'dirname "$(dirname "$(readlink -f "$(which javac || which java)")")"'; \
} > /usr/local/bin/docker-java-home
chmod +x /usr/local/bin/docker-java-home

export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64/jre
export JAVA_VERSION=8u121
export JAVA_DEBIAN_VERSION=8u121-b13-1~bpo8+1
export CA_CERTIFICATES_JAVA_VERSION=20161107~bpo8+1

apt-get install -y \
    openjdk-8-jre-headless="$JAVA_DEBIAN_VERSION" \
    ca-certificates-java="$CA_CERTIFICATES_JAVA_VERSION"

/var/lib/dpkg/info/ca-certificates-java.postinst configure
```

### Install Apache Tomcat
These instructions were adapted from [this Dockerfile](https://github.com/docker-library/tomcat/blob/64166c6cb450e6701d7b493d1d296c6c1c972a1e/8.5/jre8/Dockerfile).

Note: these very specific instructions result in installing Apache Tomcat 8.5.13. Any method to install Tomcat 8 will also work, however it is recommended that you still install to `/usr/local/tomcat`.

```shell
export CATALINA_HOME=/usr/local/tomcat
export PATH=$CATALINA_HOME/bin:$PATH
mkdir -p "$CATALINA_HOME"
cd $CATALINA_HOME

export TOMCAT_NATIVE_LIBDIR=$CATALINA_HOME/native-jni-lib
export LD_LIBRARY_PATH=${LD_LIBRARY_PATH:+$LD_LIBRARY_PATH:}$TOMCAT_NATIVE_LIBDIR
export OPENSSL_VERSION=1.1.0e-1

{ \
    echo 'deb http://deb.debian.org/debian stretch main'; \
} > /etc/apt/sources.list.d/stretch.list
{ \
    echo 'Package: *'; \
    echo 'Pin: release n=stretch'; \
    echo 'Pin-Priority: -10'; \
    echo; \
    echo 'Package: openssl libssl*'; \
    echo "Pin: version $OPENSSL_VERSION"; \
    echo 'Pin-Priority: 990'; \
} > /etc/apt/preferences.d/stretch-openssl

apt-get install -y --no-install-recommends libapr1 openssl="$OPENSSL_VERSION"

export GPG_KEYS="05AB33110949707C93A279E3D3EFE6B686867BA6 07E48665A34DCAFAE522E5E6266191C37C037D42 47309207D818FFD8DCD3F83F1931D684307A10A5 541FBE7D8F78B25E055DDEE13C370389288584E7 61B832AC2F1C5A90F0F9B00A1C506407564C17A3 713DA88BE50911535FE716F5208B0AB1D63011C7 79F7026C690BAA50B92CD8B66A3AD3F4F22C4FED 9BA44C2621385CB966EBA586F72C284D731FABEE A27677289986DB50844682F8ACB77FC2E86E29AC A9C5DF4D22E99998D9875A5110C01C5A2F6059E7 DCFD35E0BF8CA7344752DE8B6FB21E8933C60243 F3A04C595DB5B6A5F1ECA43E3B7BBB100D811BBE F7DA48BB64BCB84ECBA7EE6935CD23C10D498E23"

set -ex;
for key in $GPG_KEYS; do \
    gpg --keyserver ha.pool.sks-keyservers.net --recv-keys "$key"; \
done

export TOMCAT_MAJOR=8
export TOMCAT_VERSION=8.5.13
export TOMCAT_TGZ_URL="https://www.apache.org/dyn/closer.cgi?action=download&filename=tomcat/tomcat-$TOMCAT_MAJOR/v$TOMCAT_VERSION/bin/apache-tomcat-$TOMCAT_VERSION.tar.gz"
export TOMCAT_ASC_URL="https://www.apache.org/dist/tomcat/tomcat-$TOMCAT_MAJOR/v$TOMCAT_VERSION/bin/apache-tomcat-$TOMCAT_VERSION.tar.gz.asc"

RUN set -x
wget -O tomcat.tar.gz "$TOMCAT_TGZ_URL" 
wget -O tomcat.tar.gz.asc "$TOMCAT_ASC_URL" 
gpg --batch --verify tomcat.tar.gz.asc tomcat.tar.gz
tar -xvf tomcat.tar.gz --strip-components=1 
rm bin/*.bat 
rm tomcat.tar.gz* 

nativeBuildDir="$(mktemp -d)" 
tar -xvf bin/tomcat-native.tar.gz -C "$nativeBuildDir" --strip-components=1 
nativeBuildDeps="gcc libapr1-dev libssl-dev make openjdk-${JAVA_VERSION%%[-~bu]*}-jdk=$JAVA_DEBIAN_VERSION"
apt-get install -y --no-install-recommends $nativeBuildDeps
( \
    export CATALINA_HOME="$PWD" \
    cd "$nativeBuildDir/native" \
    ./configure \
        --libdir="$TOMCAT_NATIVE_LIBDIR" \
        --prefix="$CATALINA_HOME" \
        --with-apr="$(which apr-1-config)" \
        --with-java-home="$(docker-java-home)" \
        --with-ssl=yes \
    make -j$(nproc) \
    make install \
)
apt-get purge -y --auto-remove $nativeBuildDeps
rm -rf "$nativeBuildDir"
rm bin/tomcat-native.tar.gz

RUN set -e
nativeLines="$(catalina.sh configtest 2>&1)"
nativeLines="$(echo "$nativeLines" | grep 'Apache Tomcat Native')"
nativeLines="$(echo "$nativeLines" | sort -u)"
if ! echo "$nativeLines" | grep 'INFO: Loaded APR based Apache Tomcat Native library' >&2; then \
    echo >&2 "$nativeLines"; \
    exit 1; \
fi
```

### Install MySQL
```shell
apt-get install -y mysql-server-5.5
```
Run `mysql -u root -p` to log in using the password that was set up in the install, then run the following:
```mysql
create database pasta;
create user 'pastauser'@'localhost' identified by 'yourpassword';
grant all on pasta.* to 'pastauser' identified by 'yourpassword';
```
Use any password you want instead of `yourpassword`.

### Setup Git repository
```shell
apt-get install -y git-all
git clone https://bitbucket.org/gramoli/arrabbiata /home/pasta/arrabbiata
```

### Configure PASTA properties
Open `/home/pasta/arrabbiata/war/WEB-INF/classes/database.properties` and change the username to `pastauser` and password to the one you set.

Open `/home/pasta/arrabbiata/war/WEB-INF/classes/project.properties` and change `project.location` to `/home/pasta/content/`.

### Install tools to make the application
```shell
export JAVA_HOME=/usr/lib/jvm/java-1.8.0-openjdk-amd64/
apt-get install -y maven ant openjdk-8-jdk-headless=8u121-b13-1~bpo8+1
```

Use Java 8 for the `java` command:
```shell
update-alternatives --config java
```
Then choose the Java 8 install option.

### Allow `pasta` user to run Tomcat
```shell
chown -R pasta:pasta /usr/local/tomcat
```

### Additional setup for running submissions
```shell
useradd pastasandbox -u 1001
apt-get install -y gcc g++
```

## Installing MATLAB
This section is only required if you wish users to be able to run MATLAB submissions. If MATLAB is already installed on the server, skip to the section on "Configuring MATLAB".

Since installation of MATLAB is heavily dependant on your licence and distribution, the details of installing MATLAB are left to the user.

### Configuring MATLAB
Assuming MATLAB R2016b has been installed at `/usr/local/MATLAB`:

```shell
groupadd matlab
chgrp -R matlab /usr/local/MATLAB/
chgrp -R matlab /home/pasta/.matlab/R2016b/
usermod -aG matlab pasta
usermod -aG matlab pastasandbox
chmod g+s /home/pasta/.matlab/
chmod g+s /home/pasta/.matlab/R2016b
setfacl -d -m group:matlab:rwx /home/pasta/.matlab/R2016b/
setfacl -m group:matlab:rwx /home/pasta/.matlab/R2016b/
```

## Building the Application
Open `/home/pasta/arrabbiata/build.properties` and change the `appserver.home` variable to your Tomcat home directory (e.g. `/usr/local/tomcat`).

```shell
cd /home/pasta/arrabbiata
ant cycle
```

## Starting the application
Login as `pasta`, and run the following:
```shell
/usr/local/tomcat/bin/catalina.sh run
```
The webapp should now be available at `http://localhost:8080/PASTA`.

## Setting up Permissions
Once the application has started up for the first time, log into the `pasta` database and run the following command, substituting `username` for your username:
```mysql
INSERT INTO users(username, permission_level, active) VALUES ('username', 'INSTRUCTOR', 1);
```

Log in to PASTA using the username you set (no password by default) and go to the 'Admin' tab. In the 'Authentication System' section, choose an authentication system that suits you; e.g. 'LDAP' for University of Sydney unikey authentication.

