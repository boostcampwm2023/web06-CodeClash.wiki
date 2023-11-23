# Docker란?

Docker는 애플리케이션을 신속하게 구축하고 테스트 및 배포할 수 있는 소프트웨어이다. Docker는 컨테이너라는 표준으로 우리의 애플리케이션을 패키징하고 이 컨테이너에는 라이브러리, 시스템 도구, 코드, 런타임 등 소프트웨어를 실행하는 데에 필요한 모든 것이 포함되어 있다. Docker를 사용하면 환경에 구애받지 않고 애프리케이션을 신속하게 배포 및 확장할 수 있고 코드가 문제없이 실행될 것을 확신할 수 있다.

# Docker 작동 방식

Docker는 코드를 실행하는 표준 방식을 제공한다. Docker는 컨테이너를 위한 운영체제라고 볼 수 있다. 가상 머신이 서버 하드웨어를 가상화하는 방식과 비슷하게 컨테이너는 서버 운영 체제를 가상화한다. Docker는 각 서버에 설치되고 컨테이너를 구축, 시작, 중단하는 데 사용할 수 있는 간단한 명령어를 제공한다.

![image](https://github.com/boostcampwm2023/web06-CodeClash/assets/77053595/b83143a8-1b48-440d-a4ba-4cea3da3efb5)

가상 머신이 하나의 어플리캐이션마다 하나의 가상 OS를 생성하는 반면, Docker는 하나의 가상 운영체제가 모든 도커 컨테이너를 관리하고 그 컨테이너를 통제한다. 따라서 일반적인 가상 머신보다 훨씬 가볍게 동작한다.

# 우리의 상황

우리는 CPU 4개짜리 채점 서버를 사용하여, 사용자로부터 받은 코드를 채점 서버에서 돌린 후, 그 결과를 다시 사용자에게 전달해주는 식으로 사용하려고 한다. 중간에 API 서버가 전달을 담당하지만, 코드를 채점 서버가 실행해야하는 것은 똑같다. 여기서 큰 문제가 발생할 수 있다. 만약, 사용자가 악의적인 코드를 채점 서버로 넘겨준다면?

여기서 우리가 생각한 해결책은 다음과 같다.

- 정규 표현식을 사용한다.

정규 표현식을 사용하여 사용자가 전송하는 코드를 걸러내게끔 만들 수 있을 것이다. 하지만, 이 방법은 모든 악의적 코드에 대응하기에는 무리이다. 사실 코드를 어떻게든 정규식의 검증을 피하게 작성하는 것은 크게 어렵지 않을 것이다. 또한, 만약 지원하는 언어가 다양하다면 지원하는 언어에 대해서 정규식을 작성해줘야 하는데, 이것은 매우 어렵고 큰 작업이 될 것이다.

- 시스템 콜을 제한한다.

사용자가 제공한 코드에는 서버를 공격할 수 있는 시스템콜이 포함되어 있을 것이다. 따라서 이것을 원천적으로 차단하기 위해 시스템콜을 제한하는 방법을 생각해 보았다. 관련하여 조사중, Docker 컨테이너는 리눅스 운영체제에서 지원하는 다양ㅎ안 기능을 사용하여 컨테이너를 실행하기 위한 별도의 환경을 준비하고, 리눅스 네임스페이스와 다양한 커널 기능을 조합해 프로세스를 특별하게 실행시켜준다. 우리는 여기에 주목했다.

시스템콜을 제한하기 위해서 우리는 도커 컨테이너를 사용하여, 리눅스 커널에서 제공하는 다양한 기능들에 대해 주목했다. 우리가 조사한 것들은 다음과 같다.

## Docker Container와 컨트롤 그룹

### 컨트롤 그룹

네임스페이스가 isolate를 위한 것이라면, 컨트롤 그룹은 restriction을 설정하기 위한 것이다.

Cgroups는 컨테이너가 얼마나 자원을 쓸 수 있는지 제한을 가하여 하나의 컨테이너가 호스트의 모든 자원을 사용하는 것을 막는다

### Capabilities

`root` 권한은 컨테이너를 주무를 수 있는 모든 권한을 갖기에, `root`로 컨테이너를 실행하는 것은 권장되지 않는다. 하지만 컨테이너를 권한이 없는 `non-root` 유저로 실행하는 것도 매우 까다롭다. 이러한 문제점을 해결하기 위해 컨테이너 실행을 위해 필요한 `root` 권한을 선택적으로 제공할 수 있는 `capabilities`를 사용할 수 있다. 다음의 예가 있다.

- `CAP_CHOWN`: 파일 소유자 변경
- `CAP_NET_BIND_SERVICE`: 낮은 숫자의 네트워크 포트에 소켓을 바인드 할 수 있게 함.
- `CAP_SETUID`: 프로세스의 특권 레벨을 올리는 것이 가능함.
- `CAP_SYS_BOOT`: 시스템을 reboot할 수 있도록 함.

도커는 사용자가 컨테이너를 `root`로 실행 시 필요한 `capabilities`를 사용하고 필요없는 `capabilities`는 제공하지 않는다.

### Mandatory Access Control Systems

도커는 AppArmor와 SELinux와 같은 주요 Linux MAC 기술을 사용한다. 리눅스 버전에 따라 도커는 새로운 컨테이너에 디폴트 AppArmor profile을 적용한다. 이 디폴트 profile은 넓은 애플리케이션 호환성을 제공하며 적당히 보안에 강하다고 한다.

### seccomp

![image](https://github.com/boostcampwm2023/web06-CodeClash/assets/77053595/7b99258b-dc33-422b-ad81-ef5f388d86cf)

도커는 리눅스 기반 기술을 사용하여, 앱에 대해 격리된 공간을 만들어주는 가상화 서비스이다. 여기서 `cgroup`, `chroot`등의 기반 기술들이 포함되는데, 추가로 보안을 위하여 커널에서 제공하는 `보안 컴퓨팅 모드(seccomp)` 또한 사용할 수 있다.

![image](https://github.com/boostcampwm2023/web06-CodeClash/assets/77053595/71494277-65ad-4603-8b9e-a02663773e61)

*seccomp filter*

Docker에는 호스트 커널에 `seccomp`가 활성화되어 있는 경우 컨테이너를 생성할 때마다 기본적으로 사용하는 내장 `seccomp filter`가 있다.

이를 확인하기 위해 간단한 도커 컨테이너를 생성해보자.

```jsx
root@localhost~$ docker run -it --rm ubuntu /bin/sh
# 
# date -s '23 OCT 2022 13:46:00'
date: cannot set date: Operation not permitted
```

컨테이너 안에 접속하여 date 명령으로 os의 시간을 변경하려 했지만, 할 수 없다고 나온다.

더 자세하게 확인하기 위해선, 현재 접속해있는 컨테이너의 상태를 확인해보자.

```jsx
# ps -ef 
UID          PID    PPID  C STIME TTY          TIME CMD
root           1       0  0 13:47 pts/0    00:00:00 /bin/sh
root           8       1  0 13:47 pts/0    00:00:00 ps -ef
# 
# pidof sh
1
# 
# cat /proc/1/status | grep Seccomp
Seccomp:                2
Seccomp_filters:        1
```

1번 프로세스의 `seccomp` 값이 2로 설정되어 있다. `seccomp`의 모드는 다음과 같다.

```
   mode0
  <DISABLED>
   비활성화

  mode1
  <STRICT>
  read(), write(), exit(), sigreturn() 을 제외한 모든 syscall 거부

  mode2
  <FILTERED>
  선택적 필터링. 지정한 정책에 따라 syscall 마다 승인/거부
```

`seccomp`의 값이 2로 설정되어 있으므로, 시스템콜이 제한적으로 필터링되어 거부될 수 있다. 도커는 `seccomp`에 대한 profile을 이용하여 mode2에 대한 선별젹 시스템콜 허용/거부를 수행한다.

*Whitelist Profile과 Blacklist profile*

잠시 간단한 `seccomp profile`을 보면 다음과 같다.

```
{
   "defaultAction": "SCMP_ACT_ERRNO",
   "architectures" : [
      "SCMP_ARCH_X86_64",
      "SCMP_ARCH_X86",
      "SCMP_ARCH_X32"
   ],
   "syscalls": [
   {
      "names": [
         "mount",
         "chmod",
         "chown"
      ],
      "action": "SCMP_ACT_ALLOW"
      }
   ]
}
```

`sccomp profile`은 위와 같이 `yaml` 파일의 형식을 갖는다.

각각의 필드를 간단하게 살펴보자.

`architectures` 필드의 경우 이 `profile`이 사용될 수 있는 아키택쳐를 표시한다.

그리고 `syscalls` 필드의 경우 배열로 이루어져 있으며 각 배열에는 특정 시스템콜에 대한 허용/거부 정책을 표시한다. 위 예시에서는 `mount`, `chmod`, `chown` 시스템 콜에 대하여 `“SCMP_ACT_ALLOW”`와 같이 허용하고 있다.

마지막으로 `defaultaction`의 경우, 하단 `syscall`에서 지정되지 않은 모든 시스템콜에 대한 허용/거부 정책을 정하는데 여기서는 모두 거부하는 것을 볼 수 있다.

*그렇다면 사용자 정의 seccomp profile은 어떻게 만들까?*

```
docker run -it --rm --security-opt seccomp=/root/custom.json \
    ubuntu /bin/sh
```

위와 같이, 직접 `custom profile` 을 생성한 후 이를 이용하여 컨테이너를 구동할 수도 있다.

```
docker run -it --rm --security-opt seccomp=unconfined \
    ubuntu /bin/sh
```

위와 같이 `'--security-opt`' 의 옵션으로 `'seccomp=unconfined'` 를 줄 경우, 모든 시스템콜 함수를 허용하게 된다.

보안성을 높이기 위하여 `seccomp` 기능과 `profile` 에 대하여 이해하고, 어플리케이션에 필요한 최소한의 권한만을 주도록 하자.

# 결론

따라서 보안적 이슈로 인해 우리는 Docker 컨테이너를 사용해 채점 서버를 구성하기로 했고, 시스템 콜의 제한을 막기 위해 seccomp라는 기능을 이용하기로 했다. 또한 컨트롤 그룹을 이용하여 도커 컨테이너에 대한 리소스 사용을 CPU 하나로 제어할 생각이다


