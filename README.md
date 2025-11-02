### Jpa 연습 예제에 맞춰 작성해본 코드

💡 예시 연습문제 모음 (JPA + 3계층 연습용)
🧾 1. 영화 관리 API (기본 CRUD)

난이도: ⭐ (가장 추천! 네 DB도 movie니까 딱 맞음)

요구사항

영화 등록

영화 목록 조회

영화 단건 조회

영화 정보 수정

영화 삭제

Entity 예시

@Entity
public class Movie {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String title;
    private String director;
    private int year;
    private double rating;
}


API 예시

기능	HTTP Method	Endpoint
영화 등록	POST	/movies
전체 영화 조회	GET	/movies
특정 영화 조회	GET	/movies/{id}
영화 수정	PUT	/movies/{id}
영화 삭제	DELETE	/movies/{id}
