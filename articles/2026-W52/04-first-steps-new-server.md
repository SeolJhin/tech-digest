# First Steps on a New Server

- 링크: https://david.alvarezrosa.com/posts/first-steps-on-a-new-server/
- 출처: David Álvarez Rosa, 2026-05-17
- 주제: 셀프 호스팅, 리눅스 서버
- 읽은 범위: 전문

새 Debian 서버를 받았을 때 순서대로 할 일을 적은 개인 점검표.

## 핵심 내용

1. 큰 루트 파티션 하나와 넉넉한 스왑으로 설치하고, DNS에 A와 AAAA 레코드를 건다.
2. root 비밀번호를 바꾸고 전체 업데이트한 뒤, sudo 권한의 일반 사용자를 만든다.
3. dotfiles와 셸을 먼저 맞춘다.
4. SSH 키를 등록하고, 접속을 확인한 다음 비밀번호 로그인을 끈다.
5. 시간대, 로캘, 호스트 이름을 정한다.
6. `ufw`로 들어오는 연결을 막고 22번만 연다.
7. `unattended-upgrades`로 보안 업데이트를 자동화하고 `fail2ban`을 켠다.
8. nginx를 설치해 80번을 열고, certbot으로 HTTPS를 적용한다.

## 분석

방화벽을 켜기 전에 SSH부터 허용하라는 식으로 순서와 주의할 점이 같이 있어서 그대로 따라 하기 좋다. 비밀번호 로그인은 적어도 root에서 끄라고 하는데, 키 접속을 확인했다면 모든 사용자에게 `PasswordAuthentication no`를 적용하는 편이 낫다.

백업, 모니터링, 디스크 용량 알림은 나오지 않는다. 글에는 없지만 Docker로 포트를 열면 ufw 규칙을 우회할 수 있으니 같이 확인한다.

## 해볼 것

이 순서를 Ansible이나 셸 스크립트로 옮겨, 서버를 다시 만들어도 같은 상태가 되게 한다.
