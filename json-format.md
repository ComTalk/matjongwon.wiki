## Description 
| No. | key | data type | description | 
| --- | --- | --- | --- |
| 1. | name | string | 식당 이름 |
| 2. | category | string[] | 식당 유형 |
| 3. | address | string | 식당 주소 |
| 4. | opening_hours | string[] | 영업 시간 리스트 |
| 5. | score | dictionary(str:str) | {"navermap": "score", "kakaomap": "score",  "googlemap" : "score"}| 각 사이트 평점
| 6. | menu | string| 음식 가격 |
| 7. | url | string | 식당 링크 |
| 8. | reviews | dictionary(str:str) | {"navermap": "naver_review_link", "kakaomap": "kakao_review_link",  "googlemap" : "google_review_link"} | 각 사이트 리뷰 링크
| 9. | thumbnails | string[] | 썸네일 사진 링크 리스트 |
| 10. | description | string | 상세 설명 |
| 11. | coordinates | dictionary(str:str) | {"latitude" : "위도" , "longitude" : "경도"} |상세 설명 |
































































