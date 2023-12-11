# API 명세서

## Auth

### 이메일로 로그인
- **엔드포인트**: `POST api/auth/login/email`
- **설명**: 이메일을 통해 사용자를 인증합니다.
- **요청 파라미터**:
  - 없음
- **요청 헤더**:
  - `Authorization`: Basic {basicToken} (basicToken: "email:passwrd"를 base64인코딩한 문자열)
- **요청 본문**:
  - 없음
- **응답**:
  - **상태 코드**: 200 OK
  - **본문**:
    ```json
    {
      "accessToken": "당신의_액세스_토큰"
      "userName": "당신의 name",
      "email": "당신의 email"
    }
    ```
  - **쿠키**:
    - `refreshToken`: (HttpOnly 쿠키)

### 이메일로 회원가입
- **엔드포인트**: `POST api/auth/register/email`
- **설명**: 이메일을 통해 새로운 사용자를 등록합니다.
- **요청 파라미터**:
  - 없음
- **요청 헤더**:
  - 없음
- **요청 본문**:
  - `RegisterUserDto` ( `RegisterUserDto` 구조 참조)
- **응답**:
  - **상태 코드**: 200 OK
  - **본문**:
    ```json
    {
      "accessToken": "당신의_액세스_토큰"
      "userName": "당신의 name",
      "email": "당신의 email"
    }
    ```
  - **쿠키**:
    - `refreshToken`: (HttpOnly 쿠키)

#### 액세스 토큰 얻기
- **엔드포인트**: `GET api/auth/token/access`
- **설명**: 리프레시 토큰을 사용하여 새로운 액세스 토큰을 얻습니다.
- **요청 파라미터**:
  - 없음
- **요청 헤더**:
  - `Authorization`: Bearer {refreshToken} (refreshToken: 로그인/회원가입 시 쿠키에 저장 발급된 refreshToken)
- **요청 본문**:
  - 없음
- **응답**:
  - **상태 코드**: 200 OK
  - **본문**:
    ```json
    {
      "accessToken": "당신의_새로운_액세스_토큰"
    }
    ```

### 데이터 전송 객체 (DTO)

#### RegisterUserDto
- **구조**:
  ```json
  {
    "name": string,
    "email": string,
    "password": string
  }
  ```

## User

### 특정 사용자 정보 얻기
- **엔드포인트**: `GET /api/users
- **설명**: 특정 사용자의 정보를 얻습니다.
- **경로 변수**:
  - `userName`: 사용자의 사용자 이름
- **요청 파라미터**:
  - `page`: 페이지네이션의 페이지
  - `limit`: 한번에 가져올 submission의 갯수
- **응답**:
  - **상태 코드**:
    - 200 OK: 성공적으로 사용자 정보를 검색한 경우
    - 404 Not Found: 해당 사용자를 찾을 수 없는 경우
  - **본문** (성공적인 경우):
    ```json
    {
      "name": "사용자 이름",
      "email": "사용자 이메일",
      "acceptCount": 제출해서 맞은 횟수,
      "failCount": 제출해서 틀린 횟수,
      "winCount": 게임에서 승리한 횟수,
      "totalCount": 게임을 플레이한 횟수,
      "submissions": "사용자 제출물 목록"
    }
    ```
  - **오류 응답** (404 Not Found):
    ```json
    {
      "message": "User not found"
    }
    ```

### 유저 정보 및 제출 기록 가져오기
- **엔드포인트**: `GET /api/users/stats/:userName``
- **설명**: 특정 사용자의 정보를 얻습니다.
- **경로 변수**:
  - `userName`: 사용자의 사용자 이름
- **요청 파라미터**:
  - 없음
- **응답**:
  - **상태 코드**:
    - 200 OK: 성공적으로 사용자 정보를 검색한 경우
    - 404 Not Found: 해당 사용자를 찾을 수 없는 경우
  - **본문** (성공적인 경우):
    ```json
    {
      "name": "사용자 이름",
      "email": "사용자 이메일",
      "acceptCount": 제출해서 맞은 횟수,
      "failCount": 제출해서 틀린 횟수,
      "winCount": 게임에서 승리한 횟수,
      "totalCount": 게임을 플레이한 횟수,
    }
    ```
  - **오류 응답** (404 Not Found):
    ```json
    {
      "message": "User not found"
    }
    ```

## 채점

### 채점 요청
- **엔드포인트**: `POST /api/scores/grade?isExample=true|false`
- **설명**: 사용자가 제출한 소스 코드를 채점합니다. 만약 isExample이 true라면, answer가 함께 제공되고, 그렇지 않으면 제공되지 않습니다. false인 경우에만 submission 기록이 남습니다.
- **요청 헤더**:
  - `Authorization`: Bearer {accessToken}
- **요청 파라미터**:
  - 'isExample: boolean'
- **요청 본문**:
  - `ScoreSubmissionDto` ( `ScoreSubmissionDto` 구조 참조)
- **응답**:
  - **상태 코드**: 200 OK
  - **본문**:

`isExample=false일 경우`
```json 
[
    {
        "runTime": 42,
        "memory": 42.246144,
        "status": "fail",
        "output": "",
        "error": "",
        "answer": "",
        "testcase": ""
    }
    ... 테스트 케이스의 갯수만큼...
]
```

`isExample=true`일 경우
```json
[
    {
        "runTime": 39,
        "memory": 42.135552,
        "status": "fail",
        "output": "",
        "error": "",
        "answer": "Oddish",
        "testcase": {
            "id": 142,
            "createdAt": "2023-11-28T17:36:50.672Z",
            "updatedAt": "2023-11-28T17:36:50.672Z",
            "input": "[[694]]",
            "output": "Oddish",
            "isExample": true
        }
    },
    ... 테스트 케이스의 갯수 만큼...
]
```

`이미 제출한 코드`일 경우

```json
{
    "message": "이미 제출된 코드입니다.",
    "submission": {
        "id": 152,
        "createdAt": "2023-12-06T18:07:25.663Z",
        "updatedAt": "2023-12-06T18:07:25.663Z",
        "language": "javascript",
        "code": "const {exec} = require('child_process'); function solution(a, b) { return a + b;    }",
        "status": "Wrong Answer",
        "codeHash": "9e26fedd837b02317aab31381a53e40d287366b3e2c0e191a6fa3e74b2b0ad38"
    }
}
```


### 데이터 전송 객체 (DTO)

#### ScoreSubmissionDto
- **구조**:
  ```json
  {
    "code": "사용자 제출 코드",
    "language": "사용자 코드 언어"
    "problemId": "채점할 문제 ID"
  }
  ```