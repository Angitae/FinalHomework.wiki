This is the last Homework about Wiki 
프로그램에 대한 설명 :
 마지막 과제이다 보니 2학기 배운 내용을 총 활용해서 소스를 작성해야 한다. 
 우선 mysql workbench에서 table을 2개 생성한다. 하나는 여태까지 수강한 과목 정보에 대한 것이고,
다른 하나는 구분하기 위해서 생성을 해준다.  Mysql TCP port number는 3306번으로 default 값을 갖는다.
 Spring과 DB를 연동하기 위해서는 DAO를 활용한다. DAO는 SQL을 사용해서 CRUD 기능을 제공하는 역할이고,
Service Object는 CRUD 기능을 사용하는 역할을 한다. 
Database에 접근하기 위해서 library에서 몇가지를 추가해준다.
mysql-connector-java(JDBC Driver), commons-dbcp(Data Source), spring-jdbc(JDBC Template)
org.apache.commons.dbcp...를 bean으로 등록시킨다. 
이 클래스를 활용하기 위해서 property를 통해 설정을 한다. user name, password를 주는 것은 hard coding이기 때문에
place-holder를 둔다. place-holder는 어떤 값을 받기 위한 곳이다. 따라서 값을 변경하고자 할 때 xml에서 변경하는 것이
아니라 properties에서 변경을 해주면 된다.(Spring이 알아서 넣어주기 때문이다.)
<context:annotation-config></context:annotation-config>
이부분이 beans.xml에 추가가 되야 annotation이 활성화가 되어서
제대로 작동해서 nullPointerException부분이 처리가 된다.
Servlet-context.xml은 Controller가 반환하는 값에 prefix와 suffix 를 붙여서 
jsp로 전달한다. 
subjectController는 model을 넘겨주어 각 view에게 해당하는 부분을 처리하게 만든다.
subjectdao는 db를 통해 query를 통해서 원하는 부분을 조회한다. 