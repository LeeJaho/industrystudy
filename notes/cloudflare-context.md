# 클라우드플레어(NET) 분석용 — 이전 세션 정리 (2026-12-15)

이전 세션에서 미국 사이버보안 산업 스터디를 진행했고, 그중 클라우드플레어 관련 내용을 모두 옮겨둔 문서다.
같은 레포의 `cybersecurity-us.html`(미국 사이버보안 산업 스터디)도 참고.

## 0. 사용자가 이번에 알고 싶은 것 (새 세션의 출발점)

사용자는 클라우드플레어를 "맨 앞단에서 막아주는 네트워크 방화벽 같은 회사"로 알고 있었다.
그런데 CPU 컴퓨팅 공급 계약을 맺었다는 소식이 나와서 헷갈려 한다. 아래 질문에 답해야 한다.

1. 클라우드플레어가 제공하는 서비스는 정확히 뭔가 (사업 부문별로, 처음 듣는 사람 기준으로)
2. 보안 회사가 왜 갑자기 CPU를 제공하나
3. CPU를 어떤 방식으로 제공하나 (서버 임대인지, Workers 같은 서버리스인지, 전용 클러스터인지)
4. 고객은 왜 AWS·구글이 아니라 클라우드플레어에서 그 기능을 받나
5. 이 CPU를 위해 데이터센터를 새로 짓는 건지, 이미 있는 건지, 새 투자가 필요한지

## 1. 클라우드플레어 기본 (이전 세션에서 정리한 내용)

- 티커 NYSE: NET. 전 세계 330~340개 이상 도시, 130여 개국에 엣지 네트워크 보유.
- 웹사이트 앞단에서 트래픽을 중계(리버스 프록시·CDN)하면서 그 위에 DDoS 방어, WAF, 봇 차단, 제로트러스트/SASE를 판매.
- 개발자 플랫폼으로 Workers(서버리스, V8 isolate), Durable Objects(상태 저장), R2(스토리지), Workers AI(GPU 추론), AI Gateway, Browser Rendering, Containers/Sandbox, Agents SDK, 원격 MCP 호스팅이 있다. 2026년 4월 "Agent Cloud" 확장을 발표했다.
- 에이전트 관련 제품: Web Bot Auth(에이전트 암호 서명 신원), Pay-per-crawl / HTTP 402(x402) 결제, AI Crawl Control, Firewall for AI.
- 해자: ① 망 규모의 경제(모든 제품이 같은 서버에서 돌아 신제품 한계원가가 낮음) ② 트래픽 경로 장악(서버를 한 번 업데이트하면 수백만 고객에 적용됨. PQC 전환 최대 수혜 위치로, 사람 트래픽 과반이 이미 PQ 암호화 상태이고 자사망 완전 PQ 전환 목표를 2027년으로 당김) ③ 무료 고객 수백만 명이 데이터 원천이자 업셀 퍼널 ④ 빠른 제품 출시 속도.
- 리스크: 순수 보안주가 아니라 인프라 성격이 섞여 있음, 매우 높은 멀티플, 대형 장애 시 신뢰 타격.

## 2. 실적 (공시 기준)

- 매출: 2023 $1.30B(+33%) → 2024 $1.67B(+29%) → 2025 $2.168B(+30%) → 2026 가이던스 $2.993~2.994B(+약 38%, 12/14 상향).
- 2026 Q3: 매출 $782.5M(+39%, 약 4년 만의 최고 성장), DBNR 122%(전년 대비 +3%p), 연 $10만 이상 고객 5,006곳(+25%)이며 이들이 매출의 75%. 유료 고객 15.8만 명 순증(역대 최대). RPO $2.877B(+34%), cRPO +37%.
- 2026 Q4 가이던스(12/14 상향): 매출 $875~876M(기존 $845~846M), Non-GAAP 영업이익 $186~187M, EPS $0.49. 연간 Non-GAAP 영업이익 $492~493M, EPS $1.41.
- 주가: 12/11 종가 $309.43(당일 -6.5%), 시가총액 약 $110B, 올해 매출 기준 PSR 약 37배. 12/14 계약 발표 후 시간외 약 +8%.
- 성장률 기울기: 29% → 30% → 37~39%로 가속 중. 팔로알토는 인수 효과를 빼면 약 13~15%로, 기울기 기준으로는 NET이 우위라는 게 이전 결론.

## 3. 2026-12-14 AI 컴퓨팅 계약 (SEC 8-K)

- 미국 AI 개발사(이름 비공개)와 7년, $8.6B 이상. CPU 컴퓨팅 인프라 $7.9B + 기존 클라우드 서비스 약정(pool-of-funds) 확대 $0.75B 이상.
- 연평균 $1.2B 이상으로 FY2026 매출의 약 41%. FY2026 기여는 미미.
- 2027 Q2 말까지 CPU 인프라 약 45% 공급, 2027년 말까지 전체 구축 완료.
- 추가 CapEx 약 $2.3B. 집행 시점은 2026 Q4 50%, 2027 상반기 40%, 2027 Q3 10%. Q3 말 현금·유가증권 $5.1B로 자체 충당 가능.
- CEO 매튜 프린스: 자체 서버 설계와 글로벌 네트워크 구축 경험을 근거로 고밀도·고성능 인프라 공급 가능. 5년 내 인터넷상 AI 에이전트 수가 사람의 1,000배가 될 것으로 전망.
- CFO 토마스 자이페르트: 수익성이 장기 목표를 상당 폭 웃돌 것.
- 비슷한 사례: 아카마이(AKAM)가 2026년 9월 앤트로픽과 7년 $11.6B CPU 계약을 맺었다(최대 약 $20B까지 확대 가능, 최대 5% 워런트, 납기·가용성 조건부 해지 가능). 같은 해 5월 $1.8B 계약의 확대판이다.

### 이전 세션의 해석 (검증 필요한 부분 포함)

- 이 CPU는 LLM 추론용(GPU)이 아니다. 에이전트의 "손발" 역할, 즉 코드 실행 샌드박스, 헤드리스 브라우저, 툴·API 호출, 상태 관리용 범용 연산이다.
- 330개 도시 엣지에 흩뿌리기보다 일부 거점 데이터센터에 고밀도로 깔 가능성이 높다(추정). 이 경우 성격은 "CPU 네오클라우드"에 가깝다.
- 상대방: 기존 클라우드 약정이 확대된 것을 보면 기존 고객이고, Q3 콜에서 OpenAI가 고객 사례로 언급됐다. OpenAI 가능성이 있지만 추측이다.
- 숫자 영향(추정): 2027년 계약 매출 약 $0.4~0.6B, 총 성장률 약 +45~50% 가능. 2028년 연 $1.2B가 전부 반영된다.
- 리스크: 고객 쏠림(2028년 매출의 25~30%), 해지·납기 조건(8-K 확인 필요), 하드웨어 임대로 인한 매출총이익률 희석(현재 약 75%), SaaS 대신 네오클라우드 멀티플을 받을 위험, 2026 Q4~2027 H1 FCF 악화.
- 에이전트 간 통신 시대의 해자: ① 에이전트와 목적지 사이트가 같은 망에 있음(지연·egress 비용 절감) ② Workers는 실제 CPU 사용 시간만 과금해 대기가 긴 에이전트에 단가가 맞음, Durable Objects는 에이전트 1개를 객체 1개로 다룸 ③ 에이전트 신원(Web Bot Auth) 표준 ④ 결제 레일(pay-per-crawl, x402) ⑤ 봇 트래픽 보안 데이터 축적. CPU 임대 자체의 해자는 약~중이다.

## 4. 출처

- Cloudflare 8-K (2026-12-14): https://www.sec.gov/Archives/edgar/data/0001477333/000147733326000063/net8k12142026exhibit991.htm
- Bloomberg: https://www.bloomberg.com/news/articles/2026-12-14/cloudflare-signs-8-6-billion-computing-deal-with-major-ai-lab
- Cloudflare Q3 2026 8-K: https://www.sec.gov/Archives/edgar/data/0001477333/000147733326000060/q326exhibit991.htm
- Cloudflare FY2025 8-K: https://www.sec.gov/Archives/edgar/data/1477333/000147733326000008/q425exhibit991.htm
- Cloudflare Agent Cloud (2026-04): https://www.cloudflare.com/press/press-releases/2026/cloudflare-expands-its-agent-cloud-to-power-the-next-generation-of-agents/
- Cloudflare Project Quantum Leap: https://blog.cloudflare.com/project-quantum-leap/
- Akamai–Anthropic: https://www.akamai.com/newsroom/press-release/akamai-announces-11-6-billion-multi-year-agreement-with-anthropic-to-support-growing-demand
- TechCrunch Akamai: https://techcrunch.com/2026/09/25/anthropic-to-pay-akamai-11-6-billion-over-seven-years-in-cloud-deal/
- SDxCentral Cloudflare–OpenAI: https://www.sdxcentral.com/news/cloudflare-helped-openai-save-token-expenses-in-blowout-quarter

## 5. 후속 세션 검증 결과 (2026-12-15) — 상세는 `cloudflare-us.html`

- 8-K 본문: "single-tenant CPU compute infrastructure services". 서버리스(Workers) 과금 구조가 아니라 전용 인프라 고정 약정이다. 앞의 "Workers CPU ms 과금이 이 딜의 해자"라는 해석은 수정이 필요하다(그 논리는 $0.75B pool-of-funds와 일반 망 사업에 해당).
- 기간: 트랜치별로 납품·인수 시점부터 84개월. CPU 계약은 "약 $7.9B, 조정·지연 할인·크레딧 차감 전" 금액이다. $0.75B pool-of-funds는 보도자료에만 나온다.
- 데이터센터: 클라우드플레어가 운영을 통제하지 않는 제3자 데이터센터(콜로케이션)를 쓴다. 리스크 항목에 "DC 공간 계약 지연"이 있다. 건물은 짓지 않는다. $2.3B CapEx 내역은 공시되지 않았지만 서버·부품으로 보는 게 합리적이다(추정).
- 해지 조건: 지연이 길어지면 미납분 해지, 사이트별 가용성 미달이면 해당분만 해지(전체 아님), 특정 회사로 경영권이 바뀌면 해지, 그 외 중대 위반·파산.
- 12/14 가이던스 상향분에 대한 계약 기여는 "de minimis"다. 즉 상향은 기존 사업 덕분이다.
- Q3 매출총이익률은 72.4%다(콜 기준, 이전에 쓴 "약 75%"는 틀림).
- Q3 콜에서 OpenAI가 언급된 건 크롤링 힌트 유료 서비스 맥락이다. 고객 추정 근거로는 약하다.
- 2027년 계약 매출 추정을 약 $0.3~0.45B로 낮춘다(하반기 램프 기준).
- 아카마이와 비교: CapEx/계약액이 아카마이는 47%($5.5B/$11.6B), 클라우드플레어는 29%($2.3B/$7.9B)다.
- 같은 날 Cloudflare Everywhere(고객 DC나 프라이빗 클라우드에서 Workers·DO·Containers 실행)도 발표했다. 보도자료에는 $8.6B 딜과의 연결 언급이 없다.
