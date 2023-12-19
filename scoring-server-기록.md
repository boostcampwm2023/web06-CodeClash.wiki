# Nov 13, 2023

프레임워크를 nest를 사용해야 하나, express를 사용해야 하나 고민했다. 채점 서버는 API 서버와 달리, 엔드포인트를 2가지 정도밖에 사용하지 않기 때문에 구성이 간단하고 셋업이 빠른 express를 사용하기로 했다. 

코드를 받아서, 그것을 실행시킨 후 그 결과를 다시 API 서버로 보내줘야 하기 때문에 코드를 어떠한 방법으로 실행시켜야할까에 대한 고민을 했다. 선택지는 약 2가지로 생각이 났다.

1. Worker Thread를 사용하여, 실행 결과를 메인 스레드로 전달하기

2. Child Process를 사용하여, stdout, stderr을 부모 프로세스로 pipe를 생성하여 결과 받기.

두 가지 방법 중 무엇이 더 나을까? 이것에 대해 판단하려면 일단 스레드와 프로세스간 차이에 대해 이해해야 한다.
운영체제 수업을 들어서 둘 간 차이에 대해서 인지하고 있지만, 이번 기회에 다시 한번 학습하기로 했다.

## 프로세스와 스레드 차이

### 프로세스란?

프로세스는 컴퓨터에서 실행되고 있는 프로그램이다. 메모리에 올라와서 실행되고 있는 프로그램 인스턴스이다. 운영체제로부터 시스템 자원을 할당 받아서 실행되고 있는 프로그램이다.

![image](https://github.com/boostcampwm2023/web06-CodeClash/assets/77053595/6a4df758-47fa-4258-b337-1d77c489c876)

위와 같이 프로세스는 독립적인 환경에서 실행되기 때문에 각각의 프로세스는 다른 프로세스의 변수나 자료구조에 접근할 수 없다. 한 프로세스가 다른 프로세스의 자원에 접근하려면 IPC를 사용해야 한다. ex) 파이프, 파일, 소켓 등

### 스레드란?

스레드는 프로세스 내에서 실행되는 흐름 단위이다. 프로세스가 할당받은 자원을 이용하여 개발자가 정의한 로직을 수행하는 역할을 한다. 일꾼이라고 보면 될 것이다.

![image](https://github.com/boostcampwm2023/web06-CodeClash/assets/77053595/2e73d70d-ea03-48c0-807f-5bb0f5b2218f)

위와 같이, 스레드는 stack 영역만 따로 할당받고 Code, Data, Heap 영역은 서로 공유한다. 하나의 프로세스 내에서 동작하는 여러 실행 흐름이므로, 프로세스 내의 자원을 서로 공유하며 실행된다. 스레드간 통신은 공유하는 자원을 통해 쉽게 가능하다. 하지만 공유하는 자원에 동시에 접근할 경우 임계영역 문제가 발생하기 때문에 주의가 필요하다.

## 멀티 프로세스와 멀티 스레드의 차이

### 멀티 프로세스

멀티 프로세싱이란 하나의 프로그램을 여러개의 프로세스로 구성하여 각 프로세스가 하나의 작업을 처리하도록 하는 것이다. 장점으로는 자식 프로세스 중 하나가 문제가 발생하더라도 각각의 환경이 격리되어 있기 때문에 그 자식 프로세스 하나만 죽는 것으로 영향이 확산되지 않는다.

하지만, 단점으로는 프로세스간 작업을 전환하는 Context Switching 과정에서의 오버헤드가 멀티 스레드 프로그램보다 훨씬 크다는 것이다. 컨텍스트 스위칭이 발생하면, 캐쉬에 있는 모든 데이터를 리셋하고 다시 다른 프로세스의 캐쉬 정보를 불러와야 한다. 이것은 비용이 많이 드는 작업이다. 또한 프로세스간 통신이 어렵기 때문에 프로그램의 복잡도를 상승시킨다.

### 멀티 스레드

멀티 스레딩은 하나의 프로그램을 여러 개의 스레드로 구성하고 각 스레드가 하나의 작업을 처리하도록 하는 것이다. 장점으로는 역시 시스템 자원 소모의 감소가 있다. 프로세스를 생성하여 자원을 할당받는 시스템콜이 줄어들기 때문에 효율적인 것이다. 또한 스레드간 간단한 통신 방법으로 프로그램의 복잡도와 응답시간이 단축된다.

하지만, 임계영역 문제가 발생하기 때문에 주의 깊은 설계가 필요하다. 또한, 스레드 하나가 영향을 받으면 그 영향이 확산되어 프로세스까지 그 영향이 확산될 수 있다는 문제가 있다.

## 우리의 선택은?

컨텍스트 스위칭으로 인한 오버헤드와 자원 소모에도 불구하고, 우리는 멀티 프로세스 방식을 사용하기로 결정했다. 이유는 다음과 같다. 만약 공격자가 많은 메모리 자원을 소모하도록 하는 악의적인 코드를 실행할 경우, 우리는 그것을 강제로 종료시키는 코드를 지금 작성하지 못했다. 만약, 멀티 스레드를 사용하는 코드로 채점할 경우, 메모리 자원을 강제적으로 많이 소모하게 할 경우, 리눅스는 가장 밥을 많이 먹는 프로세스를 종료시킨다. 즉, 스레드의 영향이 프로세스까지 번지게 되는 것이다. 이러면, 컨테이너는 채점 서버로서의 역할을 더이상 하지 못할 것이다.

하지만, 멀티 프로세스 방식으로 진행한다면, 악의적인 코드를 받아도 실행중인 자식 프로세스만 죽고, 여전히 메인 프로세스는 동작한다. 즉 영향이 전파가 안되고, 생성된 자식 프로세스에게만 영향이 국한된다. 이러한 보안상의 이유로 우리는 멀티 프로세스를 선택하기로 했다.

## 코드 작성

```js
const express = require("express");
const spawn = require("child_process").spawn;
const fs = require("fs");

const app = express();

app.use(express.json());

const attatchChildProcessEvents = (child, res, timer, startTime) => {
  let output = "";
  let error = "";

  child.stdout.on("data", (data) => {
    output += data.toString();
  });
  child.stderr.on("data", (data) => {
    error += data.toString();
  });
  child.on("exit", (code, signal) => {
    const endTime = Date.now();
    const runTime = endTime - startTime;

    clearTimeout(timer);
    res.send({
      runTime,
      memory: "not implemented",
      output,
      error,
    });
  });
};

app.post("/v2/scoring", (req, res) => {
  const { code, testcase } = req.body;
  let userCode = code;
  // testcase.parameters = "[1, 2]"
  // convert "[1, 2]" to 1, 2
  testcase.parameters = JSON.parse(testcase.parameters);
  userCode += `\nconsole.log(solution(${testcase.parameters.join(", ")}));`;

  fs.writeFileSync("userCode.js", userCode);

  // delete cashe
  delete require.cache[require.resolve("./userCode")];
  const startTime = Date.now();
  const child = spawn("node", ["./userCode.js"]);

  const timer = setTimeout(() => {
    child.kill();
    res.send({
      runTime: 2000,
      memory: 0,
      output: "",
      error: "Time Limit Exceeded",
    });
  }, 2000);

  attatchChildProcessEvents(child, res, timer, startTime);
});

app.listen(3000, () => {
  console.log("Server is listening on port 3000");
});
```

이렇게, 코드를 받으면 파일을 생성하여 자식 프로세스가 그것을 실행하고 결과를 받을 수 있도록 코드를 작성했다. 아직 초기 버전으로, 개선해야할 점이 두 가지 있다.

1. 요청이 많을 경우 자식 프로세스를 그만큼 많이 생성한다. -> 실행 시간에 영향을 준다.

2. 파일을 생성하여 실행하므로, 요청이 몰릴 경우 동기화 문제가 발생할 수 있다. -> 내가 작성한 코드와는 다른 응답으르 받는다.

다음 코드 작성에는 이것을 해결하는 코드를 구성하자.

# Nov 14, 2023

동기화 문제를 해결하기 위해, 사용 가능성을 확인하는 API를 추가해서 작성해봤다.

```js
const express = require("express");
const { spawn } = require("child_process");
const fs = require("fs");

const app = express();
app.set("idle", true);

app.use(express.json());

const attatchChildProcessEvents = (child, res, timer, startTime, memoryLimit) => {
  let output = "";
  let error = "";
  let memoryUsage = 0;

  child.stdout.on("data", (data) => {
    output += data.toString();
  });
  child.stderr.on("data", (data) => {
    error += data.toString();
  });
  child.on("message", (data) => {
    memoryUsage = data.rss / 1000000;
  });
  child.on("exit", (code, signal) => {
    const endTime = Date.now();
    const runTime = endTime - startTime;

    if (memoryUsage > memoryLimit) {
      error = "Memory Limit Exceeded";
    }

    if (timer.isTriggered) return;

    clearTimeout(timer);
    res.send({
      runTime,
      memory: memoryUsage,
      output,
      error,
    });

    app.set("idle", true);
  });
};
app.get("/v2/avaliable", (req, res) => {
  res.send({ avaliable: app.get("idle") });
});

app.post("/v2/scoring", (req, res) => {
  app.set("idle", false);

  const { code, testcase, timeLimit, memoryLimit } = req.body;
  let userCode = code;

  userCode += `\nconsole.log(solution(${testcase.parameters.join(", ")}));`;
  userCode += `\nprocess.send(process.memoryUsage());`;

  fs.writeFileSync("userCode.js", userCode);

  // delete cashe
  delete require.cache[require.resolve("./userCode")];
  const startTime = Date.now();
  const child = spawn("node", ["./userCode.js"], {
    stdio: ["pipe", "pipe", "pipe", "ipc"],
  });

  const timer = setTimeout(() => {
    child.kill();

    timer.isTriggered = true;
    res.send({
      runTime: timeLimit,
      memory: 0,
      output: "",
      error: "Time Limit Exceeded",
    });

    app.set("idle", true);
  }, timeLimit);

  attatchChildProcessEvents(child, res, timer, startTime, memoryLimit);
});

app.listen(3000, () => {
  console.log("Server is listening on port 3000");
});
```

이렇게하면 동기화 문제를 해결할 수 있지 않을까 생각해봤지만, 문제를 근본적으로 해결해주진 못한다. 확인하는 요청에도 시간이 어느정도 소요되기 때문에 상태를 바꾸는 사이 요청이 들어오면 역시나 동시에 2개의 채점을 실행해야 하는 문제가 발생한다. 따라서 1번과 2번에 대한 문제는 여전히 남아있다. 자식 프로세스는 무조건 파일을 생성한 다음, 프로그램을 실행시켜야 하는가? 파일을 쓰지 않고도 실행하는 방법이 있을까? 그렇다면 동기화 문제가 자연스럽게 해결될 것이다.

# Nov 16, 2023

```js
const express = require("express");
const { spawn } = require("child_process");
const fs = require("fs");

const app = express();

var isRunning = false;

app.use(express.json());

const attatchChildProcessEvents = (child, res, timer, startTime, memoryLimit) => {
  let output = "";
  let error = "";
  let memoryUsage = 0;

  child.stdout.on("data", (data) => {
    output += data.toString();
  });
  child.stderr.on("data", (data) => {
    error += data.toString();
  });
  child.on("message", (data) => {
    memoryUsage = data.rss / 1000000;
  });
  child.on("exit", (code, signal) => {
    const endTime = Date.now();
    const runTime = endTime - startTime;

    if (memoryUsage > memoryLimit) {
      error = "Memory Limit Exceeded";
    }

    if (!timer.isTriggered) {
      clearTimeout(timer);
      res.send({
        runTime,
        memory: memoryUsage,
        output,
        error,
      });

      isRunning = false;
    }
  });
};

app.post("/v2/scoring", (req, res) => {
  if (isRunning) {
    res.status(503).send({ error: "Server is busy" });
    return;
  }
  isRunning = true;

  const { code, testcase, timeLimit, memoryLimit } = req.body;
  let userCode = code;

  userCode += `\nconsole.log(solution(${testcase.parameters.join(", ")}));`;
  userCode += `\nprocess.send(process.memoryUsage());`;

  fs.writeFileSync("userCode.js", userCode);

  // delete cashe
  delete require.cache[require.resolve("./userCode")];
  const startTime = Date.now();
  const child = spawn("node", ["./userCode.js"], {
    stdio: ["pipe", "pipe", "pipe", "ipc"],
  });

  const timer = setTimeout(() => {
    child.kill();

    timer.isTriggered = true;
    res.send({
      runTime: timeLimit,
      memory: 0,
      output: "",
      error: "Time Limit Exceeded",
    });

    isRunning = false;
  }, timeLimit);

  attatchChildProcessEvents(child, res, timer, startTime, memoryLimit);
});

app.listen(3000, () => {
  console.log("Server is listening on port 3000");
});
```

코드를 위와 같이 전역 변수를 사용하는 방식으로 수정해주었다. 전역 변수를 사용하면 동기화 문제가 해결된다. 그리고 하나의 채점만 실행하기 때문에 1번과 2번 문제가 모두 해결된다. 하지만 새로운 문제가 발생한다. 사용자는 사용 가능한 채점 서버를 찾기 위해서 계속해서 요청을 보내야 한다는 단점이 있다. 이것은 자원 낭비로 이어지기 떄문에 다른 방법을 또 생각해봐야 했다.

채점 서버 내부에서 큐같은 것이 있으면 사용자가 계속 요청을 안보내고, 채점 서버에 그것을 쌓아놓고 순차적으로 응답하게 하면 계속 사용가능 여부를 묻는 요청에 대한 리소스 낭비가 줄어들 것이다. express에서 요청을 큐로 쌓아놓을 수 있는 기능이 있나 다음 시간에 찾아봐야겠다.

# Nov 17, 2023

```js
const express = require("express");
const { spawn } = require("child_process");
const queue = require("express-queue");

const app = express();

app.use(express.json());
app.use(queue({ activeLimit: 1, queuedLimit: -1 }));

const attatchChildProcessEvents = (child, res, timer, startTime, memoryLimit) => {
  let output = "";
  let error = "";
  let memoryUsage = 0;

  child.stdout.on("data", (data) => {
    output += data.toString();
  });
  child.stderr.on("data", (data) => {
    error += data.toString();
  });
  child.on("message", (data) => {
    memoryUsage = data.rss / 1000000;
  });
  child.on("exit", (code, signal) => {
    const endTime = Date.now();
    const runTime = endTime - startTime;

    if (memoryUsage > memoryLimit) {
      error = "Memory Limit Exceeded";
    }

    if (!timer.isTriggered) {
      clearTimeout(timer);
      res.send({
        runTime,
        memory: memoryUsage,
        output,
        error,
      });
    }
  });
};

app.post("/v2/scoring", (req, res) => {
  const { code, testcase, timeLimit, memoryLimit } = req.body;
  let userCode = code;

  userCode += `\nconsole.log(solution(${testcase.parameters.join(", ")}));`;
  userCode += `\nprocess.send(process.memoryUsage());`;

  const startTime = Date.now();
  const child = spawn("node", ["-e", userCode], {
    stdio: ["pipe", "pipe", "pipe", "ipc"],
  });

  const timer = setTimeout(() => {
    child.kill();

    timer.isTriggered = true;
    res.send({
      runTime: timeLimit,
      memory: 0,
      output: "",
      error: "Time Limit Exceeded",
    });
  }, timeLimit);

  attatchChildProcessEvents(child, res, timer, startTime, memoryLimit);
});

app.listen(3000, () => {
  console.log("Server is listening on port 3000");
});
```

요청을 큐로 쌓아놓는 것을 구현하려 했지만, 너무 어려웠다. 구글에 검색해봤는데, 내가 원하는 기능을 하는 패키지가 있다는 것을 확인했다. `express-queue`라는 이름의 패키지이다. 이 큐는 내가 허락한 만큼 큐로 쌓아놓고, 요청을 한번에 몇개 처리할 수 있는지 명시할 수 있다. 이것을 이용하여 요청을 큐에 쌓아놓고, 한번에 하나의 요청만 처리하게끔 설정해주었다. 결과적으로 위에서 언급한 문제를 모두 해결할 수 있었다. 까먹을까봐 그 문제들을 여기 써보자면, 

1. 다중 프로세스가 생성되어 실행 시간에 영향을 준다.

2. 요청이 몰릴 경우 파일이 여러개 작성되어 사용자는 자신이 제출한 코드와는 다른 응답을 받을 수 있다.

3. 사용자는 채점을 하기 위해 사용가능한 서버를 찾아야 한다 그래서 요청을 계속 보내야 한다.

위의 문제가 모두 해결되었다. 너무 뿌듯하다. 또 개선해야할 점이 무엇인지 생각해보자.

채점서버는 CPU가 4개로 구성되어 있고, 하나의 채점 컨테이너당 하나의 CPU를 할당해주려 한다. 파일 하나를 실행하는 데에 CPU 1개가 모두 사용되지는 않을 것이므로, 최적의 프로세스 실행 갯수를 알면, 요청을 한번에 몇개까지 실행시켜줄 지 수정해줄 수 있을 것이다. 이것은 채점 성능에 굉장히 많은 영향을 미치므로, 최적의 프로세스 갯수를 알아내야 하는 것이 다음 도전 과제이다.

# Nov 25, 11

자, 해야할 것들을 정리해보자.

1. 컨테이너의 리소스를 제한한다. CPU 1개, 메모리는 적당히?

2. seccomp를 이용하여 시스템콜 제한하기

3. 메모리 추적 기능 만들기

4. 최적의 프로세스 갯수 알아내기.

아래의 내용은 도커 컨테이너를 사용하고, 리눅스 커널의 seccomp 보안 기능을 사용한다. 도커 컨테이너를 왜 사용했고 seccomp는 왜 사용했는지에 대한 대답은

https://github.com/boostcampwm2023/web06-CodeClash/wiki/Docker%EB%8A%94-%EB%AC%B4%EC%97%87%EC%9D%B4%EA%B3%A0-%EC%9A%B0%EB%A6%AC%EB%8A%94-%EA%B7%B8%EA%B2%83%EC%9D%84-%EC%82%AC%EC%9A%A9%ED%95%B4%EC%95%BC%EB%A7%8C-%ED%95%98%EB%8A%94%EA%B0%80%3F

여기서 찾을 수 있다. 위의 내용을 숙지한 후, 아래의 내용으로 가자.

## 컨테이너의 리소스 제한

천천히 해보도록 하자. 우선, 1번을 하자. 컨테이너의 리소스를 제한하는 것은 크게 어렵지 않다. 리소스를 제한하는 이유는, 컨테이너 하나가 많은 리소스를 차지해버릴 때, 다른 컨테이너에 영향이 가지 않게 하기 위해서 제한하는 것이다.

리소스를 제한하는 방법은, `docker run`할 때 CPU, Memory, Disk IO 등을 제한할 수 있다.

`docker run --memory 512m`
`docker run --cpus="1"` `docker run --cpuset-cpus 0`

바로 서버에 올리지 말고 로컬에서 충분히 테스트한 후 서버에 올리자. 실제로 이녀석이 CPU를 얼마나 사용중인지도 확인할 수 있는 것 같던데, 이것도 사용해보자.
docker 컨테이너에서 현재 사용중인 Memory, CPU 사용량을 확인하려면 `docker stats` 명령어를 사용해주면 되는데

`docker stats --format “table {{.Name}}\t{{.MemUsage}}\t{{.CPUPerc}}”`

```
NAME / MEM USAGE / LIMIT / CPU %

TEST / 4.689GiB / 15.36GiB / 52.70%
```
이런 식으로 확인 가능하다

![image](https://github.com/boostcampwm2023/web06-CodeClash/assets/77053595/b4f8d9ec-243d-4c41-a166-d3306b9b00e3)
다음과 같은 옵션으로 컨테이너를 하나 생성해주었다.

```json
{
    "code": "function solution(a, b) {while(1) {} a + b}",
    "timeLimit": 3000,
    "memoryLimit": 256,
    "testcase": {
        "input": "[1, 2]",
        "output": "3"
    }
}
```

한번, 컨테이너 하나가 무한루프 도는 코드를 처리할 때 CPU 자원을 얼마나 소모하는지 확인하기 위해 무한루프 도는 코드를 보내보았다.

![image](https://github.com/boostcampwm2023/web06-CodeClash/assets/77053595/cba53f07-1d40-45c1-987f-d170e4567a2f)

CPU 한대당 하나의 테스트케이스만 채점해야겠다. ㅋㅋ.

## 컨테이너 보안

자, 이제 1번 항목과 4번 항목에 대해선 답을 찾았다. 이번에는, `seccomp`를 이용하여 시스템콜을 제한하는 것을 테스트해보자.

이것을 테스트하기 위해, 로컬에 `seccomp` 설정파일을 생성하고 컨테이너에 이것을 먹여서 제출 코드에 시스템콜을 넣어서 테스트해볼 것이다.

```json
{
    "code": "const {exec} = require('child_process'); function solution(a, b) { exec('mkdir chanwoo', (err, stdout, stderr) => { if(err) {console.log(err); return; } console.log(stdout); }); return a + b}",
    "timeLimit": 1000,
    "memoryLimit": 256,
    "testcase": {
        "input": "[1, 2]",
        "output": "3"
    }
}
```
우선 위의 코드를 실행하여, 도커 컨테이너 내부에 파일을 생성하라고 할 것이다. 이것을 컨테이너에 보낸 결과,

![image](https://github.com/boostcampwm2023/web06-CodeClash/assets/77053595/7f3a0fcb-941e-43a8-b7a0-b6e29f5ca09f)

`chanwoo` 폴더가 생겨버렸다.. ㅋㅋㅋㅋㅋ 이것을 막기 위해 시스템콜을 제한해야 한다. 커스텀 seccomp 설정 파일을 만들어서 적용시켜보자.

https://github.com/moby/moby/blob/master/profiles/seccomp/default.json

여기를 들어가보면, 아무것도 설정하지 않았을 때의 deafult profile이 있다. 여기서 우리가 제한해야할 것은 파일에 `write`, 실행중인 프로세스 지우는 `kill`, 디렉터리를 만드는 `mkdir`이다. `ctrl + F`로 해당 부분을 지운 다음, 다음의 채점 http요청으로 해당 명령어를 도커 컨테이너 내부에서 실행해보았다.

```json
{
    "code": "const {exec} = require('child_process'); function solution(a, b) { exec('kill -9 18', (err, stdout, stderr) => { if(err) {console.log(err); return; } console.log(stdout); }); return a + b}",
    "timeLimit": 1000,
    "memoryLimit": 256,
    "testcase": {
        "input": "[1, 2]",
        "output": "3"
    }
}
```

보시다시피, kill 명령으로 지금 돌아가고 있는 채점 서버를 죽이는 악의적인 코드를 자식 프로세스를 생성하여 죽이게 하고있다.

결과는??

```sh
{
    "runTime": 126,
    "memory": 45.330432,
    "status": "fail",
    "output": "3\nError: Command failed: kill -9 18\nsh: can't kill pid 18: Operation not permitted\n\n    at ChildProcess.exithandler (node:child_process:422:12)\n    at ChildProcess.emit (node:events:517:28)\n    at maybeClose (node:internal/child_process:1098:16)\n    at Socket.<anonymous> (node:internal/child_process:450:11)\n    at Socket.emit (node:events:517:28)\n    at Pipe.<anonymous> (node:net:350:12) {\n  code: 1,\n  killed: false,\n  signal: null,\n  cmd: 'kill -9 18'\n}",
    "error": ""
}
```

라고, 권한이 없다고 나온다. 굿굿! 하지만, `write`를 제거하거 해봤더니 그냥 도커 컨테이너가 생성이 안됐다. 컨테이너를 생성하기 위한 권한중에 `write`가 있는 것 같다. 따라서 이것은 제한하지 못할 것 같다. 그리고 제한해야할 기능은 무엇이 있을까... 나중에 생각하기로 했다. 나중에 공격 테스트할 때 다양한 공격들을 막을 수 있게 시스템콜을 제한하자.

이것으로 2번도 해결했다고 볼 수 있겠다.

이제, 메모리 사용량을 추적하여 해당 프로세스가 메모리 제한 이상의 메모리를 사용하면, 해당 프로세스를 종료시키고 결과를 반환하는 기능만 만들어주면, 채점 서버는 일단락 될 것이다.

# Nov 27, 2023

이런 코드를 한번 짜봤다.

```js
const pidusage = require("pidusage");

const memoryTracker = (pid) => {
  pidusage(pid, (err, stats) => {
    if(err) console.log(err);
    else console.log(stats);
  }
}
```

`/proc`에 마운트되어 있는 프로세스의 메모리를 읽어서 출력하는 그런 패키지이다. 0.1초마다 이 함수를 호출해서, 그 결과를 받는 것은 CPU 하나에게 있어서 얼마나 많은 자원을 소모할까? 만약 무시할 정도로 적게 소모한다면, 이것으로 메모리를 추적 & 관리할 수 있을 것이다. 한번 테스트해보자.

```
CONTAINER ID   NAME         CPU %     MEM USAGE / LIMIT     MEM %     NET I/O       BLOCK I/O       PIDS
3502e1b57ad6   memtracker   1.88%     38.18MiB / 5.724GiB   0.65%     5.65kB / 0B   401kB / 4.1kB   22
```

약 1프로 정도밖에 차지하지 않는다. 이정도면 성능상 유의미한 차이를 내진 않을 것이다. 따라서 0.1초마다 memory를 tracking하여, 그 이상 메모리를 먹어버리는 테스트케이스에 대해서는 강제 종료하는 솔루션을 내놓을 수 있게 되었다.

이 코드를 이제 도입하면 된다. 도입은 아주 간단하다. 기존의 코드에 메모리 트래킹 코드를 추가한 것을 아래에 써보겠다. 생각해보니 docker 컨테이너를 생성할 때 리소스제한을 해주지 않았었다. 테스팅한 노트북은 6 core 12 thread cpu를 사용하고 있다. 리소스 제한을 주지 않았을 때는 리소스를 제한없이 사용한다. 따라서 6코어 사용할 때 1퍼센트 이므로, 1코어만 사용할 때는 그보다 더 많은 CPU를 사용할 것이다........

이 방법도 사용하면 안되겠다.

### Nov 29, 2023 내용 추가

내가 지래짐작으로 더 많이 먹을 것이라고 위에 생각했지만, 지금 cpu 한개로 제한을 걸고 사용해서 성능을 확인해보니 약 1퍼센트밖에 먹지 않는다. 일단 노트북 환경이랑 실 채점 서버 환경이랑 다르니, 직접 테스트해본 후 내가 만든 memtracker를 도입해보자.

# Nov 29, 2023

seccomp로 write 권한을 주지 않으면, docker container가 생성이 안돼서 채점 서버가 동작하지 않는 문제가 있따.. 이것을 해결하기 위해 나는 다음의 차선책을 고려하게 되었다.

*새로운 `user`를 생성하여, 그 유저에 대해서 권한을 제한한다.*

user에 대한 권한(open, write, mkdir, kill 등등..)을 제한하고 그 유저로 docker container를 실행하게 했을 때 또 문제가 발생했다. /home/user/.npm 이라는 폴더 내에 cache가 write 되는데, 만약 write 권한이 없으면 에러가 발생하고 도커 컨테이너가 실행되지 않았다. 후.. 정말 쉬운 것이 없다.. `--no-cache` 옵션을 주어도 똑같았다.

이것을 어떻게 해결해야할까???....

# Dec 01. 2023

이런 식으로는 근본적으로 해결할 수 없겠다. 이렇게하면 어떨까? 고민했는데, 해결책이 하나 더 생각났다.

컨테이너를 한번 쓰고 버리는 것이다. 문제 하나에 대한 모든 테스트케이스를 채점하게 하는데,(지금은 테케 하나당 채점 서버 하나) 그렇게 한 후 결과만 보내주고 컨테이너를 없애는 것이다. 즉, 컨테이너를 문제 채점 요청이 올때마다 동적으로 생성한 후 파기하면 어떨까? 이렇게하면 컨테이너를 어떻게 터트려도 지장이 전혀 없다. 물론 오버헤드가 좀 있겠지만, 채점서버가 아예 터지는것보다 훨씬 메리트가 있지 않을까?

### Dec 03.2023 자료 조사 내용 추가

ssh를 이용하여 api server 내부에서 scoring server로 터널링한다. 그 이후, docker container를 생성하여 컨테이너에게 사용자가 제출한 코드, 테스트케이스 등등을 전달한다. 채점을 한다. 채점한 결과의 stdout, stderr을 출력한 파일을 다시 api server로 전송한다. 그 이후 사용자에게 응답으로 보내준다. 괜찮은 것 같다.

# Dec 04, 2023

드디어 해결했다. ssh를 이용하여 도커 컨테이너를 동적으로 생성하는 방식은 너무 복잡하고 개발 시간이 얼마 남지 않았기에 지금 하는 방식에서 어떻게 개선할 것인가를 고려해야 했다. 위에 언급한 대로, npm은 패키지들로부터 캐시를 만들고, 그 캐시로 패키지를 설치하는 것이다. 즉, 반드시 캐시를 사용해야 하는것. 그렇다면 npm을 하나도 이용하지 않으면 이 문제도 자연스럽게 해결될 것이란 것을 정말 갑작스럽게 깨달았다. 따라서 이것을 위해 패키지를 설치한 후, 그것을 컨테이너에 넘겨주고 `node codeRunner`로 실행하면, `npm`을 사용하지 않고 채점서버를 실행할 수 있다.

채점 인스턴스 내부에 노드 모듈을 다 깐 다음, `-v .../node_modules:/app/node_modules`로 컨테이너 내부로 마운팅했다. 그리고 실행하게 했더니 정상적으로 동작한다!

하,, 보안 관련하여 이제 무적이라고 생각한다. 내 채점서버 컨테이너 터트리는 사람께 상품을 걸겠다! 아무나 한번 터트릴 수 있다면 터트려주세요! ㅋㅋㅋㅋㅋ

# Dec 07, 2023

이제 채점 서버의 최종 형태는 다음과 같다.

```ts
const express = require("express");
const { spawn } = require("child_process");
const queue = require("express-queue");

const app = express();

app.use(express.json());
app.use(queue({ activeLimit: 1, queuedLimit: -1 }));

app.post("/v2/scoring", (req, res) => {
  const { code, testcase, timeLimit, memoryLimit, isExample } = req.body;
  let userCode = code;
  let output = "";
  let error = "";
  let childMessages = [];

  const input = testcase.input;

  userCode += "\nprocess.send(solution(" + input.slice(1, input.length - 1) + "))";
  userCode += "\nprocess.send(process.memoryUsage());";

  const startTime = Date.now();
  const child = spawn("node", ["-e", userCode], {
    stdio: ["pipe", "pipe", "pipe", "ipc"],
  });
  const memTracker = spawn("node", ["memoryTracker.js"], {
    stdio: ["pipe", "pipe", "pipe", "ipc"],
  });

  const timer = setTimeout(() => {
    child.kill();
    memTracker.kill();

    timer.isTriggered = true;
    res.send({
      runTime: timeLimit,
      memory: 0,
      status: "fail",
      output: "",
      error: "Time Limit Exceeded",
      answer: isExample ? testcase.output : "",
      testcase: isExample ? testcase : "",
    });

    return;
  }, timeLimit);

  memTracker.send(child.pid);

  memTracker.on("message", (stats) => {
    let memoryUsage = stats.memory / 1000000;

    if (memoryUsage > memoryLimit) {
      child.kill();
      memTracker.kill();

      if (!timer.isTriggered) {
        res.send({
          runTime: 0,
          memory: memoryUsage,
          status: "fail",
          output: "",
          error: "Memory Limit Exceeded",
          answer: isExample ? testcase.output : "",
          testcase: isExample ? testcase : "",
        });

        return;
      }
    }
  });

  child.stdout.on("data", (data) => {
    output += data.toString();
  });
  child.stderr.on("data", (data) => {
    error += data.toString();
  });
  child.on("message", (data) => {
    childMessages.push(data);
  });
  child.on("exit", (code, signal) => {
    const endTime = Date.now();
    const runTime = endTime - startTime;

    let memoryUsage = 0;
    let status = "fail";

    if (childMessages.length == 2) {
      memoryUsage = childMessages[1].rss / 1000000;
      if (!childMessages[0]) {
        status = "fail";
        error += "Error: return value is undefined";
      } else {
        status = childMessages[0].toString().trim() == testcase.output ? "pass" : "fail";
      }
    } else {
      memoryUsage = 0;
      status = "fail";
    }

    if (memoryUsage > memoryLimit) {
      error = "Memory Limit Exceeded";
    }

    if (!timer.isTriggered) {
      clearTimeout(timer);
      memTracker.kill();

      res.send({
        runTime,
        memory: memoryUsage,
        status: status,
        output: output,
        error,
        answer: isExample ? testcase.output : "",
        testcase: isExample ? testcase : "",
      });

      return;
    }
  });
});

app.listen(3000, () => {
  console.log("Server is listening on port 3000");
});
```

추가된 부분은 `memory tracker` 부분인데, 여기서 0.01초마다 실행하는 프로세스의 메모리 사용량을 추적하여, 그것보다 넘으면 종료시키고 메모리 사용량을 넘었다는 응답을 보내주게 된다.

이제, 런타임에서도 메모리 사용량을 실시간으로 추적하여 채점을 종료시킬 수 있게 되었다. cpu는 5퍼센트 이내로 먹으므로 채점을 하는 시간에는 큰 영향을 주지 않는다. 이것으로 보안, 메모리 트래킹 등 우리가 원했던 채점 서버의 기능을 모두 갖추게 되었다. 언어 확장은 굉장히 쉬우므로 확장에도 용이하다. ㅎㅎㅎㅎㅎㅎㅎ

# 2023-12-19

내가 네부캠을 하면서 진행했던 최종 프로젝트는 `Code Clash`라는 아케이드 알고리즘 대전 플랫폼이다. 채점 서버 대부분과 api 서버 전반적인 부분을 맡아 개발했다. 채점 서버는 다음과 같은 구조로 이루어져 있다.

![](https://velog.velcdn.com/images/h9661/post/6dac99a8-0a73-4c67-99b6-4b5594421bec/image.png)

api 서버에서 채점 요청을 받으면, 데이터베이스에서 해당 문제와 관련된 모든 테스트케이스를 가져온다. 그리고 테스트케이스 하나에 대한 채점을 각각의 채점 서버에게 `RR` 방식으로 하나씩 넘겨준다. 채점 서버는 자식 프로세스를 생성하여 제출된 코드와 테스트케이스를 가지고 문제를 채점한다. api 서버는 모든 테스트케이스에 대한 채점이 완료될 때 까지 대기하고, 모든 채점이 완료되면 클라이언트에게 다시 응답해주는 방식이다.

그리고, 채점 컨테이너 하나당, CPU 1개와 1g mem을 할당받고 있다.

![](https://velog.velcdn.com/images/h9661/post/b2594b3e-f840-4547-98e9-28990cf8a26d/image.png)


## 상황

현재, 채점 서버는 코드의 실행 시간을 엄밀하게 측정하기 위해 한번에 하나의 테스트케이스만 채점하는 상황이다. 즉 한번에 하나의 자식 프로세스만 생성하여 그 프로세스로 하여금 코드를 실행하고 결과를 받아오는 식이다.

한번 이러한 상황에서 최악의 상황을 가정하여 채점 서버로 하여금 무한 루프를 도는 코드로 약 20개의 테스트케이스를 채점하게 하면 응답으로 받는 데에 얼마만큼의 시간이 걸릴까?

한번 테스트를 해보자. 부하 테스트로는 셋업이 간단하고 사용하기 간편한 `artillery`를 사용했다.

다음의 세팅으로 테스트를 진행해보았다.

```json
{
  "config": {
    "target": "https://codeclash.site",
    "phases": [
      {
        "duration": 30,
        "arrivalRate": 1
      }
    ]
  },
  "scenarios": [
    {
      "flow": [
        {
          "post": {
            "url": "/api/scores/grade?isExample=false",
            "headers": {
              "authorization": "Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6Imd1c2Nrc2RuMTIzQG5hdmVyLmNvbSIsInN1YiI6MSwidHlwZSI6ImFjY2VzcyIsImlhdCI6MTcwMjk1NTY1NSwiZXhwIjoxNzAzMDQyMDU1fQ.dcj_8YiIUqS0J8uTexAYXVigBnCIL1lihD-npaDSsnM"
            },
            "json": {
              "code": "function solution(n) { while(1) {} return n }",
              "language": "javascript",
              "problemId": "8"
            }
          }
        }
      ]
    }
  ]
}
```

30초 동안 매 초 1명의 사용자가 채점을 요청하게 했다. 해당 문제는 테스트케이스가 3개이므로 30초동안 90개의 테스트케이스를 채점하는 것이다. 그리고 제출 코드가 무한 루프를 돌게 했으므로 최악의 상황을 가정한 것이다. 해당 문제는 시간 제한이 1초이다.

다음과 같은 결과가 나왔다.

```
--------------------------------
Summary report @ 12:31:34(+0900)
--------------------------------

http.codes.200: ................................................................ 30
http.downloaded_bytes: ......................................................... 10110
http.request_rate: ............................................................. 1/sec
http.requests: ................................................................. 30
http.response_time:
  min: ......................................................................... 1051
  max: ......................................................................... 1425
  mean: ........................................................................ 1267.1
  median: ...................................................................... 1274.3
  p95: ......................................................................... 1408.4
  p99: ......................................................................... 1408.4
http.responses: ................................................................ 30
vusers.completed: .............................................................. 30
vusers.created: ................................................................ 30
vusers.created_by_name.0: ...................................................... 30
vusers.failed: ................................................................. 0
vusers.session_length:
  min: ......................................................................... 1103.8
  max: ......................................................................... 1440.7
  mean: ........................................................................ 1283.7
  median: ...................................................................... 1300.1
  p95: ......................................................................... 1408.4
  p99: ......................................................................... 1408.4
```

응답을 받는 데에 평균적으로 1200ms가 걸렸음을 볼 수 있다. 시간 제한이 1초이기 때문에 거의 대부분의 유저가 제출하자마자 응답을 받은 것으로 볼 수 있다. 그러면 이번에는 초당 2명의 사용자가 요청하는 것으로 바꿔보자.

```json
  "config": {
    "target": "https://codeclash.site",
    "phases": [
      {
        "duration": 10,
        "arrivalRate": 2
      }
    ]
```

이렇게 바꾸고 측정한 결과, 

```
--------------------------------
Summary report @ 12:37:13(+0900)
--------------------------------

errors.ETIMEDOUT: .............................................................. 3
http.codes.200: ................................................................ 17
http.downloaded_bytes: ......................................................... 5729
http.request_rate: ............................................................. 2/sec
http.requests: ................................................................. 20
http.response_time:
  min: ......................................................................... 1071
  max: ......................................................................... 9326
  mean: ........................................................................ 5444.2
  median: ...................................................................... 5272.4
  p95: ......................................................................... 9230.4
  p99: ......................................................................... 9230.4
http.responses: ................................................................ 17
vusers.completed: .............................................................. 17
vusers.created: ................................................................ 20
vusers.created_by_name.0: ...................................................... 20
vusers.failed: ................................................................. 3
vusers.session_length:
  min: ......................................................................... 1182.6
  max: ......................................................................... 9341.4
  mean: ........................................................................ 5467.3
  median: ...................................................................... 5272.4
  p95: ......................................................................... 9230.4
  p99: ......................................................................... 9230.4
```

성능이 매우 떨어졌다. 채점 데이터가 쌓이는 순간 속도가 엄청나게 느려지는 것을 볼 수 있다. 평균 5400ms가 걸렸다.

## 개선

아까 말했지만, 지금 서버는 한번에 하나의 테스트케이스만 채점하고 있다. 이것을 2개 이상으로 늘리면, 엄밀한 시간 측정은 힘들어지겠지만 성능을 개선할 수 있겠다고 생각했다. 따라서 한번에 채점할 수 있는 테스트케이스의 수를 하나 하나씩 늘리면서 성능 측정을 해보려고 한다. 일단 2개로 늘려보고 위와 같은 부하 테스트를 진행해보았다.

```ts
// before
app.use(queue({ activeLimit: 1, queuedLimit: -1 }));

// after
app.use(queue({ activeLimit: 2, queuedLimit: -1 }));
```

코드를 이렇게 수정했다. 이제 부하테스트를 해보자.

```
--------------------------------
Summary report @ 12:46:08(+0900)
--------------------------------

http.codes.200: ................................................................ 20
http.downloaded_bytes: ......................................................... 6740
http.request_rate: ............................................................. 2/sec
http.requests: ................................................................. 20
http.response_time:
  min: ......................................................................... 1088
  max: ......................................................................... 1505
  mean: ........................................................................ 1295
  median: ...................................................................... 1274.3
  p95: ......................................................................... 1465.9
  p99: ......................................................................... 1465.9
http.responses: ................................................................ 20
vusers.completed: .............................................................. 20
vusers.created: ................................................................ 20
vusers.created_by_name.0: ...................................................... 20
vusers.failed: ................................................................. 0
vusers.session_length:
  min: ......................................................................... 1136.8
  max: ......................................................................... 1520.6
  mean: ........................................................................ 1316.5
  median: ...................................................................... 1300.1
  p95: ......................................................................... 1495.5
  p99: ......................................................................... 1495.5
```

확연하게 줄은 것을 볼 수 있다!

평균값이 1200ms로 거의 4000ms가량 줄었다. max값은 1500ms로 8000ms가량 줄었다. 측정 시간의 엄밀함에 대한 희생으로 이정도의 개선을 보인 것이면 매우 좋은 tradeoff라고 생각한다. 3개, 4개 이렇게 쭉쭉 올려보자. 해놓고 내가 더 놀라는 것 같다 ㅋㅋㅋ

이번에는 최대 채점 가능한 프로세스의 개수를 3개로 해보자.

```ts
// before
app.use(queue({ activeLimit: 2, queuedLimit: -1 }));

// after
app.use(queue({ activeLimit: 3, queuedLimit: -1 }));
```

다시 부하 테스트를 진행해보자.

```json
--------------------------------
Summary report @ 12:51:53(+0900)
--------------------------------

http.codes.200: ................................................................ 20
http.downloaded_bytes: ......................................................... 6740
http.request_rate: ............................................................. 2/sec
http.requests: ................................................................. 20
http.response_time:
  min: ......................................................................... 1050
  max: ......................................................................... 1198
  mean: ........................................................................ 1104
  median: ...................................................................... 1107.9
  p95: ......................................................................... 1176.4
  p99: ......................................................................... 1176.4
http.responses: ................................................................ 20
vusers.completed: .............................................................. 20
vusers.created: ................................................................ 20
vusers.created_by_name.0: ...................................................... 20
vusers.failed: ................................................................. 0
vusers.session_length:
  min: ......................................................................... 1064.8
  max: ......................................................................... 1223.5
  mean: ........................................................................ 1126.2
  median: ...................................................................... 1107.9
  p95: ......................................................................... 1224.4
  p99: ......................................................................... 1224.4
```

시간 제한과 일치하는, 거의 1초에 수렴하는 것을 볼 수 있다. 더 성능이 좋아졌다. 1초에 거의 수렴하니, 테스트 조건을 약간 바꿔서 해봐야 할 것 같다. 

다음과 같이 변경했다.

```
  "config": {
    "target": "https://codeclash.site",
    "phases": [
      {
        "duration": 10,
        "arrivalRate": 4
      }
    ]
```

초당 4명이 테스트케이스 3개에 대해서 요청하는 것으로 바꿔봤다. 즉 아까보다 2배의 부하가 들어오는 것이다.

다음과 같은 결과가 나왔다.

```
--------------------------------
Summary report @ 12:54:20(+0900)
--------------------------------

http.codes.200: ................................................................ 40
http.downloaded_bytes: ......................................................... 13480
http.request_rate: ............................................................. 4/sec
http.requests: ................................................................. 40
http.response_time:
  min: ......................................................................... 1054
  max: ......................................................................... 5367
  mean: ........................................................................ 3049.3
  median: ...................................................................... 3197.8
  p95: ......................................................................... 4770.6
  p99: ......................................................................... 4867
http.responses: ................................................................ 40
vusers.completed: .............................................................. 40
vusers.created: ................................................................ 40
vusers.created_by_name.0: ...................................................... 40
vusers.failed: ................................................................. 0
vusers.session_length:
  min: ......................................................................... 1107.6
  max: ......................................................................... 5381.7
  mean: ........................................................................ 3067.4
  median: ...................................................................... 3197.8
  p95: ......................................................................... 4770.6
  p99: ......................................................................... 4867
```

아까 테스트보다 2배의 부하를 걸어주니, 평균 시간이 3000ms로 증가했다. 다시 프로세스의 개수를 하나 더 늘려서 이것이 얼마나 감소하는지/증가하는지 살펴보도록 하자 무한정 늘린다고 성능이 계속 좋아지진 않을 것이다. 컨텍스트 스위칭으로 인한 오버헤드가 계속 커지기 때문이리라 생각하기 때문이다.

```ts
// before
app.use(queue({ activeLimit: 3, queuedLimit: -1 }));

// after
app.use(queue({ activeLimit: 4, queuedLimit: -1 }));
```

다음과 같이 4개로 바꿔주었고, 위에서 측정했던 것과 동일하게 부하 테스트를 해보았다.

```
--------------------------------
Summary report @ 12:59:58(+0900)
--------------------------------

http.codes.200: ................................................................ 40
http.downloaded_bytes: ......................................................... 13480
http.request_rate: ............................................................. 4/sec
http.requests: ................................................................. 40
http.response_time:
  min: ......................................................................... 1128
  max: ......................................................................... 2068
  mean: ........................................................................ 1587.5
  median: ...................................................................... 1587.9
  p95: ......................................................................... 1978.7
  p99: ......................................................................... 2018.7
http.responses: ................................................................ 40
vusers.completed: .............................................................. 40
vusers.created: ................................................................ 40
vusers.created_by_name.0: ...................................................... 40
vusers.failed: ................................................................. 0
vusers.session_length:
  min: ......................................................................... 1197.8
  max: ......................................................................... 2080.7
  mean: ........................................................................ 1606.4
  median: ...................................................................... 1587.9
  p95: ......................................................................... 1978.7
  p99: ......................................................................... 2018.7
```

위와 같은 결과가 나왔다. 평균 1500ms가 걸렸다. 다시 성능이 훨씬 개선된 것을 볼 수 있다.

이 과정을 계속 반복하여 어디까지 성능이 올라가나 살펴보자. 다시 4개에서 5개로 최대 채점 개수를 늘려주었다.

```ts
// before
app.use(queue({ activeLimit: 4, queuedLimit: -1 }));

// after
app.use(queue({ activeLimit: 5, queuedLimit: -1 }));
```

그리고 성능 측정을 다시 한번 해봤다.

```
--------------------------------
Summary report @ 13:05:08(+0900)
--------------------------------

http.codes.200: ................................................................ 40
http.downloaded_bytes: ......................................................... 13480
http.request_rate: ............................................................. 4/sec
http.requests: ................................................................. 40
http.response_time:
  min: ......................................................................... 1094
  max: ......................................................................... 1420
  mean: ........................................................................ 1217.1
  median: ...................................................................... 1224.4
  p95: ......................................................................... 1326.4
  p99: ......................................................................... 1353.1
http.responses: ................................................................ 40
vusers.completed: .............................................................. 40
vusers.created: ................................................................ 40
vusers.created_by_name.0: ...................................................... 40
vusers.failed: ................................................................. 0
vusers.session_length:
  min: ......................................................................... 1110.7
  max: ......................................................................... 1435.7
  mean: ........................................................................ 1236.4
  median: ...................................................................... 1249.1
  p95: ......................................................................... 1353.1
  p99: ......................................................................... 1353.1
```

다시 성능이 매우 좋아진 것을 볼 수 있다.. 어디까지 좋아지는거지???..

그리고 평균 시간이 시간 제한인 1초에 다시 수렴하기 때문에 부하 테스트 조건을 다시 변경해주었다.


```json
    "phases": [
      {
        "duration": 10,
        "arrivalRate": 8
      }
    ]
```

초당 8명이 한명당 3개의 테스트케이스를 채점해달라고 요청하는 상황으로 변경했다. 다시 아까의 2배이다. 처음과 비교해서는 4배이다. 결과는 어떻게 나올까?

```
--------------------------------
Summary report @ 13:07:45(+0900)
--------------------------------

http.codes.200: ................................................................ 80
http.downloaded_bytes: ......................................................... 26960
http.request_rate: ............................................................. 5/sec
http.requests: ................................................................. 80
http.response_time:
  min: ......................................................................... 1055
  max: ......................................................................... 8227
  mean: ........................................................................ 4567
  median: ...................................................................... 4583.6
  p95: ......................................................................... 7865.6
  p99: ......................................................................... 8024.5
http.responses: ................................................................ 80
vusers.completed: .............................................................. 80
vusers.created: ................................................................ 80
vusers.created_by_name.0: ...................................................... 80
vusers.failed: ................................................................. 0
vusers.session_length:
  min: ......................................................................... 1112.1
  max: ......................................................................... 8241.8
  mean: ........................................................................ 4583.7
  median: ...................................................................... 4676.2
  p95: ......................................................................... 7865.6
  p99: ......................................................................... 8024.5
```

어떤 사용자는 최대 8초 정도를 기다렸고, 평균값은 4000ms이다. 이런식으로는 평생해도 못구한다고 판단해서 스케일을 엄청 크게 한번에 늘리게 했다.

우선 최대 채점 가능한 갯수를 20개로 변경하였다. 그리고 초당 요청의 수를 16개로 이전보다 2배로 늘렸다. 최초에 비교하면 8배이다.

```ts
// before
app.use(queue({ activeLimit: 5, queuedLimit: -1 }));

// after
app.use(queue({ activeLimit: 20, queuedLimit: -1 }));
```

```json
    "phases": [
      {
        "duration": 10,
        "arrivalRate": 16
      }
    ]
```

결과는 다음과 같다. 

```
--------------------------------
Summary report @ 13:13:52(+0900)
--------------------------------

errors.ETIMEDOUT: .............................................................. 113
http.codes.200: ................................................................ 47
http.downloaded_bytes: ......................................................... 15839
http.request_rate: ............................................................. 11/sec
http.requests: ................................................................. 160
http.response_time:
  min: ......................................................................... 1596
  max: ......................................................................... 9568
  mean: ........................................................................ 4908.3
  median: ...................................................................... 3678.4
  p95: ......................................................................... 9047.6
  p99: ......................................................................... 9230.4
http.responses: ................................................................ 47
vusers.completed: .............................................................. 47
vusers.created: ................................................................ 160
vusers.created_by_name.0: ...................................................... 160
vusers.failed: ................................................................. 113
vusers.session_length:
  min: ......................................................................... 1631.5
  max: ......................................................................... 9583.8
  mean: ........................................................................ 4926.1
  median: ...................................................................... 3678.4
  p95: ......................................................................... 9230.4
  p99: ......................................................................... 9230.4
```

타임아웃이 113개가 나왔고, 200은 47개가 나왔다. 여기서 채점 가능한 최대 크기를 다시 30개로 늘려본 다음 동일한 부하 테스트를 진행해보았다.

```ts
// before
app.use(queue({ activeLimit: 20, queuedLimit: -1 }));

// after
app.use(queue({ activeLimit: 30, queuedLimit: -1 }));
```

다음과 같은 놀라운 결과가 나왔다.

## 최적의 프로세스 개수

```
--------------------------------
Summary report @ 13:18:18(+0900)
--------------------------------

errors.ETIMEDOUT: .............................................................. 117
http.codes.200: ................................................................ 43
http.downloaded_bytes: ......................................................... 14491
http.request_rate: ............................................................. 11/sec
http.requests: ................................................................. 160
http.response_time:
  min: ......................................................................... 1617
  max: ......................................................................... 9780
  mean: ........................................................................ 4811
  median: ...................................................................... 5711.5
  p95: ......................................................................... 8024.5
  p99: ......................................................................... 9230.4
http.responses: ................................................................ 43
vusers.completed: .............................................................. 43
vusers.created: ................................................................ 160
vusers.created_by_name.0: ...................................................... 160
vusers.failed: ................................................................. 117
vusers.session_length:
  min: ......................................................................... 1652.9
  max: ......................................................................... 9795.7
  mean: ........................................................................ 4830.8
  median: ...................................................................... 5711.5
  p95: ......................................................................... 8024.5
  p99: ......................................................................... 9230.4
```

타임아웃이 117개가 나왔고, 200이 43개 나왔다. 오히려 아까 자식 프로세스의 갯수가 20개일 때보다 수치가 낮은 것을 볼 수 있다. 즉 여기서부터는 컨텍스트 스위칭으로 인한 오버헤드로 인해 성능이 더 악화됐다는 것이다.

따라서 나는 최적의 프로세스 개수가 대략 25개라 판단했고, 그 값으로 최대 채점 갯수를 설정했다. 굿굿!

## 최적 프로세스 개수로 부하 테스트

실험 결과에 따라 나온 최적의 프로세스 개수를 25로 설정하고, 어느정도의 부하를 적절하게 감내할 수 있을 지 한번 테스트해봤다.

아까와 동일한 조건인 초당 16개의 채점 요청을 받는 시나리오로 테스트해봤다.

```
--------------------------------
Summary report @ 13:25:42(+0900)
--------------------------------

errors.ETIMEDOUT: .............................................................. 124
http.codes.200: ................................................................ 36
http.downloaded_bytes: ......................................................... 12132
http.request_rate: ............................................................. 11/sec
http.requests: ................................................................. 160
http.response_time:
  min: ......................................................................... 1487
  max: ......................................................................... 7802
  mean: ........................................................................ 4111.9
  median: ...................................................................... 4147.4
  p95: ......................................................................... 7557.1
  p99: ......................................................................... 7709.8
http.responses: ................................................................ 36
vusers.completed: .............................................................. 36
vusers.created: ................................................................ 160
vusers.created_by_name.0: ...................................................... 160
vusers.failed: ................................................................. 124
vusers.session_length:
  min: ......................................................................... 1593.3
  max: ......................................................................... 7815.5
  mean: ........................................................................ 4131.6
  median: ...................................................................... 4147.4
  p95: ......................................................................... 7557.1
  p99: ......................................................................... 7709.8
```

이런 수치가 나왔다. 타임아웃이 존재하면 안되므로, 초당 요청 건수를 조금씩 줄여서 모든 요청을 200으로 받게 해야겠다.

초당 요청을 14건으로 줄이고 테스트를 해봤다.

```
--------------------------------
Summary report @ 13:27:13(+0900)
--------------------------------

errors.ETIMEDOUT: .............................................................. 76
http.codes.200: ................................................................ 57
http.codes.500: ................................................................ 7
http.downloaded_bytes: ......................................................... 19573
http.request_rate: ............................................................. 9/sec
http.requests: ................................................................. 140
http.response_time:
  min: ......................................................................... 1365
  max: ......................................................................... 9239
  mean: ........................................................................ 5244
  median: ...................................................................... 5711.5
  p95: ......................................................................... 9047.6
  p99: ......................................................................... 9230.4
http.responses: ................................................................ 64
vusers.completed: .............................................................. 64
vusers.created: ................................................................ 140
vusers.created_by_name.0: ...................................................... 140
vusers.failed: ................................................................. 76
vusers.session_length:
  min: ......................................................................... 1402.5
  max: ......................................................................... 9252.7
  mean: ........................................................................ 5260.8
  median: ...................................................................... 5711.5
  p95: ......................................................................... 9047.6
  p99: ......................................................................... 9230.4
```

타임아웃이 조금 줄었다. 이번에는 12건으로 줄여보자.

```
--------------------------------
Summary report @ 13:28:27(+0900)
--------------------------------

errors.ETIMEDOUT: .............................................................. 36
http.codes.200: ................................................................ 84
http.downloaded_bytes: ......................................................... 28308
http.request_rate: ............................................................. 7/sec
http.requests: ................................................................. 120
http.response_time:
  min: ......................................................................... 1203
  max: ......................................................................... 9975
  mean: ........................................................................ 5089.2
  median: ...................................................................... 4676.2
  p95: ......................................................................... 9607.1
  p99: ......................................................................... 9999.2
http.responses: ................................................................ 84
vusers.completed: .............................................................. 84
vusers.created: ................................................................ 120
vusers.created_by_name.0: ...................................................... 120
vusers.failed: ................................................................. 36
vusers.session_length:
  min: ......................................................................... 1239.5
  max: ......................................................................... 9987.7
  mean: ........................................................................ 5105.5
  median: ...................................................................... 4676.2
  p95: ......................................................................... 9607.1
  p99: ......................................................................... 9999.2
```

다시 10건으로 줄여보자.

```
--------------------------------
Summary report @ 13:29:06(+0900)
--------------------------------

http.codes.200: ................................................................ 100
http.downloaded_bytes: ......................................................... 33700
http.request_rate: ............................................................. 15/sec
http.requests: ................................................................. 100
http.response_time:
  min: ......................................................................... 1090
  max: ......................................................................... 5348
  mean: ........................................................................ 2726.3
  median: ...................................................................... 2416.8
  p95: ......................................................................... 4770.6
  p99: ......................................................................... 5272.4
http.responses: ................................................................ 100
vusers.completed: .............................................................. 100
vusers.created: ................................................................ 100
vusers.created_by_name.0: ...................................................... 100
vusers.failed: ................................................................. 0
vusers.session_length:
  min: ......................................................................... 1159.4
  max: ......................................................................... 5363.3
  mean: ........................................................................ 2743
  median: ...................................................................... 2416.8
  p95: ......................................................................... 4770.6
  p99: ......................................................................... 5272.4
```

굿.

## 결론

최적의 프로세스 개수는 25개이고, 10초동안 초당 10건의 요청이 들어오며 그 요청 하나당 3개의 테스트케이스 채점을 요청한다. 즉, 10 초당 300개, 다시말해 초당 30개의 테스트케이스까지 우리의 서버는 채점할 수 있는 것이다. 이 상황은 최악의 최악의 최악의 상황을 가정한 것이기 때문에, 대략 100명정도 까지의 유저는 커버할 수 있지 않을까 생각한다. 100명의 유저가 접속하면, 동시 채점 요청 횟수가 많아도 10번은 안될 것이라 생각했고, 그렇다면 100명까지는 원활하게 채점을 할 수 있을 것이라 생각했기 때문이다. 정말 대략적으로 생각해봤는데, 10초당 1000명의 사람들에 대한 채점 요청을 처리할 수 있지 않을까 생각한다.

끝!