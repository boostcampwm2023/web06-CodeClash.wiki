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

## Problems

### 모든 문제 얻기 또는 특정 문제 얻기
- **엔드포인트**: `GET /api/problems`
- **설명**: 모든 문제를 얻거나 특정 문제의 세부 정보를 얻습니다.
- **요청 파라미터**:
  - `problemId` (선택사항): 특정 문제의 ID (숫자)
- **요청 헤더**:
  - `Authorization`: Bearer {accessToken}
- **응답**:
  - **상태 코드**:
    - 200 OK: 성공적으로 문제 정보를 검색한 경우
    - 400 Bad Request: `problemId`가 숫자가 아닌 경우
  - **본문** (성공적인 경우):
    - 모든 문제를 얻는 경우:
      ```json
      [
        {
          "id": 1,
          "created_at": "만들어진 시간",
          "updated_at": "업데이트된 시간",
          "time_limit": "시간 제한",
          "memory_limit": "메모리 제한",
          "sample_code": "샘플 코드",
          "title": "문제 제목",
          "description": "문제 설명"
        },
        // 다른 문제들
      ]
      ```
    - 특정 문제를 얻는 경우:
      ```json
        {
          "id": 1,
          "created_at": "만들어진 시간",
          "updated_at": "업데이트된 시간",
          "time_limit": "시간 제한",
          "memory_limit": "메모리 제한",
          "sample_code": "샘플 코드",
          "title": "문제 제목",
          "description": "문제 설명",
          "testcases": "테스트 케이스들"
        },
      ```
  - **오류 응답** (400 Bad Request):
    ```json
    {
      "message": "problemId must be a number"
    }
    ```

### 데이터 전송 객체 (DTO)

#### CreateProblemDto
- **구조**:
  ```json
  {
    'title',
    'description',
    'timeLimit',
    'memoryLimit',
  }
  ```


# Socket 명세서

<h1>서버 수신 이벤트(from client)</h1>

| event | 상황 | 필요한 데이터 |
| --- | --- | --- |
| connection | 초기 로비 연결 요청 |  |
| create_room | 방 생성 요청 | `capacity: number`<br>`roomName: string` |
| enter_room | 방 입장 요청 | `roomId: number` |
| exit_room | 방 퇴장 요청 | `roomId: number` |
| exit_lobby | 로비 퇴장 요청 | `null` |
| chat | 채팅 입력 | `roomId: string`<br>`message: string` |
| dm | 다이렉트 메시지 요청 | `userName: string`<br>`message: string` |
| ready | 플레이어 준비 상태 요청 | `roomId: string` |
| kick | 플레이어 강퇴 요청 | `userName: string`<br>`roomId: string` |


<h1>서버 송신 이벤트(to client)</h1>

| event | 상황 | 보내는 데이터 |
| --- | --- | --- |
| connection | 로비에 연결 | `status: string`<br>`message: string`<br>`userList: string[]`<br>`gameRoomList: Object[]`<br> |
| user_enter_lobby | 로비에 있는 유저에게 새로운 유저 정보 송신 | `userName: string`<br>`message: string` |
| create_room | 방을 생성한 유저에게 성공 여부와 방 정보 제공 | `status: 'success' \| 'fail'`<br>`message: string`<br>`roomId: string`<br>`roomName: string`<br>`capacity: number` |
| user_create_room | 방을 생성했을 때 로비에 있는 유저의 로비 정보 갱신 | `roomId: string`<br>`roomName: string`<br>`capacity: number`<br>`userCount: number` |
| enter_room | 방 입장 요청에 대한 성공 여부, 성공했을 시 유저 정보 제공 | `status: 'success' \| 'fail`<br>`message: string`<br>`userList` |
| user_enter_room | 방에 있는 유저들에게 입장한 유저 정보 제공 | `userName: string`<br>`message: string` |
| user_exit_room | 방에 있는 유저들에게 퇴장한 유저 정보 제공 | `userName: string`<br>`message: string` |
| chat | 채팅 전송 알림 | `status: 'success' \| 'fail'`<br>`message: string` |
| user_chat | 채팅 전송 | `userName: string`<br>`message: string` |
| dm | dm 전송 성공, 실패 알림 | `status: 'success' \| 'fail'`<br>`message: string` |
| user_dm | 대상 유저에게 dm 전송 | `userName: string`<br>`message: string` |
| ready | 준비 완료 상태 전송 | `userName: string`<br>`ready: string` |
| start | 게임 시작 알림 | `message: string` |
| kick | 강퇴 상태 알림 | `status: 'success' \| 'fail'`<br>`message: string` |

<h1> 데이터 상세

| 데이터 | 타입 | 설명 | etc |
| --- | --- | --- | --- |
| userName | string | 유저 닉네임 | |
| message | string | 요청에 대한 알림 | |
| userList | string[] | 유저 이름 리스트 | |
| gameRoomList | Object[] | 방 정보 리스트 | `room = { roomId: string, roomName: string, userCount: number }` |
| roomId | string | 방 ID | |
| roomName | string | 방 이름 | |
| status | 'success' \| 'fail' | 성공 실패 여부 | |
| userCount | number | 방 현재 인원 | |
| capacity | number | 방 최대 인원 | |


## Socket.IO API 문서

### 연결 관련 이벤트

#### `connection` - 서버 WebSocket 연결

서버에 WebSocket으로 연결되었을 때 발생하는 이벤트입니다.

- **이벤트 명**: `connection`
- **핸들러 함수 형태**:
  ```javascript
  socket.on('connection', (data) => {
      // 서버 연결 성공 후 수행할 동작
  });
  ```
- **서버에서 전송하는 데이터 예시**:
  ```javascript
  {
      status: 'success',
      message: '로비에 접속했습니다.',
      userList: [],  // 로비에 접속한 사용자 목록 :: userName의 배열
      gameRoomList: [],  // 현재 생성된 게임 방 목록 { roomId, roomName, capacity, userCount }의 배열
  }
  ```

### 로비 관련 이벤트

#### `user_enter_lobby` - 사용자 로비 입장

새로운 사용자가 로비에 입장했을 때 발생하는 이벤트입니다.

- **이벤트 명**: `user_enter_lobby`
- **핸들러 함수 형태**:
  ```javascript
  socket.on('user_enter_lobby', (data) => {
      // 로비 입장 후 수행할 동작
  });
  ```
- **서버에서 전송하는 데이터 예시**:
  ```javascript
  {
      userName: '사용자 이름',
      message: '사용자가 로비에 입장했습니다.',
  }
  ```

#### `user_exit_lobby` - 사용자 로비 퇴장

사용자가 로비에서 퇴장했을 때 발생하는 이벤트입니다.

- **이벤트 명**: `user_exit_lobby`
- **핸들러 함수 형태**:
  ```javascript
  socket.on('user_exit_lobby', (data) => {
      // 로비 퇴장 후 수행할 동작
  });
  ```
- **서버에서 전송하는 데이터 예시**:
  ```javascript
  {
      userName: '사용자 이름',
      message: '사용자가 로비에서 퇴장했습니다.',
  }
  ```

### 방 생성 및 입장 관련 이벤트

#### `create_room` - 방 생성

새로운 방이 생성되었을 때 발생하는 이벤트입니다.

- **이벤트 명**: `create_room`
- **핸들러 함수 형태**:
  ```javascript
  socket.on('create_room', (data) => {
      // 방 생성 후 수행할 동작
  });
  ```
- **서버에서 전송하는 데이터 예시**:
  ```javascript
  {
      status: 'success',
      message: '방이 생성되었습니다.',
      // ... 기타 방 정보
  }
  ```

#### `enter_room` - 방 입장

사용자가 방에 입장했을 때 발생하는 이벤트입니다.

- **이벤트 명**: `enter_room`
- **핸들러 함수 형태**:
  ```javascript
  socket.on('enter_room', (data) => {
      // 방 입장 후 수행할 동작
  });
  ```
- **서버에서 전송하는 데이터 예시**:
  ```javascript
  {
      status: 'success',
      message: '방에 입장했습니다.',
      userList: [],  // 방에 현재 접속한 사용자 목록 :: userName의 배열
  }
  ```

### 방 퇴장 관련 이벤트

#### `exit_room` - 방 퇴장

사용자가 방에서 퇴장했을 때 발생하는 이벤트입니다.

- **이벤트 명**: `exit_room`
- **핸들러 함수 형태**:
  ```javascript
  socket.on('exit_room', (data) => {
      // 방 퇴장 후 수행할 동작
  });
  ```
- **서버에서 전송하는 데이터 예시**:
  ```javascript
  {
      status: 'success',
      message: '방에서 나왔습니다.',
      userList: [],  // 로비에 접속한 사용자 목록 :: userName의 배열
      gameRoomList: [],  // 현재 생성된 게임 방 목록 { roomId, roomName, capacity, userCount }의 배열
  }
  ```

### 채팅 및 메시지 전송

#### `chat` - 방 채팅

방 내에서 채팅 메시지를 전송했을 때 발생하는 이벤트입니다.

- **이벤트 명**: `chat`
- **핸들러 함수 형태**:
  ```javascript
  socket.on('chat', (data) => {
      // 방 채팅 후 수행할 동작
  });
  ```
- **서버에서 전송하는 데이터 예시**:
  ```javascript
  {
      userName: '사용자 이름',
      message: '전송된 채팅 메시지',
  }
  ```

#### `dm` - 다이렉트 메시지

특정 사용자에게 개인 메시지를 전송했을 때 발생하는 이벤트입니다.

- **이벤트 명**: `dm`
- **핸들러 함수 형태**:
  ```javascript
  socket.on('dm', (data) => {
      // 다이렉트 메시지 전송 후 수행할 동작
  });
  ```
- **서버에서 전송하는 데이터 예시**:
  ```javascript
  {
      userName: '상대방 사용자 이름',
      message: '전송된 다이렉트 메시지',
  }
  ```

#### `ready` - 사용자 레디 상태 변경

사용자가 레디 상태를 변경했을 때 발생하는 이벤트입니다.

- **이벤트 명**: `ready`
- **핸들러 함수 형태**:
  ```javascript
  socket.on('ready', (data) => {
      // 레디 상태 변경 후 수행할 동작
  });
  ```
- **서버에서 전송하는 데이터 예시**:
  ```javascript
  {
      userName: '사용자 이름',
      ready: true,  // 레디 상태 (true 또는 false)
  }
  ```

  해당 이벤트는 사용자가 레디 상태를 변경

할 때 발생하며, 해당 방에 있는 모든 사용자에게 레디 상태 변경을 알립니다. 만약 모든 사용자가 레디 상태라면, `start` 이벤트가 발생하여 게임을 시작합니다.
  
  이를 참고하여 클라이언트에서 필요한 동작을 수행할 수 있습니다. 각 이벤트에 대한 데이터 구조 및 동작은 서버에서 전송하는 데이터 예시를 참고하여 적절히 활용하시기 바랍니다.