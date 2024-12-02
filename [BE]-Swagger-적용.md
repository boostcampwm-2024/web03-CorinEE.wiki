# 개요

![image](https://github.com/user-attachments/assets/8041c7cb-21fb-4a4a-9112-1a131fcae458)

### Swagger 설치 이유

1. **API 명세 자동화**
    - 노션 등 문서 도구로 작성한 API 명세서는 사람이 직접 관리하기 때문에 실수나 누락이 발생할 가능성이 큽니다.
    - Swagger를 활용하면 API 명세를 코드 기반으로 자동 생성하여, 실수와 불일치를 줄일 수 있습니다.
2. **효율적인 소통**
    - 클라이언트와 서버 개발자 간의 명확한 API 명세 제공으로 커뮤니케이션 비용을 줄이고 오해를 방지할 수 있습니다.
    - Swagger UI를 통해 API 동작을 시각적으로 확인하고 테스트할 수 있어 협업이 원활해집니다.
3. **유지보수 용이성**
    - API 변경 사항이 코드와 문서에 동시에 반영되므로 업데이트가 간편하고, 최신 상태를 유지할 수 있습니다.
    - 다양한 언어와 프레임워크를 지원하여 프로젝트의 확장성과 호환성을 높일 수 있습니다.

# Swagger설치 및 구현

```tsx
yanr add @nestjs/swagger
```

- ts에서 `@nest/swagger` 를 계속 인식하지 못하는 문제가 발생하였습니다.
- 알고보니 root 폴더에서 설치하고 server packages에서 설치하지 않아서 인식하지 못하는 문제였습니다. 🥵

![image](https://github.com/user-attachments/assets/129b011c-e68c-4608-b90e-4393d6b3d6af)

## main.ts

- **Swagger 설정 구성**:
    
    ```tsx
      const config = new DocumentBuilder()
        .setTitle('CorinEE API example')
        .setDescription('CorinEE API description')
        .setVersion('1.0')
        .addTag('corinee')
        .addBearerAuth(
          {
            type: 'http',
            scheme: 'bearer',
            bearerFormat: 'JWT',
            description: 'Access token used for authentication',
          },
          'access-token',
        )
        .build();
    ```
    
    - `DocumentBuilder`는 Swagger 문서의 설정을 구성하는 도우미 클래스입니다.
    - `.setTitle()`, `.setDescription()`, `.setVersion()`, `.addTag()` 메서드로 Swagger 문서의 제목, 설명, 버전, 태그를 설정합니다.
- **Swagger 문서 생성**:
    
    ```tsx
    const documentFactory = () => SwaggerModule.createDocument(app, config);
    ```
    
    - Swagger 문서를 생성하는 팩토리 함수 `documentFactory`는 `SwaggerModule.createDocument()`를 호출하여 앱과 설정을 기반으로 Swagger 문서를 생성합니다.
- **Swagger UI 설정**:
    
    ```tsx
    SwaggerModule.setup('api', app, documentFactory);
    ```
    
    - Swagger UI를 `/api` 경로에 설정하여, `/api`로 접근할 때 Swagger 문서를 볼 수 있게 합니다.

## controller.ts

```tsx

  @Get('calculate-percentage-bid/:moneyType')
  @ApiOperation({ summary: '구매 퍼센트 계산' })
  @ApiParam({ name: 'moneyType', description: '화폐 타입', example: 'KRW' })
  @ApiQuery({ name: 'percent', description: '퍼센트', example: 50 })
  @ApiResponse({ status: HttpStatus.OK, description: '구매 퍼센트 계산 결과' })
  calculatePercentBid(
    @Request() req,
    @Param('moneyType') moneyType: string,
    @Query('percent') percent: number,
  ) {
    return this.bidService.calculatePercentBuy(req.user, moneyType, percent);
  }

  @Post('bid')
  @ApiOperation({ summary: '구매 주문 생성' })
  @ApiBody({ type: TradeDto })
  @ApiResponse({
    status: HttpStatus.CREATED,
    description: '구매 주문 생성 성공',
  })
  @ApiResponse({ status: HttpStatus.BAD_REQUEST, description: '잘못된 요청' })
  @ApiResponse({
    status: HttpStatus.UNPROCESSABLE_ENTITY,
    description: '처리 불가능한 엔티티',
  })
  @ApiResponse({
    status: HttpStatus.INTERNAL_SERVER_ERROR,
    description: '서버 오류',
  })
  async bidTrade(@Request() req, @Body() bidDto: TradeData) {
    return this.bidService.createBidTrade(req.user, bidDto);
  }
```

- **@ApiOperation**
    - API의 간략한 설명과 목적을 요약합니다.
    - 예: `'구매 퍼센트 계산'`, `'구매 주문 생성'`
- **@ApiParam**
    - `Path Parameter`를 문서화합니다.
    - 예: `moneyType`의 설명과 예시를 명시.
- **@ApiQuery**
    - `Query Parameter`를 문서화합니다.
    - 예: `percent`의 설명과 예시를 명시.
- **@ApiBody**
    - 요청 바디의 데이터 타입과 구조를 명시합니다.
    - 예: `TradeDto` 타입을 설명.
- **@ApiResponse**
    - API 응답 상태 코드와 메시지를 문서화합니다.
    - 예: 성공 및 실패 시 예상되는 상태 코드와 메시지.

이처럼 Swagger를 활용하여  API의 구조와 동작을 명확히 정의할 수 있어, 클라이언트와 서버 간의 원활한 협업을 도울 수 있습니다.

## Authorizations

![image](https://github.com/user-attachments/assets/55e2a9a2-306d-4c8e-af15-e1b7cca061ac)

```tsx
    .addBearerAuth(
      {
        type: 'http',
        scheme: 'bearer',
        bearerFormat: 'JWT',
        description: 'Access token used for authentication',
      },
      'access-token',
    )
    .build();
```

Swagger 설정에서 Bearer 인증을 추가하는 부분입니다. 이를 통해 API가 JWT(즉, JSON Web Token)를 활용한 인증 방식을 사용할 수 있도록 정의합니다.

### **Swagger 적용 결과**

- Swagger UI에서 **Authorize** 버튼이 활성화됩니다.
- `Authorization` 헤더에 Bearer Token을 자동으로 추가하여 API 요청을 보낼 수 있습니다.
- 사용자 또는 개발자가 API 호출 시 인증 토큰을 손쉽게 입력하고 테스트할 수 있습니다.