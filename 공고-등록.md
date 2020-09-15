### 공고등록

<u></u>

| 메소드 | 경로             | 설명               |
| ------ | ---------------- | ------------------ |
| POST   | program/register | 공고등록           |
| POST   | program/lost     | 공고등록(실종)     |
| POST   | program/spot     | 공고등록(임시보호) |



#### 요청 헤더

```
Content-Type: multipart/form-data
Authorization: token
```



#### 요청 바디

- 일반 공고

| 변수           | 타입             | 설명                  |
| -------------- | ---------------- | --------------------- |
| registerStatus | int(Not null)    | 공고 상태값           |
| kindCd         | String(Not null) | 종                    |
| sexCd          | String(Not null) | 성별                  |
| neuterYn       | String(Not null) | 중성화 여부           |
| weight         | String(Not null) | 몸무게                |
| age            | String(Not null) | 나이                  |
| careAddr       | String(Not null) | 보호장소              |
| happenDt       | Date(Not null)   | 등록일                |
| specialMark    | String           | 특징                  |
| careTel        | String           | 전화번호              |
| email          | String           | 이메일                |
| dm             | String           | dm                    |
| dogimg         | File             | 공고 등록 강아지 사진 |
| orgNm          | String(Not null) | 관할기관              |

- 실종 공고

  | 변수           | 타입             | 설명                  |
  | -------------- | ---------------- | --------------------- |
  | registerStatus | int(Not null)    | 공고 상태값           |
  | kindCd         | String(Not null) | 종                    |
  | sexCd          | String(Not null) | 성별                  |
  | weight         | String           | 몸무게                |
  | age            | String(Not null) | 나이                  |
  | happenDt       | Date(Not null)   | 등록일                |
  | lostPlace      | String(Not null) | 실종 장소             |
  | specialMark    | String           | 특징                  |
  | careTel        | String           | 전화번호              |
  | email          | String           | 이메일                |
  | dm             | String           | dm                    |
  | dogimg         | File             | 공고 등록 강아지 사진 |
  | lostDate       | Date(Not null)   | 실종 날짜             |

- 발견 공고

  | 변수           | 타입             | 설명                  |
  | -------------- | ---------------- | --------------------- |
  | registerStatus | int(Not null)    | 공고 상태값           |
  | kindCd         | String(Not null) | 종                    |
  | sexCd          | String(Not null) | 성별                  |
  | weight         | String           | 몸무게                |
  | age            | String(Not null) | 나이                  |
  | happenDt       | Date(Not null)   | 등록일                |
  | careAddr       | String(Not null) | 보호장소              |
  | findPlace      | String(Not null) | 발견 장소             |
  | specialMark    | String           | 특징                  |
  | careTel        | String           | 전화번호              |
  | email          | String           | 이메일                |
  | dm             | String           | dm                    |
  | dogimg         | File             | 공고 등록 강아지 사진 |
  | findDate       | Date(Not null)   | 발견 날짜             |

  



#### 요청 바디 예시

- 일반공고

![image](https://user-images.githubusercontent.com/43842108/93092273-31618700-f6da-11ea-84c9-45793dd6ead2.png)

- 실종공고

  ![image](https://user-images.githubusercontent.com/43842108/93097881-1d6d5380-f6e1-11ea-9943-23c8000ec551.png)

- 발견공고

  ![image](https://user-images.githubusercontent.com/43842108/93099240-c1a3ca00-f6e2-11ea-997a-11c109ff26f6.png)

  #### 응답 바디 예시

- 공고 등록 성공시

  ```json
  {
      "status": 201,
      "message": "분양 공고 등록 성공",
      "data": {
          "userIdx": 6,
          "registerIdx": 12,
          "registerStatus": 1,
          "kindCd": "포메라니안",
          "sexCd": "F",
          "neuterYn": "Y",
          "weight": "7.8",
          "age": "4",
          "careAddr": "서울특별시 양천구 신월3동",
          "happenDt": "2017-10-10",
          "specialMark": "치석있으며건강함",
          "careTel": "02-1111-2222",
          "email": "minjin@gmail.com",
          "dm": "minjin",
          "popfile": "http://s3.ap-northeast-2.amazonaws.com/matdog/3b57a36995ea46dabb77b0f4a2e4e433.jpg"
      }
  }
  ```

- 필수 입력 정보 미입력시

  ```json
  {
      "status": 600,
      "message": "데이터베이스 에러",
      "data": null
  }
  ```

  

