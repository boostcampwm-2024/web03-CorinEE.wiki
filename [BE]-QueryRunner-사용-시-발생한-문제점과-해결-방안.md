## 1. 트랜잭션 커밋 누락 문제

### 문제 상황

매수 로직을 구현하는 과정에서 거래 완료 후 `queryRunner.commitTransaction()`을 호출하지 않아 완료된 거래가 데이터베이스에 반영되지 않는 문제가 발생했습니다.

### 해결 방안

```tsx
try {
  await queryRunner.startTransaction('READ COMMITTED');

  // 거래 로직 수행
  // ...

  // 트랜잭션 커밋 추가
  await queryRunner.commitTransaction();
  return true;
} catch (error) {
  if (queryRunner.isTransactionActive) {
    await queryRunner.rollbackTransaction();
  }
  throw error;
}

```

## 2. 트랜잭션 격리 수준 설정 미비

### 문제 상황

트랜잭션 시작 시 격리 수준을 명시적으로 설정하지 않아, 데이터 일관성 보장이 불확실했습니다.

### 해결 방안

```tsx
// 명시적으로 READ COMMITTED 격리 수준 설정
await queryRunner.startTransaction('READ COMMITTED');

```

## 3. 부적절한 데이터 업데이트 방식

### 문제 상황

데이터 업데이트 시 변경된 필드만 업데이트하지 않고 전체 데이터를 업데이트하여, 다른 프로세스에서 변경한 데이터가 덮어씌워지는 문제가 발생했습니다.

### 해결 방안

변경이 필요한 필드만 업데이트하는 방식으로 수정:

```tsx
// 잘못된 방식
await this.assetRepository.save({
  ...asset,
  quantity: newQuantity,
  price: newPrice
});

// 개선된 방식
await this.assetRepository.update(
  { id: asset.id },
  {
    quantity: newQuantity,
    price: newPrice
  }
);

// 또는 증분 업데이트 사용
await this.assetRepository.increment(
  { id: asset.id },
  'quantity',
  additionalQuantity
);

```

## 개선된 전체 코드 구조

```tsx
async executeTrade(bidDto, order, tradeData) {
  const queryRunner = this.dataSource.createQueryRunner();

  try {
    await queryRunner.connect();
    await queryRunner.startTransaction('READ COMMITTED');

    // 1. 거래 수량 검증
    const buyQuantity = Math.min(tradeData.quantity, order.ask_size);
    if (buyQuantity < 0.00000001) {
      await queryRunner.commitTransaction();
      return true;
    }

    // 2. 자산 업데이트 (부분 업데이트 방식)
    const asset = await this.assetRepository.findOne({
      where: { account: { id: account.id }, assetName: typeReceived },
      lock: { mode: 'pessimistic_write' }
    });

    if (asset) {
      await this.assetRepository.increment(
        { id: asset.id },
        'quantity',
        buyQuantity
      );
    } else {
      await this.assetRepository.createAsset(/* ... */);
    }

    // 3. 거래 내역 업데이트
    await this.tradeHistoryRepository.createTradeHistory(/* ... */);

    // 4. 트랜잭션 커밋
    await queryRunner.commitTransaction();
    return true;

  } catch (error) {
    if (queryRunner.isTransactionActive) {
      await queryRunner.rollbackTransaction();
    }
    throw error;
  } finally {
    await queryRunner.release();
  }
}

```

## 주요 개선 사항 요약

1. 트랜잭션 관리
    - 명시적인 커밋/롤백 처리
    - 격리 수준 명시적 설정
2. 데이터 업데이트 방식
    - 부분 업데이트 패턴 적용
    - 증분 업데이트 사용
    - 동시성 제어를 위한 락 추가
3. 에러 처리
    - 트랜잭션 상태 확인
    - 적절한 에러 로깅
    - 리소스 해제 보장

이러한 개선을 통해 데이터 일관성과 안정성이 크게 향상되었습니다.

### 부록 QueryRunner란 ??

- 격리된 데이터베이스 연결을 제공합니다
- 트랜잭션 관리를 담당합니다
- 여러 데이터베이스 작업을 원자적으로 실행할 수 있게 해줍니다
- 롤백 기능을 통해 데이터 일관성을 보장합니다
- 리소스 관리(연결 해제)를 담당합니다