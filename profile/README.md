<div align="center">

<img src="./logo.png" width="110" alt="OBOB" />

# OBOB · 오밥

### 오늘의 밥, 제가 정해드릴게요

자연어 대화로 지금 먹기 좋은 한 끼를 추천하는 **RAG 기반 식단 추천 서비스**

<br/>

[![Live](https://img.shields.io/badge/Live-obob.site-7B9A5E?style=for-the-badge&logo=vercel&logoColor=white)](https://obob.site)

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-3E322C?style=flat-square)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

</div>

<br/>

> "가볍게 먹을 점심 추천해줘" 한마디면, 발화에서 **끼니·목적·선호**를 추출해
> 하이브리드 검색(Dense + BM25)으로 가장 적합한 레시피를 골라줍니다.

<div align="center">
<img src="./demo.png" width="760" alt="OBOB demo" />
</div>

<br/>

## Architecture

```
React (Vercel)  ──>  Spring Boot (AWS)  ──>  FastAPI rag-api (KT Cloud)
  채팅 UI · 추천 카드      세션 · 슬롯 · 이력 · MySQL        stateless · 검색 · 추천
```

상태(세션·슬롯·추천 이력)는 Spring이 관리하고, AI 서버는 상태를 갖지 않는 **stateless 검색·추천 엔진**으로 분리했습니다.

<br/>

## Repositories

| Repository | Stack | Description |
|------------|-------|-------------|
| [**meal-bot-ai**](https://github.com/meal-bot/meal-bot-ai) | `Python` `FastAPI` | AI 서버 · RAG 파이프라인 · 데이터 전처리 |
| [**meal-bot-backend**](https://github.com/meal-bot/meal-bot-backend) | `Java 21` `Spring Boot` | 백엔드 · 세션/슬롯/이력 · 인증 · MySQL |
| [**meal-bot-frontend**](https://github.com/meal-bot/meal-bot-frontend) | `React 19` `Vite` | 프론트엔드 · 대화형 채팅 UI |

<br/>

## RAG Pipeline

```
사용자 발화
   │
   ├─ 슬롯 추출 (끼니 · 목적 · 자유 텍스트)
   │
   ├─ 임베딩 검색 (BGE-M3 → ChromaDB)  ┐
   │                                    ├─ RRF 하이브리드
   ├─ 키워드 검색 (BM25 · Kiwi)        ┘
   │
   ├─ LLM Rerank (gpt-5-mini)
   │
   └─ 답변 생성 (환각 방어 3층)
```

- **하이브리드 검색** — 의미 기반(Dense)과 키워드 기반(BM25)을 RRF로 결합해 부정·동의어 질의에도 대응
- **환각 방어** — 프롬프트 규칙·코드 검증·비-LLM fallback의 3중 구조로 "없는 정보를 만들지 않는" 추천 보장
- **코퍼스** — 정제된 레시피 **1,146건**

<br/>

## Team · 철민재

| | |
|---|---|
| **김민재** | AI 서버 · RAG 파이프라인 · 데이터 전처리 |
| **박철민** | Spring Boot 백엔드 · React 프론트엔드 |

멘토 **나상혁** (오브젠)
서경대학교 SW 아카데미 · 2026 졸업 캡스톤

<div align="center">
<br/>
<sub>© 2026 OBOB · 철민재</sub>
</div>
