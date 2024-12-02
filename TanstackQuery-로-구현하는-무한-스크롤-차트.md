# TanstackQuery 로 구현하는 무한 스크롤 차트

![chrome_uGKTpH4c2z](https://github.com/user-attachments/assets/fe12d8af-e007-455f-8312-8043f09c9ff4)

- Tanstack Query의 `useSuspenseInfiniteQuery` 를 활용하여 업비트 API 기반의 무한 스크롤 차트를 구현해볼 것이다
    - 서버 차트의 api가 존재하지만 upbit 의 차트 api 와 정확히 일치하기에 편의상 업비트 API로 칭합니다.
- 기존의 차트는 가장 최신 날짜 기준으로 200개의 캔들 데이터만 가져오기에 사용자는 과거의 차트를 볼 수 없었음
- 이에 따라 사용자 경험을 개선하기 위해 무한 스크롤을 도입하기로 결정

## `useSuspenseInfiniteQuery`
`useSuspenseInfiniteQuery` 는 무한 스크롤과 같은 페이지네이션 기능을 `Suspense` 와 함께 구현할 수 있게 해주는 강력한 훅이다


### 기존 `useInfiniteQuery` 와의 차이점

`Suspense`**통합**

- 로딩 상태를 React의 `Suspense` 를 통해 선언적으로 처리할 수 있다
- 별도의 로딩 상태 관리가 빌요 없다

**에러처리**

- `ErrorBoundary` 와 함께 사용하여 선언적으로 에러 처리가 가능하다
- try-catch 없이 깔끔하게 에러를 핸들링 할 수 있다.

## `useSuspenseInfiniteQuery` 반환 값

**fetchNextPage**

- 다음 페이지를 요청할 때 사용되는 메서드

**hasNextPage**

- 다음 페이지가 있는지 판별하는 boolean 값

## 업비트 차트 api 분석

- 우선 무한 스크롤 구현에 앞서, 업비트의 캔들 차트 api를 분석해 볼 것이다.

### API 엔드포인트

```tsx
GET https://api.upbit.com/v1/candles/{timeunit}
```

- 지원하는 timeunit은 minutes, days, weeks, months 가 존재한다

### 주요 파라미터

```tsx
interface CandleParams {
    market: string;        // 마켓 코드 (ex: KRW-BTC)
    to?: string;          // 마지막 캔들 시각 (UTC)
    count?: number;       // 캔들 개수 (최대 200개)
}
```

- 여기서 무한 스크롤울 구현하기 위해 우리가 주목해야 할 파라미터는 `to`  파라미터이다.
- `to`  파라미터는 특정 시점을 기준으로 이전의 캔들 데이터를 가져오게 된다
    - 예: `to=2024-01-01T00:00:00Z`로 요청하면 이 시점 이전의 캔들 데이터를 반환
- 여기서 알 수 있는 점은 **무한 스크롤을 요청하기 위해서는 현재 페이지의 가장 마지막 캔들의 시각을 다음 요청의 `to` 로 사용해야 한다**

## 무한 스크롤 구현 전체 코드

```tsx

export function usePeriodChart(
	market: string,
	period: CandlePeriod,
	minute?: number,
) {
	const { data, fetchNextPage, hasNextPage, refetch } =
		useSuspenseInfiniteQuery<
			Candle[],
			Error,
			InfiniteCandle,
			[string, string, CandlePeriod, number?],
			string | undefined
		>({
			queryKey: ['candles', market, period, minute],
			queryFn: ({ pageParam }) => {
				return getCandleByPeriod(market, period, pageParam, minute);
			},
			getNextPageParam: (lastPage) => {
				if (lastPage.length === 0) return undefined;
				const oldestCandle = lastPage[lastPage.length - 1];
				return oldestCandle?.candle_date_time_utc;
			},
			initialPageParam: undefined,
			select: (data) => ({
				candles: data.pages.flat(),
				hasNextPage: data.pages[data.pages.length - 1]?.length === 200,
			}),
			refetchInterval: getPeriodMs(period, minute),
		});

	return {
		refetch,
		data,
		fetchNextPage,
		hasNextPage,
	};
}

```

### 다음 페이지 파라미터 설정 `getNextPageParam`

```tsx
getNextPageParam: (lastPage) => {
    if (lastPage.length === 0) return undefined;
    const oldestCandle = lastPage[lastPage.length - 1];
    return oldestCandle?.candle_date_time_utc;
}
```

- 다음 페이지 파라미터를 설정하는 코드이다.
- 위에 업비트 api의 분석 결과로 마지막 캔들의 시각을 다음 요청의 `to` 파라미터로 사용한다
- 만약 다음 페이지가 빈 페이지라면 undefined를 반환해서 추가 로드를 중단한다

### 데이터 변환 `select`

```tsx
select: (data) => ({
    candles: data.pages.flat(),  // 모든 페이지 배열을 하나로 합침
    hasNextPage: data.pages[data.pages.length - 1]?.length === 200 // 마지막 페이지가 200개면 더 있다고 판단
})
```

- 업비트 api 에서 따로 다음 페이지의 데이터가 존재하는지 파악하는 값을 제공해주지 않기에 마지막 페이지 길이로 추가 데이터 존재 여부를 판단하기로 했다.

## 실제 사용

```tsx
export const handleScroll = (
	fetchNextPage: () => Promise<unknown>,
	options = { threshold: 45, delay: 300 },
) => {
	return throttle(
		async (logicalRange: LogicalRange | null) => {
			if (!logicalRange || logicalRange.from >= options.threshold) return;
			if (logicalRange.from < options.threshold) {
				await fetchNextPage();
			}
		},
		options.delay,
		{ leading: true },
	);
};

```

- 위 코드는 차트의 스크롤 이벤트에 달린 함수로 무한 스크롤을 직접 사용하는 코드이다.
- 차트의 시작 부분에 가까워질 때 추가 데이터를 로드하는 로직으로 실제 구현한  무한스크롤의 커스텀 훅을 사용하고 있는 모습이다