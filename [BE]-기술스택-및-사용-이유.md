# [BE] 기술스택 및 사용 이유

<img src="https://github.com/woowacourse-teams/2023-pium/assets/49794401/2be59368-9827-4797-b9e9-eb34cdb06379" width="600px">

# Java 17 & SpringBoot 3.1

- 프레임워크 지원기간을 비교해봤을 때 추후 마이그레이션 비용을 고려하여 SpringBoot 3.1.1을 선택
- SpringBoot 3.0부터는 SpringFramework 6.0 이상의 버전을 사용하고, 이는 Java 17 이상의 버전만 호환하기 때문에 Java 17을 사용한다.
  - 추가로 자바는 하위 호환성을 유지하기 때문에 프로젝트 시작 단계에서 적용하는 데 큰 애로사항은 없다고 판단

# DB

## H2

개발 단계에서 간단하게 In-memory DB를 사용하기 위해 도입

## MySQL 8.0

- 무료로 사용할 수 있는 데이터베이스다.
- 관련 자료가 많다.
- 팀원들이 가장 익숙한 데이터베이스다.

# SpringDataJpa

- 테이블과 도메인의 매핑과정을 간략화 할 수 있다.
- JPA의 영속화, 1차캐시, 변경감지와 같은 특징을 이용해 개발을 진행하는 데 있어 비즈니스 로직에 집중할 수 있다.

# Lombok

- 코드를 간략하게 작성할 수 있다.
  - @Data, @AllArgConstructor과 같은 특정 어노테이션 사용에 유의해야한다.

# LogBack

- 스프링 부트의 로그 구현체로 어플리케이션에서 발생하는 문제를 수집하고 확인할 수 있다.
- 확장 기능을 이용하여 슬랙에 알림을 보낼 수도 있다.

# RestDocs

- API 문서화를 위해 도입
- [팀 블로그 - RestDocs로 API 문서화하기](https://pium-official.github.io/restdocs-start/) 참고

# Jenkins

- 빌드 및 배포 자동화를 위해 도입
- [팀 블로그 - Jenkins와 Github Webhook을 이용해 CI/CD 구축하기](https://pium-official.github.io/ci-cd-setting/) 참고

# QueryDsl

- 동적쿼리 작성을 위해 도입
- [피움 서비스의 Querydsl 도입 이유](https://pium-official.github.io/why_we_applied_querydsl/) 참고