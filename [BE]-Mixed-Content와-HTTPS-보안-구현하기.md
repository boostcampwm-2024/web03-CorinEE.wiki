# Mixed Content와 HTTPS 보안 구현하기

배포 환경에서 Mixed Content에러를 만나 해당 에러에 대해 학습을 하고 해결해 나가는 과정을 정리했습니다.

## Mixed Content Error란?

HTTPS로 실행되고 있는 웹 페이지에서 HTTP 리소스를 로드하려고 할 때 발생하는 보안 관련 에러입니다. 이는 브라우저에서 보안상의 이유로 차단하는데, HTTPS 페이지 내에서 안전하지 않은 HTTP 콘텐츠를 차단하여 사용자를 보호하기 위함입니다.

## 발생 원인과 위험성

1. **보안 위협**
    - HTTPS는 통신 내용을 암호화하여 중간자 공격을 방지합니다
    - HTTP 리소스는 암호화되지 않은 채로 전송되어 데이터 탈취나 변조가 가능합니다
    - 전체 페이지의 보안이 약화될 수 있습니다
2. **신뢰도 문제**
    - 사용자들은 HTTPS 페이지에서 모든 통신이 안전할 것으로 기대합니다
    - Mixed Content는 이러한 신뢰를 깨뜨릴 수 있습니다
    - 브라우저에서 보안 경고를 표시하여 사용자 경험을 해칠 수 있습니다

## 해결 방법

1. **리소스 URL 수정**
    - HTTP 리소스를 전부 HTTPS로 변경합니다
    - 상대 경로(`/images/photo.jpg`)를 사용하여 현재 프로토콜을 자동으로 따르게 합니다
2. **보안 정책 설정**
    - Content Security Policy (CSP) 설정으로 HTTPS가 아닌 리소스를 차단합니다
    
    ```
    Content-Security-Policy: upgrade-insecure-requests
    
    ```
    
    - HSTS를 사용하여 HTTPS 강제 적용:
    
    ```
    Strict-Transport-Security: max-age=31536000; includeSubDomains
    
    ```
    

## Nginx를 통한 구현

Nginx로 Mixed Content를 효과적으로 처리할 수 있습니다. 제가 실제로 구현한 설정을 공유하겠습니다:

```
http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    upstream api_servers {
        server corinee_server_1:3000 weight=4 max_fails=3 fail_timeout=30s;
        keepalive 300;
        keepalive_requests 1000;
        keepalive_timeout 75s;
    }

    server {
        listen 80;
        listen 443 ssl;
        server_name corinee.site www.corinee.site;

        # SSL 설정
        ssl_certificate /etc/letsencrypt/live/corinee.site/fullchain.pem;
        ssl_certificate_key /etc/letsencrypt/live/corinee.site/privkey.pem;

        # SSL 보안 강화 설정 추가
        ssl_protocols TLSv1.2 TLSv1.3;
        ssl_prefer_server_ciphers on;
        ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384;

        # HSTS 설정 추가
        add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

        location / {
            root /usr/share/nginx/html;
            index index.html index.htm;
            try_files $uri $uri/ /index.html;
        }

        location /api {
            proxy_pass http://api_servers;

            # 프록시 설정
            proxy_next_upstream error timeout http_500 http_502 http_503 http_504;
            proxy_next_upstream_tries 3;
            proxy_next_upstream_timeout 10s;

            # 타임아웃 설정
            proxy_connect_timeout 10s;
            proxy_send_timeout 10s;
            proxy_read_timeout 10s;

            # 웹소켓 지원
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection 'upgrade';

            # 헤더 설정
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;

            # CORS 설정
            add_header 'Access-Control-Allow-Origin' '<https://www.corinee.site>' always;
            add_header 'Access-Control-Allow-Methods' 'GET, POST, OPTIONS' always;
            add_header 'Access-Control-Allow-Headers' 'DNT,User-Agent,X-Requested-With,If-Modified-Since,Cache-Control,Content-Type,Range,Authorization' always;
            add_header 'Access-Control-Expose-Headers' 'Content-Length,Content-Range' always;
        }
    }
}

```

### 보안 강화를 위한 추가 설정

1. **SSL 세션 캐시 설정**

```
ssl_session_cache shared:SSL:10m;
ssl_session_timeout 10m;

```

1. **DH 파라미터 강화**

```
ssl_dhparam /etc/nginx/dhparam.pem;

```

1. **OCSP Stapling 활성화**

```
ssl_stapling on;
ssl_stapling_verify on;
resolver 8.8.8.8 8.8.4.4 valid=300s;

```

1. **XSS 방어 헤더 추가**

```
add_header X-XSS-Protection "1; mode=block";
add_header X-Content-Type-Options nosniff;

```

## 실제 적용 시 주의사항

1. **단계적 전환**
    - 모든 리소스를 한번에 HTTPS로 전환하기보다는 중요도에 따라 단계적으로 진행
    - 전환 과정에서 발생할 수 있는 문제를 미리 테스트
2. **모니터링**
    - 브라우저 개발자 도구의 콘솔에서 Mixed Content 경고 확인
    - 서비스 로그에서 HTTP 요청 모니터링
3. **백업 계획**
    - 문제 발생 시 빠른 롤백이 가능하도록 이전 설정 백업
    - 점진적인 변경으로 리스크 최소화

이러한 방식으로 Mixed Content 문제를 해결하고 보안을 강화할 수 있었습니다.