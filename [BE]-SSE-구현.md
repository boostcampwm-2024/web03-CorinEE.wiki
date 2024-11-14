https://excalidraw.com/#room=863d877783a64958c53b,tIN2_B85Yjh8pZgXQ-iq2A

![image](https://github.com/user-attachments/assets/7eba7914-3f17-4d07-a3f7-172000d1ca3c)

# upbit.controller.ts

```tsx
import { Controller, Sse, Query } from '@nestjs/common';
import { Observable, Subject } from 'rxjs';
import { SseService } from './sse.service';
import { UpbitService } from './upbit.service';
import { CoinListService } from './coin-list.service';

@Controller('upbit')
export class UpbitController {

  constructor(
    private readonly sseService: SseService,
    private readonly upbitService: UpbitService,
    private readonly coinListService: CoinListService
  ) {}

  @Sse('price-updates')
  priceUpdates(@Query('coins') coins: string[]): Observable<MessageEvent> {
    const initData = this.sseService.initPriceStream(coins, this.coinListService.coinAddNameAndUrl);
    return concat(initData, this.sseService.getPriceUpdatesStream(coins, this.coinListService.coinAddNameAndUrl));
  }
  
  // 상세페이지용
  // @Sse('price-updates-detail')
  // priceUpdatesDetail(@Query('coins') coins:string[]): Observable<MessageEvent> {
  //   this.upbitService.connectWebSocket(coins);
  //   return this.sseService.getPriceUpdatesStream();
  // }
}
```

**GET ‘/upbit/price-updates’로 SSE 이벤트를 수신할 수 있게 구성**

`UpbitController`의 `priceUpdates` 메서드는 클라이언트가 `GET /upbit/price-updates?coins=KRW_BTC,KRW_ETH`와 같은 요청을 보내면 해당 코인들의 가격 변동 정보를 실시간으로 SSE(서버 전송 이벤트) 형태로 클라이언트에게 전송하도록 구성되어 있습니다.

- `sendWebSocket()` 메서드를 호출하여, 업비트 웹소켓 서버로부터 최신 코인 정보를 실시간으로 수신합니다.
- `getPriceUpdatesStream(coins)` 메서드는 특정 코인들(`coins` 매개변수에 포함된 코인들)에 대한 가격 업데이트 정보가 있을 때마다 이벤트를 발행하여, 클라이언트는 SSE로 실시간 업데이트를 받을 수 있습니다.

이러한 구조를 통해 클라이언트는 원하는 코인의 가격 변동을 지속적으로 수신할 수 있으며, SSE를 활용하여 서버에서 발생한 데이터를 자동으로 푸시받을 수 있습니다.

# coin-ticker-websocket.service.ts

```tsx
@Injectable()
export class UpbitService implements OnModuleInit{
	private websocket: WebSocket;

	constructor(
		private readonly coinListService: CoinListService,
		private readonly sseService: SseService
	) {};

	onModuleInit() {
		this.websocket = new WebSocket(UPBIT_WEBSOCKET_URL);
		this.connectWebSocket()
	}

	connectWebSocket() {
		this.websocket.on('open', async () => {
			await this.coinListService.getCoinListFromUpbit();
			const coin_list = this.coinListService.getAllCoinList();
			console.log('WebSocket 연결 성공');
			const subscribeMessage = JSON.stringify([
				{ ticket: 'test' },
				{ type: 'ticker', codes: coin_list }, 
			]);
			this.websocket.send(subscribeMessage);
		});
		this.websocket.on('message', (data) => {
			const message = JSON.parse(data.toString());
			const temp = this.coinListService.tempCoinAddNameAndUrl(message);
			this.sseService.sendEvent(temp);
			//현재는 전부 보냅니다.
			// const coinTick: CoinTickerDto = dtoMethod(message);
			// this.sseService.sendEvent(coinTick);
		});
		this.websocket.on('close', () => {
			console.log('WebSocket 연결이 닫혔습니다. 재연결 시도 중...');
			setTimeout(() => this.connectWebSocket(), UPBIT_WEBSOCKET_CONNECTION_TIME);
		});

		this.websocket.on('error', (error) => {
			console.error('WebSocket 오류:', error);
		});
	}
	async sendWebSocket(){
		await this.coinListService.getCoinListFromUpbit();
		const coin_list = this.coinListService.getAllCoinList();
		console.log('WebSocket 연결 성공');
		const subscribeMessage = JSON.stringify([
			{ ticket: 'test' },
			{ type: 'ticker', codes: coin_list }, 
		]);
		this.websocket.send(subscribeMessage);
	}
}
```

이전 코드에서는 각 클라이언트가 SSE를 통해 가격 업데이트를 구독할 때마다 새로운 WebSocket 이벤트가 등록되는 문제가 있었습니다. 이로 인해 불필요한 WebSocket 연결 및 이벤트가 중복되어 서버 리소스가 낭비될 가능성이 있었습니다.

현재 코드는 이러한 문제를 해결하기 위해 클라이언트의 SSE 요청과 WebSocket 이벤트를 완전히 분리하였습니다. 이제 서버에서는 단일 WebSocket 연결을 유지하여 업비트의 실시간 데이터를 수신하며, 각 클라이언트는 이미 수신된 데이터를 SSE를 통해 전달받기만 합니다.

이 구조로 인해 서버에는 단일 WebSocket 이벤트만 생성되며, 클라이언트는 WebSocket에 접근하지 않고도 서버로부터 실시간 가격 정보를 효율적으로 구독할 수 있습니다.

# coin-list.service.ts

```tsx
@Injectable()
export class CoinListService{
	private coinCodeList: string[];
	private coinNameList: Map<string, string>;
	constructor(private readonly httpService: HttpService) {}

	async getCoinListFromUpbit() {
		const response = await firstValueFrom(
			this.httpService.get(UPBIT_RESTAPI_URL),
		);
		this.coinCodeList = response.data.map((coin) => coin.market);
		this.coinNameList = new Map(
			response.data.map((coin) => [coin.market, coin.korean_name]),
		);
	}
  getAllCoinList(){
    return this.coinCodeList
  }
  tempCoinAddNameAndUrl(message) {
    message.name = this.coinNameList.get(message.code);
    message.coin_img_url = this.getCoinImageURL(message.code);

    return message;
  }
	convertToTickerDTO = (message: string) => {
		const data = JSON.parse(message);
    return {
      name: this.coinNameList.get(data.code),
      code: data.code,
      coin_img_url: this.getCoinImageURL(data.code),
      signed_change_price: data.signed_change_price,
      opening_price: data.opening_price,
      signed_change_rate: data.signed_change_rate,
      trade_price: data.trade_price,
    }
	}

	private getCoinImageURL(code: string) {
		const logoName = code.split('-')[1];
		return `${UPBIT_IMAGE_URL}${logoName}.png`;
	}
}
```

이 코드는 CoinListService 클래스입니다. CoinListService는 업비트 API로부터 최신 코인 정보를 요청하여 서버에 저장하고, 필요한 코인 데이터를 클라이언트에게 전달할 수 있도록 DTO 형식으로 가공하는 역할을 합니다.

- **getCoinListFromUpbit 메서드**: 업비트 API(UPBIT_RESTAPI_URL)에 HTTP 요청을 보내 최신 코인 목록과 이름 데이터를 가져옵니다. coinCodeList에는 코인 코드 리스트가, coinNameList에는 코인 코드와 한글 이름이 Map 형태로 저장됩니다.
- **getAllCoinList 메서드**: 저장된 coinCodeList를 반환하여, 필요한 곳에서 모든 코인 코드를 참조할 수 있도록 합니다.
- **tempCoinAddNameAndUrl 메서드**: WebSocket 메시지를 통해 수신한 코인 데이터에 한글 이름과 이미지 URL을 추가하여 반환합니다. 이는 실시간 데이터를 클라이언트에게 전달하기 전에 사용됩니다.
- **convertToTickerDTO 메서드**: 클라이언트에 전송할 데이터를 DTO 형식으로 변환하는 역할을 합니다. WebSocket 메시지에서 파싱한 데이터를 지정된 DTO 형식에 맞춰 필요한 필드를 담아 가공하여 반환합니다.
- **getCoinImageURL 메서드**: 주어진 코인 코드에 맞는 이미지 URL을 생성하여, 클라이언트에서 각 코인 이미지에 쉽게 접근할 수 있도록 합니다.

이 구조를 통해 CoinListService는 서버가 클라이언트에 최신 코인 정보를 효율적으로 제공할 수 있도록 데이터의 수집과 가공을 담당합니다.

# sse.service.ts

```tsx
@Injectable()
export class SseService implements OnModuleDestroy{
	private eventStream$ = new Subject<any>();
	private destroy$ = new Subject<void>();

	sendEvent(data: any) {
		this.eventStream$.next(data);
	}

	getPriceUpdatesStream(coins, dto:Function): Observable<MessageEvent> {
		return this.eventStream$.asObservable().pipe(
			takeUntil(this.destroy$),
			filter((data)=>coins.includes(data.code)),
			map((data) => {
				return new MessageEvent('price-update', {
					data: JSON.stringify(data),
				}) as MessageEvent;
			}),
		);
	}
	
	onModuleDestroy() {
		this.destroy$.next();
	}
}

```

이 코드는 SseService 클래스입니다. SseService는 서버에서 실시간으로 발생하는 데이터를 클라이언트에게 전송하는 역할을 합니다. 주로 Subject와 Observable을 활용하여 서버에서 이벤트가 발생할 때마다 클라이언트에게 이벤트를 보내는 구조입니다.

- **eventStream$**:
    - Subject<any> 타입으로, 서버에서 발생하는 데이터를 담고 방출하는 역할을 합니다.
    - 코인 가격 업데이트와 같은 실시간 이벤트를 SSE를 통해 클라이언트로 전송하기 위해 사용됩니다.
- **destroy$**:
    - Subject<void> 타입으로, 스트림 구독의 종료 시점을 제어하는 역할을 합니다.
    - takeUntil(this.destroy$)를 통해 Observable을 자동으로 종료할 수 있으며, 서버가 종료되거나 특정 이벤트가 발생했을 때 destroy$가 방출되면 관련 스트림 구독이 모두 종료됩니다.
- **sendEvent(data: any)**:
    - 외부에서 데이터를 받아와 eventStream$에 next(data)를 호출하여 방출하는 메서드입니다.
    - eventStream$을 구독 중인 모든 클라이언트는 sendEvent가 호출될 때마다 데이터 업데이트를 수신합니다.
- **getPriceUpdatesStream(coins, dto: Function)**:
    - Observable<MessageEvent>를 반환하는 메서드로, 클라이언트가 이 스트림을 구독하면 실시간 데이터(eventStream$)를 SSE 방식으로 받을 수 있습니다.
    - filter((data) => coins.includes(data.code))는 특정 코인 목록에 포함된 코드만 필터링하여, 클라이언트가 요청한 코인만 이벤트를 수신하게 합니다.
    - map((data) => new MessageEvent(...))는 수신된 데이터를 MessageEvent 형식으로 변환합니다. SSE는 MessageEvent 타입을 사용하여 이벤트를 전달하므로 클라이언트가 'price-update' 이벤트로 실시간 데이터를 구분할 수 있습니다.
    - takeUntil(this.destroy$)는 destroy$가 방출될 때 해당 스트림 구독을 종료시킵니다.
- **클라이언트 구독 종료 방식**:
    - takeUntil(this.destroy$)로 관리되며, onModuleDestroy에서 destroy$.next()가 호출될 때 모든 구독이 종료됩니다. 이는 메모리 누수를 방지하는 중요한 방법입니다.

이 구조를 통해 SseService는 클라이언트에게 요청받은 코인 데이터만 필터링하여 전송하고, 서버 종료 시 모든 구독을 안전하게 종료하여 리소스 누수를 방지할 수 있습니다.

## 단계별 데이터 전송 과정

- **클라이언트가 SSE 엔드포인트에 요청**
    - 클라이언트는 `price-updates`와 같은 SSE 엔드포인트에 연결 요청을 보냅니다.
    - 예시: `http://corinee/upbit/price-updates?coins=BTC,ETH`
- **서버에서 SSE 스트림 생성 (`@Sse` 데코레이터)**
    - `UpbitController`의 `priceUpdates` 메서드는 `@Sse('price-updates')` 데코레이터를 사용하여 SSE 스트림을 생성합니다.
    - `getPriceUpdatesStream` 메서드를 호출하여 `SseService`에서 `coinTickerStream$` 스트림을 구독합니다.
- **`coinTickerStream$` 스트림이 데이터를 기다림**
    - `coinTickerStream$` 스트림은 `Subject`로 정의되어 있어, `next(data)`가 호출될 때까지 대기합니다.
    - `getPriceUpdatesStream`은 `filter`, `map`, `takeUntil` 연산자를 통해 데이터를 처리하고 필터링할 준비를 합니다.
- **새 데이터 발생 (`coinTickerData` 메서드)**
    - 코인의 가격이나 상태가 변경되면 `coinTickerData(data)` 메서드가 호출됩니다.
    - 이 메서드는 `this.coinTickerStream$.next(data);`를 실행하여 `coinTickerStream$`에 새 데이터를 전달합니다.
- **데이터 처리 (`pipe` 연산자)**
    - `next(data)`로 들어온 데이터는 `pipe`에서 정의한 연산자를 거치며 처리됩니다:
        - `takeUntil(this.coinTickerdestroy$)`: `coinTickerdestroy$`가 활성화되기 전까지 스트림을 유지합니다.
        - `filter((data) => coins.includes(data.code))`: 요청한 코인(`coins` 배열)에 해당하는 데이터만 통과합니다.
        - `map((data) => new MessageEvent(...))`: 데이터를 `dto` 형식으로 변환한 뒤 `MessageEvent`로 감싸서 SSE 형식으로 변환합니다.
- **클라이언트에게 데이터 전송**
    - 최종적으로 `MessageEvent`로 변환된 데이터가 클라이언트의 SSE 연결을 통해 전송됩니다.
    - 클라이언트는 `EventSource` 객체를 통해 서버에서 오는 데이터를 실시간으로 수신합니다.