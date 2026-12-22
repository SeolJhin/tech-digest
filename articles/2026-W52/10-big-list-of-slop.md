# The Big List of Slop

- 링크: https://ohadravid.github.io/posts/2026-11-list-of-slop/
- 출처: Ohad Ravid, 2026-11-30
- 주제: 코드 리뷰, AI 코딩
- 읽은 범위: 전문

"그럴듯하지만 가치 없는 코드"를 유형별로 이름 붙이고 처방까지 적은 목록.

## 핵심 내용

| 유형 | 무엇인가 | 처방 |
| --- | --- | --- |
| MacGyver Class (매우 위험) | 락과 소켓처럼 흔한 부품을 묶은 어설픈 저수준 클래스 | 설계를 고친다 |
| Sneaky Dict (매우 위험) | 타입 없는 dict로 값을 몰래 넘김 | 중요하면 타입을 주고, 아니면 지운다 |
| Paranoia / Insanity Tests | 일어나지 않을 일이나 로그 한 줄까지 테스트 | 지운다 |
| Thesaurus Naming | Connection이면 될 것을 Nexus, Conduit로 | 평범한 이름을 쓴다 |
| Regex로 XML, JSON 파싱 | 지금은 되지만 언젠가 터짐 | 근본 원인을 고친다 |
| 한 번 쓰는 재사용 부품 | 이름, 문서, 테스트까지 있지만 한 곳에서만 씀 | 인라인으로 합친다 |
| Validate, Don't Parse | 정렬했는지 다시 검사 | 검사를 빼거나 타입으로 보장한다 |
| Load-bearing Façade | 필요 없어진 코드를 테스트 때문에 남겨둠 | 정말 쓰는지 확인하고 지운다 |
| Pinching Keystrokes | `import json as j` | 전체 이름을 쓴다 |

## 분석

얼마나 AI 같은지와 얼마나 해로운지를 따로 매긴 점이 재미있다. 위험하다고 꼽은 유형은 설계가 잘못돼서 생긴 것이 많아, 코드만 다듬으면 또 나온다.

경계 조건 테스트나 외부 입력 검사까지 지우면 곤란하다. 글에서 지우라는 것은 얻는 것이 없는 테스트다.

## 해볼 것

표에서 자주 보는 유형 세 개를 골라 코드 리뷰 점검 목록에 넣는다.
