> 코드 스타일
>
- **[캠퍼스 핵데이 Java 코딩 컨벤션](https://naver.github.io/hackday-conventions-java/)**
    - 적용법 아래 링크 참고 👇

      [InteliJ 네이버 Java 코딩 컨벤션 적용하기 + Checkstyle](https://bestinu.tistory.com/64)


> 디렉토리 구조
>
- Spring Data JDBC 사용
- 프로젝트 구조
    - 도메인마다 폴더 구분

    ```markdown
    src
    ㄴdomain
      ㄴdomain1
        ㄴcontroller
        ㄴservice
        ㄴrepository
        ㄴentity
        ㄴdto
        ㄴexception
      ㄴdomain2
      ㄴ...
    ㄴglobal
      ㄴconfig
      ㄴexception(핸들러/공통)
    ```

- 예외 관리
    - 예외 메세지는 enum으로 관리
    - 도메인별 예외 클래스 생성
- DTO
    - `xxxRequestDto` & `xxxResponseDto`
    - DTO 개수 많아지면(각각 2개) 요청/응답 폴더 구분
    - 응답 형식은 일관되게