# 서버 생성
이번 프로젝트는 VPC가 아닌 Classic 모드로 설정했다.

생성 자체는 간단하다. 타입을 정해주고 서버 이름을 설정한 후 관리자 비밀번호를 얻기 위한 인증키를 설정한다.

<img width="687" alt="image" src="https://github.com/boostcampwm2023/web06-CodeClash/assets/111179843/02a70231-7842-45dc-81cc-e5453a937d47">

처음 생성할 땐 보유하고 있는 인증키가 없을 것이므로 원하는 이름을 입력하고 인증키를 생성하면 된다. 

그 다음은 ACG를 선택해야 하는데, 새로 생성해도 되지만 기본으로 존재하는 ncloud-default-acg를 선택했다.

ACG는 NCP에서 자체적으로 제공하는 방화벽 기능이라고 생각하면 된다.

설정을 마친 뒤 서버 생성 버튼을 누르고 조금 기다리면 생성된다. ssh로 서버에 접속하기 위해서 포트 포워딩을 설정하자.


# 포트 포워딩

<img width="952" alt="image" src="https://github.com/boostcampwm2023/web06-CodeClash/assets/111179843/4fff10d9-c0fb-4b81-a8bf-fc6d17a0d207">

생성한 서버를 클릭하고 포트 포워딩 설정을 누르면 아래와 같은 창이 나온다.

<img width="952" alt="image" src="https://github.com/boostcampwm2023/web06-CodeClash/assets/111179843/8832fb42-401a-4177-b753-99f9237e7bd4">

NCP상에서 포트 포워딩의 내부 포트는 22번 포트로 접속된다. 즉 ssh로 접속하는 용도로만 사용할 수 있는 것이다.

여기서 NCP의 서버 구조에 대해 더 자세히 알아보자.

서버 상세 정보에서 포트 포워딩 정보를 보면 **서버 접속용 공인 IP**라는 것이 존재한다.

![image](https://github.com/boostcampwm2023/web06-CodeClash/assets/111179843/99d6b333-d7bf-487f-be1e-4925674a4db5)

이미지 출처: https://velog.io/@xeonu/NCP-MySQL-%EC%84%9C%EB%B2%84%EB%A5%BC-DataGrip%EA%B3%BC-%EC%97%B0%EB%8F%99

서버 접속용 공인 IP를 통해 내 계정에서 생성한 서버들이 묶여있는 네트워크망에 접속할 수 있다. 즉 서버 접속용 공인 IP는 계정별로 하나만 존재하는 것이며, 실제로 여러 서버들을 생성하더라도 서버 접속용 공인 IP는 동일한 것을 확인할 수 있다. 그리고 이 네트워크망 내부에서 서버들을 식별하는 것이 비공인 IP이다.

결론적으로 서버 접속용 공인 IP의 특정 포트로 접속할 때 네트워크망 내부의 특정 서버의 22번 포트로 연결해주는 것이 NCP의 포트 포워딩이다.

# 공인 IP

앞서 말했듯이 내부 포트는 22번으로 고정되므로 서비스를 위해 서버 접속용 공인 IP를 사용할 수는 없다. 그래서 외부로 노출할 IP를 발급받아야 하고 NCP에서 제공하는 Public IP 서비스를 이용했다.

<img width="855" alt="image" src="https://github.com/boostcampwm2023/web06-CodeClash/assets/111179843/554c3864-14d2-44f0-9a41-2040bb10a58f">

공인 IP 신청을 누르고 적용할 서버만 선택해주면 간단하게 생성할 수 있다. 요금이 부과되므로 사용하지 않을 때는 꼭 반납하도록 하자.

그리고 공인 IP와 포트 포워딩을 동시에 사용하는 경우 공인 IP를 통해 ssh로 접속하는 것은 불가능하다. 22번 포트가 포트 포워딩에 우선적으로 할당되므로 공인 IP에서는 해당 포트를 사용할 수 없다.

