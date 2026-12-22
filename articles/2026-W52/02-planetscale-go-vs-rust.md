# Go vs Rust: What happens under the hood

- 링크: https://planetscale.com/blog/go-vs-rust
- 출처: PlanetScale, Ahmed Darwich, 2026-12-16
- 주제: 프로그래밍 언어, 성능
- 읽은 범위: 전문

Rust는 비용을 컴파일할 때 내고, Go는 실행할 때 낸다.

## 핵심 내용

- 공통점: 둘 다 네이티브로 컴파일되고 정적 타입이다. 인터프리터 언어에서 옮길 때 빨라지는 큰 이유다. 글은 Anthropic Messages API를 Python에서 Rust로 옮겨 요청당 CPU가 약 70%, 메모리가 80% 넘게 줄었다는 사례를 든다.
- 빌드: Rust는 빌림 검사와 LLVM 최적화 때문에 느리다. Laravel Cloud 예에서 처음부터 빌드하는 데 Go 1분 4초, Rust 3분 1초였다.
- 바이너리: Go에는 런타임이 들어간다. 그래서 프로세스를 fork하는 Postgres 안에 넣기 어렵고, Rust는 넣기 쉽다.
- 메모리: Rust는 소유권으로 해제 시점을 컴파일 때 정한다. Go는 GC가 정리하고, 기본값으로 힙이 살아 있는 데이터의 약 2배까지 늘 수 있다. Discord가 2분마다 겪은 지연 급증이 예로 나온다.
- 동시성: Go는 2KB 스택으로 시작하는 고루틴이 기본이다. Rust는 보통 Tokio를 쓴다. 데이터 경쟁은 Rust가 컴파일 오류로 막고, Go는 `-race` 테스트로 찾는다.

## 분석

메모리와 동시성을 같은 기준으로 설명해서 따라가기 쉽다. Discord 사례는 Go 1.9.2 시절 이야기이고, Laravel 벤치마크는 무엇을 쟀는지 이 글만 봐서는 알기 어렵다. 수치는 참고만 한다.

끝에서 단순함과 추상화를 예전만큼 중요하게 볼 필요가 없다고 하는데 동의하지 않는다. 코드를 빨리 쓰게 됐어도 읽고 고치는 데 드는 시간은 그대로다.

## 해볼 것

글의 Go 예제를 `go build -gcflags=-m`과 `go run -race`로 돌려 힙 이동과 경쟁 상태 보고를 직접 본다.
