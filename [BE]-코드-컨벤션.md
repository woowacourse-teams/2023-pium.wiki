### Layered Architecture

패키지 구조는 Layered Architecture를 따른다.

```text
pium
ㄴ controller
ㄴ service
ㄴ domain
ㄴ repository
...
```

- 하위 레이어에서 상위 레이어를 참조하지 않도록 하기 위해 DTO는 service 계층에 존재한다.

### DTO

- 빌더 사용 시, 클래스 레벨에 @Builder , @AllArgsConstructor(access = AccessLevel.PRIVATE) 사용한다.
- 하나의 DTO내에서만 필요한 클래스의 경우 내부 클래스로 작성 한다. 이 때, 내부 클래스는 static으로 작성한다.

재정의 예시는 다음과 같다.
```java
@Getter
@Builder
@NoArgsConstructor(access = AccessLevel.PRIVATE)
@AllArgsConstructor(access = AccessLevel.PRIVATE)
public class PetPlantResponse {

    ...

    private DictionaryPlantResponse dictionaryPlant;

    @Getter
    @NoArgsConstructor
    public static class DictionaryPlantResponse {

        private Long id;
        private String name;

        @Builder
        private DictionaryPlantResponse(Long id, String name) {
            this.id = id;
            this.name = name;
        }
    }
}
```

### TEST

- static으로 지정되어있는 Fixture는 영속화 하지 않도록 한다.

- Transactional
  - Service 계층에서 우선적으로 클래스 레벨에는 read-only=true 옵션을 사용한다.
  - CUD가 필요한 메서드에는 메서드 레벨로 @Transactional 옵션을 사용한다.

### 예외

- 표준 예외를 사용하는 것을 기본으로 한다.
- 예외 메세지를 작성할 때는 개발자가 생각하는 문제 + 원인 형식으로 작성한다.
  - (ex) 해당 반려식물이 존재하지 않습니다. id = 1L

### ResponseEntityExceptionHandler 사용

- 개발자가 예측하지 못한 예외에 대한 1차적인 처리를 해준다.
- 스프링 MVC와 관련된 예외는 모두 GlobalExceptionHandler에서 처리한다.
- 제공해주는 기본 메세지를 우선적으로 사용하고, 이후에 수정이 필요하면 override한다.

### 엔티티의 equals 재정의

- 엔티티의 equals는 다음을 고려하여 재정의한다.
  - 동일한 클래스여야한다.
  - 영속화 과정에서 Proxy로 감싸져있는 객체의 경우 HibernateProxy 객체의 동등성도 함께 비교한다.
  - 준영속상태의 객체를 고려하여 entity.id가 아닌 entity.getId()를 이용하여 비교한다.

재정의 예시는 다음과 같다
```java
 public final boolean equals(Object o) {
        if (this == o) return true;
        if (o == null) return false;
        Class<?> oEffectiveClass = o instanceof HibernateProxy ? ((HibernateProxy) o).getHibernateLazyInitializer().getPersistentClass() : o.getClass();
        Class<?> thisEffectiveClass = this instanceof HibernateProxy ? ((HibernateProxy) this).getHibernateLazyInitializer().getPersistentClass() : this.getClass();
        if (thisEffectiveClass != oEffectiveClass) return false;
        DictionaryPlant that = (DictionaryPlant) o;
        return getId() != null && Objects.equals(getId(), that.getId());
    }
```

### assertAll -> assertSoftly

assertAll을 사용해야하는 테스트는 assertSoftly로 작성한다.

### 기타
- api 명세 수정 내용이 이뤄지는 즉시 프론트에 전달할 것
- controller, service 메서드 네이밍
- 기본으로 CRUD를 사용하고 겹치거나 필요한 경우에 추가적으로 작성
  - (ex) read(), readAll()