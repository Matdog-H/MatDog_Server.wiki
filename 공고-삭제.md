### 공고 삭제

| 메소드 | 경로                           | 설명            |
| ------ | ------------------------------ | --------------- |
| DELETE | program/register/{registerIdx} | 공고 삭제       |
| DELETE | program/lost/{registerIdx}     | 공고 삭제(실종) |
| DELETE | program/spot/{registerIdx}     | 공고 삭제(발견) |



#### 요청 헤더

```
Content-Type: application/json
Authorization: token
```



#### 응답 바디

- 특정 공고 삭제

  ```
  {
      "status": 204,
      "message": "분양 공고 삭제 성공",
      "data": null
  }
  ```

  