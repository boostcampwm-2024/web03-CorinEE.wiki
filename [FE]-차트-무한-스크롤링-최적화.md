```tsx
export const handleScroll = (
	fetchNextPage: () => Promise<unknown>,
	options = { threshold: 40 },
) => {
	return async (logicalRange: LogicalRange | null) => {
		if (!logicalRange || logicalRange.from >= options.threshold) return;
		if (logicalRange.from < options.threshold) {
			await fetchNextPage();
		}
	};
};

```

- 현재 스크롤 이벤트는 차트의  마지막 부분을 계산하여 캔들의 마지막 부분과 가까워 지면 데이터를 추가적으로 요청한다
- 현재 드래그 동작 중에 조건을 만족하는 모든 순간마다 fetch 요청이 발생하기에 요청의 중복이 매우 심함

## 동작결과


https://github.com/user-attachments/assets/44094109-2e82-4909-9cff-b0a894014081


![image](https://github.com/user-attachments/assets/81addda8-6905-42e4-aeec-8e195766c360)

- 실제 위의 결과처럼 드레깅 시 너무 많은 중복 요청이 발생하여 upbit 에서 429 에러로 막은 모습
- 위 문제를 해결하기 위해 디바운싱(debouncing) or 쓰로틀링(throttling) 기술을 활용해보기로 결정

## 디바운싱

<aside>
💡

연이어 호출되는 함수들 중 마지막 함수만 호출하도록 하는 것

</aside>

- 연속된 함수 호출을 하나의 호출로 그룹화 하는 기술
- 마지막 호출 후 일정 시간이 지난 후에만 함수를 실행한다.
- 현재 차트를 왼쪽으로 일정 위치 이상 드래깅 시 사용자가 드래깅을 할 때 마다  API 요청을 하게 된다
- 즉 서버에 너무 많은 HTTP 요청이 들어가기 때문에 위와 같이 429 에러 발생

```tsx
export const handleScroll = (
   fetchNextPage: () => Promise<unknown>,
   options = { threshold: 40, delay: 300 }
) => {
   return debounce(
       async (logicalRange: LogicalRange | null) => {
           if (!logicalRange || logicalRange.from >= options.threshold) return;
           if (logicalRange.from < options.threshold) {
               await fetchNextPage();
           }
       },
       options.delay,
       { leading: true }
   );
};
```

- 기존 코드는 스크롤할 때마다 실행되었다(100번 스크롤 = 100번 API 호출)
- 개선된 코드는 마지막 스크롤 후 delay 만큼 기다린 후 실행된다
- 즉 API 호출 횟수가 감소된다

```
// 예: 차트를 빠르게 스크롤하는 경우

// 원본
1초 동안 스크롤 시:
- 60 FPS = 60번의 이벤트 발생
- 60번의 fetchNextPage 호출 가능
- 서버에 60번의 요청 발생 가능
- 네트워크 대역폭 낭비
- 서버 리소스 낭비
- UI 성능 저하

// 개선
1초 동안 스크롤 시:
- 60 FPS = 60번의 이벤트 발생
- 1번의 fetchNextPage 호출 (디바운스)
- 서버에 1번의 요청만 발생
- 네트워크 대역폭 절약
- 서버 리소스 절약
- 부드러운 UI 경험
```

### 개선 결과


https://github.com/user-attachments/assets/5f423c62-952c-4a27-bed7-a3d7709774d5


## 쓰로틀링

<aside>
💡

일정 시간 동안 이벤트 핸들러를 한 번만 실행하도록 제어하는 것

</aside>

- 함수의 호출 빈도를 일정 시간 간격으로 제한하는 기술
- 지정된 시간 동안 최대 1번만 실행되도록 보장

```tsx

export const handleScroll = (
	fetchNextPage: () => Promise<unknown>,
	options = { threshold: 40 },
) => {
	return async (logicalRange: LogicalRange | null) => {
		if (!logicalRange || logicalRange.from >= options.threshold) return;
		if (logicalRange.from < options.threshold) {
			await fetchNextPage();
		}
	};
};

```

```
// 기존 시나리오
// 1초 동안 빠르게 스크롤 할 경우
1ms: logicalRange.from = 39 -> fetchNextPage 호출
50ms: logicalRange.from = 38 -> fetchNextPage 호출
100ms: logicalRange.from = 37 -> fetchNextPage 호출
150ms: logicalRange.from = 36 -> fetchNextPage 호출
// ... 계속해서 호출될 수 있음

// 쓰로틀링 적용
0ms: 스크롤 시작 -> 무시
100ms: 스크롤 -> 무시
200ms: 스크롤 -> 무시
500ms: 스크롤 -> 실행 ⭐ (첫 실행이 delay 후에 발생)
1000ms: 스크롤 -> 실행
```

- 쓰로틀링은 위의 동작 시나리오와 같이 작동하며 연속으로 발생하는 이벤트의 처리를 제어하고, 성능 향상을 도모할 수 있다.

### 동작 결과

https://github.com/user-attachments/assets/5db5e94f-362e-4c82-ac99-b5506f7297ed

## 디바운싱 vs  쓰로틀링

### 디바운싱

- 연속된 이벤트의 마지막 호출만 실행
- 이벤트가 멈춘 후 지정된 시간이 지나면 실행
- 중간 이벤트는 모두 무시

**장점**

- API 호출 최소화
- 마지막 상태만 처리
- 불필요한 중간 처리 방지

### 쓰로틀링

- 일정 시간 간격으로 실행 보장
- 중간 이벤트들도 일정 간격으로 처리
- 연속적인 피드백 제공

**장점**

- 일정한 실행 간격 보장
- 실시간 피드백 가능
- 예측 가능한 동작

```
// 디바운싱 시나리오 (delay: 500ms)
시간    | 이벤트        | 동작          | 데이터 호출
0ms     | 드래그 시작   | 타이머 시작    | ❌ (무시)
100ms   | 드래그 중     | 타이머 리셋    | ❌ (무시)
200ms   | 드래그 중     | 타이머 리셋    | ❌ (무시)
300ms   | 드래그 중     | 타이머 리셋    | ❌ (무시)
400ms   | 드래그 중     | 타이머 리셋    | ❌ (무시)
800ms   | 드래그 끝     | 타이머 시작    | ❌ (무시)
1300ms  | 대기         | 타이머 완료    | ✅ (실행)

// 쓰로틀링 시나리오 (delay: 500ms)
시간    | 이벤트        | 동작          | 데이터 호출
0ms     | 드래그 시작   | 실행 대기     | ❌ (무시)
100ms   | 드래그 중     | 실행 대기     | ❌ (무시)
500ms   | 드래그 중     | 첫 실행      | ✅ (실행)
600ms   | 드래그 중     | 실행 대기     | ❌ (무시)
1000ms  | 드래그 중     | 두번째 실행   | ✅ (실행)
1100ms  | 드래그 중     | 실행 대기     | ❌ (무시)
1500ms  | 드래그 끝     | 세번째 실행   | ✅ (실행)
```

## 쓰로틀링 선택

- 차트 무한 스크롤은 디바운싱 방식보다는 쓰로틀링 방식이 어울리다고 판단했음

### 사용자 경험 비교

**디바운싱**

- 드래그가 완전히 멈출 때까지 업데이트 없음
- 갑작스러운 변화로 인한 불편한 UX
- 사용자가 언제 업데이트될지 예측하기 어려움

**쓰로틀링**

- 드래그하는 동안 일정 간격으로 데이터 업데이트
- 드래그 시 끊기지 않고 부드러운 시각적 피드백
- 예측 가능한 동작

**사용자 경험 비교**

```
// 디바운싱의 경우
사용자: "차트를 드래그하고 있는데..."
├─ 드래그 중: 아무 반응 없음
├─ 드래그 중: 아무 반응 없음
├─ 드래그 중: 아무 반응 없음
└─ 드래그 끝: "잠시 후... 데이터 로딩!"

// 쓰로틀링의 경우
사용자: "차트를 드래그하고 있는데..."
├─ 0.5초: "새로운 데이터 로딩!"
├─ 1.0초: "새로운 데이터 로딩!"
├─ 1.5초: "새로운 데이터 로딩!"
└─ 드래그 끝: "마지막 데이터까지 확인 완료!"
```