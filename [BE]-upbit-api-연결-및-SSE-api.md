# Nest에서 Upbit api 받아오기

## Upbit module 생성

### upbit.service

```tsx
import { Injectable, OnModuleInit } from '@nestjs/common';
import { Subject } from 'rxjs';
import * as WebSocket from 'ws';

@Injectable()
export class UpbitService implements OnModuleInit {
	private ws: WebSocket;
  private priceUpdates$: Subject<any> = new Subject(); // SSE로 전달할 스트림 생성

	onModuleInit() {
		this.connectWebSocket();
	}

	private connectWebSocket() {
		this.ws = new WebSocket('wss://api.upbit.com/websocket/v1');

		this.ws.on('open', () => {
			console.log('WebSocket 연결 성공');
			// 구독할 마켓 설정
			const subscribeMessage = JSON.stringify([
				{ ticket: 'test' },
				{ type: 'ticker', codes: ['KRW-BTC', 'KRW-ETH'] }, // 원하는 코인 추가
			]);
			this.ws.send(subscribeMessage);
		});

		this.ws.on('message', (data) => {
			const message = JSON.parse(data.toString());
      this.priceUpdates$.next(message); // SSE로 전달하기 위해 데이터 방출
		});

		this.ws.on('close', () => {
			console.log('WebSocket 연결이 닫혔습니다. 재연결 시도 중...');
			setTimeout(() => this.connectWebSocket(), 3000); // 재연결 로직
		});

		this.ws.on('error', (error) => {
			console.error('WebSocket 오류:', error);
		});
	}
  // SSE 컨트롤러가 사용할 데이터 스트림을 반환
  getPriceUpdatesStream() {
    return this.priceUpdates$.asObservable();
  }
}

```

- **`OnModuleInit` 인터페이스 구현**:
    - `NestJS`에서 `OnModuleInit` 인터페이스를 구현하면, 이 서비스가 모듈에 로드될 때 `onModuleInit` 메서드가 자동으로 실행됩니다.
    - 여기서 `connectWebSocket` 메서드를 호출하여 WebSocket 연결을 초기화합니다.
- **WebSocket 초기화 (`connectWebSocket` 메서드)**:
    - `connectWebSocket` 메서드에서 업비트 API의 WebSocket 엔드포인트에 연결을 시도합니다 (`wss://api.upbit.com/websocket/v1`).
    - WebSocket 연결이 성공하면 `open` 이벤트 핸들러에서 구독 메시지를 보내고, 특정 마켓(`KRW-BTC`, `KRW-ETH`)의 실시간 시세 데이터를 구독합니다.
- **WebSocket 메시지 수신 (`on('message')` 핸들러)**:
    - WebSocket 연결을 통해 데이터가 전송될 때마다 `message` 이벤트가 발생합니다.
    - `data.toString()`을 사용하여 수신된 데이터가 문자열로 변환되고, `JSON.parse`를 통해 JSON 형식으로 파싱됩니다.
    - 이 파싱된 메시지를 `this.priceUpdates$`의 `next` 메서드를 사용해 방출합니다. 이렇게 방출된 데이터는 `getPriceUpdatesStream` 메서드를 통해 `Observable` 형태로 SSE 컨트롤러에 전달됩니다.
- **연결 끊김 시 자동 재연결**:
    - WebSocket 연결이 끊길 때 `close` 이벤트가 발생하고, 이를 처리하여 3초 후 `connectWebSocket` 메서드를 다시 호출하여 재연결을 시도합니다.
    - 이 로직을 통해 업비트 WebSocket 연결이 유지될 수 있도록 합니다.
- **에러 처리 (`on('error')` 핸들러)**:
    - WebSocket 연결 도중 에러가 발생하면 `error` 이벤트가 발생하고, 콘솔에 에러 내용을 출력하여 문제를 파악할 수 있게 합니다.
- **SSE 데이터 스트림 (`getPriceUpdatesStream` 메서드)**:
    - `getPriceUpdatesStream` 메서드는 `priceUpdates$`를 `Observable` 형태로 반환하여, SSE 컨트롤러가 이 데이터 스트림을 통해 클라이언트에게 실시간 데이터를 전송할 수 있게 합니다.
    - 이를 통해 SSE로 데이터를 구독하는 클라이언트는 업비트의 실시간 시세 데이터를 받아볼 수 있습니다.

### upbit.contorller

```tsx
import { Controller, Sse } from '@nestjs/common';
import { UpbitService } from './upbit.service';
import { Observable } from 'rxjs';
import { map } from 'rxjs/operators';

@Controller('upbit')
export class UpbitController {
  constructor(private readonly upbitService: UpbitService) {}

  @Sse('price-updates')
  priceUpdates(): Observable<MessageEvent> {
    return this.upbitService.getPriceUpdatesStream().pipe(
      map((data) => {
        // MessageEvent 타입에 맞게 필요한 속성 추가
        return new MessageEvent('price-update', {
          data: JSON.stringify(data), // 실제 데이터
        }) as MessageEvent;
      }),
    );
  }
}
```

- **`@Controller('upbit')` 데코레이터**:
    - `UpbitController` 클래스는 `/upbit` 경로의 엔드포인트를 정의하는 역할을 합니다. 이 컨트롤러의 모든 엔드포인트는 `/upbit` 경로를 기본 경로로 가지게 됩니다.
- **`@Sse('price-updates')` 데코레이터**:
    - `@Sse` 데코레이터는 `NestJS`에서 **SSE(Server-Sent Events)**를 사용하는 엔드포인트를 정의할 때 사용합니다.
    - 여기서는 `/upbit/price-updates` 경로로 설정되어, 클라이언트가 `http://localhost:3000/upbit/price-updates`에 연결하면 서버가 실시간 데이터 스트림을 제공합니다.
- **`priceUpdates()` 메서드**:
    - 이 메서드는 `Observable<MessageEvent>` 타입의 데이터를 반환하며, `UpbitService`로부터 실시간 시세 데이터를 스트림 형태로 가져옵니다.
    - `priceUpdates` 메서드는 `this.upbitService.getPriceUpdatesStream()`을 통해 시세 데이터를 구독하고, `map` 연산자를 사용해 각 데이터를 `MessageEvent` 객체로 변환하여 클라이언트에 전달합니다.
- **`this.upbitService.getPriceUpdatesStream()`**:
    - `UpbitService`의 `getPriceUpdatesStream()` 메서드를 호출하여 실시간 데이터 스트림을 구독합니다.
    - `UpbitService`는 업비트 API의 WebSocket을 통해 실시간 데이터를 받아 `priceUpdates$`라는 `Subject`에 방출하고 있으며, `getPriceUpdatesStream()`을 통해 `Observable` 형태로 제공됩니다.
- **`map` 연산자**:
    - `map` 연산자를 사용하여, `getPriceUpdatesStream`에서 방출되는 데이터를 `MessageEvent` 객체로 변환합니다. 이 `MessageEvent`는 SSE를 통해 클라이언트로 전송됩니다.
    - `new MessageEvent('price-update', { data: JSON.stringify(data) })` 구문을 통해 `MessageEvent` 객체를 생성하고, 클라이언트가 이해할 수 있도록 `data`를 JSON 문자열로 변환하여 전달합니다.
    - **`'price-update'`**: 이 이벤트 이름은 클라이언트에서 이벤트 유형을 구분하는 데 사용됩니다.
    - **`JSON.stringify(data)`**: 실제 데이터는 JSON 형식으로 변환되어 `MessageEvent` 객체에 포함됩니다.

### main.ts

```tsx
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';

async function bootstrap() {
	const app = await NestFactory.create(AppModule);

	app.enableCors({
    origin: [
			'http://localhost:5173',
		 'http://175.106.98.147'
		],// 허용할 클라이언트 주소
    methods: 'GET,HEAD,PUT,PATCH,POST,DELETE',
    credentials: true,
  });

	await app.listen(process.env.PORT ?? 3000);
}
bootstrap();

```

- cors를 해결하기 위해 허용할 클라이언트 주소 추가

## 클라이언트 측에선

```tsx
const eventSource = new EventSource('http://localhost:3000/upbit/price-updates?coins=KRW-BTC&coins=KRW-ETH&coins=KRW-XRP');

eventSource.onmessage = function (event) {
  console.log('실시간 데이터 수신:', event.data);
};

eventSource.onerror = function () {
  console.log('연결이 끊겼습니다. 재연결 시도 중...');
};
```

이벤트 소스로 서버측 api주소를 등록해 이벤트가 생길때마다 데이터를 수신할 수 있도록 한다.

# SSE의 장점

### **간단하고 가벼운 프로토콜**

- SSE는 **HTTP 기반** 프로토콜로, 별도의 복잡한 설정이나 프로토콜 학습 없이도 쉽게 사용할 수 있습니다.
- 클라이언트와 서버가 HTTP 요청을 통해 연결되고, 서버에서 클라이언트로 데이터를 스트리밍하는 방식이기 때문에 WebSocket보다 초기 설정이 간단합니다.

### 2. **자동 재연결 지원**

- 클라이언트와의 연결이 끊겼을 때, 브라우저가 자동으로 재연결을 시도합니다.
- 재연결 로직을 수동으로 구현하지 않아도 되며, 서버 측에서도 특별히 추가 구현 없이 안정적인 연결 상태를 유지할 수 있습니다.

### 3. **다중 이벤트 스트림**

- SSE는 여러 유형의 이벤트를 정의하고, 클라이언트에서 원하는 이벤트만 구독할 수 있습니다.
- 예를 들어, `event: price-update`와 같이 이벤트 유형을 지정해 여러 종류의 데이터를 스트리밍할 수 있어 유연성이 높습니다.