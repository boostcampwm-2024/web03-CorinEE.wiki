<h1>NestJS 핵심 구성 요소</h1>
<h2>Service</h2>
<p><a href="https://docs.nestjs.com/providers#services">https://docs.nestjs.com/providers#services</a></p>
<blockquote>
<p>비즈니스 로직을 구현하는 계층입니다. 데이터 처리, DB 상호작용, 외부 API호출 등을 담당합니다.</p>
</blockquote>
<pre><code class="language-tsx">import { Injectable } from '@nestjs/common';

@Injectable()
export class UserService {
  getUserById(userId: number) {
    // 데이터베이스 조회나 비즈니스 로직 수행
    return { id: userId, name: 'John Doe' };
  }
}
</code></pre>
<ul>
<li>@Injectable() 데코레이터가 있어야 DI(의존성 주입)가 가능합니다.</li>
<li>서비스는 모듈의 provider 등록하여 컨트롤러에서 사용할 수 있습니다.
컨트롤러는 DI를 통해 Service를 받아 사용할 수 있습니다.</li>
</ul>
<h3>DI(의존성 주입)</h3>
<p>의존성 주입(Dependency Injection)은 객체 지향 프로그래밍에서 객체가 다른 객체에 의존할 때, 그 의존성을 외부에서 주입해주는 방식입니다. 주입을 통해 객체 간 결합도를 낮추고 코드의 재사용성과 유지 보수성을 높일 수 있습니다.</p>
<ol>
<li><strong>의존성(Dependency)</strong>: 한 클래스가 다른 클래스의 기능을 필요로 하는 관계를 말합니다. 예를 들어, 클래스 <code>A</code>가 클래스 <code>B</code>의 기능을 사용할 때, <code>A</code>는 <code>B</code>에 의존성이 있습니다.</li>
<li><strong>의존성 주입</strong>: <code>A</code> 클래스가 직접 <code>B</code> 인스턴스를 생성하는 대신, 외부에서 생성된 <code>B</code> 인스턴스를 전달받도록 합니다. 이 방식으로 <code>A</code>와 <code>B</code>의 결합도를 낮춰 더 유연한 설계가 가능합니다.</li>
<li><strong>주입 방법</strong>:
<ul>
<li><strong>생성자 주입</strong>: 객체 생성 시 생성자를 통해 의존성을 주입합니다.</li>
<li><strong>세터 주입</strong>: 객체 생성 후 세터 메서드를 통해 의존성을 주입합니다.</li>
<li><strong>인터페이스 주입</strong>: 인터페이스를 통해 의존성을 주입하는 방식입니다.</li>
</ul>
</li>
</ol>
<h3>@Injectable() - 의존성 주입</h3>
<pre><code class="language-tsx">import { Injectable } from '@nestjs/common';

@Injectable()
export class UserService {
  private users = [{ id: 1, name: 'John Doe' }];

  findAll() {
    return this.users;
  }

  findOne(id: number) {
    return this.users.find(user =&gt; user.id === id);
  }
}
</code></pre>
<p>현재 클래스가 의존성 주입을 통해 다른 클래스에 주입될 수 있음을 나타냅니다.</p>
<h3>@Inject() - 명시적인 의존성 주입</h3>
<p>명시적인 의존성 주입을 제공하는 데코레이터입니다.</p>
<p>특정 서비스나 프로바이더를 직접 주입해야 할 때 사용합니다.</p>
<pre><code class="language-tsx">import { Injectable, Inject } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';

@Injectable()
export class AppService {
  constructor(
    @Inject(ConfigService) private configService: ConfigService
  ) {}

  getAppConfig() {
    return this.configService.get('app');
  }
}
</code></pre>
<p>위 예시에서 <code>@Inject(ConfigService)</code>는 <code>ConfigService</code>를 명시적으로 주입하여 사용합니다.</p>
<p>이렇게 하면 NestJS가 <code>ConfigService</code>를 찾아서 <code>AppService</code>에 주입합니다.</p>
<h3>@Optional() - 선택적 의존성 주입</h3>
<p>의존성 주입이 선택적인 경우 사용됩니다.</p>
<p>의존성이 없더라도 에러를 발생시키지 않고 해당 인스턴스가 undefined로 주입됩니다.</p>
<pre><code class="language-tsx">import { Injectable, Optional } from '@nestjs/common';
import { SomeService } from './some.service';

@Injectable()
export class MyService {
  constructor(
    @Optional() private readonly someService?: SomeService
  ) {}

  execute() {
    if (this.someService) {
      return this.someService.performAction();
    }
    return 'No service available';
  }
}
</code></pre>
<p>위 코드에서 <code>SomeService</code>가 주입되지 않으면, <code>someService</code>는 <code>undefined</code>로 주입됩니다.</p>
<p>이때 <code>someService</code>가 <code>undefined</code>일 경우에는 다른 로직을 실행합니다.</p>
<h3>@Global() - 글로벌 서비스로 설정</h3>
<p>특정 서비스나 모듈이 전체 application에서 사용될 수 있도록 설정할 때 사용됩니다.</p>
<p>이걸 사용하면 해당 서비스가 앱 전체에서 공유됩니다.</p>
<pre><code class="language-tsx">import { Global, Module } from '@nestjs/common';

@Global()
@Module({
  providers: [SomeService],
  exports: [SomeService],
})
export class SomeModule {}
</code></pre>
<h3>@Transaction() - 트랜잭션 관리</h3>
<p>트랜잭션 관리를 위해 사용됩니다.</p>
<p>DB관련 작업에서 여러 쿼리를 하나의 트랜잭션으로 묶고 싶을 때 유용합니다.</p>
<pre><code class="language-tsx">import { Injectable } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { User } from './user.entity';
import { Transaction, TransactionManager, EntityManager } from 'nestjs-query/packages/core';

@Injectable()
export class UserService {
  constructor(
    @InjectRepository(User) private userRepository: Repository&lt;User&gt;,
  ) {}

  @Transaction()
  async createUser(
    name: string,
    @TransactionManager() manager: EntityManager,
  ): Promise&lt;User&gt; {
    const user = manager.create(User, { name });
    return await manager.save(user);
  }
}
</code></pre>
<h2>Controller</h2>
<p><a href="https://docs.nestjs.com/controllers">https://docs.nestjs.com/controllers</a></p>
<blockquote>
<p>HTTP 요청을 받아 응답하는 계층입니다.
경로와 메서드를 정의하고 서비스의 메서드를 호출해 데이터를 제공합니다.
전통적인 라우터의 개념과 동일합니다.</p>
</blockquote>
<pre><code class="language-tsx">import { Controller, Get, Param } from '@nestjs/common';
import { UserService } from './user.service';

@Controller('user')
export class UserController {
  constructor(private readonly userService: UserService) {}

  @Get(':id')
  getUser(@Param('id') id: number) {
    return this.userService.getUserById(id);
  }
}
</code></pre>
<ul>
<li>@Controller  데코레이터가 필요합니다. 컨트롤러 내부에서 DI를 통해 서비스를 사용해야 합니다.</li>
<li>컨트롤러는 Service를 주입받고, Module의 controllers에 등록합니다.</li>
</ul>
<h3>어노테이션 vs 데코레이터</h3>

  | 어노테이션 (Annotation) | 데코레이터 (Decorator)
-- | -- | --
언어 지원 | Java, C#, Kotlin 등 | JavaScript, TypeScript, Python 등
기능 | 주로 메타데이터 제공 (컴파일/런타임에 사용) | 클래스나 함수의 동작을 수정하거나 확장 (런타임에 실행)
처리 시점 | 주로 컴파일 시점이나 런타임 | 런타임 시점에 동적으로 처리
형태 | 주로 @Annotation 형태로 사용 | 주로 @Decorator 형태로 사용
용도 | 메타데이터를 제공하여 컴파일러나 프레임워크에서 처리 | 코드의 동작을 동적으로 변경


<h3>pipe(RxJS의 연산자)</h3>
<blockquote>
<p>RxJS에서 <strong>연산자들을 체이닝(chaining)</strong> 하는 데 사용되는 메서드입니다. 이 메서드는 Observable 객체에 <strong>여러 연산자</strong>를 연결하여 데이터를 변형하고 처리할 수 있게 해줍니다.</p>
</blockquote>
<pre><code class="language-tsx">import { of } from 'rxjs';
import { map, filter } from 'rxjs/operators';

of(1, 2, 3, 4, 5)  // 1, 2, 3, 4, 5를 발행하는 Observable
  .pipe(
    filter(x =&gt; x % 2 === 0),   // 짝수만 필터링
    map(x =&gt; x * 2)              // 각 값을 2배로 변환
  )
  .subscribe(console.log);        // 출력: 4, 8
</code></pre>
<ul>
<li><code>pipe()</code>는 여러 연산자를 인자로 받습니다. 각 연산자는 <code>Observable</code>을 반환하며, 이러한 연산자들이 순차적으로 실행됩니다.</li>
<li>첫 번째 연산자(<code>filter</code>)는 원본 <code>Observable</code>의 데이터를 받아 필터링하고, 그 결과는 두 번째 연산자(<code>map</code>)로 전달됩니다.</li>
<li><strong>각 연산자는 원본 데이터를 변환하거나 필터링</strong>하는데, 이 결과는 순차적으로 연결되어 최종적으로 **구독(subscribe)**을 통해 출력됩니다.</li>
<li>자주 사용하는 연산자
<ul>
<li>
<p>tap()</p>
<ul>
<li>사이드 이펙트</li>
<li>값을 변형하지 않고, 어떤 작업(로깅, 디버깅)을 할 때 사용됩니다.</li>
</ul>
<pre><code class="language-tsx">of(1, 2, 3).pipe(
  tap(x =&gt; console.log(`Current value: ${x}`))
).subscribe();
</code></pre>
</li>
<li>
<p>switchMap() - <code>아직 이해못함….</code></p>
<ul>
<li>다른 Observable을 반환</li>
<li>원본 스트림의 데이터를 기반으로 새로운 Observable을 반환할 때 사용</li>
</ul>
<pre><code class="language-tsx">import { of, interval } from 'rxjs';
import { switchMap } from 'rxjs/operators';

interval(1000).pipe(
  switchMap(val =&gt; of(`New data: ${val}`))  // 원본 값에 따라 새로운 Observable을 반환
).subscribe(console.log);
</code></pre>
</li>
</ul>
</li>
</ul>
<h3>RxJS 연산자란??</h3>
<blockquote>
<p>RxJS의 연산자는 Observable(비동기 데이터 스트림, <strong>다양한 이벤트나 데이터 흐름을 다루기 위해 사용</strong>되는 객체)을 변형하거나 처리할 수 있는 함수들을 의미합니다. 이들은 체이닝하여 여러 개의 작업을 순차적으로 처리할 수 있게 해주며, 이를 통해 비동기 데이터 흐름을 쉽게 다룰 수 있습니다.</p>
</blockquote>
<p>비동기 데이터 흐름을 처리하고 다루기 위한 라이브러리입니다.</p>
<p>연산자(operators)는 RxJS의 핵심 기능으로, Observables(비동기 스트림 데이터)를 처리하는 데 사용됩니다.</p>
<p>내가 이해하고 있던 고차함수의 개념입니다.</p>
<h3>@UsePipes</h3>
<p>입력 데이터의 변환이나 검증을 처리하는 로직을 포함하며, 요청 처리 전에 데이터를 가공할 수 있게 해줍니다.</p>
<pre><code class="language-tsx">import { Controller, Post, Body, UsePipes } from '@nestjs/common';
import { ParseIntPipe } from './parse-int.pipe';
import { ValidationPipe } from './validation.pipe';

@Controller('items')
export class ItemsController {
  @Post()
  @UsePipes(ParseIntPipe, ValidationPipe)  // 여러 파이프 적용
  createItem(@Body() createItemDto: CreateItemDto) {
    return `Item ${createItemDto.name} created!`;
  }
}
</code></pre>
<p>이 예시에서는 <code>ParseIntPipe</code>와 <code>ValidationPipe</code>가 <code>createItem</code> 메서드에 동시에 적용됩니다.</p>
<p>데이터는 먼저 <code>ParseIntPipe</code>를 통해 처리되고, 그 후 <code>ValidationPipe</code>가 실행됩니다.</p>
<h2>Middleware</h2>
<p><a href="https://docs.nestjs.com/middleware">https://docs.nestjs.com/middleware</a></p>
<blockquote>
<p>요청 처리 전의 추가 로직을 삽입할 때 사용됩니다. 예를 들어, 로깅이나 인증 처리에 사용할 수 있습니다.</p>
</blockquote>
<pre><code class="language-tsx">import { Injectable, NestMiddleware } from '@nestjs/common';
import { Request, Response, NextFunction } from 'express';

@Injectable()
export class LoggerMiddleware implements NestMiddleware {
  use(req: Request, res: Response, next: NextFunction) {
    console.log('Request...');
    next();
  }
}

//Middleware 적용 예시
@Module({
  imports: [CatsModule],
})
export class AppModule implements NestModule {
  configure(consumer: MiddlewareConsumer) {
    consumer
      .apply(LoggerMiddleware)
      .forRoutes('cats');
  }
}
</code></pre>
<ul>
<li>HTTP 요청을 처리하는 미들웨어</li>
<li>사용하고자하는 라우터를 미리 등록해야합니다. 등록하지 않으면 컴파일 에러는 발생하지 않지만, 미들웨어가 적용이 안됩니다.</li>
</ul>
<h3>@UserMiddleware()</h3>
<p>특정 미들웨어를 라우트나 컨트롤러에 적용할 때 사용되는 데코레이터</p>
<pre><code class="language-tsx">//미들웨어
import { Injectable, NestMiddleware } from '@nestjs/common';
import { Request, Response, NextFunction } from 'express';

@Injectable()
export class LoggingMiddleware implements NestMiddleware {
  use(req: Request, res: Response, next: NextFunction) {
    console.log(`Request made to: ${req.url}`);
    next();  // 다음 미들웨어로 요청을 전달
  }
}
//위의 미들웨어 사용하는 컨트롤러
import { Controller, Get, UseMiddleware } from '@nestjs/common';
import { LoggingMiddleware } from './logging.middleware';

@Controller('example')
export class ExampleController {
  @Get()
  @UseMiddleware(LoggingMiddleware)  // 특정 라우트에 미들웨어 적용
  getExample() {
    return 'This is the example endpoint';
  }
}
</code></pre>
<ul>
<li><code>@UseMiddleware(LoggingMiddleware)</code>는 <code>LoggingMiddleware</code>를 <code>ExampleController</code>의 <code>/example</code> 라우트에 적용합니다.</li>
<li>요청이 <code>/example</code>로 들어오면 <code>LoggingMiddleware</code>가 실행되고, 콘솔에 요청 URL을 로그로 남깁니다.</li>
</ul>
<h3>@Inject() - 의존성 주입</h3>
<pre><code class="language-tsx">import { Injectable, NestMiddleware, Inject } from '@nestjs/common';
import { Request, Response, NextFunction } from 'express';
import { LoggerService } from './logger.service';  // 의존성 주입할 서비스

@Injectable()
export class LoggingMiddleware implements NestMiddleware {
  constructor(@Inject(LoggerService) private readonly loggerService: LoggerService) {}

  use(req: Request, res: Response, next: NextFunction) {
    this.loggerService.log(`Request made to: ${req.url}`);  // 서비스 사용
    next();
  }
}
</code></pre>
<p>특정 Service의 의존성을 주입받아 사용할 수 있습니다.</p>
<h3>@UseGuards(), @UseInterceptors()와 미들웨어 결합하기</h3>
<p>@UseInterceptors()와도 결합이 가능합니다.</p>
<pre><code class="language-tsx">import { Injectable, NestMiddleware, UseGuards } from '@nestjs/common';
import { Request, Response, NextFunction } from 'express';
import { AuthGuard } from './auth.guard';

@Injectable()
export class AuthMiddleware implements NestMiddleware {
  @UseGuards(AuthGuard)  // 미들웨어와 가드 결합
  use(req: Request, res: Response, next: NextFunction) {
    // 인증 및 권한 부여 로직
    console.log('Auth Middleware');
    next();
  }
}
</code></pre>
<p><code>@UseGuards()</code> 데코레이터와 미들웨어를 결합하여 인증 및 권한 부여 로직을 처리할 수 있습니다. <code>@UseGuards()</code>는 <strong>라우트 보호</strong>를 위한 데코레이터로, 미들웨어에서 요청이 적절한지 확인한 후, 필요에 따라 <code>Guard</code>를 적용할 수 있습니다.</p>
<h2>Decorator</h2>
<p><a href="https://docs.nestjs.com/microservices/basics#decorators">https://docs.nestjs.com/microservices/basics#decorators</a></p>
<blockquote>
<p>클래스, 메서드, 매개변수 등에 메타데이터를 추가하는 함수
커스텀 데코레이터도 생성가능합니다.</p>
</blockquote>
<pre><code class="language-tsx">import { createParamDecorator, ExecutionContext } from '@nestjs/common';

export const User = createParamDecorator(
  (data: unknown, ctx: ExecutionContext) =&gt; {
    const request = ctx.switchToHttp().getRequest();
    return request.user;
  },
);
</code></pre>
<ul>
<li>커스텀 데코레이터 생성가능합니다.</li>
<li>Parameter, Method, Class 등에 적용 가능</li>
<li>별도 등록 불필요</li>
<li><a href="https://www.notion.so/13a3b8b7e1a080eeb725eee236ab365f?pvs=21">사용자 정의 데코레이터</a></li>
</ul>
<h2>Exception filters</h2>
<p><a href="https://docs.nestjs.com/exception-filters">https://docs.nestjs.com/exception-filters</a></p>
<blockquote>
<p>예외를 포착하여 응답 형식을 정의</p>
</blockquote>
<pre><code class="language-tsx">// http-exception.filter.ts
@Catch(HttpException)
export class HttpExceptionFilter implements ExceptionFilter {
  catch(exception: HttpException, host: ArgumentsHost) {
    const ctx = host.switchToHttp();
    const response = ctx.getResponse&lt;Response&gt;();
    const status = exception.getStatus();

    response
      .status(status)
      .json({
        statusCode: status,
        timestamp: new Date().toISOString(),
        message: exception.message,
      });
  }
}
</code></pre>
<ul>
<li>@UserFilters() 데코레이터로 적용 가능, @Catch() 데코레이터를 사용해서 작성</li>
<li>Module의 providers에 등록 가능</li>
</ul>
<h3>@Catch</h3>
<p>예외 필터 클래스에서 특정 유형의 예외를 처리하도록 지정하는 데 사용됩니다.</p>
<p>예외 필터는 특정 예외를 캐치하고 그에 맞는 로직을 처리합니다.</p>
<p>내장 클래스 외에도 커스텀 필터를 생성할 수 있습니다.</p>
<pre><code class="language-tsx">import { ExceptionFilter, Catch, ArgumentsHost, HttpException } from '@nestjs/common';
import { Response } from 'express';

@Catch(HttpException)  // HttpException을 캐치하여 처리
export class HttpExceptionFilter implements ExceptionFilter {
  catch(exception: HttpException, host: ArgumentsHost) {
    const response = host.switchToHttp().getResponse&lt;Response();
    const status = exception.getStatus();
    const message = exception.message;

    response
      .status(status)
      .json({
        statusCode: status,
        message: message,
        timestamp: new Date().toISOString(),
      });
  }
}
//@All - 일반적인 방법으로 모든 예외를 처리하고자 할 때 사용
import { ExceptionFilter, Catch, ArgumentsHost, AllExceptionsFilter } from '@nestjs/common';
import { Response } from 'express';

@Catch()  // 모든 예외를 처리하는 필터
export class AllExceptionsFilter implements ExceptionFilter {
  catch(exception: any, host: ArgumentsHost) {
    const response = host.switchToHttp().getResponse&lt;Response&gt;();
    const status = exception instanceof HttpException ? exception.getStatus() : 500;
    const message = exception.message || 'Internal server error';

    response
      .status(status)
      .json({
        statusCode: status,
        message: message,
        timestamp: new Date().toISOString(),
      });
  }
}
</code></pre>
<p>위 예시에서 <code>@Catch(HttpException)</code> 데코레이터는 <code>HttpException</code> 예외를 처리하는 필터로, 해당 예외가 발생하면 <code>catch</code> 메서드가 실행되어 클라이언트에게 적절한 응답을 반환합니다.</p>
<h3>@UserFilters()</h3>
<p>예외 필터를 컨트롤러나 메서드에 적용할 때 사용됩니다.</p>
<p>이 데코레이터를 사용하면 특정 컨트롤러나 메서드에서 발생한 예외를 지정된 예외 필터로 처리할 수 있습니다.</p>
<pre><code class="language-tsx">import { Controller, Get, UseFilters } from '@nestjs/common';
import { HttpExceptionFilter } from './http-exception.filter';

@Controller('cats')
@UseFilters(HttpExceptionFilter)  // CatsController에서 HttpExceptionFilter 사용
export class CatsController {
  @Get()
  findAll() {
    throw new HttpException('Forbidden', 403);
  }
}
</code></pre>
<p>위 예시에서 <code>@UseFilters(HttpExceptionFilter)</code>는 <code>CatsController</code>의 모든 메서드에서 발생하는 예외를 <code>HttpExceptionFilter</code>로 처리하도록 설정합니다.</p>
<p>예를 들어, <code>findAll()</code> 메서드에서 <code>HttpException</code>이 발생하면 <code>HttpExceptionFilter</code>가 이를 처리하게 됩니다.</p>
<h2>Gateway</h2>
<p><a href="https://docs.nestjs.com/websockets/gateways#overview">https://docs.nestjs.com/websockets/gateways#overview</a></p>
<blockquote>
<p>WebSocket 통신을 처리하는 데 사용</p>
</blockquote>
<pre><code class="language-tsx">import { WebSocketGateway, SubscribeMessage, MessageBody } from '@nestjs/websockets';

@WebSocketGateway()
export class ChatGateway {
  @SubscribeMessage('message')
  handleMessage(@MessageBody() message: string, @ConnectedSocket() client: Socket): void {
    console.log(`Received message: ${message}`);
    client.emit('response', `Hello, your message: ${message}`);
  }
}
//@WebSocketGateway()
// : ChatGateway 클래스를 WebSocket 게이트 웨이로 설정한다.
//@SubscribeMessage()
// : client가 message라는 이벤트로 메시지를 보내면 handleMwssage가 실행된다.
//@MessageBody()
// : client가 보낸 메시지 본문을 메세드 파라미터로 전달하기 위해 사용된다.
//@ConnectedSocket()
// : 현재 연결된 WebSocket client를 참조하는 데 사용된다. 
//   이걸 이용해서 특정 client에게만 메세지 전송 가능

</code></pre>
<ul>
<li>@WebSocketGateway() 데코레이터가 필요합니다.</li>
<li>Module의 providers에 등록 필요, Service 주입 가능</li>
<li><a href="http://Socket.IO">Socket.IO</a> 서버와 연결</li>
</ul>
<h3>OnGatewayConnection / OnGatewayDisconnect</h3>
<pre><code class="language-tsx">import { WebSocketGateway, OnGatewayConnection, OnGatewayDisconnect } from '@nestjs/websockets';
import { Socket } from 'socket.io';

@WebSocketGateway()
export class EventsGateway implements OnGatewayConnection, OnGatewayDisconnect {
  handleConnection(client: Socket): void {
    console.log(`Client connected: ${client.id}`);
  }

  handleDisconnect(client: Socket): void {
    console.log(`Client disconnected: ${client.id}`);
  }
}
//client연결되면 handleConnection 호출
//clinet와 연결이 끊기면 handleDisconnect 호출
</code></pre>
<h3>AfterInit</h3>
<pre><code class="language-tsx">import { WebSocketGateway, AfterInit } from '@nestjs/websockets';

@WebSocketGateway()
export class EventsGateway implements AfterInit {
  afterInit() {
    console.log('WebSocket gateway initialized!');
  }
}
</code></pre>
<p>게이트웨이가 초기화된 후에 실행되는 메서드를 지정하는 데 사용됩니다.</p>
<p>서버가 시작될 때 필요한 초기화 작업을 이 메서드에서 할 수 있습니다.</p>
<h2>Repository</h2>
<p><a href="https://docs.nestjs.com/recipes/sql-typeorm">https://docs.nestjs.com/recipes/sql-typeorm</a></p>
<blockquote>
<p>데이터베이스 상호작용을 추상화한 계층입니다. TypeORM이나 Prisma와 같은 ORM(Object Relational Mapping) 라이브러리를 통해 데이터를 조회하고 조작하는 기능을 제공합니다.</p>
</blockquote>
<pre><code class="language-tsx">import { EntityRepository, Repository } from 'typeorm';
import { User } from './user.entity';

@EntityRepository(User)
export class UserRepository extends Repository&lt;User&gt; {
  findByName(name: string) {
    return this.findOne({ where: { name } });
  }
}

// user.service
@Injectable()
export class UserService {
  constructor(
    @InjectRepository(UserRepository) private readonly userRepository: UserRepository,
  ) {}

  async getUserByName(name: string) {
    return this.userRepository.findByName(name);
  }
}

//module 등록 예시
@Module({
  imports: [
    TypeOrmModule.forFeature([UserRepository]), // UserRepository를 forFeature로 등록
  ],
  providers: [UserService],
  exports: [UserService], // 다른 모듈에서 사용 가능하게 UserService를 내보냄
})
export class UserModule {}
</code></pre>
<ul>
<li>Module에서 TypeOrmModule.forFeature([Repository])로 등록</li>
</ul>
<h3>@EntityRepository() - 옛날방식</h3>
<p><code>TypeORM</code>에서 <code>Repository</code> 클래스를 커스터마이징할 때 사용됩니다.</p>
<p>일반적으로 <code>Entity</code>에 대해 정의된 기본 <code>Repository</code>를 확장하고자 할 때 사용됩니다.</p>
<h3>@InjectRepository() - 최신방식</h3>
<p><code>Repository</code>를 서비스에 주입할 때 사용되는 데코레이터입니다.</p>
<pre><code class="language-tsx">import { Injectable } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { UserRepository } from './user.repository';
import { User } from './user.entity';

@Injectable()
export class UserService {
  constructor(
    @InjectRepository(UserRepository)  // UserRepository를 주입받음
    private readonly userRepository: UserRepository,
  ) {}

  // 사용자를 ID로 찾기
  async findOneById(id: number): Promise&lt;User&gt; {
    return this.userRepository.findOne(id);  // Repository 메서드 호출
  }
}
</code></pre>
<h3>엔티티에서 사용되는 데코레이터</h3>
<ol>
<li>
<p>@PrimaryGeneratedColumn()</p>
<p>이 데코레이터는 <strong>기본 키</strong>를 자동으로 생성하는 컬럼을 정의합니다.</p>
<p>기본적으로 <code>AUTO_INCREMENT</code>로 동작합니다.</p>
<pre><code class="language-tsx">@Entity()
export class User {
  @PrimaryGeneratedColumn()
  //다른 방식을 사용하고 싶을때
  @PrimaryGeneratedColumn('uuid')
  id: number;
}
</code></pre>
</li>
<li>
<p>@PrimaryColumn()</p>
<p>기본 키로 사용되는 컬럼을 정의하는 데 사용</p>
<p><code>@PrimaryGeneratedColumn()</code>과 다르게 자동 증가가 아니라, 수동으로 값을 설정해야 합니다.</p>
<pre><code class="language-tsx">@Entity()
export class User {
  @PrimaryColumn()
  userId: string;
}
</code></pre>
</li>
<li>
<p>@Column()</p>
<p>이 데코레이터는 <strong>일반 컬럼</strong>을 정의합니다.</p>
<p>DB의 table에서 해당 필드를 정의하며, 타입, 길이, 고유성 등의 속성을 설정할 수 있습니다.</p>
<pre><code class="language-tsx">@Entity()
export class User {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  name: string;

  @Column()
  email: string;
  //속성 추가 방식
  @Column({ length: 100 })
	name: string;

	@Column({ type: 'int', nullable: true })
	age: number | null;
}
</code></pre>
<p>주요 속성:</p>
<ul>
<li><code>type</code>: 컬럼의 데이터 타입을 설정 (예: <code>string</code>, <code>int</code>, <code>boolean</code>, <code>date</code>, <code>json</code> 등)</li>
<li><code>length</code>: 문자열 타입 컬럼의 길이를 설정 (예: <code>varchar(255)</code>)</li>
<li><code>default</code>: 기본값을 설정</li>
<li><code>nullable</code>: 값이 <code>null</code>일 수 있는지 여부를 설정</li>
<li><code>unique</code>: 값이 고유해야 하는지 여부를 설정</li>
</ul>
</li>
<li>
<p>@CreateDateColumn(), @UpdateDateColumn()</p>
<p>이 데코레이터는 <strong>생성일/수정일</strong>을 나타내는 컬럼을 자동으로 생성합니다.</p>
<p>값은 해당 엔티티가 처음 저장될 때 / 업데이트될 때마다 자동으로 설정</p>
<pre><code class="language-tsx">@Entity()
export class User {
  @PrimaryGeneratedColumn()
  id: number;

  @CreateDateColumn()
  createdAt: Date;
  
  @UpdateDateColumn()
  updatedAt: Date;
}
</code></pre>
</li>
<li>
<p>@VersionColumn()</p>
<p>이 데코레이터는 <strong>낙관적 락</strong>을 구현하는 데 사용됩니다.</p>
<p><code>@VersionColumn()</code>을 사용하면 해당 컬럼이 버전 번호를 관리하여 동시에 여러 사용자가 동일한 레코드를 수정하는 것을 방지할 수 있습니다.</p>
<pre><code class="language-tsx">@Entity()
export class User {
  @PrimaryGeneratedColumn()
  id: number;

  @VersionColumn()
  version: number;
}
</code></pre>
</li>
<li>
<p>@ManyToOne(), @OneToMany(), @ManyToMany(), @OneToOne()</p>
<p>엔티티 간의 <strong>관계를 정의</strong>하는 데 사용</p>
<p>각 관계는 데이터베이스에서 외래 키를 사용하여 연결됩니다.</p>
<ul>
<li>
<p>@JoinTable()</p>
<p><strong>다대다(ManyToMany)</strong> 관계에서, 테이블 간의 관계를 나타내는 중간 테이블을 생성할 때 사용됩니다.</p>
<pre><code class="language-tsx">@Entity()
export class Post {
  @PrimaryGeneratedColumn()
  id: number;

  @ManyToMany(() =&gt; Tag)
  @JoinTable()  // 중간 테이블을 설정
  tags: Tag[];
}
</code></pre>
</li>
<li>
<p>@JoinColumn()</p>
<p><strong>일대일 관계</strong>나 <strong>다대일 관계</strong>에서 외래 키 컬럼을 정의할 때 사용됩니다.</p>
<pre><code class="language-tsx">@Entity()
export class UserProfile {
  @PrimaryGeneratedColumn()
  id: number;

  @OneToOne(() =&gt; User)
  @JoinColumn()  // 외래 키 컬럼 설정
  user: User;
}
</code></pre>
</li>
</ul>
<pre><code class="language-tsx">//@ManyToOne()
@Entity()
export class Post {
  @PrimaryGeneratedColumn()
  id: number;

  @ManyToOne(() =&gt; User, (user) =&gt; user.posts)
  user: User;
}
//@OneToMany()
@Entity()
export class User {
  @PrimaryGeneratedColumn()
  id: number;

  @OneToMany(() =&gt; Post, (post) =&gt; post.user)
  posts: Post[];
}
//@ManyToMany()
@Entity()
export class Post {
  @PrimaryGeneratedColumn()
  id: number;

  @ManyToMany(() =&gt; Tag, (tag) =&gt; tag.posts)
  @JoinTable()
  tags: Tag[];
}
//@OneToOne()
@Entity()
export class UserProfile {
  @PrimaryGeneratedColumn()
  id: number;

  @OneToOne(() =&gt; User)
  @JoinColumn()
  user: User;
}
</code></pre>
</li>
<li>
<p>@Index()</p>
<p>데이터베이스 테이블에서 인덱스를 생성할 때 사용</p>
<pre><code class="language-tsx">@Entity()
@Index(&quot;idx_name&quot;, [&quot;name&quot;, &quot;email&quot;])  // name과 email 컬럼에 인덱스 추가
export class User {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  name: string;

  @Column()
  email: string;
}
</code></pre>
</li>
</ol>
<h2>Subscriber</h2>
<p><a href="https://docs.nestjs.com/techniques/database#subscribers">https://docs.nestjs.com/techniques/database#subscribers</a></p>
<blockquote>
<p><strong>Event-driven</strong> 프로그래밍을 위한 클래스입니다. 데이터베이스 이벤트나 애플리케이션 이벤트에 응답하여 작업을 수행할 수 있습니다. 예를 들어, <code>TypeORM</code>에서는 특정 엔티티의 변화가 있을 때 이를 감지하고, 이벤트를 처리하는 <strong>Subscriber</strong>를 구현할 수 있습니다.</p>
</blockquote>
<pre><code class="language-tsx">import { EntitySubscriberInterface, EventSubscriber, InsertEvent } from 'typeorm';
import { User } from './user.entity';

@EventSubscriber()
export class UserSubscriber implements EntitySubscriberInterface&lt;User&gt; {
  listenTo() {
    return User;
  }

  beforeInsert(event: InsertEvent&lt;User&gt;) {
    console.log('Before user insert:', event.entity);
  }
}

//모듈 설정
@Module({
  imports: [
    TypeOrmModule.forRoot({
      type: 'mysql',  // MySQL 사용 예시
      host: 'localhost',
      port: 3306,
      username: 'root',
      password: 'password',
      database: 'test',
      entities: [User],  // 엔티티 등록
      subscribers: [UserSubscriber],  // Subscriber 등록
      synchronize: true,
    }),
    TypeOrmModule.forFeature([User]),  // 엔티티 등록
  ],
})
export class AppModule {}
</code></pre>
<ul>
<li><code>@EventSubscriber()</code> 데코레이터를 사용하여 클래스에 이벤트 구독 기능을 활성화</li>
<li>Module의 providers에 등록 필요</li>
<li>DB연결할 때 subscribers도 등록해줘야합니다.</li>
</ul>
<h3>관련 데코레이터</h3>
<pre><code class="language-tsx">import { EntitySubscriberInterface, EventSubscriber, BeforeInsert } from 'typeorm';
import { User } from './user.entity';

@EventSubscriber()
export class UserSubscriber implements EntitySubscriberInterface&lt;User&gt; {
  listenTo() {
    return User;
  }

  @BeforeInsert()
  beforeInsert(event: InsertEvent&lt;User&gt;) {
    console.log('Before Insert event:', event.entity);
    // 엔티티 삽입 전에 실행되는 로직을 작성할 수 있습니다.
  }
}
</code></pre>
<ul>
<li><strong><code>@EventSubscriber()</code></strong>: 해당 클래스를 Subscriber로 정의합니다.</li>
<li><strong><code>@BeforeInsert()</code></strong>: 엔티티 삽입 전에 호출됩니다.</li>
<li><strong><code>@BeforeUpdate()</code></strong>: 엔티티 업데이트 전에 호출됩니다.</li>
<li><strong><code>@BeforeRemove()</code></strong>: 엔티티 삭제 전에 호출됩니다.</li>
<li><strong><code>@AfterInsert()</code></strong>: 엔티티 삽입 후에 호출됩니다.</li>
<li><strong><code>@AfterUpdate()</code></strong>: 엔티티 업데이트 후에 호출됩니다.</li>
<li><strong><code>@AfterRemove()</code></strong>: 엔티티 삭제 후에 호출됩니다.</li>
<li><strong><code>@AfterLoad()</code></strong>: 엔티티 로드 후에 호출됩니다.</li>
</ul>
<h1>정리</h1>
<h2>기본 흐름</h2>
<ol>
<li><strong>Module</strong>
<ul>
<li>애플리케이션에서 기능별로 모듈을 생성합니다.</li>
<li>각 모듈은 Service, Controller, Repository 등을 포함합니다.</li>
<li>모듈은 서비스, 컨트롤러, 프로바이더 등을 등록하여 다른 모듈에서 사용할 수 있도록 합니다.</li>
</ul>
</li>
<li><strong>Controller → Service</strong>
<ul>
<li>컨트롤러는 클라이언트의 HTTP 요청을 받습니다.</li>
<li>컨트롤러는 서비스를 사용하여 비즈니스 로직을 처리합니다.</li>
<li>서비스는 Repository나 다른 의존성 서비스를 주입받고 데이터를 처리합니다.</li>
</ul>
</li>
<li><strong>Service → Repository</strong>
<ul>
<li>서비스는 비즈니스 로직을 처리합니다. 데이터베이스와의 상호작용을 위해 Repository를 사용하여 데이터를 가져오거나 저장합니다.</li>
<li>Repository는 ORM을 통해 데이터베이스와 직접 연결되어 데이터를 처리합니다.</li>
</ul>
</li>
<li><strong>Middleware → Guard → Interceptor → Pipe</strong>
<ul>
<li>미들웨어는 요청을 처리하기 전에 실행되며, 요청의 흐름을 수정하거나 로그를 기록하는 등의 역할을 합니다.</li>
<li>가드는 인증 및 권한을 검사하여 요청을 처리할 수 있는지 결정합니다.</li>
<li>인터셉터는 요청/응답을 가로채고, 데이터를 변형하거나, 로깅, 트랜잭션 관리 등의 작업을 수행합니다.</li>
<li>파이프는 유효성 검사, 변환 작업 등을 처리합니다.</li>
</ul>
</li>
<li><strong>Decorator</strong>
<ul>
<li>데코레이터는 클래스를 정의할 때, 함수나 메서드에 추가적인 메타데이터를 부여하는 데 사용됩니다.</li>
<li>예를 들어, @Get(), @Post()와 같은 HTTP 경로를 지정하는 데코레이터는 컨트롤러에서 사용됩니다.</li>
<li>Custom Decorators도 만들어서, 예를 들어 @User()와 같은 데코레이터로 컨트롤러의 파라미터를 처리할 수 있습니다.</li>
</ul>
</li>
<li><strong>Guard / Interceptor / Pipe / Filter / Gateway</strong>
<ul>
<li>가드는 컨트롤러나 라우트에 @UseGuards()로 적용합니다.</li>
<li>인터셉터는 @UseInterceptors()로 적용하여 요청과 응답을 처리합니다.</li>
<li>파이프는 @UsePipes()로 데이터 유효성 검사 및 변환을 수행합니다.</li>
<li>필터는 예외 처리 후 결과를 사용자에게 반환하기 전에 응답 형식을 수정합니다.</li>
<li>게이트웨이는 실시간 양방향 통신을 처리하는 데 사용되며, WebSocket 이벤트를 구독하고 처리합니다.</li>
</ul>
</li>
</ol>
<h2>종속 관계</h2>
<ol>
<li><strong>모듈을 구성하는 흐름</strong>
<ul>
<li><strong>모듈</strong> → <strong>서비스</strong> → <strong>컨트롤러</strong></li>
<li>예시: <code>UserModule</code>은 <code>UserService</code>와 <code>UserController</code>를 포함하며, 이들은 <code>UserRepository</code>와 연동되어 데이터베이스와 상호작용합니다.</li>
</ul>
</li>
<li><strong>미들웨어, 가드, 인터셉터, 파이프의 관계</strong>
<ul>
<li><strong>미들웨어</strong>: 요청 전처리 (<code>LoggerMiddleware</code> 등)</li>
<li><strong>가드</strong>: 인증 및 권한 검사 (<code>AuthGuard</code> 등)</li>
<li><strong>인터셉터</strong>: 요청/응답 로깅 및 트랜잭션 처리 (<code>LoggingInterceptor</code> 등)</li>
<li><strong>파이프</strong>: 요청 데이터 검증 및 변환 (<code>ValidationPipe</code> 등)</li>
</ul>
</li>
<li><strong>디펜던시 주입(Dependency Injection)</strong>
<ul>
<li>각 컴포넌트는 <strong>모듈</strong>에 등록되어야 하며, <strong>컨트롤러</strong>나 <strong>서비스</strong>에서 <strong>주입받기</strong> 위해 <code>constructor</code>를 사용하여 DI를 처리합니다.</li>
</ul>
</li>
</ol>
<h3>참고자료</h3>
<p>chatGPT, Claude, 공식문서</p>
<!-- notionvc: 81005f1b-6922-446d-8969-cd0d4e08132f --># NestJS 핵심 구성 요소

## Service

https://docs.nestjs.com/providers#services

> 비즈니스 로직을 구현하는 계층입니다. 데이터 처리, DB 상호작용, 외부 API호출 등을 담당합니다.
> 

```tsx
import { Injectable } from '@nestjs/common';

@Injectable()
export class UserService {
  getUserById(userId: number) {
    // 데이터베이스 조회나 비즈니스 로직 수행
    return { id: userId, name: 'John Doe' };
  }
}
```

- @Injectable() 데코레이터가 있어야 DI(의존성 주입)가 가능합니다.
- 서비스는 모듈의 provider 등록하여 컨트롤러에서 사용할 수 있습니다.
컨트롤러는 DI를 통해 Service를 받아 사용할 수 있습니다.

### DI(의존성 주입)

의존성 주입(Dependency Injection)은 객체 지향 프로그래밍에서 객체가 다른 객체에 의존할 때, 그 의존성을 외부에서 주입해주는 방식입니다. 주입을 통해 객체 간 결합도를 낮추고 코드의 재사용성과 유지 보수성을 높일 수 있습니다.

1. **의존성(Dependency)**: 한 클래스가 다른 클래스의 기능을 필요로 하는 관계를 말합니다. 예를 들어, 클래스 `A`가 클래스 `B`의 기능을 사용할 때, `A`는 `B`에 의존성이 있습니다.
2. **의존성 주입**: `A` 클래스가 직접 `B` 인스턴스를 생성하는 대신, 외부에서 생성된 `B` 인스턴스를 전달받도록 합니다. 이 방식으로 `A`와 `B`의 결합도를 낮춰 더 유연한 설계가 가능합니다.
3. **주입 방법**:
    - **생성자 주입**: 객체 생성 시 생성자를 통해 의존성을 주입합니다.
    - **세터 주입**: 객체 생성 후 세터 메서드를 통해 의존성을 주입합니다.
    - **인터페이스 주입**: 인터페이스를 통해 의존성을 주입하는 방식입니다.

### @Injectable() - 의존성 주입

```tsx
import { Injectable } from '@nestjs/common';

@Injectable()
export class UserService {
  private users = [{ id: 1, name: 'John Doe' }];

  findAll() {
    return this.users;
  }

  findOne(id: number) {
    return this.users.find(user => user.id === id);
  }
}
```

현재 클래스가 의존성 주입을 통해 다른 클래스에 주입될 수 있음을 나타냅니다.

### @Inject() - 명시적인 의존성 주입

명시적인 의존성 주입을 제공하는 데코레이터입니다.

특정 서비스나 프로바이더를 직접 주입해야 할 때 사용합니다.

```tsx
import { Injectable, Inject } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';

@Injectable()
export class AppService {
  constructor(
    @Inject(ConfigService) private configService: ConfigService
  ) {}

  getAppConfig() {
    return this.configService.get('app');
  }
}
```

위 예시에서 `@Inject(ConfigService)`는 `ConfigService`를 명시적으로 주입하여 사용합니다. 

이렇게 하면 NestJS가 `ConfigService`를 찾아서 `AppService`에 주입합니다.

### @Optional() - 선택적 의존성 주입

의존성 주입이 선택적인 경우 사용됩니다. 

의존성이 없더라도 에러를 발생시키지 않고 해당 인스턴스가 undefined로 주입됩니다.

```tsx
import { Injectable, Optional } from '@nestjs/common';
import { SomeService } from './some.service';

@Injectable()
export class MyService {
  constructor(
    @Optional() private readonly someService?: SomeService
  ) {}

  execute() {
    if (this.someService) {
      return this.someService.performAction();
    }
    return 'No service available';
  }
}
```

위 코드에서 `SomeService`가 주입되지 않으면, `someService`는 `undefined`로 주입됩니다. 

이때 `someService`가 `undefined`일 경우에는 다른 로직을 실행합니다.

### @Global() - 글로벌 서비스로 설정

특정 서비스나 모듈이 전체 application에서 사용될 수 있도록 설정할 때 사용됩니다.

이걸 사용하면 해당 서비스가 앱 전체에서 공유됩니다.

```tsx
import { Global, Module } from '@nestjs/common';

@Global()
@Module({
  providers: [SomeService],
  exports: [SomeService],
})
export class SomeModule {}
```

### @Transaction() - 트랜잭션 관리

트랜잭션 관리를 위해 사용됩니다.

DB관련 작업에서 여러 쿼리를 하나의 트랜잭션으로 묶고 싶을 때 유용합니다.

```tsx
import { Injectable } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { User } from './user.entity';
import { Transaction, TransactionManager, EntityManager } from 'nestjs-query/packages/core';

@Injectable()
export class UserService {
  constructor(
    @InjectRepository(User) private userRepository: Repository<User>,
  ) {}

  @Transaction()
  async createUser(
    name: string,
    @TransactionManager() manager: EntityManager,
  ): Promise<User> {
    const user = manager.create(User, { name });
    return await manager.save(user);
  }
}
```

## Controller

https://docs.nestjs.com/controllers

> HTTP 요청을 받아 응답하는 계층입니다. 
경로와 메서드를 정의하고 서비스의 메서드를 호출해 데이터를 제공합니다.
전통적인 라우터의 개념과 동일합니다.
> 

```tsx
import { Controller, Get, Param } from '@nestjs/common';
import { UserService } from './user.service';

@Controller('user')
export class UserController {
  constructor(private readonly userService: UserService) {}

  @Get(':id')
  getUser(@Param('id') id: number) {
    return this.userService.getUserById(id);
  }
}
```

- @Controller  데코레이터가 필요합니다. 컨트롤러 내부에서 DI를 통해 서비스를 사용해야 합니다.
- 컨트롤러는 Service를 주입받고, Module의 controllers에 등록합니다.

### 어노테이션 vs 데코레이터

|  | **어노테이션 (Annotation)** | **데코레이터 (Decorator)** |
| --- | --- | --- |
| **언어 지원** | Java, C#, Kotlin 등 | JavaScript, TypeScript, Python 등 |
| **기능** | 주로 메타데이터 제공 (컴파일/런타임에 사용) | 클래스나 함수의 동작을 수정하거나 확장 (런타임에 실행) |
| **처리 시점** | 주로 컴파일 시점이나 런타임 | 런타임 시점에 동적으로 처리 |
| **형태** | 주로 `@Annotation` 형태로 사용 | 주로 `@Decorator` 형태로 사용 |
| **용도** | 메타데이터를 제공하여 컴파일러나 프레임워크에서 처리 | 코드의 동작을 동적으로 변경 |
- 어노테이션은 metadata를 제공하고, compiler나 runtime에 의해 처리되는 정보를 나타내는 방식으로 사용
- 데코레이터는 클래스나 함수의 동작을 확장하거나 수정하는 방식으로 사용되며, 주로 동적 실행을 통해 동작합니다.
- **어노테이션**은 주로 정보를 제공하는 역할을 하고, **데코레이터**는 코드의 동작을 **실행 시점에서 수정**하는 데 사용된다고 볼 수 있습니다.

### Patch vs Put

| 특성 | **PUT** | **PATCH** |
| --- | --- | --- |
| **목적** | 전체 리소스를 수정하거나 새로 생성 | 리소스의 일부를 수정 |
| **요청 본문** | 리소스의 전체 데이터를 포함 | 수정할 필드만 포함 |
| **Idempotent** | 예 (반복 요청 시 결과가 동일) | 아니오 (하지만 특정 경우에는 동일) |
| **사용 예** | 리소스를 완전히 교체할 때 | 리소스의 일부를 수정할 때 |

### @Controller

해당 클래스가 Controller임을 선언하는 데코레이터 입니다.

라우팅 처리를 담당하며, 클래스 내의 메서드를 HTTP 요청과 매핑할 수 있게 해줍니다.

```tsx
import { Controller, Get } from '@nestjs/common';

@Controller('cats')
export class CatsController {
  @Get()
  findAll(): string {
    return 'This action returns all cats';
  }
}
```

- `@Controller('cats')`: 이 클래스는 `cats` URL 경로와 관련된 요청을 처리합니다.
- `@Get()`: `GET /cats` 요청을 처리하는 메서드입니다.

### @Get(), @Post(), @Patch(), @Put(), @Delete()

```tsx
import { Controller, Get, Post, Body } from '@nestjs/common';

@Controller('users')
export class UsersController {
  @Get()
  getAllUsers(): string {
    return 'This action returns all users';
  }

  @Post('Tom')
  createUser(@Body() createUserDto: { name: string; age: number }): string {
    return `User ${createUserDto.name} created with age ${createUserDto.age}`;
  }
  @Put(':id')
  updateTask(@Param('id') id: string): string {
    return `This action updates the task with id ${id}`;
  }

  @Patch(':id')
  partialUpdateTask(@Param('id') id: string): string {
    return `This action partially updates the task with id ${id}`;
  }

  @Delete(':id')
  deleteTask(@Param('id') id: string): string {
    return `This action deletes the task with id ${id}`;
  }
}
```

- `@Get()`: `GET /users` 요청을 처리하는 메서드입니다.
- `@Post()`: `POST /users/Tom` 요청을 처리하는 메서드로, 요청 본문에 포함된 `createUserDto`를 받아 사용자 데이터를 생성합니다.

### @Param(), @Query(), @Body(), @Headers()

```tsx
import { Controller, Get, Post, Param, Query, Body } from '@nestjs/common';

@Controller('products')
export class ProductsController {
	@Get()
  getHeaders(@Headers() headers: Record<string, string>): string {
    return `Request headers: ${JSON.stringify(headers)}`;
  }
  
  @Get(':id')
  getProduct(@Param('id') id: string): string {
    return `This action returns product with id ${id}`;
  }

  @Get()
  getProducts(@Query('category') category: string): string {
    return `This action returns products in category ${category}`;
  }

  @Post()
  createProduct(@Body() createProductDto: { name: string; price: number }): string {
    return `Product ${createProductDto.name} created with price ${createProductDto.price}`;
  }
}
```

- `@Headers()`: 요청의 모든 헤더 정보를 추출합니다.
- `@Param('id')`: URL 경로에서 `id` 파라미터를 추출하여 사용합니다. 예: `GET /products/1`에서 `id`는 `1`이 됩니다.
- `@Query('category')`: URL 쿼리 파라미터에서 `category`를 추출합니다. 예: `GET /products?category=electronics`에서 `category`는 `electronics`입니다.
- `@Body()`: `POST` 요청의 본문에서 데이터를 추출합니다.

### @HttpCode()

HTTP 응답의 상태 코드를 설정하는 데 사용됩니다.

```tsx
import { Controller, Post, HttpCode } from '@nestjs/common';

@Controller('auth')
export class AuthController {
  @Post('login')
  @HttpCode(200)
  login(): string {
    return 'Login successful';
  }
}
```

### @Redirect()

```tsx
import { Controller, Get, Redirect } from '@nestjs/common';

@Controller('home')
export class HomeController {
  @Get()
  @Redirect('https://www.nestjs.com', 302)
  getHome(): string {
    return 'This action redirects to the NestJS website';
  }
}
```

- `@Redirect('https://www.nestjs.com', 302)`: `GET /home` 요청에 대해 `https://www.nestjs.com`으로 리다이렉트합니다.

### @Request()

HTTP 요청 객체를 컨트롤러 메서드에 전달하는 데코레이터

```tsx
import { Controller, Get, Request } from '@nestjs/common';

@Controller('example')
export class ExampleController {
  @Get()
  getHello(@Request() req): string {
    console.log(req.body);  // 요청 본문
    console.log(req.query);  // 쿼리 파라미터
    console.log(req.user);   // 인증된 사용자 정보

    return 'Hello, World!';
  }
}
```

### 주요 속성

- `req.body`: HTTP 요청의 본문 데이터
- `req.query`: 요청 URL의 쿼리 파라미터
- `req.params`: URL 경로 파라미터
- `req.headers`: 요청 헤더
- `req.user`: 인증된 사용자 정보 (JWT를 사용할 경우)

### @Response()

HTTP 응답 객체를 컨트롤러 메서드에 전달하는 데코레이터입니다. 

이를 통해 응답 객체를 직접 조작하여, HTTP 응답 상태 코드, 헤더, 본문 등을 설정할 수 있습니다.

```tsx
import { Controller, Get, Response } from '@nestjs/common';
import { Response as Res } from 'express'; // express의 응답 객체를 타입으로 지정

@Controller('example')
export class ExampleController {
  @Get()
  getHello(@Response() res: Res): void {
    // 상태 코드 200, JSON 응답 본문
    res.status(200).json({ message: 'Hello, World!' });

    // 또는
    // res.send('Hello, World!');
  }
}
```

### 주요 메서드

- `res.status(code)`: 응답 상태 코드 설정
- `res.json(data)`: JSON 형식으로 응답 본문 설정
- `res.send(data)`: 응답 본문을 보냄
- `res.redirect(url)`: 리다이렉트 응답
- `res.set(header, value)`: 응답 헤더 설정

## Module

https://docs.nestjs.com/modules

> 모듈은 `@Module()` 데코레이터로 어노테이션이 달린 클래스입니다. `@Module()` 데코레이터는 **Nest**가 애플리케이션 구조를 구성하는 데 사용하는 메타데이터를 제공합니다.
> 

```tsx
import { Module } from '@nestjs/common';
import { UserService } from './user.service';
import { UserController } from './user.controller';

@Module({
  controllers: [UserController],
  providers: [UserService],
})
export class UserModule {}
```

- @Module 데코레이터가 필요하며, Controller와 Service를 controllers와 provides 배열에 각각 등록해야 합니다.
- 모듈은 여러 Controller, Service, Middleware, Gateway 등을 포함하여 NestJs Application을 구성합니다.

### @Module()

> 모듈 클래스에서 반드시 사용하는 데코레이터로, 해당 클래스를 모듈로 정의하고, 컨트롤러, 서비스, 다른 모듈을 설정합니다.
> 

```tsx
import { Module } from '@nestjs/common';
import { UserController } from './user.controller';
import { UserService } from './user.service';

@Module({
  imports: [],               // 다른 모듈을 가져올 때 사용
  controllers: [UserController],  // 이 모듈에 포함할 컨트롤러들
  providers: [UserService],  // 이 모듈에 포함할 서비스들
})
export class UserModule {}
```

- `imports`: 이 모듈에서 **다른 모듈**을 가져올 때 사용합니다.
- `controllers`: 이 모듈에서 **컨트롤러**를 설정합니다.
- `providers`: 의존성 주입이 필요한 **서비스**나 **프로바이더**를 설정합니다.

### @Global()

[[@Global() - 글로벌 서비스로 설정](https://www.notion.so/Global-13a3b8b7e1a0804990b0f86363457d9a?pvs=21)](https://www.notion.so/Global-13a3b8b7e1a0804990b0f86363457d9a?pvs=21) 

위의 설명과 동일합니다.

### Dynamic Module

https://docs.nestjs.com/modules#dynamic-modules

```tsx
import { Module, DynamicModule } from '@nestjs/common';

@Module({})
export class UserModule {
  static forRoot(config: string): DynamicModule {
    return {
      module: UserModule,
      providers: [
        {
          provide: 'CONFIG',
          useValue: config,
        },
      ],
    };
  }
}
```

동적 모듈을 사용하면 런타임에 모듈을 구성하고 설정할 수 있어, 유연한 모듈 구성이 가능합니다.

## Guard

https://docs.nestjs.com/guards

> 인증이나 권한을 제어하는 데 사용됩니다. 특정 조건을 검사하여 요청을 허용하거나 차단할 수 있습니다.
> 

```tsx

import { Injectable } from '@nestjs/common';
import { Observable } from 'rxjs';
import { tap } from 'rxjs/operators';

@Injectable()
export class LoggingInterceptor {
  intercept(context, next) {
    console.log('Before...');

    const now = Date.now();
    return next
      .handle()
      .pipe(
        tap(() => console.log(`After... ${Date.now() - now}ms`)),
      );
  }
}
```

- 인증 검사 로직 인터페이스를 구현하고 @Injectable() 데코레이터를 추가합니다.
- Module의 providers에 등록이 필요합니다.

### @UseGuards()

컨트롤러나 메서드에서 Guard를 적용하는 데 사용하는 데코레이터

이 데코레이터를 사용하면 요청을 처리하기 전에 지정된 Guard가 실행되어 유효성 검사나 권한 검사를 수행

```tsx
import { Controller, Get, UseGuards } from '@nestjs/common';
import { AuthGuard } from './auth.guard';  // AuthGuard 예시

@Controller('user')
export class UserController {
  @Get()
  @UseGuards(AuthGuard)  // AuthGuard가 이 메서드에 적용됨
  findOne() {
    return 'User data';
  }
}
```

### @SetMetadata()

Guard가 **메타데이터**를 사용할 수 있도록 설정하는 데코레이터

```tsx
import { Controller, Get, SetMetadata, UseGuards } from '@nestjs/common';
import { RolesGuard } from './roles.guard';

@Controller('user')
export class UserController {
  @Get()
  @SetMetadata('roles', ['admin'])  // 'admin' 권한이 있어야 함
  @UseGuards(RolesGuard)  // RolesGuard 적용
  findOne() {
    return 'User data';
  }
}
```

`@SetMetadata('roles', ['admin'])`는 `RolesGuard`가 이 메서드에 적용될 때, 메타데이터로 `roles`를 전달하여 **권한 검증**에 사용할 수 있게 합니다.

### 사용자 정의 데코레이터

1. 데코레이터 생성
    
    ```tsx
    import { SetMetadata } from '@nestjs/common';
    
    // 사용자 정의 데코레이터
    export const Roles = (...roles: string[]) => SetMetadata('roles', roles);
    ```
    
    이렇게 메서드처럼 만들고 Module에 따로 등록할 필요는 없습니다.
    
    단순하게 `@+(메서드명)` 으로 사용하면 됩니다.
    
2. 데코레이터 사용
    
    ```tsx
    import { Controller, Get, UseGuards } from '@nestjs/common';
    import { RolesGuard } from './roles.guard';
    import { Roles } from './roles.decorator';
    
    @Controller('admin')
    export class AdminController {
      @Get()
      @Roles('admin')  // 'admin' 역할만 접근 가능
      @UseGuards(RolesGuard)  // RolesGuard가 역할을 확인
      getAdminData() {
        return 'Admin data';
      }
    }
    ```
    

## Interceptor

https://docs.nestjs.com/interceptors

> 요청과 응답을 가로채 처리할 때 사용됩니다. 로깅, 캐싱, 데이터 변환, 에러 처리 등에 활용됩니다.
> 

```tsx
import { Injectable, NestInterceptor, ExecutionContext, CallHandler } from '@nestjs/common';
import { Observable } from 'rxjs';
import { tap } from 'rxjs/operators';

@Injectable()
export class LoggingInterceptor implements NestInterceptor {
  intercept(context: ExecutionContext, next: CallHandler): Observable<any> {
    //여기서 중간에 가로채서 하고싶은 작업을 합니다.
    return next.handle().pipe(tap(() => console.log('Response...')));
  }
}
// context : 현재 요청에 대한 정보를 제공하는 객체. 요청의 세부 정보를 확인할 수 있습니다.
// next : 핸들러의 실행을 제어하는 객체
// next.handle() : 실제 핸들러가 실행되도록 한다. 중간에 가로챘던 그 함수
```

- Module의 providers에 등록이 필요합니다.
- Controller나 route에 @UseInterceptors() 데코레이터로 적용

### @UserInterceptors

컨트롤러나 메서드에 적용하여 인터셉터를 사용하는 데코레이터입니다. 

이 데코레이터는 하나 이상의 인터셉터를 핸들러나 컨트롤러에 바인딩할 수 있습니다.

```tsx
@Controller('users')
@UseInterceptors(LoggingInterceptor, AnotherInterceptor)  // 순차적으로 실행됨
export class UserController {
  @Get()
  getUsers() {
    return ['user1', 'user2'];
  }
}
```

- **`LoggingInterceptor`**: 요청을 가로채고, `next.handle()`을 호출하여 핸들러가 실행되게 합니다.
- **`AnotherInterceptor`**: 두 번째 인터셉터로, 역시 요청을 가로채고 `next.handle()`을 호출하여 핸들러 실행을 기다립니다.
- **핸들러 실행**: 요청이 실제 핸들러에 전달되고, 결과가 반환됩니다.
- **`AnotherInterceptor`** 응답을 처리 후 반환.
- **`LoggingInterceptor`** 응답을 처리 후 반환.

## Pipes

https://docs.nestjs.com/pipes

> 요청 데이터의 유효성 검사와 변환을 수행합니다.
> 

```tsx
import { PipeTransform, Injectable, ArgumentMetadata, BadRequestException } from '@nestjs/common';

@Injectable()
export class ValidationPipe implements PipeTransform {
  transform(value: any, metadata: ArgumentMetadata) {
    if (!value) {
      throw new BadRequestException('Validation failed');
    }
    return value;
  }
}
```

- Module의 providers에 등록이 필요합니다.
- Parameter나 route에 @UsePipes() 데코레이터로 적용

### Pipes vs pipe

| **항목** | **Pipes** | **pipe** |
| --- | --- | --- |
| **정의** | NestJS에서 요청 데이터를**검증**하거나**변환**하는 구성 요소 | RxJS의**연산자 체인**으로, 비동기 흐름을 처리할 때 사용 |
| **사용 위치** | 요청 본문, 파라미터, 쿼리 등에서**데이터 변환/검증** | Observable을 처리하는**Interceptor**나**서비스**에서 사용 |
| **주요 용도** | 요청 데이터 처리 전에 변환, 검증 | 비동기 데이터 흐름 처리 및 변환 |
| **예시** | `@UsePipes(ParseIntPipe)` | `next.handle().pipe(tap(() =&gt; {...}))` |

### pipe(RxJS의 연산자)

> RxJS에서 **연산자들을 체이닝(chaining)** 하는 데 사용되는 메서드입니다. 이 메서드는 Observable 객체에 **여러 연산자**를 연결하여 데이터를 변형하고 처리할 수 있게 해줍니다.
> 

```tsx
import { of } from 'rxjs';
import { map, filter } from 'rxjs/operators';

of(1, 2, 3, 4, 5)  // 1, 2, 3, 4, 5를 발행하는 Observable
  .pipe(
    filter(x => x % 2 === 0),   // 짝수만 필터링
    map(x => x * 2)              // 각 값을 2배로 변환
  )
  .subscribe(console.log);        // 출력: 4, 8
```

- `pipe()`는 여러 연산자를 인자로 받습니다. 각 연산자는 `Observable`을 반환하며, 이러한 연산자들이 순차적으로 실행됩니다.
- 첫 번째 연산자(`filter`)는 원본 `Observable`의 데이터를 받아 필터링하고, 그 결과는 두 번째 연산자(`map`)로 전달됩니다.
- **각 연산자는 원본 데이터를 변환하거나 필터링**하는데, 이 결과는 순차적으로 연결되어 최종적으로 **구독(subscribe)**을 통해 출력됩니다.
- 자주 사용하는 연산자
    - tap()
        - 사이드 이펙트
        - 값을 변형하지 않고, 어떤 작업(로깅, 디버깅)을 할 때 사용됩니다.
        
        ```tsx
        of(1, 2, 3).pipe(
          tap(x => console.log(`Current value: ${x}`))
        ).subscribe();
        ```
        
    - switchMap() - `아직 이해못함….`
        - 다른 Observable을 반환
        - 원본 스트림의 데이터를 기반으로 새로운 Observable을 반환할 때 사용
        
        ```tsx
        import { of, interval } from 'rxjs';
        import { switchMap } from 'rxjs/operators';
        
        interval(1000).pipe(
          switchMap(val => of(`New data: ${val}`))  // 원본 값에 따라 새로운 Observable을 반환
        ).subscribe(console.log);
        ```
        

### RxJS 연산자란??

> RxJS의 연산자는 Observable(비동기 데이터 스트림, **다양한 이벤트나 데이터 흐름을 다루기 위해 사용**되는 객체)을 변형하거나 처리할 수 있는 함수들을 의미합니다. 이들은 체이닝하여 여러 개의 작업을 순차적으로 처리할 수 있게 해주며, 이를 통해 비동기 데이터 흐름을 쉽게 다룰 수 있습니다.
> 

비동기 데이터 흐름을 처리하고 다루기 위한 라이브러리입니다.

연산자(operators)는 RxJS의 핵심 기능으로, Observables(비동기 스트림 데이터)를 처리하는 데 사용됩니다. 

내가 이해하고 있던 고차함수의 개념입니다.

### @UsePipes

입력 데이터의 변환이나 검증을 처리하는 로직을 포함하며, 요청 처리 전에 데이터를 가공할 수 있게 해줍니다.

```tsx
import { Controller, Post, Body, UsePipes } from '@nestjs/common';
import { ParseIntPipe } from './parse-int.pipe';
import { ValidationPipe } from './validation.pipe';

@Controller('items')
export class ItemsController {
  @Post()
  @UsePipes(ParseIntPipe, ValidationPipe)  // 여러 파이프 적용
  createItem(@Body() createItemDto: CreateItemDto) {
    return `Item ${createItemDto.name} created!`;
  }
}
```

이 예시에서는 `ParseIntPipe`와 `ValidationPipe`가 `createItem` 메서드에 동시에 적용됩니다. 

데이터는 먼저 `ParseIntPipe`를 통해 처리되고, 그 후 `ValidationPipe`가 실행됩니다.

## Middleware

https://docs.nestjs.com/middleware

> 요청 처리 전의 추가 로직을 삽입할 때 사용됩니다. 예를 들어, 로깅이나 인증 처리에 사용할 수 있습니다.
> 

```tsx
import { Injectable, NestMiddleware } from '@nestjs/common';
import { Request, Response, NextFunction } from 'express';

@Injectable()
export class LoggerMiddleware implements NestMiddleware {
  use(req: Request, res: Response, next: NextFunction) {
    console.log('Request...');
    next();
  }
}

//Middleware 적용 예시
@Module({
  imports: [CatsModule],
})
export class AppModule implements NestModule {
  configure(consumer: MiddlewareConsumer) {
    consumer
      .apply(LoggerMiddleware)
      .forRoutes('cats');
  }
}
```

- HTTP 요청을 처리하는 미들웨어
- 사용하고자하는 라우터를 미리 등록해야합니다. 등록하지 않으면 컴파일 에러는 발생하지 않지만, 미들웨어가 적용이 안됩니다.

### @UserMiddleware()

특정 미들웨어를 라우트나 컨트롤러에 적용할 때 사용되는 데코레이터

```tsx
//미들웨어
import { Injectable, NestMiddleware } from '@nestjs/common';
import { Request, Response, NextFunction } from 'express';

@Injectable()
export class LoggingMiddleware implements NestMiddleware {
  use(req: Request, res: Response, next: NextFunction) {
    console.log(`Request made to: ${req.url}`);
    next();  // 다음 미들웨어로 요청을 전달
  }
}
//위의 미들웨어 사용하는 컨트롤러
import { Controller, Get, UseMiddleware } from '@nestjs/common';
import { LoggingMiddleware } from './logging.middleware';

@Controller('example')
export class ExampleController {
  @Get()
  @UseMiddleware(LoggingMiddleware)  // 특정 라우트에 미들웨어 적용
  getExample() {
    return 'This is the example endpoint';
  }
}
```

- `@UseMiddleware(LoggingMiddleware)`는 `LoggingMiddleware`를 `ExampleController`의 `/example` 라우트에 적용합니다.
- 요청이 `/example`로 들어오면 `LoggingMiddleware`가 실행되고, 콘솔에 요청 URL을 로그로 남깁니다.

### @Inject() - 의존성 주입

```tsx
import { Injectable, NestMiddleware, Inject } from '@nestjs/common';
import { Request, Response, NextFunction } from 'express';
import { LoggerService } from './logger.service';  // 의존성 주입할 서비스

@Injectable()
export class LoggingMiddleware implements NestMiddleware {
  constructor(@Inject(LoggerService) private readonly loggerService: LoggerService) {}

  use(req: Request, res: Response, next: NextFunction) {
    this.loggerService.log(`Request made to: ${req.url}`);  // 서비스 사용
    next();
  }
}
```

특정 Service의 의존성을 주입받아 사용할 수 있습니다.

### @UseGuards(), @UseInterceptors()와 미들웨어 결합하기

@UseInterceptors()와도 결합이 가능합니다.

```tsx
import { Injectable, NestMiddleware, UseGuards } from '@nestjs/common';
import { Request, Response, NextFunction } from 'express';
import { AuthGuard } from './auth.guard';

@Injectable()
export class AuthMiddleware implements NestMiddleware {
  @UseGuards(AuthGuard)  // 미들웨어와 가드 결합
  use(req: Request, res: Response, next: NextFunction) {
    // 인증 및 권한 부여 로직
    console.log('Auth Middleware');
    next();
  }
}
```

`@UseGuards()` 데코레이터와 미들웨어를 결합하여 인증 및 권한 부여 로직을 처리할 수 있습니다. `@UseGuards()`는 **라우트 보호**를 위한 데코레이터로, 미들웨어에서 요청이 적절한지 확인한 후, 필요에 따라 `Guard`를 적용할 수 있습니다.

## Decorator

https://docs.nestjs.com/microservices/basics#decorators

> 클래스, 메서드, 매개변수 등에 메타데이터를 추가하는 함수
커스텀 데코레이터도 생성가능합니다.
> 

```tsx
import { createParamDecorator, ExecutionContext } from '@nestjs/common';

export const User = createParamDecorator(
  (data: unknown, ctx: ExecutionContext) => {
    const request = ctx.switchToHttp().getRequest();
    return request.user;
  },
);
```

- 커스텀 데코레이터 생성가능합니다.
- Parameter, Method, Class 등에 적용 가능
- 별도 등록 불필요
- [[사용자 정의 데코레이터](https://www.notion.so/13a3b8b7e1a080eeb725eee236ab365f?pvs=21)](https://www.notion.so/13a3b8b7e1a080eeb725eee236ab365f?pvs=21)

## Exception filters

https://docs.nestjs.com/exception-filters

> 예외를 포착하여 응답 형식을 정의
> 

```tsx
// http-exception.filter.ts
@Catch(HttpException)
export class HttpExceptionFilter implements ExceptionFilter {
  catch(exception: HttpException, host: ArgumentsHost) {
    const ctx = host.switchToHttp();
    const response = ctx.getResponse<Response>();
    const status = exception.getStatus();

    response
      .status(status)
      .json({
        statusCode: status,
        timestamp: new Date().toISOString(),
        message: exception.message,
      });
  }
}
```

- @UserFilters() 데코레이터로 적용 가능, @Catch() 데코레이터를 사용해서 작성
- Module의 providers에 등록 가능

### @Catch

예외 필터 클래스에서 특정 유형의 예외를 처리하도록 지정하는 데 사용됩니다. 

예외 필터는 특정 예외를 캐치하고 그에 맞는 로직을 처리합니다.

내장 클래스 외에도 커스텀 필터를 생성할 수 있습니다.

```tsx
import { ExceptionFilter, Catch, ArgumentsHost, HttpException } from '@nestjs/common';
import { Response } from 'express';

@Catch(HttpException)  // HttpException을 캐치하여 처리
export class HttpExceptionFilter implements ExceptionFilter {
  catch(exception: HttpException, host: ArgumentsHost) {
    const response = host.switchToHttp().getResponse<Response();
    const status = exception.getStatus();
    const message = exception.message;

    response
      .status(status)
      .json({
        statusCode: status,
        message: message,
        timestamp: new Date().toISOString(),
      });
  }
}
//@All - 일반적인 방법으로 모든 예외를 처리하고자 할 때 사용
import { ExceptionFilter, Catch, ArgumentsHost, AllExceptionsFilter } from '@nestjs/common';
import { Response } from 'express';

@Catch()  // 모든 예외를 처리하는 필터
export class AllExceptionsFilter implements ExceptionFilter {
  catch(exception: any, host: ArgumentsHost) {
    const response = host.switchToHttp().getResponse<Response>();
    const status = exception instanceof HttpException ? exception.getStatus() : 500;
    const message = exception.message || 'Internal server error';

    response
      .status(status)
      .json({
        statusCode: status,
        message: message,
        timestamp: new Date().toISOString(),
      });
  }
}
```

위 예시에서 `@Catch(HttpException)` 데코레이터는 `HttpException` 예외를 처리하는 필터로, 해당 예외가 발생하면 `catch` 메서드가 실행되어 클라이언트에게 적절한 응답을 반환합니다.

### @UserFilters()

예외 필터를 컨트롤러나 메서드에 적용할 때 사용됩니다. 

이 데코레이터를 사용하면 특정 컨트롤러나 메서드에서 발생한 예외를 지정된 예외 필터로 처리할 수 있습니다.

```tsx
import { Controller, Get, UseFilters } from '@nestjs/common';
import { HttpExceptionFilter } from './http-exception.filter';

@Controller('cats')
@UseFilters(HttpExceptionFilter)  // CatsController에서 HttpExceptionFilter 사용
export class CatsController {
  @Get()
  findAll() {
    throw new HttpException('Forbidden', 403);
  }
}
```

위 예시에서 `@UseFilters(HttpExceptionFilter)`는 `CatsController`의 모든 메서드에서 발생하는 예외를 `HttpExceptionFilter`로 처리하도록 설정합니다. 

예를 들어, `findAll()` 메서드에서 `HttpException`이 발생하면 `HttpExceptionFilter`가 이를 처리하게 됩니다.

## Gateway

https://docs.nestjs.com/websockets/gateways#overview

> WebSocket 통신을 처리하는 데 사용
> 

```tsx
import { WebSocketGateway, SubscribeMessage, MessageBody } from '@nestjs/websockets';

@WebSocketGateway()
export class ChatGateway {
  @SubscribeMessage('message')
  handleMessage(@MessageBody() message: string, @ConnectedSocket() client: Socket): void {
    console.log(`Received message: ${message}`);
    client.emit('response', `Hello, your message: ${message}`);
  }
}
//@WebSocketGateway()
// : ChatGateway 클래스를 WebSocket 게이트 웨이로 설정한다.
//@SubscribeMessage()
// : client가 message라는 이벤트로 메시지를 보내면 handleMwssage가 실행된다.
//@MessageBody()
// : client가 보낸 메시지 본문을 메세드 파라미터로 전달하기 위해 사용된다.
//@ConnectedSocket()
// : 현재 연결된 WebSocket client를 참조하는 데 사용된다. 
//   이걸 이용해서 특정 client에게만 메세지 전송 가능

```

- @WebSocketGateway() 데코레이터가 필요합니다.
- Module의 providers에 등록 필요, Service 주입 가능
- [Socket.IO](http://socket.io/) 서버와 연결

### OnGatewayConnection / OnGatewayDisconnect

```tsx
import { WebSocketGateway, OnGatewayConnection, OnGatewayDisconnect } from '@nestjs/websockets';
import { Socket } from 'socket.io';

@WebSocketGateway()
export class EventsGateway implements OnGatewayConnection, OnGatewayDisconnect {
  handleConnection(client: Socket): void {
    console.log(`Client connected: ${client.id}`);
  }

  handleDisconnect(client: Socket): void {
    console.log(`Client disconnected: ${client.id}`);
  }
}
//client연결되면 handleConnection 호출
//clinet와 연결이 끊기면 handleDisconnect 호출
```

### AfterInit

```tsx
import { WebSocketGateway, AfterInit } from '@nestjs/websockets';

@WebSocketGateway()
export class EventsGateway implements AfterInit {
  afterInit() {
    console.log('WebSocket gateway initialized!');
  }
}
```

게이트웨이가 초기화된 후에 실행되는 메서드를 지정하는 데 사용됩니다. 

서버가 시작될 때 필요한 초기화 작업을 이 메서드에서 할 수 있습니다.

## Repository

https://docs.nestjs.com/recipes/sql-typeorm

> 데이터베이스 상호작용을 추상화한 계층입니다. TypeORM이나 Prisma와 같은 ORM(Object Relational Mapping) 라이브러리를 통해 데이터를 조회하고 조작하는 기능을 제공합니다.
> 

```tsx
import { EntityRepository, Repository } from 'typeorm';
import { User } from './user.entity';

@EntityRepository(User)
export class UserRepository extends Repository<User> {
  findByName(name: string) {
    return this.findOne({ where: { name } });
  }
}

// user.service
@Injectable()
export class UserService {
  constructor(
    @InjectRepository(UserRepository) private readonly userRepository: UserRepository,
  ) {}

  async getUserByName(name: string) {
    return this.userRepository.findByName(name);
  }
}

//module 등록 예시
@Module({
  imports: [
    TypeOrmModule.forFeature([UserRepository]), // UserRepository를 forFeature로 등록
  ],
  providers: [UserService],
  exports: [UserService], // 다른 모듈에서 사용 가능하게 UserService를 내보냄
})
export class UserModule {}
```

- Module에서 TypeOrmModule.forFeature([Repository])로 등록

### @EntityRepository() - 옛날방식

`TypeORM`에서 `Repository` 클래스를 커스터마이징할 때 사용됩니다. 

일반적으로 `Entity`에 대해 정의된 기본 `Repository`를 확장하고자 할 때 사용됩니다.

### @InjectRepository() - 최신방식

`Repository`를 서비스에 주입할 때 사용되는 데코레이터입니다.

```tsx
import { Injectable } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { UserRepository } from './user.repository';
import { User } from './user.entity';

@Injectable()
export class UserService {
  constructor(
    @InjectRepository(UserRepository)  // UserRepository를 주입받음
    private readonly userRepository: UserRepository,
  ) {}

  // 사용자를 ID로 찾기
  async findOneById(id: number): Promise<User> {
    return this.userRepository.findOne(id);  // Repository 메서드 호출
  }
}
```

### 엔티티에서 사용되는 데코레이터

1. @PrimaryGeneratedColumn()
    
    이 데코레이터는 **기본 키**를 자동으로 생성하는 컬럼을 정의합니다. 
    
    기본적으로 `AUTO_INCREMENT`로 동작합니다.
    
    ```tsx
    @Entity()
    export class User {
      @PrimaryGeneratedColumn()
      //다른 방식을 사용하고 싶을때
      @PrimaryGeneratedColumn('uuid')
      id: number;
    }
    ```
    
2. @PrimaryColumn()
    
    기본 키로 사용되는 컬럼을 정의하는 데 사용
    
    `@PrimaryGeneratedColumn()`과 다르게 자동 증가가 아니라, 수동으로 값을 설정해야 합니다.
    
    ```tsx
    @Entity()
    export class User {
      @PrimaryColumn()
      userId: string;
    }
    ```
    
3. @Column()
    
    이 데코레이터는 **일반 컬럼**을 정의합니다. 
    
    DB의 table에서 해당 필드를 정의하며, 타입, 길이, 고유성 등의 속성을 설정할 수 있습니다.
    
    ```tsx
    @Entity()
    export class User {
      @PrimaryGeneratedColumn()
      id: number;
    
      @Column()
      name: string;
    
      @Column()
      email: string;
      //속성 추가 방식
      @Column({ length: 100 })
    	name: string;
    
    	@Column({ type: 'int', nullable: true })
    	age: number | null;
    }
    ```
    
    주요 속성:
    
    - `type`: 컬럼의 데이터 타입을 설정 (예: `string`, `int`, `boolean`, `date`, `json` 등)
    - `length`: 문자열 타입 컬럼의 길이를 설정 (예: `varchar(255)`)
    - `default`: 기본값을 설정
    - `nullable`: 값이 `null`일 수 있는지 여부를 설정
    - `unique`: 값이 고유해야 하는지 여부를 설정
4. @CreateDateColumn(), @UpdateDateColumn()
    
    이 데코레이터는 **생성일/수정일**을 나타내는 컬럼을 자동으로 생성합니다. 
    
    값은 해당 엔티티가 처음 저장될 때 / 업데이트될 때마다 자동으로 설정
    
    ```tsx
    @Entity()
    export class User {
      @PrimaryGeneratedColumn()
      id: number;
    
      @CreateDateColumn()
      createdAt: Date;
      
      @UpdateDateColumn()
      updatedAt: Date;
    }
    ```
    
5. @VersionColumn()
    
    이 데코레이터는 **낙관적 락**을 구현하는 데 사용됩니다. 
    
    `@VersionColumn()`을 사용하면 해당 컬럼이 버전 번호를 관리하여 동시에 여러 사용자가 동일한 레코드를 수정하는 것을 방지할 수 있습니다.
    
    ```tsx
    @Entity()
    export class User {
      @PrimaryGeneratedColumn()
      id: number;
    
      @VersionColumn()
      version: number;
    }
    ```
    
6. @ManyToOne(), @OneToMany(), @ManyToMany(), @OneToOne()
    
    엔티티 간의 **관계를 정의**하는 데 사용
    
    각 관계는 데이터베이스에서 외래 키를 사용하여 연결됩니다.
    
    - @JoinTable()
        
        **다대다(ManyToMany)** 관계에서, 테이블 간의 관계를 나타내는 중간 테이블을 생성할 때 사용됩니다.
        
        ```tsx
        @Entity()
        export class Post {
          @PrimaryGeneratedColumn()
          id: number;
        
          @ManyToMany(() => Tag)
          @JoinTable()  // 중간 테이블을 설정
          tags: Tag[];
        }
        ```
        
    - @JoinColumn()
        
        **일대일 관계**나 **다대일 관계**에서 외래 키 컬럼을 정의할 때 사용됩니다.
        
        ```tsx
        @Entity()
        export class UserProfile {
          @PrimaryGeneratedColumn()
          id: number;
        
          @OneToOne(() => User)
          @JoinColumn()  // 외래 키 컬럼 설정
          user: User;
        }
        ```
        
    
    ```tsx
    //@ManyToOne()
    @Entity()
    export class Post {
      @PrimaryGeneratedColumn()
      id: number;
    
      @ManyToOne(() => User, (user) => user.posts)
      user: User;
    }
    //@OneToMany()
    @Entity()
    export class User {
      @PrimaryGeneratedColumn()
      id: number;
    
      @OneToMany(() => Post, (post) => post.user)
      posts: Post[];
    }
    //@ManyToMany()
    @Entity()
    export class Post {
      @PrimaryGeneratedColumn()
      id: number;
    
      @ManyToMany(() => Tag, (tag) => tag.posts)
      @JoinTable()
      tags: Tag[];
    }
    //@OneToOne()
    @Entity()
    export class UserProfile {
      @PrimaryGeneratedColumn()
      id: number;
    
      @OneToOne(() => User)
      @JoinColumn()
      user: User;
    }
    ```
    
7. @Index()
    
    데이터베이스 테이블에서 인덱스를 생성할 때 사용
    
    ```tsx
    @Entity()
    @Index("idx_name", ["name", "email"])  // name과 email 컬럼에 인덱스 추가
    export class User {
      @PrimaryGeneratedColumn()
      id: number;
    
      @Column()
      name: string;
    
      @Column()
      email: string;
    }
    ```
    

## Subscriber

https://docs.nestjs.com/techniques/database#subscribers

> **Event-driven** 프로그래밍을 위한 클래스입니다. 데이터베이스 이벤트나 애플리케이션 이벤트에 응답하여 작업을 수행할 수 있습니다. 예를 들어, `TypeORM`에서는 특정 엔티티의 변화가 있을 때 이를 감지하고, 이벤트를 처리하는 **Subscriber**를 구현할 수 있습니다.
> 

```tsx
import { EntitySubscriberInterface, EventSubscriber, InsertEvent } from 'typeorm';
import { User } from './user.entity';

@EventSubscriber()
export class UserSubscriber implements EntitySubscriberInterface<User> {
  listenTo() {
    return User;
  }

  beforeInsert(event: InsertEvent<User>) {
    console.log('Before user insert:', event.entity);
  }
}

//모듈 설정
@Module({
  imports: [
    TypeOrmModule.forRoot({
      type: 'mysql',  // MySQL 사용 예시
      host: 'localhost',
      port: 3306,
      username: 'root',
      password: 'password',
      database: 'test',
      entities: [User],  // 엔티티 등록
      subscribers: [UserSubscriber],  // Subscriber 등록
      synchronize: true,
    }),
    TypeOrmModule.forFeature([User]),  // 엔티티 등록
  ],
})
export class AppModule {}
```

- `@EventSubscriber()` 데코레이터를 사용하여 클래스에 이벤트 구독 기능을 활성화
- Module의 providers에 등록 필요
- DB연결할 때 subscribers도 등록해줘야합니다.

### 관련 데코레이터

```tsx
import { EntitySubscriberInterface, EventSubscriber, BeforeInsert } from 'typeorm';
import { User } from './user.entity';

@EventSubscriber()
export class UserSubscriber implements EntitySubscriberInterface<User> {
  listenTo() {
    return User;
  }

  @BeforeInsert()
  beforeInsert(event: InsertEvent<User>) {
    console.log('Before Insert event:', event.entity);
    // 엔티티 삽입 전에 실행되는 로직을 작성할 수 있습니다.
  }
}
```

- **`@EventSubscriber()`**: 해당 클래스를 Subscriber로 정의합니다.
- **`@BeforeInsert()`**: 엔티티 삽입 전에 호출됩니다.
- **`@BeforeUpdate()`**: 엔티티 업데이트 전에 호출됩니다.
- **`@BeforeRemove()`**: 엔티티 삭제 전에 호출됩니다.
- **`@AfterInsert()`**: 엔티티 삽입 후에 호출됩니다.
- **`@AfterUpdate()`**: 엔티티 업데이트 후에 호출됩니다.
- **`@AfterRemove()`**: 엔티티 삭제 후에 호출됩니다.
- **`@AfterLoad()`**: 엔티티 로드 후에 호출됩니다.

# 정리

## 기본 흐름

1. **Module**
    - 애플리케이션에서 기능별로 모듈을 생성합니다.
    - 각 모듈은 Service, Controller, Repository 등을 포함합니다.
    - 모듈은 서비스, 컨트롤러, 프로바이더 등을 등록하여 다른 모듈에서 사용할 수 있도록 합니다.
2. **Controller → Service**
    - 컨트롤러는 클라이언트의 HTTP 요청을 받습니다.
    - 컨트롤러는 서비스를 사용하여 비즈니스 로직을 처리합니다.
    - 서비스는 Repository나 다른 의존성 서비스를 주입받고 데이터를 처리합니다.
3. **Service → Repository**
    - 서비스는 비즈니스 로직을 처리합니다. 데이터베이스와의 상호작용을 위해 Repository를 사용하여 데이터를 가져오거나 저장합니다.
    - Repository는 ORM을 통해 데이터베이스와 직접 연결되어 데이터를 처리합니다.
4. **Middleware → Guard → Interceptor → Pipe**
    - 미들웨어는 요청을 처리하기 전에 실행되며, 요청의 흐름을 수정하거나 로그를 기록하는 등의 역할을 합니다.
    - 가드는 인증 및 권한을 검사하여 요청을 처리할 수 있는지 결정합니다.
    - 인터셉터는 요청/응답을 가로채고, 데이터를 변형하거나, 로깅, 트랜잭션 관리 등의 작업을 수행합니다.
    - 파이프는 유효성 검사, 변환 작업 등을 처리합니다.
5. **Decorator**
    - 데코레이터는 클래스를 정의할 때, 함수나 메서드에 추가적인 메타데이터를 부여하는 데 사용됩니다.
    - 예를 들어, @Get(), @Post()와 같은 HTTP 경로를 지정하는 데코레이터는 컨트롤러에서 사용됩니다.
    - Custom Decorators도 만들어서, 예를 들어 @User()와 같은 데코레이터로 컨트롤러의 파라미터를 처리할 수 있습니다.
6. **Guard / Interceptor / Pipe / Filter / Gateway**
    - 가드는 컨트롤러나 라우트에 @UseGuards()로 적용합니다.
    - 인터셉터는 @UseInterceptors()로 적용하여 요청과 응답을 처리합니다.
    - 파이프는 @UsePipes()로 데이터 유효성 검사 및 변환을 수행합니다.
    - 필터는 예외 처리 후 결과를 사용자에게 반환하기 전에 응답 형식을 수정합니다.
    - 게이트웨이는 실시간 양방향 통신을 처리하는 데 사용되며, WebSocket 이벤트를 구독하고 처리합니다.

## 종속 관계

1. **모듈을 구성하는 흐름**
    - **모듈** → **서비스** → **컨트롤러**
    - 예시: `UserModule`은 `UserService`와 `UserController`를 포함하며, 이들은 `UserRepository`와 연동되어 데이터베이스와 상호작용합니다.
2. **미들웨어, 가드, 인터셉터, 파이프의 관계**
    - **미들웨어**: 요청 전처리 (`LoggerMiddleware` 등)
    - **가드**: 인증 및 권한 검사 (`AuthGuard` 등)
    - **인터셉터**: 요청/응답 로깅 및 트랜잭션 처리 (`LoggingInterceptor` 등)
    - **파이프**: 요청 데이터 검증 및 변환 (`ValidationPipe` 등)
3. **디펜던시 주입(Dependency Injection)**
    - 각 컴포넌트는 **모듈**에 등록되어야 하며, **컨트롤러**나 **서비스**에서 **주입받기** 위해 `constructor`를 사용하여 DI를 처리합니다.

### 참고자료

chatGPT, Claude, 공식문서