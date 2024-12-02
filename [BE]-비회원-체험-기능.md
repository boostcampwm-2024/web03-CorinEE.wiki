# 개요

### **현재 문제점**

- 특정 Admin 계정을 공유하여 비회원 체험을 제공하는 방식은 보안 및 관리 측면에서 한계가 있음.
    - **보안 문제**: 동일 계정을 여러 사용자가 공유하면 민감한 정보 노출 가능성.
    - **관리 문제**: 활동 로그 추적 및 권한 관리의 어려움.

### **개선 방안**

1. **일시적인 계정 생성**
    - 비회원 체험 요청 시 임시 계정을 자동 생성.
    - 계정은 UUID 또는 무작위 생성된 고유 ID를 사용해 생성.
2. **세션 만료 시 처리**
    - **로그아웃** 또는 **시간 만료** 시:
        - 해당 계정을 데이터베이스에서 삭제.
        - 관련 세션 정보도 함께 제거.
3. **시간 만료 구현**
    - 임시 계정 생성 시 만료 시간을 설정 (24시간).
    - Redis 또는 DB에서 TTL(Time-to-Live) 설정을 활용해 자동 삭제.

# auth.module

## user.entity

```tsx
@Entity()
@Unique(['username'])
export class User extends BaseEntity {
	@PrimaryGeneratedColumn()
	id: number;

	@Column({ default: false })
	isGuest: boolean;
```

- user.entity에 `isGeust` 컬럼 추가

## auth.service

```tsx
  async guestSignIn(): Promise<{
    access_token: string;
    refresh_token: string;
  }> {
    const guestName = `guest_${uuidv4()}`;
    await this.registerGuestUser(guestName);

    const guestUser = await this.findUserByUsername(guestName);
    await this.cacheGuestUser(guestUser.id);

    return this.generateTokens(guestUser.id, guestUser.username);
  }
```

- 게스트 로그인시 `guestSignIn()`으로 함수 분리

```tsx
  private async cacheGuestUser(userId: number): Promise<void> {
    await this.redisRepository.setAuthData(
      `guest:${userId}`,
      JSON.stringify({ userId }),
      GUEST_ID_TTL,
    );
  }
```

- redis에 만료시간 저장

```tsx
  async logout(userId: number): Promise<{ message: string }> {
    await this.redisRepository.deleteAuthData(`refresh:${userId}`);
    const user = await this.findUserById(userId);
    if (user.isGuest) {
      await this.userRepository.delete({ id: userId });
      return { message: 'Guest user data successfully deleted' };
    }
    return { message: 'User logged out successfully' };
  }
```

- 비회원 계정 로그아웃시 데이터 삭제

# schedule.module

## clean-up.service.ts

```tsx
async cleanupExpiredGuests(): Promise<void> {
    this.logger.log('Expired guest cleanup started.');
  
    // 1. 데이터베이스에서 모든 게스트 유저 가져오기
    const guestUsers = await this.userRepository.find({ where: { isGuest: true } });
  
    for (const user of guestUsers) {
      try {
        // 2. Redis에서 해당 유저 키 확인
        const redisKey = `guest:${user.id}`;
        const redisData = await this.redisRepository.getAuthData(redisKey);
  
        if (!redisData) {
          // Redis에 데이터가 없으면 유저 삭제
          await this.userRepository.delete({ id: user.id });
          this.logger.log(`Deleted guest user from DB with ID: ${user.id}`);
        }
      } catch (error) {
        this.logger.error(`Error cleaning up guest user with ID: ${user.id}`, error.stack);
      }
    }
  
    this.logger.log('Expired guest cleanup finished.');
  }
  

  @Cron('0 */30 * * * *') // 30분 마다 실행
  async handleCron(): Promise<void> {
    this.logger.log('Running scheduled guest cleanup...');
    await this.cleanupExpiredGuests();
  }
```

- crontab을 활용하여 정해진 시간마다 비활성된 비회원계정 조회
1. db에서 모든 비회원 유저를 가져옴
2. rediskey를 조회하여 아직 redis db에 비회원계정 정보가 남아있는지 확인
3. redis에 데이터가 없으면 만료되었다는 뜻으로 비회원계정 db 삭제

## 마치며

이번 개선 방안을 통해 비회원 체험 기능의 **보안성**과 **운영 효율성**을 동시에 강화할 수 있습니다.

특정 계정을 공유하는 기존 방식에서 벗어나, 사용자별로 임시 계정을 생성하고 이를 시간 만료 또는 로그아웃 시 자동으로 삭제하는 구조로 전환함으로써, 민감한 정보 노출 위험을 최소화하고, 관리 부담을 줄일 수 있습니다.