
이름 | URL | METHOD | body | res
-- | -- | -- | -- | --
코드 실행 및 채점 | problems/:id/submission?test={boolean} | POST | code, language, type | runTime, memory, output, error
게임 다시하기 |   |   |   |  
게임 나가기 | lobby | GET |   |
-- | -- | -- | -- | --
회원가입 | auth/register/email | POST  | name, email, password | accessToken, refreshToken 
로그인 | auth/login/email | POST  | 헤더 athorization: basic {email:password} <- base64 인코딩 |  accessToken, refreshToken

---
<h1>서버 수신 이벤트(from client)</h1>

| event | 상황 | 필요한 데이터 |
| --- | --- | --- |
| create_room | 방 생성 요청 | `capacity`: 방 최대 인원수<br>`roomName`: 방 이름 |
| enter_room | 방 입장 요청 | `roomId`: 방 ID |
| exit_room | 방 퇴장 요청 | `roomId`: 방 ID |
| exit_lobby | 로비 퇴장 요청 | `null` |
| chat | 채팅 입력 | `roomId`: 방 ID<br>`message`: 채팅 내용 |


<h1>서버 송신 이벤트(to client)</h1>

| event | 상황 | 보내는 데이터 |
| --- | --- | --- |
| lobby_connect | 로비에 연결 | `userName`: 유저 닉네임<br>`message`: 연결 성공 알림<br>`userList`: 로비의 유저 리스트<br>`gameRoomList`: 방 리스트 |
| create_room | 방을 생성한 유저에게 성공 여부와 방 정보 제공 | `status`: 성공 여부<br>`message`: 생성 성공 알림<br>`roomId`: 방 ID<br>`roomName`: 방 이름<br>`capacity`: 방 최대 인원수 |
| user_create_room | 방을 생성했을 때 로비에 있는 유저의 로비 정보 갱신 | `roomId`: 방 ID<br>`roomName`: 방 이름<br>`capacity`: 방 최대 인원수<br>`userCount`: 방 현재 인원수 |
| enter_room | 방 입장 요청에 대한 성공 여부, 성공했을 시 유저 정보 제공 | `status`: 성공 여부<br>`message`: 입장 성공, 실패 알림<br>`userList`: 방의 유저 리스트 |
| user_enter_room | 방에 있는 유저들에게 입장한 유저 정보 제공 | `userName`: 접속한 유저 닉네임<br>`message`: 접속한 유저 알림 |
| user_exit_room | 방에 있는 유저들에게 퇴장한 유저 정보 제공 | `userName`: 퇴장한 유저 닉네임<br>`message`: 퇴장한 유저 알림 |
| lobby_exit | 로비에 있는 유저들에게 로그아웃한 유저 정보 제공 | `userName`: 로그아웃한 유저 닉네임<br>`message`: 로그아웃한 유저 알림 |
| chat | 채팅 전송 | `userName`: 채팅 작성한 유저 닉네임<br>`message`: 채팅 내용 |



Certainly! Here's a tabular representation of the Socket.IO API events along with their descriptions and example data:

| Event Name          | Description                                   | Example Data                                                                                                     |
|---------------------|-----------------------------------------------|------------------------------------------------------------------------------------------------------------------|
| connection          | 서버 WebSocket 연결                          | `{ status: 'success', message: '로비에 접속했습니다.', userList: [], gameRoomList: [] }`                           |
| user_enter_lobby     | 사용자 로비 입장                              | `{ userName: '사용자 이름', message: '사용자가 로비에 입장했습니다.' }`                                              |
| user_exit_lobby      | 사용자 로비 퇴장                              | `{ userName: '사용자 이름', message: '사용자가 로비에서 퇴장했습니다.' }`                                            |
| create_room          | 방 생성                                       | `{ status: 'success', message: '방이 생성되었습니다.', ... 기타 방 정보 }`                                           |
| enter_room           | 방 입장                                       | `{ status: 'success', message: '방에 입장했습니다.', userList: [] }`                                                |
| exit_room            | 방 퇴장                                       | `{ status: 'success', message: '방에서 나왔습니다.', userList: [], gameRoomList: [] }`                              |
| chat                | 방 채팅                                        | `{ userName: '사용자 이름', message: '전송된 채팅 메시지' }`                                                      |
| dm                  | 다이렉트 메시지                                | `{ userName: '상대방 사용자 이름', message: '전송된 다이렉트 메시지' }`                                          |
| ready               | 사용자 레디 상태 변경                         | `{ userName: '사용자 이름', ready: true }`                                                                        |

These are the main Socket.IO events in the provided code, and each event has a corresponding description and example data structure. You can use this table as a reference for creating the documentation in the desired format.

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