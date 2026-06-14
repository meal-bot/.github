# OBOB (오밥)

RAG 기반 대화형 식단 추천 서비스. 사용자의 자연어 발화에서 끼니·목적·선호를 추출해
하이브리드 검색(Dense + BM25)으로 레시피를 추천한다.

## Architecture
React (Vercel) ──> Spring Boot (AWS) ──> FastAPI RAG 서버 (KT Cloud)

세션·슬롯·이력·MySQL      stateless · 검색/추천
- **Frontend** — React 19 + Vite. 채팅 UI, 추천 카드.
- **Backend** — Spring Boot (Java 21). 세션/슬롯 상태 관리, 추천 이력, 인증, MySQL.
- **AI Server** — FastAPI. RAG 파이프라인(BGE-M3 임베딩 + ChromaDB + BM25 → RRF 하이브리드 → LLM rerank → 답변 생성).

## Repositories

| Repo | 설명 |
|------|------|
| [프론트엔드 레포명](링크) | React 프론트엔드 |
| [백엔드 레포명](링크) | Spring Boot 백엔드 |
| [rag-api](링크) | FastAPI AI 서버 / RAG |

## Tech Stack

`React` `Spring Boot` `FastAPI` `ChromaDB` `BGE-M3` `BM25` `MySQL` `Docker` `GitHub Actions`

## Team — 철민재

- **김민재** — AI 서버 · RAG 파이프라인 · 데이터 전처리
- **박철민** — Spring Boot 백엔드 · React 프론트엔드
