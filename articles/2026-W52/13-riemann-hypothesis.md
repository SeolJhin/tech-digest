# What Is the Riemann Hypothesis?

- 링크: https://www.kirupa.com/ai_fundamentals/riemann_hypothesis.htm
- 출처: kirupa, 2026-12-17
- 주제: 수학, AI 보조 증명, Lean
- 읽은 범위: 전문. 증명 소식은 다른 출처의 검색 결과로도 확인

167년 묵은 리만 가설을 공식 없이 설명하고, 2026년 11월에 나온 AI 보조 증명이 무엇을 바꾸는지 정리한 글.

## 핵심 내용

- 가설의 뜻: 소수의 개수는 매끄러운 추정치에서 제곱근 정도까지만 벗어난다. 공정한 동전 던지기의 오차와 비슷하다. 제타 함수의 중요한 영점이 모두 한 직선 위에 있다는 말과 같다.
- 어려웠던 이유: 영점이 무한히 많아 12조 개를 확인해도 증명이 아니다. 9억 근처에서야 처음 깨진 추측도 있었다.
- 증명: 2026-11-20 Levent Alpöge가 Claude와 함께 찾은 증명을 Lean 코드로 공개했다. 약 1,700만 줄이다. 다음 날 Lean FRO와 Mathlib Initiative가 인증했다.
- 역할: 전략은 Alpöge가 정했고, Claude가 어려운 수학의 많은 부분을 했다고 한다.
- 바뀌지 않는 것: RSA 같은 암호는 그대로 안전하다. 다음 소수를 예측할 수도 없다.
- 남은 일: 왜 성립하는지는 아직 사람이 이해하지 못했다. 상금은 출판 후 2년을 버텨야 해서 빨라도 2028년 말이다. 같은 시기에 나온 Alessandro Masullo의 사람 증명은 문제가 지적돼 검토 중이다.

## 분석

컴퓨터 검사와 인증은 끝났고 동료 심사는 아직이다. Lean은 증명에 빈틈이 없는지를 검사한다. 증명한 문장이 실제 리만 가설과 같은지는 별도 도구와 사람이 확인했다.

글에서는 Alpöge를 수학자라고만 소개하는데, 다른 자료에는 Anthropic 소속으로 나온다. Claude의 기여를 평가할 때 같이 알아둘 내용이다.

## 다른 출처

- [The Next Web: Lean and Mathlib certify the proof](https://thenextweb.com/news/lean-mathlib-certify-riemann-hypothesis-proof-alpoge-claude)
- [arXiv 2612.09198: The Alpöge-Claude proof of the Riemann hypothesis](https://arxiv.org/pdf/2612.09198)

두 글은 검색 결과로만 확인했고 전문은 읽지 않았다.
