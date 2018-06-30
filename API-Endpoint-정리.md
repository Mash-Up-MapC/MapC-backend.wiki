# MAPC API 명세 정리



## 1. 날씨/대기 정보 API

#### Get - /weather?latitude="123.123989"&longitude="38.30300"

* Content-Type : application/json

```json
- Request
- Response

{

	"currentTemperature" : "29.5",

	"maximumTemperature" : "36.5",

	"minimumTemperature" : "17.5",

	"humidity" : "80",

	"wind" : "2",

	"fineDust" : "24"

}

```



## 2. 오늘의 옷 조합 추천 API

#### Get - /clothes/recommend?latitude="123.123989"&longitude="38.30300"

- Content-Type : application/json

```json
- Request
- Response

옷들: 

[     

    {         

        "name" : "반팔",       

        "icon_url" : "www.awshhhppp.com/image/aaa"

    },    
    {         

		"name" : "긴바지",       

		"icon_url" : "www.awshhhppp.com/image/aaa"

	 },   
     {         

		"name" : "마스크",       

		"icon_url" : "www.awshhhppp.com/image/aaa"

	 },   

	... 

]

```



## 3. COLOR 관련 API

### 3-1. 색깔 리스트 조회

#### Get - /color

- Content-Type : application/json

```json
- Request
- Response

[
    {
        "color" : "#000000"
    },
    {
        "color" : "#000000"
    },
    {
        "color" : "#000000"
    },
    {
        "color" : "#000000"
    },
    {
        "color" : "#000000"
    },
]
```



### 3.2 - 컬러 조합 추천

#### Get - /color/coloration?selectionColor="color HEX"

- Content-Type : application/json

```json
- Request
- Response

[
    {
        "color" : "#000000"
    },
    {
        "color" : "#000000"
    },
    {
        "color" : "#000000"
    },
    {
        "color" : "#000000"
    },
    {
        "color" : "#000000"
    },
]

```