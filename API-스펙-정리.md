# 맛집 목록 조회
## 기본 정보
```http request
GET /v1/place
```
맛집 목록 조회

## Request
### parameter

|Name|Type|Description|Required|
|---|---|---|---|
|query|String|검색 질의어|X|
|page|Integer|결과 페이지 번호, 기본값 1|X|
|size|Integer|한 페이지에 보여질 결과 수, 기본값 10|X|

## Response
### meta

|Name|Type|Description|
|---|---|---|
|total_count|Integer|총 문서 수|
|count|Integer|요청 페이지의 문서수|
|is_end|Boolean|현제 페이지가 마지막 문서인지 여부, 값이 false이면 페이지를 증가시켜 다음 페이지 요청할 수 있음|

### documents

|Name|Type|Description|
|---|---|---|
|name|String|음식점 이름|
|category|String[]|음식점 분류|
|description|String|음식점 설명|
....

## Sample
### Request
```http request
curl -X GET "https://localhost:3000/v1/place?query=강남구&page=1&size=10"
```

### Response
```http request
HTTP/1.1 200 OK
Content-Type: application/json;charset=UTF-8
{
  "meta": {
    "total_count": 50281,
    "count": 10,
    "is_end": false
  },
  "documents": [
    {
      "name": "크레미엘",
      "category": ["제과", "제빵"],
      "description": "단숨에 양재동 주민들의 마음을 사로잡은 파티시에 부부의 빵집".
      ...
    },
    ...
  ]
}
```
