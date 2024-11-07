- 프로젝트 패키지 매니저를 yarn berry 로 결정 한 뒤 우리는 또다시 2가지 방식을 골라야했다.
- **zero-instal**l 방식과 **Non-zero-install** 방식이다.
- 프로젝트 세팅 초기 `git clone` 후 `yarn install`을 하지 않아도 된다는 zero-install 방식의 장점에 끌렸으나 **yarn berry 4** 이후 부터 zero-install은 더 이상 default 설정이 아니게 변경 되었다는 점을 발견했다
- zero-install 이 default 설정이 아니게 되었다는 점은 사람들이 zero-install 에 관해 불만이 생겼다는 뜻으로 해석 했으며 어떠한 부분에서 문제점이 존재했는지 파악해보자

## Zero-install 은 왜 못생겼는가

- zero-install 의 원리는 이러하다

```jsx
.yarn/
  ├── cache/          # 오프라인 캐시 (의존성 zip 파일들)
  ├── releases/       # Yarn 자체 릴리즈
  ├── plugins/        # Yarn 플러그인들
  └── sdks/           # 개발 도구 통합
.pnp.cjs             # Plug'n'Play 런타임
.yarnrc.yml          # Yarn 설정
```

```jsx
# Zero Install을 사용할 때 (.gitignore)
!.yarn/cache
!.yarn/patches
!.yarn/plugins
!.yarn/releases
!.yarn/sdks
!.yarn/versions
!.pnp.*

# Zero Install을 사용하지 않을 때 (.gitignore)
.yarn/cache
.yarn/install-state.gz
.pnp.*
```

- zero-install을 설정할 때와 설정하지 않을 때 `.gitignore`  파일의 차이점이 보일 것이다.
- `.yarn/cache`  파일은 Yarn Berry 에서 사용하는 의존성 패키지들의 캐시 저장소로 zero-install 시 해당 파일을 `git`에 올려 별도의 설치 과정 없이 라이브러리를 사용할 수 있게 해준다.
- 즉 라이브러리 의존성에 관련된 파일들을 모두 `git`에 올려 별도의 install 과정 없이 사용 가능하게 해준다
- 하지만 위 과정에서 `node_modules`  방식에 비해 용량이 압축되었다 해도 엄청 가벼운 수준 까지는 아니라는 점이다.
- 이것저것 추가된 무거운 프로젝트의 경우 의존성이 500mb 를 넘는 경우도 존재하며 위 문제를 해결하기 위해 git lfs 와 같은 별도의 솔루션을 채택한다.
- 이러한 이유로 현재 zero-install 방식은 default 방식에서 밀려나게 되었다.

## 우리가 zero-install 을 사용하지 않는 이유

### Git 저장소 크기 문제

```jsx
# Zero Install 사용 시
.yarn/
  └── cache/    # 수백 MB 이상의 캐시 파일
                # 모든 의존성 패키지가 .zip 파일로 저장

# Zero Install 미사용 시
.yarn/          # 기본 설정 파일만 포함
.yarnrc.yml     # 훨씬 작은 저장소 크기
```

- 프로젝트 세팅 초기 Git 저장소 크기 문제가 발생하지 않지만 추후 프로젝트를 확장할 시 git 저장소 크기 문제가 발생할 가능성이 있음