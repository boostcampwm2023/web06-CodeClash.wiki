# React Query란 무엇일까?
리액트 쿼리는 서버의 값을 클라이언트에서 이용할때 캐싱, 로딩, 값 업데이트, 에러 핸들링 등 비동기 과정을 좀 더 편하게 사용하기 위한 라이브러리이다.
장점은 이와 같다.

1. 간편한 데이터 관리
2. 실시간 업데이트 및 동기화
3. 데이터 캐싱

이러한 장점과 동시에 학습 목적으로 프로젝트에 도입하고자 했다.

# 사용법
```
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { ReactQueryDevtools } from "@tanstack/react-query-devtools";

interface ProviderProps {
  children: React.ReactNode;
}

const Provider: React.FC<ProviderProps> = ({ children }) => {
  const queryClient = new QueryClient();

  return (
    <QueryClientProvider client={queryClient}>
      {children}
      <ReactQueryDevtools initialIsOpen={true} />
    </QueryClientProvider>
  );
};

export default Provider;
```
이와 같은 Provier 컴포넌트로 app을 감싼다.

그 후 이와 같은 방식으로 데이터를 가져온다.
```
  const { isLoading, data, isError, error } = useQuery('get-product', () => {
    return axios.get(
      '주소 삽입',
    )
  })
```
키값, 프로미스 함수를 넣어 데이터를 가져오는 구조다.

# 근데 왜 안썼을까?
### 러닝커브
기존에 사용하던 방식이 아니다. 무슨 소리냐고 하면 현재의 지식으로 React Query를 통해 간단한 get,post 정도는 처리할 수 있다. 그런데 이걸 통해 로그인을 처리하고 JWT 토큰을 관리하기에는 굳이? 라는 생각이 들었다. 

### 많지 않은 Rest Api
axios를 통해 가져와야 할 정보가 많지 않다. 대부분 소켓 통신으로 이루어져 로그인, 유저 정보 가져오기 정도만 Rest Api를 통해 해결되고 있는 상황이기 때문에 자주 사용되고 있지 않는 Rest Api를 위해 도입해야 할 이유를 느끼지 못했다. 또한 Provider가 사용되어 오히려 복잡도가 올라 갈 수 있다고 생각했다.


