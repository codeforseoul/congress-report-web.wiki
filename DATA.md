사용할 데이터를 결정해야죠~

## 1. 사는 곳(행정동)과 국회의원(선거구)를 연결

포퐁 API 중에 뭘 사용할지...

https://github.com/teampopong/data-assembly
https://github.com/teampopong/data-assembly/blob/master/assembly.csv
이 파일에 19대 국회의원 정보와 선거구가 들어있네요...

의원
http://api.popong.com/v0.1/person/?api_key=test

검색
http://api.popong.com/v0.1/person/search?q=박&api_key=test

```
{
    items: [
        {
            wiki: null,
            address_id: null,
            name: "윤택중",
            twitter: null,
            gender: "m",
            image: null,
            name_cn: "尹宅重",
            blog: null,
            birthday: "1910-01-01",
            facebook: null,
            address: null,
            name_en: "Yoon Taeg-jung",
            education: "동경중앙대학교",
            homepage: null,
            id: 19101117,
            education_id: [null]
        },
        ...
    ],
    kind: "gov#people",
    next_page: 2
}
```

## 2. 성적표로 사용할 데이터?

국회 데이터 
https://github.com/teampopong/data-assembly

- 출석률?
- 의안발의?