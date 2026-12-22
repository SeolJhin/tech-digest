# WebAssembly를 다시 검토할 때가 됐다는 글

- 원문: [Recalculating How We Use WebAssembly](https://sarah.dev/blog/recalculating-how-we-use-webassembly/)
- 저자: Sarah Drasner, 2026-12-12
- 주제: WebAssembly, 샌드박스, 서버리스
- 조사일: 2026-12-22

## 요약

AI 덕분에 WebAssembly(WASM)를 도입하는 수고는 줄었고, 에이전트가 만든 코드를 격리해서 돌릴 곳은 더 필요해졌다. 그러니 예전에 WASM을 포기한 팀도 다시 검토해 보라는 글이다.

인용한 자료를 따라가 보니 방향은 맞다. 다만 "손으로 최적화하지 않아도 빠르다"는 말은 저자가 예로 든 Google Sheets 사례와 맞지 않는다. Docker 창업자의 말도 본인이 나중에 설명한 뜻과 다르게 읽히기 쉽다.

## 저자

Chrome에서 AI와 웹 생태계를 맡은 Google Distinguished Engineer다. 그전에는 Google 앱들이 함께 쓰는 웹, Android, iOS, 멀티플랫폼 기반을 이끌었고, Netlify 부사장과 Microsoft Azure Principal을 지냈다([소개](https://sarah.dev/)).

이 글에서는 Chrome 팀과 별개로 Google 안에 WASM 팀을 만들었다고 밝힌다. 실무를 잘 아는 사람이지만 WASM이 널리 쓰이기를 바라는 위치이기도 하다.

같이 볼 만한 글로 [Reflections on 2025](https://sarah.dev/blog/reflections-on-2025/)가 있다. AI를 무조건 반기거나 무조건 의심하는 태도를 모두 경계하고, 사람이 읽을 수 있는 코드를 기준으로 삼자고 한다. WASM 글에서 장점과 한계를 같이 적은 것도 같은 태도로 보인다.

## 글의 주장

1. 도입 비용이 줄었다. 툴체인을 맞추고 언어끼리 연결하는 코드를 쓰는 일을 AI가 많이 덜어준다. 운영 환경의 디버깅과 관측은 여전히 사람이 챙겨야 한다.
2. 쓸 곳이 늘었다. 모듈을 1ms 안에 띄울 수 있어 요청마다 새로 만들어도 된다. 에이전트가 만든 코드를 돌리기에도 알맞다.
3. 표준이 갖춰졌다. Wasm 3.0과 WASI 0.3이 나와 큰 걸림돌이 사라졌다.
4. 기본 권한이 없다. 파일, 네트워크, 자식 프로세스는 호스트가 허락한 것만 쓸 수 있다.
5. 그래도 샌드박스가 곧 안전은 아니다. 적대적인 코드를 돌린다면 OS나 microVM 격리를 함께 써야 한다.

저자는 플러그인, 엣지 컴퓨팅, 여러 클라이언트가 같이 쓰는 로직, 에이전트 코드 실행에 권한다. 운영체제 전체가 필요하거나 오래된 POSIX 프로그램이라면 컨테이너가 낫다고 본다.

## 인용한 자료 확인

### Google Sheets 사례

> 글: 한 번 작성해 이식 가능한 형태로 컴파일하면 손으로 최적화하지 않아도 빠르다.

[Google의 사례 글](https://web.dev/case-studies/google-sheets-wasmgc)에 나온 과정은 다르다. 계산 엔진을 WasmGC로 옮긴 첫 버전은 JavaScript보다 약 2배 느렸다. 최적화를 거친 뒤에야 JavaScript보다 약 2배 빨라졌다.

- JVM과 V8이 해주던 인라이닝과 가상 호출 최적화를 직접 넣어 계산 시간을 약 40% 개선했다.
- 정규식은 WASM으로 컴파일한 라이브러리 대신 브라우저의 `RegExp`를 쓰면서 100배 가까이 빨라졌다.
- JavaScript에 맞춰져 있던 핵심 자료구조를 다시 썼다.

검토를 시작한 때가 2020년 말이고 성능 수치가 처음 나온 때가 2022년 초다. 그때는 표준과 컴파일러가 모두 초기였으니 지금은 더 수월할 수 있다. 그래도 옮기기만 하면 빨라진다고 기대하면 안 된다.

### Wasm 3.0과 WASI 0.3

[Wasm 3.0](https://webassembly.org/news/2025-09-17-wasm-3.0/)은 2025년 9월 17일에 나왔다. 가비지 컬렉션, 64비트 주소, 예외 처리, 꼬리 호출이 들어갔다. 64비트 메모리도 웹에서는 16GB까지만 쓸 수 있다. 발표 당시 주요 브라우저 대부분이 지원했고, Wasmtime 같은 독립 런타임은 작업 중이었다.

[WASI 0.3](https://bytecodealliance.org/articles/WASI-0.3)은 2026년 6월 11일에 발표됐다. 0.2에서는 컴포넌트마다 이벤트 루프가 따로 있어 비동기 컴포넌트를 조합할 수 없었는데, 0.3에서는 호스트가 하나로 관리한다. 규격은 확정됐지만 Python, JavaScript, C#, C용 도구는 발표 시점에 아직 만드는 중이었다. 쓰려는 언어의 지원 상태부터 확인해야 한다.

### 콜드 스타트 0.5ms

[Fermyon](https://www.fermyon.com/blog/introducing-wasm-functions)이 자사 제품 Spin을 두고 발표한 수치다. [Akamai](https://www.akamai.com/blog/developers/spinkube-k3s)도 자체 시험에서 0.5ms가 나왔고 AWS Lambda는 100~500ms라고 적었다. 두 회사는 지금 한 회사라서 서로를 검증하는 근거는 되지 않는다. 측정 장비와 조건은 찾지 못했다.

### Docker 창업자의 말

> Solomon Hykes, 2019: 2008년에 WASM과 WASI가 있었다면 Docker를 만들 필요가 없었을 것이다.

WASM이 Docker를 대체한다는 뜻으로 자주 인용되지만, Hykes는 나중에 그렇게 생각한 적이 없다고 설명했다([The New Stack이 인용한 InfoWorld 인터뷰](https://thenewstack.io/webassembly-wont-replace-docker-anytime-soon-docker-cto/)). 당시 이어 쓴 글에서도 Linux, Windows, WASM 컨테이너를 Docker가 나란히 돌리는 모습을 그렸다([Fermyon의 정리](https://www.fermyon.com/blog/dockercon-fermyon-video)).

### 샌드박스 안에서 생기는 문제

[Lehmann 등의 USENIX Security 2020 논문](https://www.usenix.org/conference/usenixsecurity20/presentation/lehmann)은 네이티브 프로그램에서는 이미 막힌 고전적인 메모리 공격이 WASM에서는 그대로 통한다고 보고했다. 상수여야 할 데이터를 덮어쓰는 식으로 WASM에서만 되는 공격도 있다. 세 플랫폼에서 실제로 동작하는 공격을 만들어 보였다.

C나 C++ 코드를 WASM으로 옮긴다고 코드 자체가 안전해지지는 않는다는 뜻이다.

### 샌드박스를 벗어나는 문제

글에서 2023년 Cranelift 버그라고 부른 [CVE-2023-26489](https://nvd.nist.gov/vuln/detail/CVE-2023-26489)는 생각보다 심각했다. x86_64에서 주소 계산이 잘못되어, 악성 모듈이 자기 메모리 시작점에서 약 34GB 떨어진 곳까지 읽고 쓸 수 있었다. 심각도는 Critical이다. 공격이 있었는지 나중에 알아내기도 어려웠다.

Wasmtime 4.0.1, 5.0.1, 6.0.1에서 고쳐졌다. WASM으로 남의 코드를 돌린다면 런타임 업데이트를 미루면 안 되는 이유다.

### 검증 연구

- [Crocus](https://par.nsf.gov/biblio/10546563-lightweight-modular-verification-webassembly-native-instruction-selection) (ASPLOS 2024): Cranelift가 WASM을 기계어로 바꾸는 규칙을 자동으로 검증한다. 이미 알려진 버그 3개를 다시 찾았고 새 버그도 2개 찾았다. 평가 범위는 ARM의 정수 연산이라 컴파일러 전체를 증명한 것은 아니다.
- [WaVe](https://par.nsf.gov/biblio/10442363) (UC San Diego 등): WASI를 구현한 런타임이 샌드박스 규칙을 지키는지 기계로 검증했다. 성능은 기존 런타임과 견줄 만하다고 한다. 저자 말대로 아직 연구용이다.

## 다른 의견

에이전트 코드를 WASM에서 돌릴 때의 제약은 원문에 자세히 나오지 않는다. [Morph의 안내서](https://www.morphllm.com/webassembly-sandbox)는 Pyodide로 모든 파이썬 코드를 돌릴 수는 없고 기본 메모리도 2GB로 제한된다고 설명한다. 간단한 계산에는 문제가 없지만, 시스템 패키지가 필요한 작업은 막힌다. 샌드박스를 다루는 업체의 글이라는 점은 감안해야 한다.

## 정리

| 상황 | 판단 |
| --- | --- |
| 사용자가 만든 플러그인 실행 | 먼저 검토한다. 기본 권한이 없다는 점이 잘 맞는다 |
| 에이전트가 만든 짧은 계산 코드 | 쓸 만하다. 필요한 라이브러리가 되는지 확인한다 |
| 패키지 설치나 셸이 필요한 에이전트 작업 | 컨테이너나 microVM이 낫다 |
| 서로 모르는 사용자의 코드를 한 서버에서 실행 | WASM만 믿지 않고 OS나 microVM 격리를 겹친다 |
| 평범한 웹 앱 | 옮길 이유가 없다. 무거운 계산이 있을 때만 따져본다 |

## 해볼 것

- Wasmtime으로 파일을 읽는 모듈을 돌려, `--dir` 옵션을 줄 때와 안 줄 때를 비교한다.
- 같은 모듈의 시작 시간을 직접 재서 0.5ms라는 발표와 비교한다.

## 확인 범위

- 직접 읽음: 원문, 저자 소개와 2025년 회고, Google Sheets 사례, Wasm 3.0과 WASI 0.3 발표, CVE 보안 공지, USENIX 논문 초록
- 검색 결과에 나온 내용만 확인: Fermyon과 Akamai 수치, Hykes의 해명, Crocus와 WaVe, Morph 안내서
- 확인하지 못함: Hykes의 원래 트윗, Google 내부 성과의 수치
