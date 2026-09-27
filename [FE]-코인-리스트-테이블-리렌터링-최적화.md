## 🛠 문제 분석

현재 코인 리스트에 어떤 문제점이 있는지 살펴보자.

<img width="1178" height="873" alt="image" src="https://github.com/user-attachments/assets/82c0334a-7d41-4ee1-a0e4-1636d44f393e" />


현재 코인 리스트는 서버로부터 SSE 데이터를 끊임 없이 전달 받으며 화면에 렌더링한다.

**이때, 가격이 변한 코인 행(row)뿐만 아니라 가격이 변하지 않은 코인 행까지 리렌더링 되는**

**문제가 발생했다. 참고로 현재 구조 상 코인 행(row)은 하나하나의 Coin 컴포넌트로 되어 있다.**

게다가, 하단에 페이지네이션 버튼 컴포넌트인 **`ScrollPageButton 컴포넌트`**와  부모인 

**`CoinList 컴포넌트`**까지 리렌더링 되고 있다.

원인를 분석하고자 현재 컴포넌트 구조를 도식화 해보자.

```tsx
<CoinView>
	<CointList> // 현재 여기서 SSE 데이터를 가져옴
		<Coin/> // props로 CoinList에서 받아온 SSE 데이터를 전달 받아 사용
		<ScrollPageButton/>
	</CointList>
</CoinView>
```

CoinList 컴포넌트를 좀 더 들여다 보면 다음과 같다.

<img width="703" height="872" alt="image" src="https://github.com/user-attachments/assets/a0774124-f707-42a7-b630-3f9f30be89b0" />


문제가 발생했던 이유는 간단하다.

CoinList 내부 sseData는 useSSETicker 훅을 통해 실시간으로 받아온 데이터이다.

**즉, 컴포넌트 내부의 상태이므로 상태가 실시간으로 변경되니 CoinList 컴포넌트가 리렌더링** 

**되었던 것이다.** **또한, 당연하게도 Coin, ScrollPageButton 컴포넌트 역시 자식 컴포넌트이므로**

**리렌더링 되었던 것이다.**

백문이불어일견 실제로 리렌더링이 일어나는지 **CoinList**, **Coin**, **ScrollpageButton** 컴포넌트에

각각 **`console.log`** 를 넣어보자.

1️⃣ 먼저, **`CoinList`** 컴포넌트를 확인하자

```tsx
function CoinList({ markets, activeCategory }: CoinListProps) {
	// 생략
	**console.log('CoinList 리렌더링 !!')**
	return (
		// 생략
	);
}

export default CoinList;
```

<img width="1920" height="879" alt="image" src="https://github.com/user-attachments/assets/e3ae73e2-7155-476e-bf94-fbcc9919a96b" />


**`ConList`** 컴포넌트가 미친 듯이 리렌더링 되는 것을 확인할 수 있다.

2️⃣ 이번에는 **`Coin`** 컴포넌트가 리렌더링 되는지 확인해보자.

```tsx
function Coin({ formatters, market, sseData, isInterest }: CoinProps) {
	// 생략
	**console.log(`Coin(${market.korean_name}) 리렌더링 !!`)**
	return (
		// 생략
	);
}

export default Coin;
```

<img width="1007" height="870" alt="image" src="https://github.com/user-attachments/assets/1c857a77-1936-4153-ae65-625e57c66dc0" />


현재 페이지 내 리스트에 있는 모든 **`Coin`** 컴포넌트가 미친 듯이 리렌더링 되는 것을 확인할 수 있다. 

3️⃣ 마지막으로 **`ScrollPageButton`**컴포넌트도 리렌더링 되는지 확인해보자.

```tsx
function ScrollPageButton({
	pageNumber,
	handleScrollPage,
	currentScrollPage,
}: ScrollPageButtonProps) {
	// 생략
	**console.log(`${pageNumber}번 ScrollPageButton 컴포넌트 리렌더링 !!`)**
	return (
	// 생략
	);
}

export default ScrollPageButton;

```

<img width="1751" height="866" alt="image" src="https://github.com/user-attachments/assets/cfa8a9ab-e818-435f-8aa5-b24aed20de0e" />


각 페이지 버튼마다 미친 듯이 리렌더링 되는 것을 확인할 수 있다.

**즉, 실시간으로 변하는 sseData에 의해 CoinList, Coin, ScrollpageButton 세 컴포넌트는**

**매 초마다 불필요하게 잦은 렌더링이 발생하고 있어 성능상 매우 비효율적임을 알 수 있다.**

React Profiler 도구를 이용해서 한번 확인하자.

<img width="732" height="877" alt="image" src="https://github.com/user-attachments/assets/1d1469c8-4271-4c5e-9215-a0317544acfb" />


**`플레임 차트`**를 보면 **`CoinList`**와 그 하위 컴포넌트들이 렌더링 되는 것을 확인할 수 있다.

심지어, **`Rendered at`** 을 보면 **`CoinList`**컴포넌트가 미친 듯이 리렌더링고 있는 것까지 볼 수 있다.

## 🚀 문제 해결

두 가지 해결 방법이 떠올랐다.

1️⃣ **첫 번째 방법은, sseData를 CoinList가 아닌 Coin 컴포넌트에서 받는 것이다.**

**그러나, 위의 방법은 각 코인마다 SSE 데이터를 받기 위해 HTTP 스트림 연결을 해야 되므로** 

**비효율적이다.**

예컨대, **비트코인 컴포넌트**와, **이더리움 컴포넌트** 모두 sseData를 받기 위해 서버와 **`HTTP 스트림`**

연결을 해야 한다. 한 페이지에 10개의 코인이 있으므로 10개의 독립적인 네트워크 연결을 해야 되는

것이다.  

2️⃣ **두 번째 방법은, sseData를 전역 상태로 관리하고 Coin 컴포넌트는 자신이 필요한 데이터만 구독하는 것이다.**

**`zustand`**의 **`selector`** 기능을 이용한다면 전역 상태에서 필요한 데이터만 쉽게 구독하는 로직을 

구현할 수 있기에, 두 번째 방법으로 문제 해결을 접근했다.

예를 들면, 전역 상태로 모든 코인의 데이터를 관리한다. 

<aside>
💡

참고로, 현재 프로젝트에서 서버로부터 전달 받는 **`sseData`** 는 모든 코인 데이터에 대한

정보를 담고 있다. 

</aside>

**그리고 각 Coin 컴포넌트는 자신의 market (비트코인, 이더리움 등) 에 맞는 데이터만 전역 상태에서**

**선택적으로 가져오는 것이다.**

이제 해결 과정을 살펴보자.

먼저, **`zustand`**를 사용해 **`ssetStore`**를 만들어준다.

```tsx
import { SSEDataType } from '@/types/ticker';
import { create } from 'zustand';

interface SSEState {
	sseData: SSEDataType;
	updateSSEData: (data: SSEDataType) => void; 
}

**export const useSSEStore = create<SSEState>((set) => ({
	sseData: {}, // 초기에는 빈 객체
	updateSSEData: (data) => set({ sseData: data }), // sseData 업데이트 함수
}));**
```

그리고, 다음과 같이 Provider 컴포넌트를 만든다.

```tsx
import { useSSETicker } from '@/hooks/SSE/useSSETicker';
import { useSSEStore } from '@/store/sseStore';
import { MarketData } from '@/types/market';
import { useEffect } from 'react';

**function SSEProvider({
	children,
	markets,
}: {
	children: React.ReactNode;
	markets: MarketData[];
}) {
	const {updateSSEData} = useSSEStore(); //updateSSEData 함수를 가져오고
	const { sseData } = useSSETicker(markets); //sseData를 훅을 통해 가져오고

	useEffect(() => {
		if (sseData) //sseData가 null일 수도 있으므로
		updateSSEData(sseData); //updateSSEData 함수를 통해 전역상태 sseData로 업데이트
	}, [sseData]);

	return children;
}**

export default SSEProvider;
```

**`SSEProvider`** 컴포넌트는 view와 관련 없이 비즈니스 로직을 처리하는 컴포넌트이다.

그리고 컴포넌트 계층 구조를 다음과 같이 한다.

```tsx
<CoinView>
	<SSEProvider> // 여기서 SSEData를 가져옴
		<CointList> 
			<Coin/>
			<ScrollPageButton/>
		</CointList>
	<SSEProvider/>
</CoinView>
```

여기서 한 가지 든 의문은 SSEProvider 에서 sseData 상태 관리를 하는데, 그렇다면 이전과

마찬가지로 sseData가 변하면 상태가 변한 것이니 그의 자식 컴포넌트인 **CoinList**, **Coin,** 

**ScriollPageButton** 컴포넌트도 리렌더링 되는 것이 아닌가이다. 

**결론은 그렇지 않다.** 이는 **`zustand`**의 동작 방식과 연관이 있다. 

**`zustand`**는 상태 관리를 쉽게 하도록 도와주지만, React의 렌더링 최적화를 위해 **`구독`**방식으로

동작한다. **즉, 자식 컴포넌트가 해당 상태를 구독하지 않으면 리렌더링 되지 않는 것이다.**

**따라서, CoinList 와 ScrollPageButton 컴포넌트는 sseStore를 구독하지 않을 것이므로 리렌더링이**

**이제 발생하지 않는다.** 

참고로, Recoil, Redux 라이브러리 역시 이러한 구독 시스템을 이용한다.

다시 돌아와서, 계층 구조를 위와 같이 하고 CoinList 내의 sseData를 받아오는 useSSETicker 훅을

삭제하였다. 그리고 **`Coin`** 컴포넌트에서 **`sseStore`**를 구독하고 **`seletor`**를 이용하여 **`sseData`** 중

자신의 **`market`** 정보만 받아오도록 하였다.

```tsx
function Coin({ formatters, market, isInterest }: CoinProps) {

	**const coinInfo = useSSEStore((state) => state.sseData[market.market]);**
	// 생략

	return (
	// 생략
	);
}
```

## 🛸 결과

<img width="1520" height="870" alt="image" src="https://github.com/user-attachments/assets/56834484-5c1c-46a3-8be7-b8c153bad8e7" />


**이전과 달리 모든 코인이 아니라, 변화가 일어난 코인만 리렌더링 되는 것을 확인할 수 있다.**

시세 변화가 빨라서 그렇지 확실히 가격이 변화한 Coin 컴포넌트만 리렌더링 된다.

좀 더 차이를 보고자, 코인의 갯수가 4개밖에 없는 마지막 페이지에서 확인해보자.

이번에는 개선 전과 후, 두 결과를 첨부하여 명확히 비교해보겠다.

**✅ 개선 전** 

<img width="1450" height="868" alt="image" src="https://github.com/user-attachments/assets/508cbb18-2a53-47e5-b39d-4be2de894a42" />


**✅ 개선 후**

<img width="1450" height="868" alt="image" src="https://github.com/user-attachments/assets/32166f25-aca8-402c-b9e7-a97741576dbb" />


확실히 개선 전과 후가 달라진 것을 확인할 수 있다.

이번에는 profiler로 확인해보자.

<img width="890" height="775" alt="image" src="https://github.com/user-attachments/assets/94a6205a-bba7-4e5d-b108-d6cc38dd1f86" />



이제 **`CoinList`**와 그 하위 컴포넌트들이 리렌더링 되지 않는 것을 알 수 있다.

물론 Rendered at 을 통해 자세히 들어가면 순간 순간마다 가격이 변화한 Coin 컴포넌트는 리렌더링

되는 것을 볼 수 있다. 하지만, **여기서 중요한 점은 이제 CoinList, ScrollPageButton 컴포넌트는** 

**리렌더링 되지 않고, 가격이 변화한 Coin 컴포넌트만 리렌더링 된다는 것이다.**

참고로 **`SSEProvider`** 컴포넌트는 sseData 를 받아오는 컴포넌트이므로 데이터를 받아오는 

순간 순간 마다 미친 듯이 리렌더링 된다. 

**그러나, view 와 직접적으로 관련이 없으므로 DOM 조작을 하지 않기에 이전처럼 View와 비즈니스** 

**로직이 분리가 안됐을 때와 달리 성능상 크게 영향을 끼치지 않는다.**

이제 개선 전과 개선 후의 **`Performance`**를 비교해보자.

✅ **개선 전**

<img width="890" height="775" alt="image" src="https://github.com/user-attachments/assets/dbf33dd7-b3cc-4a40-afb0-226bc509d0b1" />


상단 노란색 CPU 사용량 차트를 보면 CPU 사용률이 지속적으로 컸다 작았다를 반복하는 것을 

볼 수 있다. 또한, 스크립트 실행 시간은 총 2212ms 인 것도 볼 수 있다.

✅ **개선 후**

<img width="1159" height="820" alt="image" src="https://github.com/user-attachments/assets/92e7dc53-59fc-4953-a569-09a463ee1d77" />


개선 전과 상단의 CPU 사용량 차트를 비교하면 엄청난 성능 개선이 된 것을 확인할 수 있다.

또한, 스크립트 실행시간은 474ms로 **`약 78.6% 감소`** (1738ms 단축)의 성능 개선을 이루었다.