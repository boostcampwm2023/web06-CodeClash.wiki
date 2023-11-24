우리는 API 서버에서 다음 모듈을 구성하고, 사용할 것을 기획에서 얘기했다.

1. `인증 모듈`

2. `유저 모듈`

3. `문제 모듈`

4. `테스트 케이스 모듈`

5. `채점 모듈`

6. `제출 모듈`

7. `방 모듈`

위의 사항들에 대해서 구현한 것에 대해서 차근 차근 작성하고 기록하도록 하겠다.

# 인증 모듈

우리의 인증 절차는 다음과 같이 생각했다.

![image](https://github.com/boostcampwm2023/web06-CodeClash/assets/77053595/17508492-9f47-4200-b3d4-d727a769b803)


사용자가 로그인, 회원가입을 하면 accessToken과 refreshToken을 발급한다. 여기서, 우리는 왜 수많은 인증 수단들 중에서, 왜 jwt를 선택했을까?? 이것을 알기 위해선, 여러가지 인증들에 대해 공부해야 했고, 그것을 기록으로 남겼다.

## 쿠키 방식

쿠키 방식은 클라이언트 측에서 저장되는 데이터이다. 장점과 단점은 다음과 같다.

### 장점

- 간단하고 쉽게 구현할 수 있다.
- 상태를 유지하고 사용자를 식별하는 데에 효과적이다.

### 단점
- 보안이 취약하다. 쿠키는 클라이언트에 저장되므로 악의적인 조작이 가능하다.
- 한정된 용량으로 인해 제한된 데이터를 저장할 수 있다.

## 세션 방식

세션 방식은 서버 측에 클라이언트 데이터를 저장하고 클라이언트는 세션 식별자를 사용하여 상태를 유지한다(ex uuid)

### 장점

- 데이터는 클라이언트에 저장되지 않기에 보안이 우수하다.
- 쿠키보다 더 많은 데이터를 저장할 수 있다.

### 단점

- 서버에 저장되므로 서버 부하가 발생한다.
- 세션 식별자를 유지하기 위해 쿠키 또는 URL 매개변수가 필요하다.

## JWT 방식

jwt 방식은 json 형식으로 정보를 안전하게 전송하기 위한 인증 토큰이다. 클라이언트와 서버간의 토큰 기반 인증을 제공한다.

### 장점

- 클라이언트 측에 저장되므로 서버 부하가 줄어든다.
- 정보를 안전하게 전송할 수 있다.

### 단점

- 토큰이 한번 발급되면 변경할 수 없다. 만료 기간이나 갱신 매커니즘을 구현해야 한다.

## Oauth 방식

Oauth는 서드 파티 앱이 사용자의 리소스에 접근할 수 있도록 권한을 부여하기 위한 프로토콜이다.

### 장점

- 사용자 비밀번호를 제공하지 않아도 되어서 보안이 향상된다.
- 다양한 서비스간에 사용자 인증을 공유할 수 있다.

### 단점

- 복잡한 프로토콜이어서 구현이 복잡하다.
- 애플리캐이션 간의 권한 부여 및 토큰 관리에 대한 정책이 필요하다.

간단하게 작성해 보았다. 우리는 어떤 장점으로 인해 jwt를 선택했을까??

우리의 서버는 자원이 굉장히 부족하다. 또한 개발 기간이 짧다. 쿠키를 사용하면, 클라이언트 측에서 쿠키를 관리하므로, 서버의 자원을 사용하지 않아도 되지만, 보안에 취약하므로 패스했다. 세션 방식은 서버측에 사용자 데이터를 저장하기 때문에 디비가 털리지 않는한 안전하지만, 우리의 서버는 ssd가 20gb밖에 안되므로, 이 방식도 선택하지 않기로 했다. 비록, 지금은 사용자가 별로 없지만 많은 데이터가 쌓이면 안그래도 db 데이터 저장하는 것도 벅찰 탠데 사용자 정보까지 전부 서버에서 저장하게 되므로 서버에 부하가 클 것이라 판단했기 때문이다. Oauth 방식은 이제 거의 표준으로 사용되지만 accessToken을 서버에 저장해야 한다는 점, 구현이 복잡하여 짧은 개발 기간 동안 인증/인가에 많은 시간을 쏟을 수 없다는 점 때문에 선택하지 않게 되었다.

위와 같은 이유로, 우리는 서버에 저장하지 않아도 되며 사용자 측에서 정보를 저장하게 하고 보안성도 우수한 jwt를 사용하게 되었다. refresh 토큰의 경우에는 쿠키에 저장하는 대신, https를 사용하고 http only 옵션을 걸어서 클라이언트에서 이것을 참조하지 못하게 하여 보안을 더욱 더 강화했다. 쿠키를 무단 사용할 수 있지만,  이것으로 우리의 요구사항에 딱 알맞는 선택지가 되어 너무 만족한다.

Oauth 모듈은 다음과 같이 구현했다. 

`controller`
```ts
@Controller('api/auth')
export class AuthController {
  constructor(private readonly authService: AuthService) {}

  @Post('login/email')
  @UseGuards(BasicTokenGuard)
  async loginByEmail(@User() user, @Response() res) {
    const { email, id } = user;

    const { accessToken, refreshToken } = await this.authService.loginUser({
      email,
      id,
    });

    res
      .cookie('refreshToken', refreshToken, {
        httpOnly: true,
        path: '/',
      })
      .send({ accessToken });
  }

  @Post('register/email')
  async registerByEmail(
    @Body() registerByEmailDto: RegisterUserDto,
    @Response() res,
  ) {
    const { accessToken, refreshToken } =
      await this.authService.registerWithEmail(registerByEmailDto);

    res
      .cookie('refreshToken', refreshToken, {
        httpOnly: true,
        path: '/',
      })
      .send({ accessToken });
  }

  @Post('token/access')
  @UseGuards(RefreshTokenGuard)
  getAccessToken(@Token() token) {
    const newToken = this.authService.rotateToken(token, false);

    return {
      accessToken: newToken,
    };
  }
}
```

인증 모듈에는 3개의 엔드포인트가 존재한다.

1. 로그인 -> accessToken, refreshToken 발급

2. 회원가입 -> accessToken, refreshToken 발급

3. 재발급 -> accessToken 발급

구상한 것들만 지금 엔드포인트로 제공하고 있고, 다른 필요한 경우가 생기면 작성할 예정이다. jwt 기반으로 `guard`들도 만들어 주었다.

```ts
@Injectable()
export class BasicTokenGuard implements CanActivate {
  constructor(private readonly authService: AuthService) {}

  async canActivate(context: ExecutionContext): Promise<boolean> {
    const req = context.switchToHttp().getRequest();
    const rawToken = req.headers.authorization;

    if (!rawToken) {
      throw new UnauthorizedException('No token provided');
    }

    const token = this.authService.extractTokenFromHeader(rawToken, false);
    const { email, password } = this.authService.decodeBasicToken(token);

    const user = await this.authService.authenticateWithEmailAndPassword({
      email,
      password,
    });

    req.user = user;
    return true;
  }
}
```

유저가 로그인하면, 정보를 바탕으로 인증하는 가드이다. 그리고 accessToken, refreshToken을 검증하는 가드들도 만들어 주었다.

```ts
@Injectable()
class BearerTokenGuard implements CanActivate {
  constructor(
    private readonly authService: AuthService,
    private readonly usersService: UsersService,
  ) {}

  async canActivate(context: ExecutionContext): Promise<boolean> {
    const req = context.switchToHttp().getRequest();
    const rawToken = req.headers.authorization;

    if (!rawToken) {
      throw new UnauthorizedException('no token provided');
    }

    const token = this.authService.extractTokenFromHeader(rawToken, true);
    const decode = this.authService.verifyToken(token);
    const user = await this.usersService.getUserByEmail(decode.email);

    req.token = token;
    req.tokenType = decode.type;
    req.user = user;

    return true;
  }
}

@Injectable()
export class AccessTokenGuard extends BearerTokenGuard {
  async canActivate(context: ExecutionContext): Promise<boolean> {
    await super.canActivate(context);
    const req = context.switchToHttp().getRequest();

    if (req.tokenType !== 'access') {
      throw new UnauthorizedException('this is not access token');
    }

    return true;
  }
}

@Injectable()
export class RefreshTokenGuard implements CanActivate {
  constructor(
    private readonly authService: AuthService,
    private readonly usersService: UsersService,
  ) {}

  async canActivate(context: ExecutionContext): Promise<boolean> {
    const req = context.switchToHttp().getRequest();

    // get refresh token from cookie
    const token = req.cookies.refreshToken;

    if (!token) {
      throw new UnauthorizedException('no refresh token provided');
    }

    const decode = this.authService.verifyToken(token);
    const user = await this.usersService.getUserByEmail(decode.email);

    req.token = token;
    req.tokenType = decode.type;
    req.user = user;

    return true;
  }
}
```

위와 같은 엔드포인트와 가드를 만들어서, accessToken과 refreshToken을 검증하여 인증/인가하는 방식을 구현하였다.

그리고 유저의 역할에 따라 문제를 만들 수도 있고, 지울 수도 있게 하기 위해 `AdminGuard`도 만들었다.

```ts
export class AdminGuard extends BasicTokenGuard {
  async canActivate(context: ExecutionContext): Promise<boolean> {
    await super.canActivate(context);
    const req = context.switchToHttp().getRequest();

    if (req.user.role !== 'admin') {
      throw new UnauthorizedException('this user is not admin');
    }

    return true;
  }
}
```

토큰이 유효하면서, 어드민인지 아닌지 판단하기 위해 위의 가드를 만들었다.



# 유저, 문제, 테스트케이스, 서브미션 모듈

유저, 문제, 테스트케이스, 서브미션 모듈은 크게 제공하는 API는 없기 때문에 한번에 묶어서 기록하려고 한다.

## 테이블

![image](https://github.com/boostcampwm2023/web06-CodeClash/assets/77053595/2f2b423f-d972-44d3-afcd-5b7f79129a69)

현재 우리의 테이블이다. 수정할 것이 몇가지 있는데, 수정하는 즉시 문서도 업데이트 하도록 하겠다.

## User

`user controller`
```ts
@Controller('api/users')
export class UsersController {
  constructor(private readonly usersService: UsersService) {}

  @Get(':userName')
  async getUserInfo(@Param('userName') userName: string) {
    const user = await this.usersService.getUserByName(userName);

    if (!user) {
      throw new NotFoundException('User not found');
    }

    return {
      name: user.name,
      email: user.email,
      submissions: user.submissions,
    };
  }
}
```

유저 컨트롤러는 위와 같이 유저의 이름으로, 해당 유저의 이메일, 이름, 제출 기록을 가져올 수 있도록 엔드포인트를 하나 만들었다. 우리는 로비에서 유저의 이름을 클릭했을 때 해당 유저의 정보를 보여주는 기능이 있다. 해당 기능을 위해 이 엔드포인트를 하나 만들었다.

## Submission

`submissions controller`
```ts
@Controller('api/submissions')
export class SubmissionsController {
  constructor(private readonly submissionsService: SubmissionsService) {}
  @Get()
  getSubmissions() {
    return this.submissionsService.getSubmissions();
  }

  @Get(':userName')
  getSubmissionByUserName(@Param('userName') userName: string) {
    return this.submissionsService.getSubmissionByUserName(userName);
  }
}
```

서브미션 컨트롤러도 마찬가지로 지금은 크게 제공되는 api는 없다. 프로젝트가 발전하고 요구사항이 생기면 그때 수정하여 엔드포인트를 제공하도록 한다.

## Problem

```ts
@Controller('api/problems')
export class ProblemsController {
  constructor(private readonly problemsService: ProblemsService) {}

  @Get('')
  @UseGuards(AccessTokenGuard)
  getProblem(@Query('problemId') problemId: number) {
    if (!problemId) {
      return this.problemsService.getAllProblems();
    } else {
      if (isNaN(problemId)) {
        throw new BadRequestException('problemId must be a number');
      }

      return this.problemsService.getProblem(problemId);
    }
  }

  @Post('new')
  @UseGuards(AdminGuard)
  createProblem(@Body() createProblemDto: CreateProblemDto) {
    return this.problemsService.createProblem(createProblemDto);
  }

  @Patch(':problemId')
  @UseGuards(AdminGuard)
  updateProblem(
    @Param('problemId', ParseIntPipe) problemId: number,
    @Body() updateProblemDto: CreateProblemDto,
  ) {
    return this.problemsService.updateProblem(problemId, updateProblemDto);
  }

  @Delete(':problemId')
  @UseGuards(AdminGuard)
  deleteProblem(@Param('problemId', ParseIntPipe) problemId: number) {
    return this.problemsService.deleteProblem(problemId);
  }
}
```

문제 모듈에서는, 어드민 유저만 문제를 만들거나 삭제하거나 수정할 수 있게 만들어 두었다.

## Testcase

```ts
@Controller('api/testcases')
export class TestcasesController {
  constructor(private readonly testcasesService: TestcasesService) {}
  @Get()
  @UseGuards(AccessTokenGuard)
  getTestcases(@Query('problemId') problemId: number) {
    if (!problemId) {
      return this.testcasesService.getAllTestcases();
    } else {
      if (isNaN(problemId)) {
        throw new BadRequestException('problemId must be a number');
      }

      return this.testcasesService.getTestcases(problemId);
    }
  }

  @Post('new')
  @UseGuards(AdminGuard)
  createTestcase(@Body() createTestcaseDto: CreateTestcaseDto) {
    return this.testcasesService.createTestcase(createTestcaseDto);
  }

  @Patch(':testcaseId')
  @UseGuards(AdminGuard)
  updateTestcase(
    @Param('testcaseId', ParseIntPipe) testcaseId: number,
    @Body() updateTestcaseDto: UpdateTestcaseDto,
  ) {
    return this.testcasesService.updateTestcase(testcaseId, updateTestcaseDto);
  }

  @Delete(':testcaseId')
  @UseGuards(AdminGuard)
  deleteTestcase(@Param('testcaseId', ParseIntPipe) testcaseId: number) {
    return this.testcasesService.deleteTestcase(testcaseId);
  }
}
```

마찬가지로, 어드민 유저만이 테스트케이스를 추가하거나, 수정하거나 삭제할 수 있게 일단 구성해두었다.

## Score

```ts
@Controller('v2/scores')
export class ScoresController {
  constructor(private readonly scoresService: ScoresService) {}

  @Post('api/grade')
  @UseGuards(AccessTokenGuard)
  async grade(@Body() submission: ScoreSubmissionDto, @User() user) {
    return await this.scoresService.grade(submission, user);
  }
}
```

사용자가 accessToken과 함께 문제 체점을 요청하면, 서비스에서는 다음과 같은 일이 일어난다.

```ts
  async grade(submission: ScoreSubmissionDto, user: UserTable) {
    const { code, problemId, language } = submission;
    const problem = await this.problemsService.getProblem(problemId);
    const promises = [];

    for (let i = 0; i < problem.testcases.length; i++) {
      promises.push(
        fetch(`${scoringServers[currentServer]}/v2/scoring`, {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({
            code,
            language,
            timeLimit: problem.timeLimit,
            memoryLimit: problem.memoryLimit,
            testcase: problem.testcases[i],
          }),
        }),
      );
      currentServer = (currentServer + 1) % scoringServers.length;
    }

    let results = await Promise.all(promises);
    results = await Promise.all(results.map((result) => result.json()));
    const status = results.every((result) => result.status === 'pass')
      ? 'pass'
      : 'fail';

    await this.submissionsService.createSubmission(
      {
        code,
        language,
        status,
      } as CreateSubmissionDto,
      problemId,
      user.id,
    );

    return results;
  }
```

문제에서 모든 테스트케이스를 가져온 후, 채점 서버 하나당 테스트케이스 하나를 채점하게 한다. 모든 테스트케이스 채점이 완료될 때 까지 기다린다. 그리고 그 결과를 클라이언트에게 다시 전달해준다.

이 부분에서 고민이 많았는데, 채점 서버 하나당 문제 하나를 채점하게 할 것이냐, 아니면 채점 서버 하나당 테스트케이스 하나를 채점하게 할 것이냐에 대해서 말이다.

1. 채점서버 하나당 문제 하나 채점하게 하기

이 경우, 하나의 서버에 데이터를 한번만 보내면 되기 때문에, 데이터 전송에 의한 오버헤드는 줄어들 것이다. 하지만, 하나의 채점 서버가 모든 테스트케이스를 채점하려면, 굉장히 많은 시간이 걸린다. 지금의 채점 서버는 테스트케이스를 한번에 하나씩 돌리기 때문이다(소요 시간의 정확도를 위해). 따라서 클라이언트는 테스트케이스의 갯수만큼 많은 시간을 기달려야 할 것이다.

2. 채점서버 하나당 테스트케이스 하나 채점하게 하기

이 경우에는, 똑같은 code를 테스트케이스의 갯수만큼 서버에게 전달하기 때문에, 데이터 전송에 의한 오버헤드가 전자보다 더 크다는 단점이 있다. 하지만, 3대의 서버가 테스트케이스를 하나씩 처리하기 때문에 더 빠른 응답을 받을 수 있다는 장점이 있다.

위의 코드에서 보았겠지만, 우리의 선택은 후자이다. 데이터 전송에 의한 오버헤드는 굉장히 미미할 것이라 판단했고, 클라이언트가 더 빠르게 응답받는 것이 중요하다고 생각했기 때문이다.

## Room