### Yona

VCS는 Version Control System의 약자로 우리말로 하면 형상관리 툴이라고 하면 되겠습니다. 대표적인 것으로 Subversion과 git이 있습니다. 여기서는 svn과 git을 동시에 지원하는 [Yona](https://github.com/yona-projects/yona)를 설치하여 사용하도록 하겠습니다.

Yona는 Naver에서 개발한 Open Source Yobi의 fork Version입니다. Naver에서 Yobi의 지원을 더이상 하지 않아서 개발자인 채수원 님께서 Yona라는 이름으로 Fork 하여 개발을 진행하고 있습니다. (그래서 지원이 더디지만 쓸만합니다.)

Yona는 Database로 MariaDB를 사용하는 Version과 DB 서버를 별도로 구성하기 어려운 환경에서 사용할 수 있는 embedded db H2를 사용하는 두가지 version이 존재합니다. 설치 방법은 Github의 메인 페이지의 README에 잘 설명되어 있습니다. 여기서는 추가로 DB File과 설정 등을 별도의 디렉토리에 유지하여 Upgrade에 대응하기 좋은 방법을 소개하도록 하겠습니다.

Yona는 Play Framework 으로 개발되어 있는 Java Application 입니다. 따라서 기본적으로 Java가 설치되어 있어야 합니다.

#### JDK 설치

```bash
# as root or sudo user
$ sudo mkdir -p /usr/java/src && cd /usr/java/src
$ sudo wget --no-check-certificate --no-cookies \
    --header "Cookie: oraclelicense=accept-securebackup-cookie" \
    http://download.oracle.com/otn-pub/java/jdk/8u102-b14/jdk-8u102-linux-x64.tar.gz
$ sudo tar xvzf jdk-8u102-linux-x64.tar.gz
$ sudo mv jdk1.8.0_102 .. && cd ..
$ sudo ln -s ./jdk1.8.0_102 jdk1.8.0
```

#### Yona 사용자 계정 생성

root 권한 또는 sudouser Yona 계정을 생성합니다.

```bash
$ sudo groupadd yona
$ sudo useradd -s /bin/bash -d /home/yona -m -g yona yona
$ sudo passwd yona
  !yOn@#34756
$ sudo chage -m 0 -M 99999 -I -1 -E -1 yona
$ sudo chage --list yona
Last password change			                          		: Sep 07, 2016
Password expires					                              : never
Password inactive					                              : never
Account expires						                              : never
Minimum number of days between password change		      : 0
Maximum number of days between password change		      : 99999
Number of days of warning before password expires	      : 7
```

사용자를 생성하고 사용자의 기본 언어와 파일 인코딩을 설정한다.

```bash
# as yona
$ vi ~/.bashrc
. . .
LANG="ko_KR.UTF-8"
SUPPORTED="ko_KR.UTF-8:ko_KR:ko"

$ source ~/.bashrc
```

위의 2 Line을 추가해 준 후, 다시 로그인 하던가 `source` 명령어를 사용하면 된다.

#### Yona 작업 디렉토리 생성

아래와 같은 디렉토리 구조로 생성할 것입니다.

```
/ -+- data -+- yona -+- engine -+- src
   |                 |          +- yona-1.0.3
   |                 |          +- yona-1.0.4
   |                 +- data -+- conf
   |                 |        +- db
   |                 |        +- logs
   |                 |        +- repo
   |                 |        +- uploads
   |                 +- startYona.sh
   |                 +- stopYona.sh
   |                 +- tail.sh
   +- usr -+- java -+- jdk1.7.0 -> ./jdk1.7.0_80
                    +- jdk1.7.0_80
                    +- jdk1.8.0 -> ./jdk1.8.0_66
                    +- jdk1.8.0_66
                    +- src
```
* src : 다운로드 받은 zip 파일이 위치합니다.
* engine : 다운로드 받은 압축파일을 해제할 곳입니다.
* data : Yona가 구동되면 생성되는 conf, repo, upload, db 등의 디렉토리가 위치할 곳입니다.


```bash
# ------------------------------------------------
# mkdir directory structure
# as root or sudo user
$ sudo mkdir -p /data/yona/engine/src /data/yona/data/db

# 생성한 디렉토리의 소유권을 yona로 변경
$ sudo chown -Rf yona:yona /data/yona
```

#### Yona 설치

Yobi에서 Yona로 넘어가면서 mariadb를 권장하고 있지만 사용할 사람이 많지 않기 때문에 h2 database도 충분하리라고 생각이 든다. 따라서 h2 version을 설치하도록 한다.

> 외부 네트웍이 방화벽으로 막혀 있다면 설치 패키지 zip 파일은 이미 다운로드 받아 `/data/yona/engine/src` 디렉토리에 위치시킨 상태입니다.

```bash
# as yona
$ cd /data/yona/engine/src
$ wget -O yona-h2-v1.0.4-bin.zip https://github.com/yona-projects/yona/releases/download/v1.0.4/yona-h2-v1.0.4-bin.zip
$ unzip yona-h2-v1.0.4-bin.zip -d ..
$ cd ../yona-1.0.4
```

#### Yona 실행

`conf/applicaton.conf` 와 `conf/application-logger.xml` 파일을 생성하기 위하여 한번 실행을 시킵니다.

```bash
# as yona
$ cd /data/yona/engine/yona-1.0.4
$ JAVA_HOME=/usr/java/jdk1.8.0 YONA_HOME=/data/yona/data _JAVA_OPTIONS="-Dhttp.port=39000" bin/yona
```

> 위의 명령어에서 `YONA_HOME` 이 굉장히 중요합니다. `YONA_HOME`을 별도의 디렉토리에 지정하였기 때문에 Data를 옮기는 작업을 할 필요가 없습니다.

위의 명령어로 실행을 시킨 후, 브라우져를 열어 접속을 하면 사이트 관리자 계정을 생성하는 화면이 열립니다.

![yona-install-01.png](https://collab.oyarr.com/files/143)

| key | value |
| --- | --- |
| 아이디 | admin |
| 이름 | 관리자 |
| 이메일 | admin@brainage.net |
| 비밀번호 | !aDmiN#987 |

그러면 Yona는 사이트 관리자 계정을 생성하고 Application의 Secret Key를 생성하여 `application.conf` 에 기록을 합니다.
그리고 사용자에게 Yona Server를 Restart 하라고 안내합니다. 안내에 따라 Restart를 하기 전에 설정 작업을 수행합니다.

#### Yona 설정

그러면 `/data/yona/data` 디렉토리 아래에 다음과 같은 구조의 디렉토리에 파일이 생성이 됩니다.

```
/data/yona/data
.
├── conf
│   ├── application.conf
│   └── application-logger.xml
├── logs
│   ├── access.log
│   ├── application.log
│   ├── mail.log
│   └── root.log
├── yona.h2.db
└── yona.trace.db
```

`conf` 디렉토리가 생성이 되면서 `application-logger.xml` 파일과 `application.conf` 파일 두 개가 생성이 됩니다. 그리고 h2 database의 yona.h2.db 파일이 생성이 됩니다. 여기서는 DB 파일을 옮기고 설정을 변경하도록 하겠습니다.

```bash
# as yona
$ cd /data/yona/data
$ mkdir -p ./db
$ \mv -v ./*.db ./db
‘./yona.h2.db’ -> ‘./db/yona.h2.db’
‘./yona.trace.db’ -> ‘./db/yona.trace.db’
```

H2 Databse의 DB 파일을 옮겼기 때문에 해당 설정을 변경해 주도록 하겠습니다.

```bash
# as yona
$ vi ./conf/application.conf
```

```conf
. . .
# Database configuration
# ~~~~~
# You can declare as many datasources as you want.
# By convention, the default datasource is named `default`
#
ebeanconfig.datasource.default=default
# H2 Configuration
db.default.driver=org.h2.Driver
# db.default.url="jdbc:h2:mem:yona;MODE=PostgreSQL;DB_CLOSE_DELAY=-1"
db.default.url="jdbc:h2:file:/data/yona/data/db/yona;MODE=PostgreSQL;MV_STORE=FALSE;MVCC=FALSE;CACHE_SIZE=131072;AUTO_SERVER=TRUE"
# db.default.user=sa
# db.default.password=sa
db.default.logStatements=true
db.default.partitionCount=20
db.default.maxConnectionsPerPartition=10
db.default.minConnectionsPerPartition=2
db.default.acquireIncrement=4
db.default.acquireRetryAttempts=3
db.default.acquireRetryDelay=1 seconds
db.default.connectionTimeout=3 second
db.default.statementsCacheSize=1000
. . .
```

아래와 같이 실행하여 정상적으로 실행되는지 확인합니다.

```bash
# as yona
$ cd /data/yona/engine/yona-1.0.4
$ JAVA_HOME=/usr/java/jdk1.8.0 YONA_HOME=/data/yona/data _JAVA_OPTIONS="-Dhttp.port=39000" bin/yona
# $ JAVA_HOME=/usr/java/jdk1.8.0 YONA_HOME=/data/yona/data _JAVA_OPTIONS="-Dhttp.port=39000 -Dconfig.file=/data/yona/data/conf/application.conf -Dlogger.file=/data/yona/data/conf/application-logger.xml" bin/yona
```

> 참고로 이렇게 `data` 디렉토리를 별도로 분리하는 목적은 Yona Upgrade시 Migration의 편리성 때문입니다. 쉽게 관리하기 위해 위와 같은 작업을 하는 것입니다. 실행되는 데로 그냥 쓰실 경우에는 위의 작업을 수행할 필요가 없습니다.

#### Yona 구동 스크립트 생성하기

브라우져로 접속하여 `admin` 계정으로 접속하여 로그인 되는 것이 확인 되었다면 `Ctrl+C` 로 Yona Server를 종료하고 구동 관련 스크립트를 생성합니다.

```bash
# as yona
$ cd /data/yona && touch startYona.sh stopYona.sh tail.sh && chmod 700 *.sh
```

Yona 구동 스크립트는 아래와 같습니다.

```bash
# as yona
$ vi startYona.sh
```

```bash
#!/bin/sh
# startYona.sh

export JAVA_HOME=/usr/java/jdk1.8.0
export YONA_VERSION="1.0.4"
export YONA_HOME="/data/yona/data"
export YONA_BASE="/data/yona/engine/yona-${YONA_VERSION}"

JAVA_OPTS="-server"
JAVA_OPTS="${JAVA_OPTS} -Xms2048m"
JAVA_OPTS="${JAVA_OPTS} -Xmx2048m"
JAVA_OPTS="${JAVA_OPTS} -Dsun.lang.ClassLoader.allowArraySyntax=true"
JAVA_OPTS="${JAVA_OPTS} -Djava.awt.headless=true"
JAVA_OPTS="${JAVA_OPTS} -Djava.net.preferIPv4Stack=true"
JAVA_OPTS="${JAVA_OPTS} -Dhttp.port=39000"
JAVA_OPTS="${JAVA_OPTS} -Dyona.home=${YONA_HOME}"
# JAVA_OPTS="${JAVA_OPTS} -Dconfig.file=/data/yona/data/conf/application.conf"
# JAVA_OPTS="${JAVA_OPTS} -Dlogger.file=/data/yona/data/conf/application-logger.xml"
export JAVA_OPTS

nohup ${YONA_BASE}/bin/yona > ${YONA_HOME}/logs/server.log 2>&1 &
```

로그를 Tail 할 수 있는 tail.sh 스크립트는 아래와 같습니다.

```bash
# as yona
$ vi tail.sh
```

```bash
#!/bin/sh
# tail.sh

tail -f /data/yona/data/logs/server.log /data/yona/data/logs/root.log /data/yona/data/logs/application.log
```

Yona를 stop 시키는 stopYona.sh 스크립트는 아래와 같습니다.

```bash
# as yona
$ vi stopYona.sh
```

```bash
#!/bin/sh
# stopYona.sh

pid=`cat /data/yona/data/RUNNING_PID`
echo "stop Yona($pid)..."
kill -9 $pid
rm -rf /data/yona/data/RUNNING_PID
```

이제 접속하면 아래와 같은 화면을 보실 수 있습니다.

![yona-install-02.png](https://collab.oyarr.com/files/144)


#### Upgrade

위의 구조에서는 Upgrade도 아주 쉽습니다.

> 아래는 다음 버전인 `1.0.5`가 나왔다는 가정하에서입니다. 이 글을 쓰는 시점에서는 `1.0.4`가 최신 버전입니다.

우선 새로운 버전을 다운로드 받고 압축을 풀어줍니다.

```bash
# as yona
$ cd /data/yona/engine/src
$ wget -O yona-h2-v1.0.5-bin.zip https://github.com/yona-projects/yona/releases/download/v1.0.4/yona-h2-v1.0.5-bin.zip
$ unzip yona-h2-v1.0.5-bin.zip -d ..
```

그리고 `startYona.sh` 파일의 Version 정보를 수정해 줍니다.

```bash
# as yona
$ cd /data/yona
$ vi startYona.#!/bin/sh
```

```bash
#!/bin/sh
# startYona.sh

export JAVA_HOME=/usr/java/jdk1.8.0
export YONA_VERSION="1.0.5"
export YONA_HOME="/data/yona/data"
export YONA_BASE="/data/yona/engine/yona-${YONA_VERSION}"

JAVA_OPTS="-server"
JAVA_OPTS="${JAVA_OPTS} -Xms2048m"
JAVA_OPTS="${JAVA_OPTS} -Xmx2048m"
JAVA_OPTS="${JAVA_OPTS} -Dsun.lang.ClassLoader.allowArraySyntax=true"
JAVA_OPTS="${JAVA_OPTS} -Djava.awt.headless=true"
JAVA_OPTS="${JAVA_OPTS} -Djava.net.preferIPv4Stack=true"
JAVA_OPTS="${JAVA_OPTS} -Dhttp.port=39000"
JAVA_OPTS="${JAVA_OPTS} -Dyona.home=${YONA_HOME}"
# JAVA_OPTS="${JAVA_OPTS} -Dconfig.file=/data/yona/data/conf/application.conf"
# JAVA_OPTS="${JAVA_OPTS} -Dlogger.file=/data/yona/data/conf/application-logger.xml"
export JAVA_OPTS

nohup ${YONA_BASE}/bin/yona > ${YONA_HOME}/logs/server.log 2>&1 &
```

이제 `stopYona.sh`와 `startYona.sh`를 순서대로 실행시켜 재기동을 하면 쉽게 Upgrade가 완료됩니다.
