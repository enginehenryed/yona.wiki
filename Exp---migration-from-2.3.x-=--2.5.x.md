# Experiment: Migration from 2.3.x to 2.5.x
yona 의 핵심 Framework Play의 버전을 2.3.x로부터 2.5.x로 업데이트 한다. 그 경과를 로그한다.

### 여정
- Jul 23 (SUN) 13시, 착수
- Jul 23 (SUN) 13시, yona-projects Guide 읽기 - README.md
- Jul 23 (SUN) 14시, sbt 설치 via HomeBrew
- Jul 23 (SUN) 14시, yona-projects/yona clone
- Jul 23 (SUN) 14시, MariaDB 설치 via HomeBrew
- Jul 23 (SUN) 14시, MariaDB 세팅 (guided by README)
- Jul 23 (SUN) 14시, Yona 설치 시작 (guided by README)  
  activator를 curl로 받고, 내부 경로에 git clone하지 않고, yona 라는 형제 path를 만들어서 디렉토리 구조를 형성함.  
  e.g. yona-proejcts/activator, yona-projects/yona. 이 결과, activator가 작동하지 않아 폐기
- Jul 23 (SUN) 15시, Yona 설치 재시도 (2)
  README에 적힌대로 activator를 upzip하고 그 내부에 git clone. 이후, activator 가 있는 경로에서 ./activator 명령실행. 작동하지 않음.
- Jul 23 (SUN) 15시, Yona 설치 재시도 (3)  
  README에 '../activator'를 실행하라고 하였는데, literally 이 말 그대로 실행하기로 결심
  activator가 의도한바 대로 작동함을 확인. activator (혹은 sbt) 명령을 실행하는 시점에 위치해 있는 path가 어떤 역할을 함을 인지.
- Jul 23 (SUN) 15시, ../activator하였을 떄, activator가 멈추어 있는 것 처럼 보이는 현상 인지  
  plugins.sbt에서 log level을 기존 warn에서 debug로 바꾸어, 실제 멈추어 있는 것이 아니라, 작업을 하고 있는 중임을 확인 (많은 경우 다운로드)
- Jul 23 (SUN) 16시, "Specified key was too long" Issue
  README에 언급한대로 mariadb를 설정하였음에도 불구하고, 같은 issue가 계속 발생함. application을 start하는 도중에 계속 에러가 발생하므로, 실제 app 구동을 성공하지 못함.
  - create table label ( ... someKey(...)) 에서 문제발생하고 있는 것으로 인지하여, 무언가 DB 상태 변경을 코드로서 기록하고 있음을 추정.
  - 프로젝트 전체에서 검색하여 "create table label" 을 발견. 이를 주석처리 후 start. 오류 여전히 발생.
  - 이를 삭제 후 start. 오류 여전히 발생.
  - 이슈 핸들링을 위한 리서치 지속
- Jul 24 (SUN) 00시, 도움을 요청하기로 결정
- Jul 24 (MON) 11시, 프로젝트 마스터 (doortts) 에게 "Specified key was too long" 이슈 보고
- Jul 24 (MON) 15시, README에 비슷한 사례에 대한 TroubleShooting이 있다는 정보를 획득 (doortts)
- Jul 24 (MON) 17시, TroubleShooting 내용 열람, 처한 상황과 조금 상이함을 인지
- Jul 24 (MON) 20시, 범 Mysql community에서 정보를 구해보기로 결정
  - Laravel (PHP기반 framework) 유저가 작성한 "Specificed key was too long" 이슈가 있었는데, Mysql v.5.7.7++ 에서는 문제가 없을 것이라는 블로그를 우연히 발견. 이것에서 영감을 얻어 현재 장치에 구성된 MariaDB 버전을 확인
  - MariaDB는 brew로 최신버전을 설치하였으므로, 최신일 것으로 추정. => 실제 최신. 10.2.7
  - MariaDB 구동을 했을 때, console에 mysql server 5.6.xx이 출력되고 있음을 인지. 이것에 의심.
  - 올 초 (2017) 장치에 mysql 5.6 을 설치하였고, 서비스 처럼 항시 구동하도록 구성하였음을 상기.
  - MariaDB가 server로서 장치에 이미 돌아가고 있는 mysql server를 그대로 이용할 수 있음을 인지.
  - Mysql 5.6을 장치에서 제거, 제거 후 MariaDB 구동하니, 자동으로 10.2.7 서버를 사용함을 확인.
  - yona 정상 구동 확인.
  - 해당 이슈와 TroubleShooting을 yona 프로젝트에 보고하기로 결정.
- Jul 24 (MON) 21시, 본격적인 migration 착수. 전략은 2.3 => 2.4 이후, 2.4 => 2.5
- Jul 24 (MON) 21시, Play 공식 홈페이지로부터 migration guide 2.4, 2.5 획득 및 열람
- Jul 24 (MON) 22시, 2.4로 마이그레이션 시작
  - addSbtPlugin("com.typesafe.play" % "sbt-plugin" % "2.4.0") 수정, Play 2.4를 dependency로 포함. (plugins.sbt)
  - sbt.version=0.13.8 (build.properties)
  - "org.specs2" %% "specs2-core" % "3.5" % "test"를 libraryDependencies로 추가 (build.sbt)  
    '++=' 라고 하는 notation이 흥미롭게 느껴졌으나 깊이 리서치 하지 않음. Seq(...) 에 기입하였는데, Play 웹사이트의 manual과 조금 달랐으나, 일단 기입해보기로 결정.
  - libraryDependencies += evolutions (build.sbt), evolutions를 사용하는 것으로 짐작하였기 때문에 추가하기로 결정. libraryDependencies가 build.sbt와 plugins.sbt 두 파일에 나뉘어 정의되어 있는 의도에 대해 의문.
- Jul 24 (MON) 23시, Ebean 설정 변경
  - addSbtPlugin("com.typesafe.sbt" % "sbt-play-ebean" % "1.0.0") 기입. (plugins.sbt)
  - ... .enablePlugins(PlayScala, PlayEbean) 수정. (build.sbt)
  - ebean.default = ["models.*"], ebean.orders = ["models.Order", "models.OrderItem"] 수정. (application.conf.default)
- Jul 25 (TUE) 00시, yona-projects에 mysql 관련 troubleShooting [보고](https://github.com/yona-projects/yona/issues/246).
- Jul 25 (TUE) 01시, Unresolved dependency: org.scalaz.stream#scalaz-stream_2.11;0.7a: not found  
  [정보](https://github.com/mmizutani/sbt-play-gulp/issues/3)를 획득. resolvers += "scalaz-bintray" at "https://dl.bintray.com/scalaz/releases" 추가. (build.sbt)
- Jul 25 (TUE) 02시, type Page is not a member of package com.avaje.ebean.
  - [stack overflow](https://stackoverflow.com/questions/31205461/play-framework-ebean-computer-database-java-2-4) 참조하여 수정하기로 결정.
  - Error가 발생하고 있는 list.scala.html에서 먼저 수정 실험. com.avaje.ebean.page => com.avaje.ebean.PagedList 로 수정. Error로그에 더이상 나타나지 않음을 인지.
- Jul 25 (TUE) 06시, Project 전체에 걸쳐 com.aveje.ebean.page => com.avaje.ebean.PagedList 로 수정.
- Jul 25 (TUE) 07시, type Finder is not a member of object play.db.ebean.Model. [이곳](https://stackoverflow.com/a/33593049) 으로부터 영감얻어 play.db.ebean.Model => com.avaje.ebean.Model로 수정.
- Jul 25 (TUE) 07시, value DEFAULT_MAX_TEXT_LENGTH is not a member of object play.api.mvc.BodyParsers.parse. [여기](https://playframework.com/documentation/2.4.x/api/scala/index.html#play.api.mvc.BodyParsers$parse$)를 참조하여 play.api.mvc.BodyParsers.parse.DefaultMaxTextLength 로 수정.
- Jul 25 (TUE) 07시, type mismatch; found   : play.api.i18n.Lang, required: play.api.i18n.Messages. @(userLanguage:Lang, ...) => @(userLanguage:Messages, ...) 로 수정
- Jul 25 (TUE) 08시, cannot find symbol, symbol:   class PagingList, location: package com.avaje.ebean. PagingList => PagedList로 수정. getPagingList() => getPagedList()로 수정.

