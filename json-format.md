## Description 
| No. | key | data type | description | 
| --- | --- | --- | --- |
| 1. | name | string | 식당 이름 |
| 2. | category | string[] | 식당 유형 |
| 3. | address | string | 식당 주소 |
| 4. | opening_hours | string | 영업 시간 |
| 5. | score | dictionary(str:str) | {"kakao_map":"score", "tripadvisor": "score",  "google_map" : "score"}|
| 6. | menu | dictionary(str:str) | {"음식" : "가격"} |
| 7. | url | string | 식당 링크 |
| 8. | reviews | string | 리뷰 링크 |

## 참고) 네이버맵
- 네이버맵은 2021년 10월까지의 결과로만 지금 표시되고 2022년 내에 사라질 예정이어서 스코어에서는 제외
- 대신 리뷰도 보통 더 많기 때문에 url, 리뷰 링크를 네이버맵으로 표시 
<img width="299" alt="image" src="https://user-images.githubusercontent.com/13113652/197397308-90a1d339-9eef-4092-a711-40720c329920.png">

## 추가 아이디어 
- 주차에 대한 정보도 제공되면 좋을듯? (주차공간이 어느정도인지)

## Example (강남구 제한) 
Ex1)
{
"name" : "스케줄 청담", 
"category" : ["양식"],
"address" : "서울 강남구 선릉로152길 37 1층",
"opening_hours" : "매일 11:00~01:00",
"score" : {"kakao_map":"3.8", "tripadvisor": "4.3",  "google_map" : "3.9",
"menu" : {'Americano': '4,000', 'Cafe Latte': '5,000'},
"url" : "https://naver.me/GfaMZAvk",
"reviews" : "https://pcmap.place.naver.com/restaurant/1793289940/review?entry=bmp&from=map&fromPanelNum=1&ts=1666535787792"
}, 

Ex2)
{
"name" : "중앙해장", 
"category" : ["해장국", "국밥"],
"address" : "서울 강남구 영동대로 86번길 17 육인빌딩 1층",
"opening_hours" : "매일 11:00~22:00",
"score" : {"kakao_map":"3.8, "tripadvisor": "4.4",  "google_map" : "3.8",
"menu" : {'한우양선지 해장국': '12,000', '한우내장탕': '15,000', '한우1++양지곰탕': '14,000', '한우우족탕': '21,000', '한우1++양지수육 (중)': '42,000', '곱창전골 (중)': '65,000'},
"url" : "https://naver.me/5Rct4XVA",
"reviews" : "https://pcmap.place.naver.com/restaurant/1493771409/review?entry=bmp&from=map&fromPanelNum=1&ts=1666535835165"
}










































































