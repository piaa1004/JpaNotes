# JpaNotes

JPA를 공부하며 **영속성 컨텍스트 · 연관관계 · N+1 · ID 생성 전략**을 정리한 노트입니다.
엔티티 생명주기에서 출발해 연관관계 매핑과 cascade를 도메인 모델링(Aggregate) 관점으로 다시 보고, N+1 문제와 ID 생성 전략은 실제 SQL이 나가는 수준까지 따라갑니다.

![JPA](https://img.shields.io/badge/JPA-59666C?logo=hibernate&logoColor=white)
![Hibernate](https://img.shields.io/badge/Hibernate-59666C?logo=hibernate&logoColor=white)
![Spring Data JPA](https://img.shields.io/badge/Spring%20Data%20JPA-6DB33F?logo=spring&logoColor=white)
![QueryDSL](https://img.shields.io/badge/QueryDSL-0769AD)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)

> 2025년 6월부터 2026년 3월까지 정리했습니다. 노트에서 다룬 내용을 직접 돌려 본 실험 코드는 [JpaLab](https://github.com/piaa1004/JpaLab)에 있습니다.

<br>

## 목차

- [한눈에 보기](#한눈에-보기)
- [먼저 읽어 볼 만한 글](#먼저-읽어-볼-만한-글)
- [전체 노트](#전체-노트)

<br>

## 한눈에 보기

<p align="center">
  <img src="docs/images/overview.png" alt="노트 지도: JPA 기본 → 연관관계(방향 · FK 위치 · Aggregate · 관계의 강도) → 매핑 · ID 전략 · Spring Data JPA" width="100%">
</p>

<br>

## 먼저 읽어 볼 만한 글

| 글 | 다루는 질문 |
|---|---|
| [Aggregate Root와 Cascade](<Associations In JPA/3.1 Aggregate Root.md>) | cascade는 언제 써도 되는가? 생명주기를 함께하는 경계(Aggregate) 안에서만 쓴다 |
| [Association vs Cascade](<Associations In JPA/4. JPA Assocation vs Cascade.md>) | 연관관계(참조)와 영속성 전파는 왜 따로 생각해야 하는가 |
| [Pure Aggregation](<Associations In JPA/4.1 Pure Aggregation.md>) · [Weak Composition](<Associations In JPA/4.2 Weak Composition.md>) · [Strong Composition](<Associations In JPA/4.3 Strong Composition.md>) | 관계의 강도에 따라 cascade와 orphanRemoval을 어떻게 고르는가 |
| [N + 1](<11) N + 1.md>) | 게시글·댓글 목록에서 N+1이 어떻게 생기고, fetch join·batch size·DTO 조회로 어떻게 푸는가 |
| [1:1에서 FK를 어디에 둘까](<Associations In JPA/9.1 user and profile table.md>) | User와 Profile 중 누가 외래 키를 가져야 하는가 |
| [GenerationType.IDENTITY](<JPA Annotations/GeneratedValue/GenerationType.IDENTITY.md>) | IDENTITY 전략에서는 왜 persist 시점에 INSERT가 바로 나가는가 |

<br>

## 전체 노트

### JPA 기본

- [Introduction](<1) Introduction.md>)
- [JPA vs JDBC](<2) JPA vs JDBC.md>)
- [JPA 아키텍처](<3) JPA Arch.md>)
- [Entity 클래스](<4) What is JPA entity class.md>)
- [Identifier Property](<5) JPA Identifier Property.md>)
- [Entity Lifecycle](<6) JPA Entity Lifecycle.md>)
- [Persistence Unit](<7) JPA Persistence Unit.md>)
- [Callback 메서드와 엔티티 리스너](<8) JPA Callback Methods.md>)
- [CRUD](<9) JPA CRUD Methods and Example.md>)
- [EntityManager](<10) JPA EntityManager.md>)
- [N + 1](<11) N + 1.md>)
- [JPQL](<12) JPQL.md>)

### 연관관계 (Associations In JPA)

- [Association Mapping](<Associations In JPA/1. Association Mapping In JPA.md>)
- [연관 매핑 애노테이션](<Associations In JPA/2. JPA Association Mapping Annotation.md>)
- [Cascade](<Associations In JPA/3. JPA Cascade.md>)
- [Aggregate Root](<Associations In JPA/3.1 Aggregate Root.md>)
- [Association vs Cascade](<Associations In JPA/4. JPA Assocation vs Cascade.md>)
  - [Pure Aggregation](<Associations In JPA/4.1 Pure Aggregation.md>)
  - [Weak Composition](<Associations In JPA/4.2 Weak Composition.md>)
  - [Strong Composition](<Associations In JPA/4.3 Strong Composition.md>)
- [One-to-Many 단방향](<Associations In JPA/5. One-to-Many Unidirectional Association Mapping.md>)
- [Many-to-One 단방향](<Associations In JPA/6. Many-to-One Unidirectional Association Mapping.md>)
- [One-to-Many / Many-to-One 양방향](<Associations In JPA/7. One-to-Many, Many-to-One Bidirectional Association Mapping.md>)
- [Many-to-Many 양방향](<Associations In JPA/8. Many-to-Many Bidirectional Association Mapping.md>)
- [One-to-One 단방향](<Associations In JPA/9. One-to-One Unidirectional Association Mapping.md>)
  - [User와 Profile 테이블](<Associations In JPA/9.1 user and profile table.md>)
  - [주 테이블과 대상 테이블](<Associations In JPA/9.2 Main Table and Target Table.md>)
  - [Profile에 FK를 두는 이유](<Associations In JPA/9.3 why define fk in profile.md>)
- [One-to-One 양방향](<Associations In JPA/One-to-One Bidirectional Association Mapping.md>)
- [연관관계의 inverse(주인이 아닌 쪽)](<Associations In JPA/Inverse.md>)
- [객체 그래프와 Aggregation](<Associations In JPA/Object Graph and Aggregation.md>)

### 매핑 애노테이션 (JPA Annotations)

- [@Entity](<JPA Annotations/@Entity.md>) · [@Table](<JPA Annotations/@Table.md>) · [@Column](<JPA Annotations/@Column.md>) · [@Transient](<JPA Annotations/@Transient.md>)
- [@Embeddable과 @Embedded](<JPA Annotations/@Embeddable and @Embedded.md>) · [@EmbeddedId](<JPA Annotations/@EmbeddedId.md>)

### ID 생성 전략 (GeneratedValue)

- [@GeneratedValue](<JPA Annotations/GeneratedValue/@GeneratedValue.md>)
- [@SequenceGenerator와 @TableGenerator](<JPA Annotations/GeneratedValue/@SequenceGenerator and @TableGenerator.md>)
- [GenerationType.IDENTITY](<JPA Annotations/GeneratedValue/GenerationType.IDENTITY.md>)
- [SQL 표준 IDENTITY 컬럼](<JPA Annotations/GeneratedValue/IDENTITY.md>)
- [MySQL AUTO_INCREMENT](<JPA Annotations/GeneratedValue/MySQL AUTO_INCREMENT.md>)
- [PostgreSQL Sequence](<JPA Annotations/GeneratedValue/PostgreSQL Sequence.md>)
- [JDBC Statement.RETURN_GENERATED_KEYS](<Statement.RETURN_GENERATED_KEYS.md>)

### Spring Data JPA

- [Page](<spring-data-jpa/Page.md>) · [Pageable](<spring-data-jpa/Pageable.md>)
- [Page + QueryDSL](<spring-data-jpa/Page+QueryDSL.md>)
- [QueryDSL + @QueryProjection](<spring-data-jpa/Querydsl+@QueryProjection.md>)

### 그 밖의 글

- [DB 프로토콜](<Database Protocol.md>)
- 게시판 프로젝트의 엔티티·서비스 클래스 분석: [Entity 클래스 소개](<Entity class_intro.md>) · [클래스 요약](<class_summary.md>) · [프로젝트 클래스 요약](<project_classes_summary.md>)
