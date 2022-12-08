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

최종 크롤링 데이터(네이버, 다음카카오, 구글)은 [final_contents.json](https://raw.githubusercontent.com/ComTalk/matjongwon/scrapers/scrapers/data/final_contents.json) 에서 확인 가능하다.

총 데이터는 35개이며, 예시는 다음과 같다.

1) 

{"name": "테라스룸", 

"category": ["음식점", "양식"], 

"address": "서울특별시 강남구 청담동 90-19 올리브빌딩 테라스룸", 

"opening_hours": ["목\n11:30 - 새벽 02:00", "금\n11:30 - 새벽 02:00", "토\n11:30 - 새벽 02:00", "일\n11:30 - 새벽 02:00", "월\n정기휴무 (매주 월요일)", "화\n11:30 - 새벽 02:00", "수\n11:30 - 새벽 02:00", "- 런치 L.O.14:45 / 디너 L.O. 20:30"], 

"score": {"navermap": "4.3", "kakaomap": "3.3", "googlemap": "4.2"}, 

"menu": "Aperol Spritz | 아페롤 스프리츠 22,000 | Negroni | 네그로니 24,000", 

"url": "http://www.instagram.com/terraceroom.seoul", 

"reviews": {"navermap": "https://m.place.naver.com/restaurant/1724662353/review/visitor", "kakaomap": "https://place.map.kakao.com/1793492580#comment", "googlemap": "https://www.google.co.kr/maps/place/%ED%85%8C%EB%9D%BC%EC%8A%A4%EB%A3%B8/@37.5246112,127.0404781,17z/data=!4m7!3m6!1s0x357ca567d7cbb463:0xef8b9b807e5e21f8!8m2!3d37.5246112!4d127.0426668!9m1!1b1"}, 

"thumbnails": ["https://ldb-phinf.pstatic.net/20221205_189/1670232520719FBii0_JPEG/KakaoTalk_Photo_2022-11-29-15-07-33-1.jpeg", "https://ldb-phinf.pstatic.net/20221205_245/1670232520886zhJjq_JPEG/KakaoTalk_Photo_2022-11-29-15-07-33-2.jpeg", "https://ldb-phinf.pstatic.net/20221205_155/1670232520727MvMBt_JPEG/KakaoTalk_Photo_2022-11-29-15-07-33-3.jpeg"], 

"description": "테라스룸은 여행지의 경험과 문화를 선사하는 라이프스타일 공간 브랜드입니다.\n\n음식은 레스토랑에서, 술은 바에서, 커피는 카페에서 소비하는 전형적인 리테일 공간에서 벗어나 소비자들의 라이프 타임에 적합한 음식과 주류, 음악, 서비스, 엔터테인먼트까지 경험할 수 있도록 고안되었습니다.\n\n이름에서도 알 수 있듯 야외(Terrace)와 실내(Room) 공간의 조화를 통해 한 공간에서도 다양한 분위기를 느낄 수 있다는 점은 테라스룸만의 매력. 낮에는 햇살과 함께 브런치를 즐기는 유럽의 테라스를, 밤에는 다이닝 홀과 클래식 바가 결합된 고급 호텔의 모습과 분위기를 연출합니다.\n\n테라스룸의 CLASSIC BAR는 국내에서 쉽게 찾기 힘든 유니크한 바틀을 다수 포함한 다양하고 풍부한 주류 라인업을 보유하고 있으며, 밤에 국한된 주류의 소비를 넘어 낮에도 자연스럽게 주류를 즐기는 공간과 문화를 전달하기 위해 다양한 형태의 BAR를 선보이고 있습니다.\n\n유럽의 식전주, 낮술 문화로 알려진 아페리티보 (Aperitivo) 문화, Aperol을 중심으로 한 스프리츠 (Spritz) 칵테일과 Campari와 같은 비터 스윗(BitterSweet) 등 국내에서는 아직 다소 생경할 수 있는 유럽의 주류 문화를 자연스럽게 녹여내어, 테라스룸 바에서 즐기는 술 한잔으로도 여행과 같은 경험을 제공합니다.\n\n감각적인 큐레이터들이 엄선한 음악과 취향, 라이프스타일을 담아낸 테라스룸만의 큐레이션 채널, 테라스룸 에디션을 운영하고 있습니다. 순간의 분위기, 상황에 맞는 음악과 큐레이션을 통해 테라스룸이 추구하는 공간을 경험할 수 있습니다.\n\n테라스룸을 찾는 이들에게 고급스럽고 이국적인 분위기에서 좋은 식재료로 선별된 유러피안 음식과 커피, 와인, 칵테일을 즐기는 공간, 나아가 좋은 취향과 라이프스타일을 향유하는 사람들이 소중히 시간을 보낼 수 있는 공간으로 인식되길 바랍니다.", 

"coordinates": {"latitude": "37.5246112", "longitude": "127.0404781"}}

2)

{"name": "까폼", 

"category": ["음식점", "태국음식"], 

"address": "서울특별시 강남구 신사동 655-15 지하1층", 

"opening_hours": ["금\n11:30 - 22:00", "토\n11:30 - 23:00", "일\n11:30 - 23:00", "월\n11:30 - 22:00", "화\n11:30 - 22:00", "수\n11:30 - 22:00", "목\n11:30 - 22:00", "- 일요일 및 공휴일은 발렛파킹서비스를 운영하지 않습니다.\n접기", "맛있는녀석들 343회, 21.09.17.\n2021년 9월 17일\n 돼지뼈찜/소고기쌀국수/팟타이/레드커리\n펼쳐보기", "", ""], 

"score": {"navermap": "4.52", "kakaomap": "4.2", "googlemap": "4.5"}, 

"menu": "태국 소고기 쌀국수 10,000 | 카오카무 13,000 | 뿌님팟퐁커리 27,000 | 텃만꿍 13,000 | 팟카파오무쌉 12,000 | 쏨땀 13,000 | 똠얌꿍 20,000 | 카오팟 뿌/꿍 11,000 | 팍붕화이뎅/공심채볶음 12,000 | 그린커리 12,000 | 얌운센 14,000 | 모닝글로리 10,000 | 커무양 18,000 | 카무 24,000 | 팟타이 13,000 | 팟씨유 13,000 | 팟키마오 13,000 | 낭까이덧 8,000 | 텃만꿍(4pcs) 13,000 | 카오만 까이 13,000", 

"url": "http://instagram.com/krap_pom", 

"reviews": {"navermap": "https://m.place.naver.com/restaurant/38969614/review/visitor", "kakaomap": "https://place.map.kakao.com/558503389#comment", "googlemap": "https://www.google.co.kr/maps/place/Krap+Pom/@37.5248554,127.035908,17z/data=!4m7!3m6!1s0x357ca3885cd83b8f:0xf3ac1e7a5e7897e5!8m2!3d37.5248554!4d127.0380967!9m1!1b1"}, 

"thumbnails": ["https://ldb-phinf.pstatic.net/20181006_229/1538826452177NHmLK_JPEG/vIM3pc2u9RZcltsW_s7nHvBy.jpg", "https://ldb-phinf.pstatic.net/20181006_117/1538826347368h7vCA_JPEG/RcbsC_CY477wba_MxssOn2Mh.jpg", "https://ldb-phinf.pstatic.net/20181006_179/1538826347021wk5ie_JPEG/1r0SqKS5rEGQCbmxlTpPKnuV.jpg"], 

"description": "한국화되지 않은 진짜 현지의 태국맛을 느껴보세요.", 

"coordinates": {"latitude": "37.5248554", "longitude": "127.035908"}}
























































