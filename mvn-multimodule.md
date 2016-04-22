설정: http://www.codetab.org/apache-maven-tutorial/maven-multi-module-project/

실행: 
```
mvn install -Dmaven.test.skip=true // 패키지 생성을 하지 않을 경우 sub-module 실행 오류 발생
mvn test -pl sub-module // 서브모듈 실행
mvn test // 전체 모듈 테스트 실행
```

