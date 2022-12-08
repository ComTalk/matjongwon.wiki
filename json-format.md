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


# 추가 설명 

1 - 10 까지는 네이버에서 크롤링 했음. 없는 데이터는 '' 이나 [] 으로 대체.
11 은 구글맵을 통해서 위도야 경도를 구함.

크롤링은 파이썬 Selenium 라이브러리를 이용하였으며, 코드는 [여기](https://github.com/ComTalk/matjongwon/tree/scrapers/scrapers)서 확인가능하다.

최종 크롤링 데이터(네이버, 다음카카오, 구글)은 final_contents.json 에서 확인 가능하다.
























































