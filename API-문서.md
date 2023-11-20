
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
