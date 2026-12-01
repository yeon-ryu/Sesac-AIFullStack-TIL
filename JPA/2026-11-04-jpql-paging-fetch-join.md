# Spring JPA
## 스프링 데이터 JPA

Spring 프레임워크에서 JPA 를 편리하게 사용할 수 있도록 제공하는 Spring Data 모듈 중 하나이다.

JPA 를 추상화 시켜 Repository 라는 인터페이스를 사용하고 쿼리 메소드를 호출하는 것만으로 손쉽게 SQL문을 생성할 수 있다. (Repository ← CrudRepository ← PagingAndSortingRepository ← JpaRepository)

- Spring 및 JPA 기반의 Repository 구축을 위해 인터페이스와 쿼리메소드 제공
- Querydsl 쿼리 지원 및 이에 따른 안전한 JPA 쿼리 처리
- pagination 지원
- Spring Data JPA 를 사용하면 기존의 EntityManagerFactory, EntityManager, EntityTransaction 같은 객체가 필요 없다.

### 사용

application.yml

```yaml
spring:
  datasource:
    driver-class-name: com.mysql.cj.jdbc.Driver
    url: jdbc:mysql://localhost:3306/menudb
    username: ohgiraffers
    password: ohgiraffers
  jpa:
    show-sql: true # SQL 문을 보여준다.
    open-in-view: false # 영속성 컨텍스트를 Controller 까지 열어두지 않는다.
    hibernate:
      ddl-auto: none # 테이블을 자동 생성하지 않는다.
    properties:
      hibernate:
        format_sql: true # SQL 문을 예쁘게 보여준다.
```

필드와 칼럼의 카멜케이스-언더스코어 변환은 자동으로 해준다.

1. JpaRepository 를 상속 받아 Repository 를 만든다. `JpaRepository<관리할 엔티티, 엔티티 식별자 타입>`
    - JpaRepository 들은 `@EnableJpaRepositories` 어노테이션 설정이 되어 있어 따로 설정하지 않아도 기본적으로 bean 으로 등록 된다.
    
    ```java
    import com.ohgiraffers.springdatajpa.menu.entity.Menu;
    import org.springframework.data.jpa.repository.JpaRepository;
    
    // @Repository 어노테이션 안 달아도 자동으로 bean 으로 등록 된다.
    // JpaRepository<관리할 엔티티, 엔티티 식별자 타입>
    public interface MenuRepository extends JpaRepository<Menu, Integer> {
    }
    ```
    
2. JpaRepository 를 상속 받고 있는 Repository 를 호출하여 jpa 사용
    
    ```java
    import com.ohgiraffers.springdatajpa.menu.dto.MenuResponse;
    import com.ohgiraffers.springdatajpa.menu.entity.Category;
    import com.ohgiraffers.springdatajpa.menu.entity.Menu;
    import com.ohgiraffers.springdatajpa.menu.exception.ResourceNotFoundException;
    import com.ohgiraffers.springdatajpa.menu.repository.CategoryRepository;
    import com.ohgiraffers.springdatajpa.menu.repository.MenuRepository;
    import org.springframework.stereotype.Service;
    import org.springframework.transaction.annotation.Transactional;
    
    @Service
    public class MenuService {
    
        private final MenuRepository menuRepository;
        private final CategoryRepository categoryRepository;
    
        public MenuService(MenuRepository menuRepository, CategoryRepository categoryRepository) {
            this.menuRepository = menuRepository;
            this.categoryRepository = categoryRepository;
        }
    
        private Menu findMenuEntity(int menuCode) {
            return menuRepository.findById(menuCode)
                    .orElseThrow(() -> new ResourceNotFoundException("메뉴를 찾을 수 없습니다."));
        }
    
        private MenuResponse toResponse(Menu menu) {
            Category category = menu.getCategory();
    
            return new MenuResponse(menu.getMenuCode(), menu.getMenuName(), menu.getMenuPrice()
                    ,category.getCategoryCode(), category.getCategoryName(), menu.getOrderableStatus());
        }
    
        @Transactional(readOnly = true)
        public MenuResponse findMenu(int menuCode) {
            return toResponse(findMenuEntity(menuCode));
        }
        
        @Transactional(readOnly = true)
        public List<MenuResponse> findMenus() {
            return menuRepository.findAll().stream().map(this::toResponse).toList();
        }
    }
    ```
    
3. Entity 를 DTO 로 바꿔 컨트롤러로 전달

### 추가, 수정, 삭제

save(), findById() → 수정, delete()

바로 DB 에 적용을 하려면 (최종 확정 X) flush() 사용

- 추가
    
    ```java
    @Transactional
    public MenuResponse createMenu(MenuRequest request) {
        Category category = findCategory(request.getCategoryCode());
        Menu menu = new Menu(request.getMenuName(), request.getMenuPrice(), category, request.getOrderableStatus());
        
        return toResponse(menuRepository.save(menu));
    }
    ```
    
- 수정 : 수정은 따로 save 를 쓰지 않아도 엔티티를 영속하게 가져오고 수정하면 변경이 반영된다. (트랜잭션 종료 시 update 반영됨)
    
    ```java
    @Transactional
    public MenuResponse updateMenu(int menuCode, MenuRequest request) {
        Menu menu = findMenuEntity(menuCode);
        Category category = findCategory(request.getCategoryCode());
    
        // Menu 엔티티에 값을 세팅하는 update 메소드 정의함
        menu.update(request.getMenuName(), request.getMenuPrice(), category, request.getOrderableStatus());
    
        return toResponse(menu);
    }
    ```
    
- 삭제
    
    ```java
    @Transactional
    public void deleteMenu(int menuCode) {
        Menu menu = findMenuEntity(menuCode);
        menuRepository.delete(menu);
    }
    ```
    

## 쿼리 메소드

쿼리 메소드 : 네이밍 룰에 맞게 메소드의 이름으로 필요한 쿼리를 만들어 주는 기능

해당 Repository 인터페이스에 작성하기에 엔티티 이름을 생략하고 쓸 수 있다.

**find + 엔티티 이름 + By + 엔티티의 변수 이름**

- findBy + 변수 이름 1 + AND + 변수 이름 2
- findBy + 변수 이름 1 + OR + 변수 이름 2
- findBy + 변수 이름 1 + Between
- findBy + 변수 이름 1 + After

```java
public interface MenuRepository extends JpaRepository<Menu, Integer> {

    /* N 원 이상 메뉴를 비싼 순서로 보여주세요 */
    /* WHERE menu_price >= minPrice ORDER BY menu_price DESC */
    List<Menu> findByMenuPriceGreaterThanEqualOrderByMenuPriceDesc(int minPrice);
}
```

- `boolean existsByUserId(String userId);` : userId 중복 여부 확인

## JPQL

Java Persistence Query Language : **엔티티 객체를 중심으로** 개발할 수 있는 객체 지향 쿼리

테이블과 컬럼이 아니라 엔티티와 필드를 대상으로 조회하는 JPA 언어이다.

- SQL 보다 간결하며 특정 DBMS 에 의존하지 않는다.
- find() 메소드와 달리 항상 데이터베이스에 SQL 을 실행해서 조회한다. (캐시 사용 X)
- SELECT, UPDATE, DELETE 는 동일하게 사용하지만 INSERT 는 persiste() 메소드를 사용한다.
- 변수는 `:@Param 에 넣어준 변수명` 의 형태로 사용한다.

```java
public interface MenuRepository extends JpaRepository<Menu, Integer> {

    /* 메뉴 이름에 검색어가 포함된 메뉴를 보여주세요 */
    /* 검색어는 :keyword 에 바인딩하고 앞뒤에 %를 붙여 검색한다. */
    /* 메뉴 이름에 검색어가 포함된 메뉴를 보여주세요 */
    @Query("SELECT m FROM Menu m WHERE m.menuName LIKE CONCAT('%', :keyword, '%') ORDER BY m.menuCode")
    List<Menu> searchByMenuName(@Param("keyword") String nameKeyword);
}
```

## 페이징 처리

- `org.springframework.data.domain.Page` , `org.springframework.data.domain.Pageable` 활용.
    - page 는 0 부터 시작한다
    - `Page` 는 `Slice` 를 상속하여 `List<T> content` , number(=page), size 를 가지고 있고 `Page`는 totalElements, totalPages 를 가지고 있다.
- `Page.map()` : 페이지 번호와 전체 건수 같은 정보는 유지하면서 content 안의 Menu 만 MenuResponse 로 바꾼다. 반환 결과는 다시 Page 이다.

```java
package com.ohgiraffers.springdatajpa.menu.dto;

import org.springframework.data.domain.Page;
import java.util.List;

public class PageResponse<T> {

    private final List<T> content;
    private final int page;
    private final int size;
    private final long totalElements;
    private final int totalPages;

    private PageResponse(List<T> content, int page, int size, long totalElements, int totalPages) {
        this.content = content;
        this.page = page;
        this.size = size;
        this.totalElements = totalElements;
        this.totalPages = totalPages;
    }

    public static <T> PageResponse<T> from(Page<T> page) {
		    // page 의 getContent() 등은 page 가 상속하고 있는 Slice 에 존재하는 메소드이다.
        return new PageResponse<>(
                page.getContent(),
                page.getNumber(),
                page.getSize(),
                page.getTotalElements(),
                page.getTotalPages()
        );
    }

    // 이하 getter
}
```

```java
@Transactional(readOnly = true)
public PageResponse<MenuResponse> findMenuPage(Pageable pageable) {
    Page<MenuResponse> responsePage = menuRepository.findAll(pageable)  // Page<Menu>
            // Page.map() : 페이지 번호와 전체 건수 같은 정보는 유지하면서 content 안의 Menu 만 MenuResponse 로 바꾼다.
            .map(this::toResponse); // 스트림의 map() 과 목적은 비슷하지만 결과가 다시 Page 라는 점이 다르다.

    return PageResponse.from(responsePage);
}
```

```java
@GetMapping("/page")
public ResponseEntity<PageResponse<MenuResponse>> findMenuPage(
				// page 는 0부터 시작한다.
        @PageableDefault(size=5, page=0, sort="menuCode") Pageable pageable
) {
    return ResponseEntity.ok(menuService.findMenuPage(pageable));
}
```

api-test.http

```
### 페이징하여 메뉴 조회
GET http://localhost:8080/api/v1/menus/page?page=2&size=3&sort=menuCode,asc
```

반환 받은 결과

```json
{
  "content": [
    {
      "menuCode": 7,
      "menuName": "민트미역국",
      "menuPrice": 15000,
      "categoryCode": 4,
      "categoryName": "한식",
      "orderableStatus": "Y"
    },
    {
      "menuCode": 8,
      "menuName": "한우딸기국밥",
      "menuPrice": 20000,
      "categoryCode": 4,
      "categoryName": "한식",
      "orderableStatus": "Y"
    },
    {
      "menuCode": 9,
      "menuName": "홍어마카롱",
      "menuPrice": 9000,
      "categoryCode": 12,
      "categoryName": "서양",
      "orderableStatus": "Y"
    }
  ],
  "page": 2,
  "size": 3,
  "totalElements": 27,
  "totalPages": 9
}
```

## fetch join

N + 1 문제 : Lazy 방식으로 찾아오면 Menu 만 select 하고 그 이후 각각 category 를 select 로 조회해 온다. 이렇게 계속 select 를 하여 발생할 수 있는 문제를 N+1 문제라고 한다.

```java
public interface MenuRepository extends JpaRepository<Menu, Integer> {

    // JOIN FETCH m.category 메뉴와 연결된 카테고리를 조인, 연관 객체를 함께 로딩하겠다는 목적까지 포함
    @Query(value="SELECT m FROM Menu m JOIN FETCH m.category"
        , countQuery="SELECT COUNT(m) FROM Menu m")
    Page<Menu> findPageWithCategory(Pageable pageable);
}
```

```java
@Transactional(readOnly = true)
public PageResponse<MenuResponse> findMenuPage(Pageable pageable) {
    // 카테고리를 조인하여 연관된 객체를 같이 가져오도록 변경
    Page<MenuResponse> responsePage = menuRepository.findPageWithCategory(pageable)
            .map(this::toResponse);

    return PageResponse.from(responsePage);
}
```

카테고리를 불러올 때 List<Menu> 를 가져올 때 fetch join 하면 결과에 문제가 발생할 수 있다.

- [Spring JPA](#spring-jpa)
  - [스프링 데이터 JPA](#스프링-데이터-jpa)
    - [사용](#사용)
    - [추가, 수정, 삭제](#추가-수정-삭제)
  - [쿼리 메소드](#쿼리-메소드)
  - [JPQL](#jpql)
  - [페이징 처리](#페이징-처리)
  - [fetch join](#fetch-join)
