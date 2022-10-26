<!--
백엔드 변경 및 추가 사항 2022.10.13
1. 응답 포맷 통일  - 첨부된 api_response.json 참고
  - body - 요청한 리소스에 대한 데이터
  - pagin_meta - 페이지네이션에 대한 메타 데이터
    - total_count : 총 갯수
    - total_page : 총 페이지 수
    - current_page : 현재 페이지
    - size : 페이지당 조회되는 데이터 수
2. 정렬 추가
  - swager 문서 참고하여 스키마에 정의된 항목들 내에서 정렬 가능
  - ex) 상품 일련번호로 정렬 - sort: id, sort_by: asc or desc 이러한 형태로 요청 
3. 필터 추가
  - filters 파라미터에 {"key": "필터 항목", "condition": "조건", "value": "값"} 이러한 형태로 요청
    - condition 값들은 =, >, >=, <, <=, in, like 내에서 요청 가능
    - 관계에 대한 필터링은 . 을 통해서 구분
      - 상품 조회에서 상품 카테고리 명으로 필터를 할 경우 key 값을 product_category.name 이러한 형태로 요청
    - filters 에 전달된 파라미터는 모두 and 조건으로 조회가 됨
4. 페이징 처리 추가
  - page : 현재 페이지
  - size : 페이지당 조회되는 데이터 수
    - 기본값 : 50
    - 최대값 : 100
5. 로그인 API 변경
  - 기존 Query String 요청 방식에서 Body 로 요청 (POST 방식)
  - 응답값에 User 데이터 추가

위 내용들은 일단 Products 관련 API에만 적용이 되어 있고 다른 API에도 적용 예정입니다.
정렬 또는 필터에 사용되는 항목들은 swager 문서 보시면 각 API별로 응답 스키마가 작성이 되어 있는데 해당 스키마 내에 있는 항목들을 이용하여 사용하면 됩니다.

```
ex) http://localhost:8000/products/?sort=id&sort_by=asc&filters={"key": "name", "condition": "like", "value": "메리큐브"}&filters={"key": "product_category.name", "condition": "=", "value": "일반과자"}&page=1&size=50&filters={"key": "product_like.user_id", "condition": "=", "value": "1"}&filters={"key": "product_category_id", "condition": "in", "value": "1,2,3"}
```
-->