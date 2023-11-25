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

# ACG 설정

아까 말했듯 일종의 방화벽을 설정하는 것이라고 생각하면 된다. ACG 카테고리에서 아까 서버를 생성할 때 등록한 ACG를 선택하고 설정 버튼을 누르면 아래와 같은 창이 나온다.

<img width="950" alt="image" src="https://github.com/boostcampwm2023/web06-CodeClash/assets/111179843/6bec4cdb-1777-4fa1-a7ed-df30bf933d04">

기본적으로 22(linux), 3389(window)번 포트는 접근 허용이 되어 있다. 여기에 추가하고 싶은 규칙을 쓰면 된다.

프로토콜을 설정하고 접근 소스가 허용하고 싶은 IP를 설정한다. 그리고 허용 포트를 설정해야 하는데, 80(HTTP), 443(HTTPS)를 설정해줬다.

여기까지 하면 `http://아이피 주소`를 통해 접근이 가능하다. 다음은 도메인 설정에 대해 알아보자.

# DNS 설정

가비아에서 `codeclash.site` 도메인을 발급받았다. NCP의 Global DNS 서비스를 이용해서 도메인을 연결해주자.

네이버의 DNS 서비스를 사용하는 것이므로 가비아의 네임서버 설정에서 네이버의 서버를 등록해줘야 한다.

Global DNS 카테고리에서 등록기관 설정 정보를 클릭하면 아래와 같은 화면이 나온다.

<img width="492" alt="image" src="https://github.com/boostcampwm2023/web06-CodeClash/assets/111179843/8ab55b0c-c165-424c-85ff-563c69c229c0">

이것을 가비아의 네임서버 설정에 등록해준다.

<img width="614" alt="image" src="https://github.com/boostcampwm2023/web06-CodeClash/assets/111179843/7ebbad24-60e3-4de2-84bc-52854cb83bcc">

다시 NCP로 돌아와서 레코드 설정을 해주자. 레코드 추가 버튼을 클릭한 후

<img width="674" alt="image" src="https://github.com/boostcampwm2023/web06-CodeClash/assets/111179843/1c199b63-e0fb-44dc-8b6e-c86f7352c84d">


호스트에는 @, 레코드 타입은 A(Ipv4 매칭 태입), 나머지는 기본 설정으로 놔두고 레코드 값에 발급받은 공인 IP를 적어주면 된다.

레코드 타입은 종류가 많아서 따로 정리된 문서를 참고하면 좋을 것 같다. 호스트에 대해서 간단히 설명하면, `https://mail.naver.com`이라는 url에서 `mail`이 호스트이다. `naver.com`이라는 도메인 안의 네트워크에서 특정 지점을 나타내주는 것을 호스트라고 생각할 수 있다. @로 설정하면 모든 호스트에 해당하게 하는 것이다.

---

위 설정까지 모두 마치면 발급받은 도메인을 통해 내 서버에 접속할 수 있다. 👏


