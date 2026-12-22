# We Stopped Our JVM From Ever Booting Cold Again

- 링크: https://medium.com/engineering-housing/we-stopped-our-jvm-from-ever-booting-cold-again-b5dbd492fe88
- 출처: Medium의 `engineering-housing`. 저자와 날짜를 확인하지 못함
- 주제: JVM, 콜드 스타트
- 읽은 범위: 원문을 읽지 못함. 제목만 확인

## 확인한 것

주소에 나온 제목뿐이다. 어떤 방법을 썼는지, 얼마나 빨라졌는지 알 수 없어 요약하지 않는다.

## 읽을 때 확인할 질문

- 어떤 방법인가? JVM 시작을 줄이는 방법으로는 CRaC(실행 중인 JVM을 저장했다가 복원), GraalVM 네이티브 이미지, 클래스 데이터 공유(CDS), 미리 데워 둔 인스턴스가 있다.
- 줄인 것이 시작 시간인가, JIT가 최적화를 마칠 때까지의 예열 시간인가?
- 복원 방식이라면 열려 있던 DB 연결, 비밀 값, 난수 상태를 어떻게 다시 만들었나?
- "ever"라는 표현대로 배포와 확장 상황까지 모두 해결했나?

## 배경 자료

- [Spring Boot 문서: Checkpoint and Restore With the JVM](https://docs.spring.io/spring-boot/reference/packaging/checkpoint-restore.html)

이 글이 CRaC를 썼다는 뜻은 아니다. 문서도 검색 결과로만 확인했다.
