- 현재 비트코인 코인들의 정보를 가져오는 api를 호출함
- 위 과정에서 비트코인 카테고리들을 상태로 관리하고 있으며 상태가 변할 시  api가 다시 호출되는 상황이 발생했음
- 이를 해결하기 위해 `staleTime` 과 `gcTime` 을 활용하여 api 호출을 최소화 했음

## 기존 코드

```jsx
import { getMarketAll } from '@/api/coin';
import { useQuery } from '@tanstack/react-query';

export function useMarketAll() {
	const { isPending, error, data } = useQuery({
		queryKey: ['markets'],
		queryFn: getMarketAll,
	});

	return { isPending, error, data };
}
// ===================================================================================//

import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import Router from './Router';
function App() {
	const queryClient = new QueryClient({
		defaultOptions: {
			queries: {
				refetchOnWindowFocus: false,
				refetchOnMount: true,
			},
		},
	});

	return (
		<QueryClientProvider client={queryClient}>
			<Router />
		</QueryClientProvider>
	);
}

export default App;

```

### 문제 상황

- 기존 코드는 다음과 같은 문제가 있었다
    - 상태 변경 시마다 API가 불필요하게 재호출된다
    - 데이터 캐싱 전략이 명확하지 않음
    - 불필요한 네트워크 요청으로 인한 성능 저하

### 해결 방법

### staleTime

- 데이터가 fresh 한 상태로 유지되는 시간
- fresh 상태일 때는 쿼리 인스턴스가 새로 마운트되어도 재요청하지 않음
- 기본값은 0(항상 다시 요청)
- 설정 예: `staleTime: 1000 * 60` (1분)

### gcTime(garbage collection Time)

- 비활성화된 캐시 데이터가 메모리에 유지되는 시간
- 이 시간이 지나면 캐시가 가비지 컬렉션 된다. 즉 지정된 시간이 지나면 캐싱된 데이터가 사용 불가능하다
- 설정 예: `gcTime: 1000 * 60 * 5` (5분)

## 수정 코드

```jsx
import { getMarketAll } from '@/api/coin';
import { useQuery } from '@tanstack/react-query';

export function useMarketAll() {
	const { isPending, error, data } = useQuery({
		queryKey: ['markets'],
		queryFn: getMarketAll,
		staleTime: 1000 * 60, // 1분
		gcTime: 1000 * 60 * 5, // 5분
	});

	return { isPending, error, data };
}
// ===================================================================================//

import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import Router from './Router';
function App() {
	const queryClient = new QueryClient({
		defaultOptions: {
			queries: {
				refetchOnWindowFocus: false,
				refetchOnMount: false,
			},
		},
	});

	return (
		<QueryClientProvider client={queryClient}>
			<Router />
		</QueryClientProvider>
	);
}

export default App;

```

## 최적화 효과

1. **데이터 신선도 관리**
    - 1분 동안은 데이터를 fresh한 상태로 유지
    - 불필요한 API 호출 감소
    - 사용자에게 충분히 최신의 데이터 제공
2. **메모리 관리**
    - 5분 동안 캐시 데이터 유지
    - 재방문 시 빠른 데이터 로딩
    - 효율적인 메모리 사용
3. **성능 향상**
    - 네트워크 요청 최소화
    - 서버 부하 감소
    - 사용자 경험 개선