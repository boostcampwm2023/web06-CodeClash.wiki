
이름 | URL | METHOD | body | res
-- | -- | -- | -- | --
코드 실행 및 채점 | problems/:id/submission?test={boolean} | POST | code, language, type | runTime, memory, output, error
게임 다시하기 |   |   |   |  
게임 나가기 | lobby | GET |   |
-- | -- | -- | -- | --
회원가입 | auth/register/email | POST  | name, email, password | accessToken, refreshToken 
로그인 | auth/login/email | POST  | 헤더 athorization: basic {email:password} <- base64 인코딩 |  accessToken, refreshToken

