# How DoorDash Reduced LLM Search Costs by 98% Without Losing Accuracy

- 링크: https://careersatdoordash.com/blog/how-doordash-reduced-llm-search-costs-by-98-without-losing-accuracy/
- 출처: DoorDash 기술 블로그. 원문 날짜를 확인하지 못함
- 주제: LLM 비용, 검색, 캐시
- 읽은 범위: 원문을 읽지 못함. 다른 매체에 보도된 내용의 요약으로 적었다

LLM 업체가 묶어 파는 웹 검색을 떼어내 직접 고르고 캐시해서 검색 비용을 줄였다고 한다.

## 보도된 내용

- 방식: Decoupled Search Grounding(DSG). MCP 호환 관문을 두어 검색과 모델의 추론을 분리한다. 그래서 검색 업체를 모델과 따로 바꿀 수 있다.
- 캐시: 같은 질문을 재사용하는 정확 일치 캐시와, 비슷한 질문을 찾는 의미 캐시 두 겹이다.
- 비용: 소매 질문 1,000건당 $7.90에서 $0.11로, 드문 질문은 $10.37에서 $0.146으로 줄었다. 모델 추론 비용은 빠진 수치다.
- 정확도: 소매 질문 7,988건에서 93.90%로, 기본 Google 검색의 93.40%와 비슷했다.

## 분석

98%는 검색 비용만 따진 수치다. 모델 추론 비용은 빠져 있어서 전체 청구액이 98% 줄었다고 읽으면 안 된다.

캐시 적중률 99.4%는 같은 질문 500개를 다시 돌린 시험 결과라고 한다. 최신성이 중요한 FreshQA 시험에서는 비교한 5개 모델 모두 기본 검색이 더 나았다.

## 해볼 것

LLM 기능의 비용을 모델, 검색, 기타로 나눠 본다. 원문을 읽게 되면 이 기록의 수치를 대조한다.

## 참고한 출처

- [InfoQ](https://infoq.com/news/2026/11/doordash-decoupled-search)
- [MarkTechPost](https://www.marktechpost.com/2026/11/30/doordash-decoupled-search-grounding-mcp-gateway/)
- [explainx.ai](https://explainx.ai/blog/doordash-dsg-decoupled-search-grounding-98-percent-llm-cost-2026)

세 글은 검색 결과에 나온 요약만 봤다.
