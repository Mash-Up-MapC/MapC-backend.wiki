## 1. CourseRoute API (Bus)

#### 버스노선도 조회
#### Get - BASEURL/courses/route

* Content-Type : application/json

```json
- Request
- Response

[
    {
        "title": "A코스",
        "sub_title": "도심, 고궁코스",
        "main_color": "#fd7674",
        "options": [
            "광화문 ↔ 세종문화회관\n배차간격 20분~40분"
        ],
        "stations": [
            {
                "stations_number": 1,
                "station_name": "광화문(기점)",
                "station_location": {
                    "lat": 37.576141,
                    "lng": 126.976869
                }
            },
            {
                "stations_number": 2,
                "station_name": "덕수궁",
                "station_location": {
                    "lat": 37.566068,
                    "lng": 126.975168
                }
            },
            ...
        ]
    },
    ...
]


```

## 2. Guide API

#### UUID 유효성 검사
#### Get - BASEURL/guide/validation?uuid=1234567891

- Content-Type : application/json

```json
- Request
- Response

{
    "isRight": false
}

```

---
---


#### 정류장 주변 정보 조회 ( 추후 변경 예정 )
#### Get - BASEURL/guide/info

- Content-Type : application/json

```json
- Request
- Response

{
    "courseName": "광화문(기점)",
    "description": "~",
    "audioContent": "여기는 광화문 입니다, 한국의 미를 느껴보세요,",
    "stationImageUrl": [
        "https://s3.ap-northeast-2.amazonaws.com/key-s3/mapc/%E1%84%80%E1%85%AA%E1%86%BC%E1%84%92%E1%85%AA%E1%84%86%E1%85%AE%E1%86%AB1.JPG",
        "https://s3.ap-northeast-2.amazonaws.com/key-s3/mapc/%E1%84%80%E1%85%AA%E1%86%BC%E1%84%92%E1%85%AA%E1%84%86%E1%85%AE%E1%86%AB2.jpg",
        "https://s3.ap-northeast-2.amazonaws.com/key-s3/mapc/%E1%84%80%E1%85%AA%E1%86%BC%E1%84%92%E1%85%AA%E1%84%86%E1%85%AE%E1%86%AB3.jpeg"
    ],
    "history": [
        {
            "imageUrl": "https://s3.ap-northeast-2.amazonaws.com/key-s3/mapc/%E1%84%89%E1%85%A5%E1%84%8B%E1%85%AE%E1%86%AF%E1%84%8E%E1%85%A5%E1%86%BC%E1%84%89%E1%85%A1.jpeg",
            "content": "~"
        }
    ],
    "attraction": [
        {
            "imageUrl": "http://tong.visitkorea.or.kr/cms/resource/20/399120_image2_1.jpg",
            "title": "경운동민병옥가옥",
            "content": "~ "
        },
        {
            "imageUrl": "http://tong.visitkorea.or.kr/cms/resource/16/2373216_image2_1.jpg",
            "title": "경성 부민관 폭탄 의거지",
            "content": "~"
        },
        {
            "imageUrl": "http://tong.visitkorea.or.kr/cms/resource/31/1568231_image2_1.jpg",
            "title": "경희궁",
            "content": "~"
        }
    ],
    "restaurant": [
        {
            "imageUrl": "http://tong.visitkorea.or.kr/cms/resource/46/1953246_image2_1.JPG",
            "title": "가마목",
            "content": "~"
        },
        {
            "imageUrl": "http://tong.visitkorea.or.kr/cms/resource/44/1885344_image2_1.jpg",
            "title": "개성만두 궁",
            "content": "~"
        },
        {
            "imageUrl": "http://tong.visitkorea.or.kr/cms/resource/11/1291311_image2_1.jpg",
            "title": "개화",
            "content": "~"
        }
    ]
}
```





## 3. Course API

#### 코스 리스트 조회
#### Get - BASEURL/courses/courses

- Content-Type : application/json

```json
- Request
- Response

[
    {
        "id": 1,
        "type": "A코스",
        "name": "도심, 고궁코스",
        "price": [
            "성인 18000원",
            "학생(5-고등학생) 12000원"
        ],
        "main_color": "#fd7674",
        "sub_color": "#0cfd7674",
        "icon": "https://bitbucket.org/opklnm102/mapc-image-storage/raw/6d59d778e643f2a14560b3764184797d7386aec4/icon/ic_course_a.png"
    },
    ...
]
```

---
---

#### 코스의 관광지 리스트 더보기
#### Get - BASEURL/courses/{course_Id}/{page} - (courses/1/0)

- Content-Type : application/json

```json
- Request
- Response

{
    "page": 0,
    "tourist_attractions": [
        {
            "name": "광화문(기점)",
            "img": "https://s3.ap-northeast-2.amazonaws.com/key-s3/mapc/%E1%84%82%E1%85%A1%E1%86%B7%E1%84%89%E1%85%A1%E1%86%AB+%E1%84%8F%E1%85%A6%E1%84%8B%E1%85%B5%E1%84%87%E1%85%B3%E1%86%AF%E1%84%8F%E1%85%A1.JPG",
            "description": "대한민국의 심장부 시청 주변은 서울은 물론 대한민국의 심장\n으로 불린다. 이곳은 줄곧 우리나라 정치, 행정의 중심이며, \n서울을 찾은 여행자들에게도 첫 번째로 꼽히는 방문지이다. \n경복궁과 덕수궁은 말할 것도 없고, 대한민국의 과거, 현재, \n미래를 보고 싶다면 이만한 곳도 없다."
        },
        ...
    ]
}
```



## 4. Booking API

#### 투어 예약하기
#### Post - BASEURL/booking/course

- Content-Type : application/json

```json
- Request

{
	"uuid" : "1234567891",
	"courseId" : 1,
	"adultPersonnel" : 3,
	"childPersonnel" : 5,
	"bookingDate" : "2018-08-24",
	"boardingTime" : "14:00 ~ 14:30",
	"bookerName" : "김동희",
	"cellPhoneNumber" : "01012341234",
	"sumPrice" : 35000,
	"paymentMethod" : "card"
}

- Response

{
    "boardingPlace": "(탑승지를 나타냅니다.)"
}

```