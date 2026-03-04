# 지능형 골목상권 분석 비서 - Graph RAG 파이프라인 구축 플랜 (Node.js Edition)

> 기존 Python 기반 플랜을 현재 Turborepo + pnpm 모노레포 구조에 맞게 재작성한 구축 지시서입니다.

---

## 프로젝트 개요

**소상공인 창업자와 부동산 투자자를 위한 AI 상권 분석 비서**

사용자가 자연어로 "연남동에 베이커리 창업하면 어떨까?"라고 물으면, 시스템은 다음을 자동 수행합니다:

1. 자연어 질의를 구조화된 인텐트 + 엔티티로 파싱
2. Neo4j 온톨로지 그래프에서 관련 업종, 경쟁사, 타겟 고객층, 입지 조건을 추론
3. 10개 이상의 공공 API(소상공인 상가정보, 국세청, 국토교통부, 서울시 열린데이터, 카카오 로컬 등)에서 실시간 데이터 수집
4. LangGraph 파이프라인을 통해 데이터를 종합하고, Claude claude-sonnet-4-6 모델로 전문가 수준의 상권 분석 보고서 생성
5. Next.js 프론트엔드에서 지도, 차트, 보고서를 SSE 스트리밍으로 실시간 표시

**핵심 차별점:**
- **Graph RAG**: 단순 벡터 검색이 아닌 Neo4j 그래프 온톨로지로 업종 간 관계(경쟁/시너지/타겟층/입지조건)를 추론
- **멀티 API 오케스트레이션**: 공공 API 10종을 병렬로 호출하고 Redis로 결과를 캐싱
- **구조화 LLM 출력**: Anthropic Tool Use(Function Calling)로 할루시네이션 없는 구조화 보고서 생성

---

## 기술 스택 (Node.js Edition)

| 구분 | Python 원안 | Node.js 적용 |
|------|-------------|--------------|
| 언어 | Python 3.11+ | TypeScript 5.7+ |
| Backend | FastAPI | NestJS 10 |
| LLM Framework | LangChain (Python) + LangGraph | @langchain/langgraph + @langchain/core |
| LLM | Claude API (Anthropic) | @anthropic-ai/sdk (claude-sonnet-4-6) |
| HTTP Client | httpx (async) | native fetch (Node 18+) |
| 데이터 검증 | Pydantic | Zod |
| Vector DB | ChromaDB | Qdrant (이미 인프라 구성됨) |
| Cache | Redis (redis-py) | Redis + ioredis (이미 구성됨) |
| Neo4j 드라이버 | neo4j Python | neo4j-driver (이미 구성됨) |
| 패키지 관리 | pip + requirements.txt | pnpm + Turborepo |
| 비동기 | asyncio + httpx | native async/await + Promise.all |
| 환경변수 | python-dotenv | @nestjs/config + dotenv |
| 테스트 | pytest | Jest + ts-jest |

---

## 프로젝트 디렉토리 구조

```
monorepo/
├── infra/
│   └── docker-compose.yml          # 기존 파일 (Neo4j, Redis, Qdrant, Postgres 이미 포함)
├── .env / .env.local               # 환경변수 (공공 API 키 추가)
│
├── apps/
│   ├── api/src/
│   │   ├── app.module.ts           # 기존 + DataSourcesModule, CacheModule 추가
│   │   ├── health.controller.ts    # 기존
│   │   ├── graph/                  # 기존 모듈 확장
│   │   │   ├── graph.module.ts
│   │   │   ├── graph.controller.ts
│   │   │   ├── graph.service.ts    # Neo4j 쿼리 실행
│   │   │   ├── schema/
│   │   │   │   ├── schema.service.ts      # 온톨로지 스키마 초기화
│   │   │   │   └── seed.service.ts        # 시드 데이터 적재
│   │   │   └── queries/
│   │   │       └── cypher.queries.ts      # Cypher 쿼리 상수 모음
│   │   ├── data-sources/           # 신규: 공공 API 연동 모듈
│   │   │   ├── data-sources.module.ts
│   │   │   ├── base.client.ts              # 베이스 API 클라이언트 추상 클래스
│   │   │   ├── semas-store.client.ts
│   │   │   ├── nts-business.client.ts
│   │   │   ├── molit-building.client.ts
│   │   │   ├── molit-realtrade.client.ts
│   │   │   ├── seoul-floating.client.ts
│   │   │   ├── seoul-income.client.ts
│   │   │   ├── seoul-store-count.client.ts
│   │   │   ├── seoul-sales.client.ts
│   │   │   ├── mois-population.client.ts
│   │   │   ├── vworld-spatial.client.ts
│   │   │   └── kakao-local.client.ts
│   │   ├── cache/                  # 신규: Redis 캐싱 모듈
│   │   │   ├── cache.module.ts
│   │   │   └── api-cache.service.ts
│   │   ├── rag/                    # 기존 모듈 대폭 확장
│   │   │   ├── rag.module.ts
│   │   │   ├── rag.controller.ts           # POST /rag/chat (SSE 스트리밍)
│   │   │   ├── rag.service.ts              # LangGraph 파이프라인 실행
│   │   │   ├── query-parser.service.ts
│   │   │   ├── ontology-reasoner.service.ts
│   │   │   ├── api-planner.service.ts
│   │   │   ├── api-executor.service.ts
│   │   │   ├── context-builder.service.ts
│   │   │   └── report-generator.service.ts
│   │   ├── llm/                    # 기존 (그대로)
│   │   └── infra/                  # 기존 (그대로)
│   │
│   └── web/
│       ├── app/
│       │   ├── layout.tsx
│       │   ├── page.tsx
│       │   ├── market-analysis/    # 신규: 상권 분석 페이지
│       │   │   └── page.tsx
│       │   └── api/
│       │       └── market-chat/
│       │           └── route.ts    # SSE 프록시 라우트
│       ├── components/
│       │   ├── chat-playground.tsx # 기존
│       │   ├── market/             # 신규
│       │   │   ├── ChatInterface.tsx
│       │   │   ├── ReportView.tsx
│       │   │   ├── MapView.tsx
│       │   │   └── ChartView.tsx
│       │   └── ui/                 # shadcn/ui 컴포넌트
│       └── lib/
│           ├── api.ts              # 기존
│           └── market-api.ts       # 신규: 상권 분석 API 유틸
│
├── packages/
│   └── llm-core/src/
│       ├── contracts.ts            # 기존 + 상권 분석 Zod 스키마 추가
│       ├── graph.ts                # 기존 Neo4j 유틸
│       ├── langgraph.ts            # 기존 LangGraph 에이전트
│       ├── vector.ts               # 기존 Qdrant 유틸
│       ├── server.ts               # 기존
│       └── rdb.ts                  # 기존
│
└── scripts/
    ├── init-graph.ts               # Neo4j 스키마 + 시드 데이터 초기화
    ├── load-stores.ts              # 소상공인 API 상가 데이터 벌크 로딩
    └── load-poi.ts                 # POI 데이터 벌크 로딩
    # 실행: npx tsx scripts/init-graph.ts
```

---

## Phase 1: Neo4j 온톨로지 + 기본 인프라

### 1-1. Docker Compose (기존 파일 확인)

`infra/docker-compose.yml`에 이미 Neo4j 5.26, Redis 7, Qdrant, Postgres+pgvector, LiteLLM이 포함되어 있습니다. 기존 파일의 Neo4j 설정과 비밀번호를 확인하고, `.env`에 아래 키를 추가하기만 하면 됩니다. docker-compose.yml 파일 자체는 수정하지 않아도 됩니다.

### 1-2. 환경변수 추가 (`.env` / `.env.local`)

기존 `.env` 파일에 아래 변수들을 추가합니다:

```env
# === 상권 분석 추가 환경변수 ===

# 공공 API 키 (data.go.kr에서 발급)
DATA_GO_KR_API_KEY=xxxx

# 서울 열린데이터광장 API 키
SEOUL_OPEN_API_KEY=xxxx

# 카카오 REST API 키
KAKAO_REST_API_KEY=xxxx

# Vworld API 키
VWORLD_API_KEY=xxxx

# (기존 환경변수와 함께 사용)
# NEO4J_URI=bolt://localhost:7687  <- 기존
# NEO4J_USER=neo4j                 <- 기존
# NEO4J_PASSWORD=neo4j_dev_password <- 기존
# REDIS_URL=redis://localhost:6379  <- 기존
# ANTHROPIC_API_KEY=xxxx           <- 기존
```

### 1-3. Neo4j 온톨로지 스키마 (`apps/api/src/graph/schema/schema.service.ts`)

```typescript
import { Injectable } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import { createNeo4jDriver, runCypher } from '@repo/llm-core/graph';

const CONSTRAINTS = [
  'CREATE CONSTRAINT store_brno IF NOT EXISTS FOR (s:Store) REQUIRE s.business_registration_number IS UNIQUE',
  'CREATE CONSTRAINT category_code IF NOT EXISTS FOR (c:Category) REQUIRE c.category_code IS UNIQUE',
  'CREATE CONSTRAINT building_id IF NOT EXISTS FOR (b:Building) REQUIRE b.building_id IS UNIQUE',
  'CREATE CONSTRAINT region_code IF NOT EXISTS FOR (r:Region) REQUIRE r.region_code IS UNIQUE',
  'CREATE CONSTRAINT poi_id IF NOT EXISTS FOR (p:POI) REQUIRE p.poi_id IS UNIQUE',
];

const INDEXES = [
  'CREATE INDEX store_name IF NOT EXISTS FOR (s:Store) ON (s.name)',
  'CREATE INDEX store_status IF NOT EXISTS FOR (s:Store) ON (s.business_status)',
  'CREATE INDEX store_location IF NOT EXISTS FOR (s:Store) ON (s.latitude, s.longitude)',
  'CREATE INDEX category_major IF NOT EXISTS FOR (c:Category) ON (c.major_category)',
  'CREATE INDEX category_mid IF NOT EXISTS FOR (c:Category) ON (c.mid_category)',
  'CREATE INDEX region_dong IF NOT EXISTS FOR (r:Region) ON (r.dong)',
  'CREATE INDEX poi_type IF NOT EXISTS FOR (p:POI) ON (p.facility_type)',
  'CREATE INDEX building_address IF NOT EXISTS FOR (b:Building) ON (b.road_address)',
];

@Injectable()
export class SchemaService {
  constructor(private readonly config: ConfigService) {}

  async initializeSchema(): Promise<void> {
    const driver = createNeo4jDriver({
      uri: this.config.getOrThrow('NEO4J_URI'),
      username: this.config.getOrThrow('NEO4J_USER'),
      password: this.config.getOrThrow('NEO4J_PASSWORD'),
    });

    try {
      for (const constraint of CONSTRAINTS) {
        await runCypher(driver, constraint);
      }
      for (const index of INDEXES) {
        await runCypher(driver, index);
      }
    } finally {
      await driver.close();
    }
  }
}
```

### 1-4. 노드 속성 상세 정의 (Zod 스키마)

`packages/llm-core/src/contracts.ts`에 아래 스키마를 추가합니다:

```typescript
// packages/llm-core/src/contracts.ts 에 추가

import { z } from 'zod';

// Store 노드
export const StoreSchema = z.object({
  business_registration_number: z.string(), // PK
  name: z.string(),
  business_status: z.enum(['영업', '휴업', '폐업']),
  phone: z.string().optional(),
  latitude: z.number(),
  longitude: z.number(),
  road_address: z.string(),
  jibun_address: z.string().optional(),
  floor: z.number().int().optional(),
  open_date: z.string().optional(),   // ISO date string
  close_date: z.string().nullable().optional(),
  last_updated: z.string(),           // ISO datetime string
});
export type Store = z.infer<typeof StoreSchema>;

// Category 노드
export const CategorySchema = z.object({
  category_code: z.string(),
  level: z.enum(['major', 'mid', 'small']),
  major_category: z.string(),
  mid_category: z.string().nullable(),
  small_category: z.string().nullable(),
  description: z.string().optional(),
});
export type Category = z.infer<typeof CategorySchema>;

// Region 노드
export const RegionSchema = z.object({
  region_code: z.string(),
  level: z.enum(['sido', 'sigungu', 'dong', 'commercial_district']),
  sido: z.string(),
  sigungu: z.string().optional(),
  dong: z.string().optional(),
  commercial_district_name: z.string().nullable().optional(),
  commercial_district_code: z.string().nullable().optional(),
});
export type Region = z.infer<typeof RegionSchema>;

// Building 노드
export const BuildingSchema = z.object({
  building_id: z.string(),
  road_address: z.string(),
  latitude: z.number(),
  longitude: z.number(),
  build_year: z.number().int().optional(),
  total_floors: z.number().int().optional(),
  basement_floors: z.number().int().optional(),
  main_purpose: z.string().optional(),
  has_parking: z.boolean().optional(),
  has_elevator: z.boolean().optional(),
  total_area_sqm: z.number().optional(),
  approval_date: z.string().optional(),
  estimated_rent_per_sqm: z.number().optional(),
});
export type Building = z.infer<typeof BuildingSchema>;

// Demographics 노드
export const DemographicsSchema = z.object({
  id: z.string(),
  region_code: z.string(),
  population_type: z.enum(['floating', 'resident', 'worker']),
  age_group: z.string(),
  gender: z.string(),
  day_type: z.string(),
  time_slot: z.string().optional(),
  count: z.number(),
  measurement_date: z.string(),
  source: z.string(),
});
export type Demographics = z.infer<typeof DemographicsSchema>;

// POI 노드
export const POISchema = z.object({
  poi_id: z.string(),
  name: z.string(),
  facility_type: z.enum(['지하철', '초등학교', '중학교', '고등학교', '대학교', '병원', '공원', '공공기관', '대형마트', '백화점']),
  sub_type: z.string().optional(),
  latitude: z.number(),
  longitude: z.number(),
  address: z.string().optional(),
});
export type POI = z.infer<typeof POISchema>;

// Consumption 노드
export const ConsumptionSchema = z.object({
  id: z.string(),
  region_code: z.string(),
  avg_monthly_income: z.number(),
  top_spending_categories: z.array(z.string()),
  food_beverage_spending: z.number().optional(),
  leisure_spending: z.number().optional(),
  period: z.string(),
  source: z.string(),
});
export type Consumption = z.infer<typeof ConsumptionSchema>;
```

**Cypher 노드 속성 정의 예시:**

```cypher
// Store 노드 생성 예시
CREATE (s:Store {
  business_registration_number: "1234567890",
  name: "연남동 베이커리",
  business_status: "영업",
  latitude: 37.5595,
  longitude: 126.9234,
  road_address: "서울특별시 마포구 연남동 123-45",
  open_date: "2022-03-15",
  last_updated: "2024-01-01T00:00:00Z"
})

// Category 노드 생성 예시
CREATE (c:Category {
  category_code: "Q12A01",
  level: "small",
  major_category: "음식",
  mid_category: "제과/제빵/떡케이크",
  small_category: "베이커리/제과점"
})

// Region 노드 생성 예시
CREATE (r:Region {
  region_code: "1114010100",
  level: "dong",
  sido: "서울특별시",
  sigungu: "마포구",
  dong: "연남동"
})
```

### 1-5. 엣지 (관계) 정의

```cypher
// BELONGS_TO: Store -> Category
MATCH (s:Store {business_registration_number: "1234567890"})
MATCH (c:Category {category_code: "Q12A01"})
CREATE (s)-[:BELONGS_TO]->(c)

// SUB_CATEGORY: Category 계층 구조
MATCH (major:Category {level: "major", major_category: "음식"})
MATCH (small:Category {level: "small", small_category: "베이커리/제과점"})
CREATE (small)-[:SUB_CATEGORY]->(major)

// COMPETES_WITH: Category 간 경쟁 관계
MATCH (bakery:Category {small_category: "베이커리/제과점"})
MATCH (cafe:Category {small_category: "카페"})
CREATE (bakery)-[:COMPETES_WITH {intensity: "high", reason: "디저트/음료 중복 수요"}]->(cafe)

// SYNERGY_WITH: Category 간 시너지 관계
MATCH (cafe:Category {small_category: "카페"})
MATCH (bookstore:Category {small_category: "서점"})
CREATE (cafe)-[:SYNERGY_WITH {reason: "복합매장 트렌드, 독서 문화 연계"}]->(bookstore)

// TARGETS_MAINLY: Category -> Demographics 타겟 고객층
MATCH (bakery:Category {small_category: "베이커리/제과점"})
MATCH (d:Demographics {age_group: "20대", gender: "여성"})
CREATE (bakery)-[:TARGETS_MAINLY {confidence: 0.85}]->(d)

// REQUIRES_CONDITION: Category -> POI 입지 조건
MATCH (academy:Category {small_category: "학원/교육"})
MATCH (school:POI {facility_type: "초등학교"})
CREATE (academy)-[:REQUIRES_CONDITION {max_distance_m: 500, importance: "high"}]->(school)

// LOCATED_IN: Store -> Building
MATCH (s:Store {business_registration_number: "1234567890"})
MATCH (b:Building {road_address: "서울특별시 마포구 연남동 123-45"})
CREATE (s)-[:LOCATED_IN {floor: 1, unit_area_sqm: 33.0, monthly_rent: 1500000}]->(b)

// BELONGS_TO_REGION: Store/Building -> Region
MATCH (s:Store {business_registration_number: "1234567890"})
MATCH (r:Region {region_code: "1114010100"})
CREATE (s)-[:BELONGS_TO_REGION]->(r)

// NEARBY_FACILITY: Store/Region -> POI
MATCH (r:Region {region_code: "1114010100"})
MATCH (p:POI {facility_type: "지하철"})
CREATE (r)-[:NEARBY_FACILITY {distance_m: 250, walking_minutes: 3}]->(p)

// SUB_REGION: Region 계층 구조
MATCH (sigungu:Region {level: "sigungu", sigungu: "마포구"})
MATCH (dong:Region {level: "dong", dong: "연남동"})
CREATE (dong)-[:SUB_REGION]->(sigungu)

// HAS_DEMOGRAPHICS: Region -> Demographics
MATCH (r:Region {region_code: "1114010100"})
MATCH (d:Demographics {region_code: "1114010100"})
CREATE (r)-[:HAS_DEMOGRAPHICS]->(d)
```

### 1-6. 초기 시드 데이터 (`scripts/init-graph.ts`)

```typescript
// scripts/init-graph.ts
// 실행: npx tsx scripts/init-graph.ts

import 'dotenv/config';
import { createNeo4jDriver, runCypher } from '../packages/llm-core/src/graph';

// 업종 간 관계 시드 데이터
const SEED_DATA = {
  competes_with: [
    { from: '베이커리/제과점', to: '카페', intensity: 'high' },
    { from: '베이커리/제과점', to: '떡/한과', intensity: 'medium' },
    { from: '한식', to: '분식', intensity: 'medium' },
    { from: '편의점', to: '슈퍼마켓', intensity: 'high' },
    { from: '헬스클럽', to: '필라테스', intensity: 'high' },
    { from: '미용실', to: '네일숍', intensity: 'low' },
  ],
  synergy_with: [
    { from: '카페', to: '서점', reason: '복합매장 트렌드' },
    { from: '학원', to: '문구점', reason: '학생 수요' },
    { from: '소아과', to: '약국', reason: '의료 동선' },
    { from: '헬스클럽', to: '건강식품', reason: '건강 라이프스타일' },
  ],
  targets_mainly: [
    { category: '베이커리/제과점', age: '20대', gender: '여성', confidence: 0.85 },
    { category: '카페', age: '20대', gender: '전체', confidence: 0.80 },
    { category: '학원/교육', age: '10대', gender: '전체', confidence: 0.90 },
    { category: '주점/술집', age: '30대', gender: '남성', confidence: 0.70 },
  ],
  requires_condition: [
    { category: '학원/교육', facility: '초등학교', max_distance: 500 },
    { category: '학원/교육', facility: '중학교', max_distance: 500 },
    { category: '약국', facility: '병원', max_distance: 200 },
    { category: '편의점', facility: '대학교', max_distance: 300 },
  ],
} as const;

async function main() {
  const driver = createNeo4jDriver({
    uri: process.env.NEO4J_URI!,
    username: process.env.NEO4J_USER!,
    password: process.env.NEO4J_PASSWORD!,
  });

  try {
    console.log('1. 스키마 초기화 (제약조건 + 인덱스)...');
    // SchemaService.initializeSchema() 로직 직접 실행

    console.log('2. Category 노드 벌크 생성 (UNWIND 사용, 1000건씩 배치)...');
    // UNWIND $items AS item MERGE (c:Category {category_code: item.code}) SET c += item

    console.log('3. SUB_CATEGORY 엣지 연결...');
    // 대분류 -> 중분류 -> 소분류 계층 구조 연결

    console.log('4. COMPETES_WITH, SYNERGY_WITH, TARGETS_MAINLY, REQUIRES_CONDITION 시딩...');
    for (const rel of SEED_DATA.competes_with) {
      await runCypher(
        driver,
        `MATCH (a:Category {small_category: $from})
         MATCH (b:Category {small_category: $to})
         MERGE (a)-[r:COMPETES_WITH]->(b)
         SET r.intensity = $intensity`,
        { from: rel.from, to: rel.to, intensity: rel.intensity },
      );
    }

    console.log('5. 서울시 행정구역 Region 노드 + SUB_REGION 엣지...');
    // 서울시 25개 자치구 + 동 레벨 Region 노드 생성

    console.log('스키마 초기화 완료!');
  } finally {
    await driver.close();
  }
}

void main();
```

---

## Phase 2: 공공 API 연동 모듈

### 2-1. API 클라이언트 베이스 (`apps/api/src/data-sources/base.client.ts`)

Native fetch (Node 18+ 내장), Redis 캐싱, 지수 백오프 재시도, 속도 제한을 제공하는 추상 기반 클래스입니다.

```typescript
import { Injectable } from '@nestjs/common';
import { ApiCacheService } from '../cache/api-cache.service';

@Injectable()
export abstract class BaseApiClient {
  abstract readonly BASE_URL: string;
  abstract readonly CACHE_TTL: number;  // seconds
  protected readonly MAX_RETRIES = 3;

  constructor(protected readonly cache: ApiCacheService) {}

  protected async fetch<T>(endpoint: string, params: Record<string, string>): Promise<T> {
    const url = new URL(`${this.BASE_URL}${endpoint}`);
    Object.entries(params).forEach(([k, v]) => url.searchParams.set(k, v));

    let lastError: Error | undefined;
    for (let attempt = 0; attempt < this.MAX_RETRIES; attempt++) {
      try {
        const res = await globalThis.fetch(url.toString(), {
          signal: AbortSignal.timeout(10_000), // 10초 타임아웃
        });
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        return await res.json() as T;
      } catch (err) {
        lastError = err as Error;
        if (attempt < this.MAX_RETRIES - 1) {
          await new Promise(r => setTimeout(r, 2 ** attempt * 1000)); // 1s, 2s, 4s
        }
      }
    }
    throw lastError;
  }

  protected async fetchWithCache<T>(
    cacheKey: string,
    endpoint: string,
    params: Record<string, string>,
  ): Promise<T> {
    const cached = await this.cache.get<T>(cacheKey);
    if (cached) return cached;

    const data = await this.fetch<T>(endpoint, params);
    await this.cache.set(cacheKey, data, this.CACHE_TTL);
    return data;
  }

  abstract normalize(raw: unknown): unknown;
}
```

### 2-2. 각 API 클라이언트 명세

#### ① 소상공인 상가정보 API (`apps/api/src/data-sources/semas-store.client.ts`)

```typescript
import { Injectable } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import { BaseApiClient } from './base.client';
import { ApiCacheService } from '../cache/api-cache.service';
import { StoreSchema, type Store } from '@repo/llm-core/contracts';

export interface StoreInfo {
  business_registration_number: string;
  name: string;
  business_status: string;
  category_code: string;
  small_category: string;
  road_address: string;
  latitude: number;
  longitude: number;
  floor?: number;
  open_date?: string;
}

@Injectable()
export class SemasStoreClient extends BaseApiClient {
  readonly BASE_URL = 'http://apis.data.go.kr/B553077/api/open/sdsc2';
  readonly CACHE_TTL = 604800; // 7일

  constructor(
    cache: ApiCacheService,
    private readonly config: ConfigService,
  ) {
    super(cache);
  }

  async getStoresInRadius(
    lat: number,
    lng: number,
    radiusM: number,
    categoryCode?: string,
  ): Promise<StoreInfo[]> {
    const apiKey = this.config.getOrThrow('DATA_GO_KR_API_KEY');
    const cacheKey = ApiCacheService.buildKey('semas:radius', { lat, lng, radiusM, categoryCode });

    const params: Record<string, string> = {
      serviceKey: apiKey,  // URLSearchParams가 자동 인코딩 처리
      pageNo: '1',
      numOfRows: '1000',
      radius: String(radiusM),
      cx: String(lng),
      cy: String(lat),
      indsLclsCd: categoryCode ?? '',
      type: 'json',
    };

    return this.fetchWithCache<StoreInfo[]>(cacheKey, '/storeListInRadius', params);
  }

  async getStoreCountByCategory(
    lat: number,
    lng: number,
    radiusM: number,
  ): Promise<Record<string, number>> {
    const stores = await this.getStoresInRadius(lat, lng, radiusM);
    return stores.reduce((acc, store) => {
      acc[store.small_category] = (acc[store.small_category] ?? 0) + 1;
      return acc;
    }, {} as Record<string, number>);
  }

  normalize(raw: unknown): StoreInfo[] {
    // EUC-KR 응답 처리가 필요한 경우:
    // const text = new TextDecoder('euc-kr').decode(await res.arrayBuffer());
    // JSON.parse(text) 후 정규화
    return raw as StoreInfo[];
  }
}
```

**주의사항:**
- data.go.kr API 키는 디코딩된 키를 `URLSearchParams`에 직접 전달 (자동 인코딩)
- 응답이 EUC-KR인 경우 `new TextDecoder('euc-kr').decode(await res.arrayBuffer())` 사용
- 절대 decoded key를 URL에 직접 stringify 하지 말 것 (이중 인코딩 방지)

#### ② 국세청 사업자등록상태 (`apps/api/src/data-sources/nts-business.client.ts`)

```typescript
@Injectable()
export class NtsBusinessClient extends BaseApiClient {
  readonly BASE_URL = 'https://api.odcloud.kr/api/nts-businessman/v1';
  readonly CACHE_TTL = 86400; // 24시간

  // 최대 100개씩 배치 처리
  async checkBusinessStatus(brnList: string[]): Promise<Record<string, string>> {
    const results: Record<string, string> = {};
    const batches = [];
    for (let i = 0; i < brnList.length; i += 100) {
      batches.push(brnList.slice(i, i + 100));
    }

    for (const batch of batches) {
      const cacheKey = ApiCacheService.buildKey('nts:status', { batch });
      const cached = await this.cache.get<Record<string, string>>(cacheKey);
      if (cached) {
        Object.assign(results, cached);
        continue;
      }

      const res = await globalThis.fetch(`${this.BASE_URL}/status`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ b_no: batch }),
      });
      const data = await res.json();
      const batchResults: Record<string, string> = {};
      for (const item of data.data ?? []) {
        batchResults[item.b_no] = item.b_stt;
      }
      await this.cache.set(cacheKey, batchResults, this.CACHE_TTL);
      Object.assign(results, batchResults);
    }

    return results;
  }

  normalize(raw: unknown): unknown { return raw; }
}
```

#### ③ 서울시 유동인구 (`apps/api/src/data-sources/seoul-floating.client.ts`)

```typescript
@Injectable()
export class SeoulFloatingClient extends BaseApiClient {
  get BASE_URL(): string {
    return `http://openapi.seoul.go.kr:8088/${this.config.getOrThrow('SEOUL_OPEN_API_KEY')}/json`;
  }
  readonly CACHE_TTL = 86400; // 24시간

  constructor(
    cache: ApiCacheService,
    private readonly config: ConfigService,
  ) {
    super(cache);
  }

  async getFloatingPopulation(
    regionCode: string,
    ageGroup?: string,
    gender?: string,
    dayType?: string,
  ): Promise<DemographicsData[]> {
    const cacheKey = ApiCacheService.buildKey('seoul:floating', { regionCode, ageGroup, gender, dayType });
    return this.fetchWithCache(cacheKey, '/SPOP_LOCALDATA_FLOATPOP/1/1000', {
      REGION_CD: regionCode,
      ...(ageGroup && { AGRDE_FLAG_CD: ageGroup }),
      ...(gender && { GNDR_FLAG_CD: gender }),
      ...(dayType && { DOWK_FLAG_CD: dayType }),
    });
  }

  async getFloatingByTimeSlot(
    regionCode: string,
    dayType: string,
  ): Promise<Record<string, number>> {
    const data = await this.getFloatingPopulation(regionCode, undefined, undefined, dayType);
    return data.reduce((acc, d) => {
      if (d.time_slot) acc[d.time_slot] = (acc[d.time_slot] ?? 0) + d.count;
      return acc;
    }, {} as Record<string, number>);
  }

  normalize(raw: unknown): unknown { return raw; }
}
```

#### ④ 서울시 소득소비 (`apps/api/src/data-sources/seoul-income.client.ts`)

```typescript
@Injectable()
export class SeoulIncomeClient extends BaseApiClient {
  readonly BASE_URL = 'http://openapi.seoul.go.kr:8088';
  readonly CACHE_TTL = 2592000; // 30일

  async getIncomeConsumption(regionCode: string): Promise<ConsumptionData> {
    const cacheKey = ApiCacheService.buildKey('seoul:income', { regionCode });
    return this.fetchWithCache(cacheKey, `/INCOME_CNSMTN_DIST_STTS/1/100`, {
      REGION_CD: regionCode,
    });
  }

  normalize(raw: unknown): unknown { return raw; }
}
```

#### ⑤ 국토교통부 건축물대장 (`apps/api/src/data-sources/molit-building.client.ts`)

```typescript
@Injectable()
export class MolitBuildingClient extends BaseApiClient {
  readonly BASE_URL = 'http://apis.data.go.kr/1613000/BldRgstHubService';
  readonly CACHE_TTL = 2592000; // 30일

  async getBuildingInfo(
    sigunguCode: string,
    bjdongCode: string,
    bun: string,
    ji: string,
  ): Promise<BuildingInfo> {
    const cacheKey = ApiCacheService.buildKey('molit:building', { sigunguCode, bjdongCode, bun, ji });
    return this.fetchWithCache(cacheKey, '/getBrTitleInfo', {
      serviceKey: this.config.getOrThrow('DATA_GO_KR_API_KEY'),
      sigunguCd: sigunguCode,
      bjdongCd: bjdongCode,
      bun,
      ji,
      numOfRows: '10',
      pageNo: '1',
      _type: 'json',
    });
  }

  async searchBuildingsByRegion(
    regionCode: string,
    purposeFilter?: string,
  ): Promise<BuildingInfo[]> {
    const cacheKey = ApiCacheService.buildKey('molit:region', { regionCode, purposeFilter });
    return this.fetchWithCache(cacheKey, '/getBrBasisOulnInfo', {
      serviceKey: this.config.getOrThrow('DATA_GO_KR_API_KEY'),
      sigunguCd: regionCode.slice(0, 5),
      bjdongCd: regionCode.slice(5),
      ...(purposeFilter && { mainPurpsCdNm: purposeFilter }),
      numOfRows: '100',
      pageNo: '1',
      _type: 'json',
    });
  }

  normalize(raw: unknown): unknown { return raw; }
}
```

#### ⑥ 국토교통부 실거래가 (`apps/api/src/data-sources/molit-realtrade.client.ts`)

```typescript
@Injectable()
export class MolitRealtradeClient extends BaseApiClient {
  readonly BASE_URL = 'http://apis.data.go.kr/1613000';
  readonly CACHE_TTL = 2592000; // 30일

  async getCommercialTrades(regionCode: string, yearMonth: string): Promise<TradeInfo[]> {
    const cacheKey = ApiCacheService.buildKey('molit:trade', { regionCode, yearMonth });
    return this.fetchWithCache(cacheKey, '/RTMSDataSvcNrgTrade/getRTMSDataSvcNrgTrade', {
      serviceKey: this.config.getOrThrow('DATA_GO_KR_API_KEY'),
      LAWD_CD: regionCode.slice(0, 5),
      DEAL_YMD: yearMonth,
      numOfRows: '100',
      pageNo: '1',
    });
  }

  async getRentTrend(regionCode: string, months: number = 12): Promise<RentTrend> {
    const results: TradeInfo[] = [];
    const now = new Date();
    for (let i = 0; i < months; i++) {
      const d = new Date(now.getFullYear(), now.getMonth() - i, 1);
      const ym = `${d.getFullYear()}${String(d.getMonth() + 1).padStart(2, '0')}`;
      const trades = await this.getCommercialTrades(regionCode, ym);
      results.push(...trades);
    }
    // 평균 임대료 계산 및 추세 반환
    return { trades: results, averageRent: 0, trend: 'stable' };
  }

  normalize(raw: unknown): unknown { return raw; }
}
```

#### ⑦ 카카오 로컬 API (`apps/api/src/data-sources/kakao-local.client.ts`)

```typescript
@Injectable()
export class KakaoLocalClient extends BaseApiClient {
  readonly BASE_URL = 'https://dapi.kakao.com/v2/local';
  readonly CACHE_TTL = 7776000; // 90일 (지오코딩)

  constructor(
    cache: ApiCacheService,
    private readonly config: ConfigService,
  ) {
    super(cache);
  }

  private get headers(): Record<string, string> {
    return { Authorization: `KakaoAK ${this.config.getOrThrow('KAKAO_REST_API_KEY')}` };
  }

  protected async fetchKakao<T>(endpoint: string, params: Record<string, string>): Promise<T> {
    const url = new URL(`${this.BASE_URL}${endpoint}`);
    Object.entries(params).forEach(([k, v]) => url.searchParams.set(k, v));
    const res = await globalThis.fetch(url.toString(), {
      headers: this.headers,
      signal: AbortSignal.timeout(10_000),
    });
    if (!res.ok) throw new Error(`Kakao API HTTP ${res.status}`);
    return res.json() as Promise<T>;
  }

  async geocode(address: string): Promise<[number, number]> {
    const cacheKey = ApiCacheService.buildKey('kakao:geocode', { address });
    const cached = await this.cache.get<[number, number]>(cacheKey);
    if (cached) return cached;

    const data = await this.fetchKakao<{ documents: Array<{ x: string; y: string }> }>(
      '/search/address.json',
      { query: address },
    );
    const doc = data.documents[0];
    if (!doc) throw new Error(`주소 지오코딩 실패: ${address}`);
    const coords: [number, number] = [parseFloat(doc.y), parseFloat(doc.x)];
    await this.cache.set(cacheKey, coords, this.CACHE_TTL);
    return coords;
  }

  async reverseGeocode(lat: number, lng: number): Promise<string> {
    const cacheKey = ApiCacheService.buildKey('kakao:reverse', { lat, lng });
    const cached = await this.cache.get<string>(cacheKey);
    if (cached) return cached;

    const data = await this.fetchKakao<{ documents: Array<{ address: { address_name: string } }> }>(
      '/geo/coord2address.json',
      { x: String(lng), y: String(lat) },
    );
    const address = data.documents[0]?.address?.address_name ?? '';
    await this.cache.set(cacheKey, address, this.CACHE_TTL);
    return address;
  }

  async searchNearby(
    lat: number,
    lng: number,
    keyword: string,
    radiusM: number,
  ): Promise<POIInfo[]> {
    const cacheKey = ApiCacheService.buildKey('kakao:nearby', { lat, lng, keyword, radiusM });
    return this.fetchWithCache(cacheKey, '/search/keyword.json', {
      query: keyword,
      x: String(lng),
      y: String(lat),
      radius: String(radiusM),
      size: '15',
    });
  }

  async searchCategory(
    lat: number,
    lng: number,
    categoryGroupCode: string,
    radiusM: number,
  ): Promise<POIInfo[]> {
    const cacheKey = ApiCacheService.buildKey('kakao:category', { lat, lng, categoryGroupCode, radiusM });
    return this.fetchWithCache(cacheKey, '/search/category.json', {
      category_group_code: categoryGroupCode,
      x: String(lng),
      y: String(lat),
      radius: String(radiusM),
      size: '15',
    });
  }

  normalize(raw: unknown): unknown { return raw; }
}
```

#### ⑧ Vworld 공간정보 (`apps/api/src/data-sources/vworld-spatial.client.ts`)

```typescript
@Injectable()
export class VworldSpatialClient extends BaseApiClient {
  readonly BASE_URL = 'https://api.vworld.kr/req';
  readonly CACHE_TTL = 2592000; // 30일

  async getAdminBoundary(regionCode: string): Promise<GeoJSON.FeatureCollection> {
    const cacheKey = ApiCacheService.buildKey('vworld:boundary', { regionCode });
    return this.fetchWithCache(cacheKey, '/data', {
      service: 'data',
      request: 'GetFeature',
      data: 'LT_C_ADSIGG_INFO',
      key: this.config.getOrThrow('VWORLD_API_KEY'),
      attrFilter: `sig_cd:=:${regionCode.slice(0, 5)}`,
      format: 'json',
    });
  }

  async getLandUse(lat: number, lng: number): Promise<LandUseInfo> {
    const cacheKey = ApiCacheService.buildKey('vworld:landuse', { lat, lng });
    return this.fetchWithCache(cacheKey, '/data', {
      service: 'data',
      request: 'GetFeature',
      data: 'LT_C_UD801',
      key: this.config.getOrThrow('VWORLD_API_KEY'),
      geometry: 'true',
      attribute: 'true',
      buffer: '10',
      point: `${lng},${lat}`,
      format: 'json',
    });
  }

  normalize(raw: unknown): unknown { return raw; }
}
```

### 2-3. 캐싱 모듈 (`apps/api/src/cache/api-cache.service.ts`)

```typescript
import { Injectable, OnModuleInit } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import Redis from 'ioredis';
import { createHash } from 'node:crypto';

@Injectable()
export class ApiCacheService implements OnModuleInit {
  private redis!: Redis;

  constructor(private readonly config: ConfigService) {}

  onModuleInit() {
    this.redis = new Redis(this.config.getOrThrow('REDIS_URL'));
  }

  static buildKey(apiName: string, params: Record<string, unknown>): string {
    const hash = createHash('md5').update(JSON.stringify(params)).digest('hex');
    return `api:${apiName}:${hash}`;
  }

  async get<T>(key: string): Promise<T | null> {
    const raw = await this.redis.get(key);
    return raw ? (JSON.parse(raw) as T) : null;
  }

  async set(key: string, data: unknown, ttlSeconds: number): Promise<void> {
    await this.redis.setex(key, ttlSeconds, JSON.stringify(data));
  }

  async invalidatePattern(pattern: string): Promise<number> {
    const keys = await this.redis.keys(pattern);
    if (keys.length === 0) return 0;
    return this.redis.del(...keys);
  }

  async getStats(): Promise<{ hits: number; misses: number; keys: number }> {
    const info = await this.redis.info('stats');
    const keys = await this.redis.dbsize();
    // keyspace_hits/keyspace_misses 파싱
    const hits = parseInt(info.match(/keyspace_hits:(\d+)/)?.[1] ?? '0');
    const misses = parseInt(info.match(/keyspace_misses:(\d+)/)?.[1] ?? '0');
    return { hits, misses, keys };
  }
}
```

---

## Phase 3: RAG 파이프라인 핵심 구현

### 3-1. 전체 파이프라인 흐름 (`apps/api/src/rag/rag.service.ts`)

```
사용자 질의
    │
    ▼
[query_parser]        → Claude Tool Use로 intent + entities 추출
    │
    ▼
[ontology_reasoner]   → Neo4j 그래프 탐색: 경쟁업종, 타겟층, 입지조건 추론
    │
    ▼
[api_planner]         → 필요한 API 호출 목록 생성 (규칙 기반 + LLM 보완)
    │
    ▼
[api_executor]        → 공공 API 병렬 호출 (pLimit(5), Redis 캐싱)
    │
    ├── 데이터 충분?  → [context_builder] → [report_generator] → 보고서
    │
    └── 데이터 부족?  → [api_planner] 재시도 (최대 1회)
```

**State 정의 (TypeScript Annotation):**

`packages/llm-core/src/contracts.ts`에 추가:

```typescript
import { Annotation } from '@langchain/langgraph';

export const PipelineAnnotation = Annotation.Root({
  // 입력
  userQuery: Annotation<string>(),

  // query_parser 출력
  intent: Annotation<'창업분석' | '경쟁분석' | '부동산분석' | '상권트렌드' | '종합분석'>(),
  entities: Annotation<{
    region?: string;
    businessType?: string;
    radiusM?: number;
    targetAge?: string;
    targetGender?: string;
    dayType?: string;
    budgetMax?: number;
    floorPreference?: number;
    additionalConditions?: string[];
  }>(),

  // ontology_reasoner 출력
  expandedCategories: Annotation<string[]>(),
  targetDemographics: Annotation<Array<{ ageGroup: string; gender: string }>>(),
  locationConditions: Annotation<Array<{ facility: string; maxDistanceM: number }>>(),
  synergyCategories: Annotation<string[]>(),
  graphContext: Annotation<string>(),

  // api_planner 출력
  apiCalls: Annotation<Array<{
    api: string;
    method: string;
    params: Record<string, unknown>;
  }>>(),

  // api_executor 출력
  apiResults: Annotation<Record<string, unknown>>(),
  apiErrors: Annotation<string[]>(),

  // context_builder 출력
  llmContext: Annotation<string>(),

  // report_generator 출력
  report: Annotation<MarketReport>(),
  reportMarkdown: Annotation<string>(),
});

export type PipelineState = typeof PipelineAnnotation.State;

// 보고서 스키마
export const MarketReportSchema = z.object({
  summary: z.string(),
  scores: z.object({
    overall: z.number().min(0).max(100),
    competition: z.number().min(0).max(100),
    footTraffic: z.number().min(0).max(100),
    targetMatch: z.number().min(0).max(100),
    rentAffordability: z.number().min(0).max(100),
    accessibility: z.number().min(0).max(100),
  }),
  competitionAnalysis: z.object({
    totalCompetitors: z.number(),
    directCompetitors: z.number(),
    indirectCompetitors: z.number(),
    survivalRate: z.string(),
    analysisText: z.string(),
  }),
  demographicAnalysis: z.object({
    targetPopulation: z.number(),
    peakTime: z.string(),
    analysisText: z.string(),
  }),
  realEstateAnalysis: z.object({
    avgRent: z.string(),
    recommendedLocations: z.array(z.string()),
    analysisText: z.string(),
  }).optional(),
  recommendations: z.array(z.string()),
  risks: z.array(z.string()),
  dataSources: z.array(z.object({
    name: z.string(),
    date: z.string(),
  })),
});
export type MarketReport = z.infer<typeof MarketReportSchema>;
```

### 3-2. Query Parser (`apps/api/src/rag/query-parser.service.ts`)

Anthropic SDK의 Tool Use(Function Calling)로 사용자 질의를 구조화:

```typescript
import { Injectable } from '@nestjs/common';
import Anthropic from '@anthropic-ai/sdk';
import { ConfigService } from '@nestjs/config';
import type { PipelineState } from '@repo/llm-core/contracts';

const PARSE_QUERY_TOOL: Anthropic.Tool = {
  name: 'parse_query',
  description: '사용자 질의를 구조화된 형태로 파싱합니다',
  input_schema: {
    type: 'object',
    properties: {
      intent: {
        type: 'string',
        enum: ['창업분석', '경쟁분석', '부동산분석', '상권트렌드', '종합분석'],
      },
      entities: {
        type: 'object',
        properties: {
          region: { type: 'string' },
          businessType: { type: 'string' },
          radiusM: { type: 'integer', default: 500 },
          targetAge: { type: 'string' },
          targetGender: { type: 'string' },
          dayType: { type: 'string' },
          budgetMax: { type: 'integer' },
          floorPreference: { type: 'integer' },
          additionalConditions: { type: 'array', items: { type: 'string' } },
        },
      },
    },
    required: ['intent', 'entities'],
  },
};

@Injectable()
export class QueryParserService {
  private readonly client: Anthropic;

  constructor(private readonly config: ConfigService) {
    this.client = new Anthropic({ apiKey: this.config.getOrThrow('ANTHROPIC_API_KEY') });
  }

  async parse(state: Pick<PipelineState, 'userQuery'>): Promise<Partial<PipelineState>> {
    const response = await this.client.messages.create({
      model: 'claude-sonnet-4-6',
      max_tokens: 1024,
      system: `당신은 상권 분석 질의를 파싱하는 전문가입니다. 사용자의 자연어 질문을 분석하여 인텐트와 엔티티를 추출해 주세요.`,
      messages: [{ role: 'user', content: state.userQuery }],
      tools: [PARSE_QUERY_TOOL],
      tool_choice: { type: 'tool', name: 'parse_query' },
    });

    const toolUse = response.content.find(b => b.type === 'tool_use');
    if (!toolUse || toolUse.type !== 'tool_use') throw new Error('Query parsing failed');

    const input = toolUse.input as { intent: PipelineState['intent']; entities: PipelineState['entities'] };
    return { intent: input.intent, entities: input.entities };
  }
}
```

### 3-3. Ontology Reasoner (`apps/api/src/rag/ontology-reasoner.service.ts`)

Neo4j 그래프 탐색으로 온톨로지 추론:

```typescript
import { Injectable } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import { createNeo4jDriver, runCypher } from '@repo/llm-core/graph';
import type { PipelineState } from '@repo/llm-core/contracts';

function buildGraphContextText(data: {
  competitors: Array<{ smallCategory: string; categoryCode: string }>;
  synergies: Array<{ smallCategory: string }>;
  demographics: Array<{ ageGroup: string; gender: string }>;
  conditions: Array<{ facility: string; maxDistanceM: number }>;
  businessType: string;
}): string {
  return `
## 온톨로지 추론 결과 (업종: ${data.businessType})
- 경쟁 업종: ${data.competitors.map(c => c.smallCategory).join(', ')}
- 시너지 업종: ${data.synergies.map(s => s.smallCategory).join(', ')}
- 주요 타겟층: ${data.demographics.map(d => `${d.ageGroup} ${d.gender}`).join(', ')}
- 입지 필수 조건: ${data.conditions.map(c => `${c.facility} ${c.maxDistanceM}m 이내`).join(', ')}
  `.trim();
}

@Injectable()
export class OntologyReasonerService {
  constructor(private readonly config: ConfigService) {}

  async reason(state: Pick<PipelineState, 'entities'>): Promise<Partial<PipelineState>> {
    const driver = createNeo4jDriver({
      uri: this.config.getOrThrow('NEO4J_URI'),
      username: this.config.getOrThrow('NEO4J_USER'),
      password: this.config.getOrThrow('NEO4J_PASSWORD'),
    });
    const businessType = state.entities.businessType ?? '';

    try {
      // 1. 경쟁 업종 확장
      const competitors = await runCypher<{ smallCategory: string; categoryCode: string }>(
        driver,
        `MATCH (c:Category {small_category: $bt})-[:COMPETES_WITH]->(comp)
         RETURN comp.small_category AS smallCategory, comp.category_code AS categoryCode`,
        { bt: businessType },
      );

      // 2. 시너지 업종
      const synergies = await runCypher<{ smallCategory: string }>(
        driver,
        `MATCH (c:Category {small_category: $bt})-[:SYNERGY_WITH]->(s)
         RETURN s.small_category AS smallCategory`,
        { bt: businessType },
      );

      // 3. 타겟 고객층 추론
      const demographics = await runCypher<{ ageGroup: string; gender: string }>(
        driver,
        `MATCH (c:Category {small_category: $bt})-[:TARGETS_MAINLY]->(d:Demographics)
         RETURN d.age_group AS ageGroup, d.gender AS gender`,
        { bt: businessType },
      );

      // 4. 입지 조건
      const conditions = await runCypher<{ facility: string; maxDistanceM: number }>(
        driver,
        `MATCH (c:Category {small_category: $bt})-[r:REQUIRES_CONDITION]->()
         RETURN r.facility_type AS facility, r.max_distance_m AS maxDistanceM`,
        { bt: businessType },
      );

      const graphContext = buildGraphContextText({ competitors, synergies, demographics, conditions, businessType });

      return {
        expandedCategories: competitors.map(c => c.smallCategory),
        synergyCategories: synergies.map(s => s.smallCategory),
        targetDemographics: demographics,
        locationConditions: conditions,
        graphContext,
      };
    } finally {
      await driver.close();
    }
  }
}
```

### 3-4. API Planner (`apps/api/src/rag/api-planner.service.ts`)

규칙 기반 + LLM 하이브리드 방식으로 API 호출 계획 수립:

```typescript
import { Injectable } from '@nestjs/common';
import type { PipelineState } from '@repo/llm-core/contracts';

@Injectable()
export class ApiPlannerService {
  plan(state: Pick<PipelineState, 'intent' | 'entities' | 'locationConditions'>): Partial<PipelineState> {
    const calls: PipelineState['apiCalls'] = [];
    const { intent, entities } = state;

    // 항상 실행: 지오코딩 (다른 API가 좌표에 의존)
    calls.push({
      api: 'kakaoLocal',
      method: 'geocode',
      params: { address: `서울 ${entities.region}` },
    });

    if (intent === '창업분석' || intent === '종합분석') {
      calls.push({
        api: 'semasStore',
        method: 'getStoresInRadius',
        params: { radiusM: entities.radiusM ?? 500 },
      });
      calls.push({
        api: 'seoulFloating',
        method: 'getFloatingPopulation',
        params: { regionCode: '' }, // executor에서 geocode 결과로 채움
      });
      calls.push({
        api: 'seoulIncome',
        method: 'getIncomeConsumption',
        params: {},
      });
    }

    if (intent === '경쟁분석' || intent === '창업분석' || intent === '종합분석') {
      calls.push({
        api: 'ntsBusiness',
        method: 'checkBusinessStatus',
        params: {}, // 경쟁 점포 목록이 나온 후 executor에서 처리
      });
    }

    if (intent === '부동산분석' || intent === '종합분석') {
      calls.push({
        api: 'molitBuilding',
        method: 'searchBuildingsByRegion',
        params: {},
      });
      calls.push({
        api: 'molitRealtrade',
        method: 'getRentTrend',
        params: { months: 12 },
      });
    }

    if (intent === '상권트렌드' || intent === '종합분석') {
      calls.push({
        api: 'seoulStoreCount',
        method: 'getOpenCloseCount',
        params: {},
      });
    }

    // 입지 조건이 있으면 POI 검색 추가
    for (const cond of state.locationConditions ?? []) {
      calls.push({
        api: 'kakaoLocal',
        method: 'searchCategory',
        params: {
          facilityType: cond.facility,
          radiusM: cond.maxDistanceM,
        },
      });
    }

    return { apiCalls: calls };
  }
}
```

### 3-5. API Executor (`apps/api/src/rag/api-executor.service.ts`)

p-limit을 활용한 병렬 API 호출:

```typescript
import { Injectable } from '@nestjs/common';
import pLimit from 'p-limit';
import type { PipelineState } from '@repo/llm-core/contracts';
import { SemasStoreClient } from '../data-sources/semas-store.client';
import { KakaoLocalClient } from '../data-sources/kakao-local.client';
import { SeoulFloatingClient } from '../data-sources/seoul-floating.client';
import { SeoulIncomeClient } from '../data-sources/seoul-income.client';
import { MolitBuildingClient } from '../data-sources/molit-building.client';
import { MolitRealtradeClient } from '../data-sources/molit-realtrade.client';
import { NtsBusinessClient } from '../data-sources/nts-business.client';

@Injectable()
export class ApiExecutorService {
  constructor(
    private readonly semasStore: SemasStoreClient,
    private readonly kakaoLocal: KakaoLocalClient,
    private readonly seoulFloating: SeoulFloatingClient,
    private readonly seoulIncome: SeoulIncomeClient,
    private readonly molitBuilding: MolitBuildingClient,
    private readonly molitRealtrade: MolitRealtradeClient,
    private readonly ntsBusiness: NtsBusinessClient,
  ) {}

  async execute(state: Pick<PipelineState, 'apiCalls' | 'entities'>): Promise<Partial<PipelineState>> {
    const limit = pLimit(5); // 동시 최대 5개 API 호출
    const apiResults: Record<string, unknown> = {};
    const apiErrors: string[] = [];

    // 1단계: geocode 먼저 실행 (다른 API가 좌표에 의존)
    const geocodeCall = state.apiCalls.find(
      c => c.api === 'kakaoLocal' && c.method === 'geocode',
    );
    let coords: [number, number] | undefined;
    if (geocodeCall) {
      try {
        coords = await this.kakaoLocal.geocode(geocodeCall.params.address as string);
        apiResults['geocode'] = coords;
      } catch (err) {
        apiErrors.push(`geocode: ${(err as Error).message}`);
      }
    }

    // 2단계: 나머지 병렬 실행
    const remainingCalls = state.apiCalls.filter(
      c => !(c.api === 'kakaoLocal' && c.method === 'geocode'),
    );

    await Promise.all(
      remainingCalls.map(call =>
        limit(async () => {
          try {
            const result = await this.executeOne(call, coords);
            apiResults[`${call.api}.${call.method}`] = result;
          } catch (err) {
            apiErrors.push(`${call.api}.${call.method}: ${(err as Error).message}`);
          }
        }),
      ),
    );

    return { apiResults, apiErrors };
  }

  private async executeOne(
    call: PipelineState['apiCalls'][0],
    coords?: [number, number],
  ): Promise<unknown> {
    const [lat, lng] = coords ?? [0, 0];

    switch (`${call.api}.${call.method}`) {
      case 'semasStore.getStoresInRadius':
        return this.semasStore.getStoresInRadius(lat, lng, call.params.radiusM as number);

      case 'seoulFloating.getFloatingPopulation':
        return this.seoulFloating.getFloatingPopulation(
          call.params.regionCode as string || String(Math.round(lat * 10000)),
        );

      case 'seoulIncome.getIncomeConsumption':
        return this.seoulIncome.getIncomeConsumption(call.params.regionCode as string ?? '');

      case 'molitBuilding.searchBuildingsByRegion':
        return this.molitBuilding.searchBuildingsByRegion(call.params.regionCode as string ?? '');

      case 'molitRealtrade.getRentTrend':
        return this.molitRealtrade.getRentTrend(
          call.params.regionCode as string ?? '',
          call.params.months as number ?? 12,
        );

      case 'kakaoLocal.searchCategory':
        return this.kakaoLocal.searchCategory(
          lat, lng,
          call.params.facilityType as string,
          call.params.radiusM as number,
        );

      case 'ntsBusiness.checkBusinessStatus':
        return {}; // 경쟁점포 BRN 목록은 semasStore 결과에서 추출 후 호출

      default:
        throw new Error(`Unknown API call: ${call.api}.${call.method}`);
    }
  }
}
```

### 3-6. Context Builder (`apps/api/src/rag/context-builder.service.ts`)

수집된 데이터를 LLM 프롬프트용 텍스트로 정리:

```typescript
import { Injectable } from '@nestjs/common';
import type { PipelineState, StoreInfo, DemographicsData } from '@repo/llm-core/contracts';

@Injectable()
export class ContextBuilderService {
  build(state: PipelineState): Partial<PipelineState> {
    const {
      entities,
      graphContext,
      apiResults,
      expandedCategories,
      targetDemographics,
      synergyCategories,
      locationConditions,
    } = state;

    const storeData = (apiResults['semasStore.getStoresInRadius'] as StoreInfo[]) ?? [];
    const floatingData = (apiResults['seoulFloating.getFloatingPopulation'] as DemographicsData[]) ?? [];
    const buildingData = apiResults['molitBuilding.searchBuildingsByRegion'] ?? [];
    const rentTrend = apiResults['molitRealtrade.getRentTrend'] ?? null;
    const incomeData = apiResults['seoulIncome.getIncomeConsumption'] ?? null;

    // 16,000자 초과 시 우선순위 낮은 섹션 요약/제거
    const storeDataSummary = storeData.length > 50
      ? `(총 ${storeData.length}개 점포, 상위 50개만 표시)\n${JSON.stringify(storeData.slice(0, 50))}`
      : JSON.stringify(storeData);

    const llmContext = `
## 분석 요청 정보
- 질의: ${state.userQuery}
- 지역: ${entities.region}
- 업종: ${entities.businessType}
- 분석 반경: ${entities.radiusM ?? 500}m
- 분석 유형: ${state.intent}

## 온톨로지 추론 결과
${graphContext}

추가 추론:
- 경쟁 업종: ${expandedCategories.join(', ')}
- 시너지 업종: ${synergyCategories.join(', ')}
- 추론된 타겟 고객층: ${targetDemographics.map(d => `${d.ageGroup} ${d.gender}`).join(', ')}
- 입지 필수 조건: ${locationConditions.map(c => `${c.facility} ${c.maxDistanceM}m 이내`).join(', ')}

## 수집된 공공 데이터

### 경쟁 점포 현황 (소상공인 상가정보 API)
${storeDataSummary}

### 유동인구 데이터 (서울시 열린데이터)
${JSON.stringify(floatingData.slice(0, 20))}

### 소득/소비 데이터
${JSON.stringify(incomeData)}

### 건축물 정보
${JSON.stringify(buildingData)}

### 임대료 추이
${JSON.stringify(rentTrend)}

## 주의사항
- 위 데이터에 없는 내용은 절대 지어내지 마세요.
- 모든 수치에는 출처(API 이름)를 명시하세요.
- 데이터가 없는 항목은 "데이터 없음"으로 표시하세요.
    `.trim();

    return { llmContext };
  }
}
```

### 3-7. Report Generator (`apps/api/src/rag/report-generator.service.ts`)

Anthropic Tool Use로 구조화된 보고서 생성:

```typescript
import { Injectable } from '@nestjs/common';
import Anthropic from '@anthropic-ai/sdk';
import { ConfigService } from '@nestjs/config';
import { MarketReportSchema, type PipelineState, type MarketReport } from '@repo/llm-core/contracts';

function buildMarkdown(report: MarketReport): string {
  return `
# 상권 분석 보고서

## 종합 평가
${report.summary}

## 점수 현황
| 항목 | 점수 |
|------|------|
| 종합 | ${report.scores.overall}/100 |
| 경쟁 강도 | ${report.scores.competition}/100 |
| 유동인구 | ${report.scores.footTraffic}/100 |
| 타겟층 매칭 | ${report.scores.targetMatch}/100 |
| 임대료 적정성 | ${report.scores.rentAffordability}/100 |
| 접근성 | ${report.scores.accessibility}/100 |

## 경쟁 분석
${report.competitionAnalysis.analysisText}
- 총 경쟁업체: ${report.competitionAnalysis.totalCompetitors}개
- 직접 경쟁: ${report.competitionAnalysis.directCompetitors}개
- 간접 경쟁: ${report.competitionAnalysis.indirectCompetitors}개
- 생존율: ${report.competitionAnalysis.survivalRate}

## 인구/유동인구 분석
${report.demographicAnalysis.analysisText}
- 타겟 인구: ${report.demographicAnalysis.targetPopulation.toLocaleString()}명
- 피크 시간대: ${report.demographicAnalysis.peakTime}

${report.realEstateAnalysis ? `## 부동산/임대료 분석
${report.realEstateAnalysis.analysisText}
- 평균 임대료: ${report.realEstateAnalysis.avgRent}
- 추천 위치: ${report.realEstateAnalysis.recommendedLocations.join(', ')}
` : ''}

## 추천 사항
${report.recommendations.map(r => `- ${r}`).join('\n')}

## 리스크
${report.risks.map(r => `- ${r}`).join('\n')}

## 데이터 출처
${report.dataSources.map(s => `- ${s.name} (${s.date})`).join('\n')}
  `.trim();
}

const GENERATE_REPORT_TOOL: Anthropic.Tool = {
  name: 'generate_report',
  description: '상권 분석 보고서를 생성합니다',
  input_schema: {
    type: 'object',
    properties: {
      summary: { type: 'string' },
      scores: {
        type: 'object',
        properties: {
          overall: { type: 'number' },
          competition: { type: 'number' },
          footTraffic: { type: 'number' },
          targetMatch: { type: 'number' },
          rentAffordability: { type: 'number' },
          accessibility: { type: 'number' },
        },
        required: ['overall', 'competition', 'footTraffic', 'targetMatch', 'rentAffordability', 'accessibility'],
      },
      competitionAnalysis: {
        type: 'object',
        properties: {
          totalCompetitors: { type: 'number' },
          directCompetitors: { type: 'number' },
          indirectCompetitors: { type: 'number' },
          survivalRate: { type: 'string' },
          analysisText: { type: 'string' },
        },
        required: ['totalCompetitors', 'directCompetitors', 'indirectCompetitors', 'survivalRate', 'analysisText'],
      },
      demographicAnalysis: {
        type: 'object',
        properties: {
          targetPopulation: { type: 'number' },
          peakTime: { type: 'string' },
          analysisText: { type: 'string' },
        },
        required: ['targetPopulation', 'peakTime', 'analysisText'],
      },
      realEstateAnalysis: {
        type: 'object',
        properties: {
          avgRent: { type: 'string' },
          recommendedLocations: { type: 'array', items: { type: 'string' } },
          analysisText: { type: 'string' },
        },
      },
      recommendations: { type: 'array', items: { type: 'string' } },
      risks: { type: 'array', items: { type: 'string' } },
      dataSources: {
        type: 'array',
        items: {
          type: 'object',
          properties: { name: { type: 'string' }, date: { type: 'string' } },
        },
      },
    },
    required: ['summary', 'scores', 'competitionAnalysis', 'demographicAnalysis', 'recommendations', 'risks', 'dataSources'],
  },
};

@Injectable()
export class ReportGeneratorService {
  private readonly client: Anthropic;

  constructor(private readonly config: ConfigService) {
    this.client = new Anthropic({ apiKey: this.config.getOrThrow('ANTHROPIC_API_KEY') });
  }

  async generate(
    state: Pick<PipelineState, 'userQuery' | 'llmContext'>,
  ): Promise<Partial<PipelineState>> {
    const response = await this.client.messages.create({
      model: 'claude-sonnet-4-6',
      max_tokens: 4096,
      system: `당신은 대한민국 최고의 상권 분석 전문가입니다.
반드시 주어진 데이터에만 기반하여 작성하세요.
데이터에 없는 내용은 절대 지어내지 마세요.
모든 수치에는 출처를 명시하세요.
당신은 반드시 주어진 데이터에만 기반하여 작성해야 합니다.`,
      messages: [{ role: 'user', content: state.llmContext }],
      tools: [GENERATE_REPORT_TOOL],
      tool_choice: { type: 'tool', name: 'generate_report' },
    });

    const toolUse = response.content.find(b => b.type === 'tool_use');
    if (!toolUse || toolUse.type !== 'tool_use') {
      throw new Error('Report generation failed: no tool use in response');
    }

    const report = MarketReportSchema.parse(toolUse.input);
    const reportMarkdown = buildMarkdown(report);

    return { report, reportMarkdown };
  }
}
```

### 3-8. LangGraph 파이프라인 조립 (`apps/api/src/rag/rag.service.ts`)

```typescript
import { Injectable, OnModuleInit } from '@nestjs/common';
import { StateGraph, END, START } from '@langchain/langgraph';
import { PipelineAnnotation, type PipelineState } from '@repo/llm-core/contracts';
import { QueryParserService } from './query-parser.service';
import { OntologyReasonerService } from './ontology-reasoner.service';
import { ApiPlannerService } from './api-planner.service';
import { ApiExecutorService } from './api-executor.service';
import { ContextBuilderService } from './context-builder.service';
import { ReportGeneratorService } from './report-generator.service';

@Injectable()
export class RagService implements OnModuleInit {
  private pipeline!: ReturnType<typeof StateGraph.prototype.compile>;

  constructor(
    private readonly queryParser: QueryParserService,
    private readonly ontologyReasoner: OntologyReasonerService,
    private readonly apiPlanner: ApiPlannerService,
    private readonly apiExecutor: ApiExecutorService,
    private readonly contextBuilder: ContextBuilderService,
    private readonly reportGenerator: ReportGeneratorService,
  ) {}

  onModuleInit() {
    const graph = new StateGraph(PipelineAnnotation)
      .addNode('queryParser', async (state) => this.queryParser.parse(state))
      .addNode('ontologyReasoner', async (state) => this.ontologyReasoner.reason(state))
      .addNode('apiPlanner', async (state) => this.apiPlanner.plan(state))
      .addNode('apiExecutor', async (state) => this.apiExecutor.execute(state))
      .addNode('contextBuilder', async (state) => this.contextBuilder.build(state))
      .addNode('reportGenerator', async (state) => this.reportGenerator.generate(state))
      .addEdge(START, 'queryParser')
      .addEdge('queryParser', 'ontologyReasoner')
      .addEdge('ontologyReasoner', 'apiPlanner')
      .addEdge('apiPlanner', 'apiExecutor')
      .addConditionalEdges('apiExecutor', this.shouldFetchMore, {
        sufficient: 'contextBuilder',
        insufficient: 'apiPlanner',  // 최대 1회 재시도
      })
      .addEdge('contextBuilder', 'reportGenerator')
      .addEdge('reportGenerator', END);

    this.pipeline = graph.compile();
  }

  private shouldFetchMore(state: PipelineState): 'sufficient' | 'insufficient' {
    const hasData = Object.keys(state.apiResults ?? {}).length > 1;
    return hasData ? 'sufficient' : 'insufficient';
  }

  async run(userQuery: string): Promise<PipelineState> {
    return this.pipeline.invoke({ userQuery }) as Promise<PipelineState>;
  }

  async *stream(userQuery: string): AsyncIterable<{ step: string; data?: unknown }> {
    for await (const event of this.pipeline.streamEvents(
      { userQuery },
      { version: 'v2' },
    )) {
      if (event.event === 'on_chain_start') {
        yield { step: event.name };
      }
      if (event.event === 'on_chain_end' && event.name === 'reportGenerator') {
        yield { step: 'done', data: event.data.output };
      }
    }
  }
}
```

---

## Phase 4: NestJS API 엔드포인트 + 프론트엔드

### 4-1. RAG 채팅 컨트롤러 (`apps/api/src/rag/rag.controller.ts`)

NestJS SSE 스트리밍 엔드포인트:

```typescript
import { Controller, Post, Body, Res, HttpCode } from '@nestjs/common';
import { Response } from 'express';
import { z } from 'zod';
import { RagService } from './rag.service';

const ChatRequestSchema = z.object({
  message: z.string().min(1),
  sessionId: z.string().uuid().optional(),
});

@Controller('rag')
export class RagController {
  constructor(private readonly ragService: RagService) {}

  /**
   * POST /rag/chat
   * Content-Type: application/json
   * Response: text/event-stream (SSE)
   *
   * 이벤트 형식:
   * data: {"type":"status","step":"queryParser","message":"질의를 분석하고 있습니다..."}
   * data: {"type":"report","report":{...MarketReport...}}
   */
  @Post('chat')
  @HttpCode(200)
  async chat(
    @Body() body: unknown,
    @Res() res: Response,
  ): Promise<void> {
    const { message } = ChatRequestSchema.parse(body);

    const stepMessages: Record<string, string> = {
      queryParser: '질의를 분석하고 있습니다...',
      ontologyReasoner: '관련 업종 및 타겟층을 추론하고 있습니다...',
      apiPlanner: 'API 호출 계획을 수립하고 있습니다...',
      apiExecutor: '공공 데이터를 수집하고 있습니다...',
      contextBuilder: '데이터를 정리하고 있습니다...',
      reportGenerator: '보고서를 작성하고 있습니다...',
    };

    res.setHeader('Content-Type', 'text/event-stream');
    res.setHeader('Cache-Control', 'no-cache');
    res.setHeader('Connection', 'keep-alive');
    res.setHeader('X-Accel-Buffering', 'no'); // nginx 버퍼링 비활성화
    res.flushHeaders();

    try {
      for await (const { step, data } of this.ragService.stream(message)) {
        if (data) {
          const payload = JSON.stringify({ type: 'report', report: data });
          res.write(`data: ${payload}\n\n`);
        } else {
          const payload = JSON.stringify({
            type: 'status',
            step,
            message: stepMessages[step] ?? step,
          });
          res.write(`data: ${payload}\n\n`);
        }
      }
    } catch (err) {
      const payload = JSON.stringify({
        type: 'error',
        message: (err as Error).message,
      });
      res.write(`data: ${payload}\n\n`);
    } finally {
      res.write('data: [DONE]\n\n');
      res.end();
    }
  }
}
```

**참고:** NestJS의 `@Sse()` 데코레이터는 GET 방식에 최적화되어 있습니다. POST + SSE 스트리밍은 Express `Response` 객체를 직접 제어하는 방식(위 코드)이 더 적합합니다.

### 4-2. Next.js SSE 프록시 라우트 (`apps/web/app/api/market-chat/route.ts`)

```typescript
import { NextRequest } from 'next/server';

export const runtime = 'nodejs'; // Edge runtime은 SSE 지원 제한 있음

export async function POST(req: NextRequest) {
  const body = await req.json();

  const backendRes = await fetch(
    process.env.NEXT_PUBLIC_API_URL
      ? `${process.env.NEXT_PUBLIC_API_URL}/rag/chat`
      : 'http://localhost:4000/rag/chat',
    {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        Accept: 'text/event-stream',
      },
      body: JSON.stringify(body),
    },
  );

  if (!backendRes.ok) {
    return new Response(JSON.stringify({ error: 'Backend error' }), {
      status: backendRes.status,
      headers: { 'Content-Type': 'application/json' },
    });
  }

  // 스트림 그대로 프록시
  return new Response(backendRes.body, {
    headers: {
      'Content-Type': 'text/event-stream',
      'Cache-Control': 'no-cache',
      Connection: 'keep-alive',
    },
  });
}
```

### 4-3. 프론트엔드 API 유틸 (`apps/web/lib/market-api.ts`)

```typescript
export interface MarketSSEEvent {
  type: 'status' | 'report' | 'error';
  step?: string;
  message?: string;
  report?: import('@repo/llm-core/contracts').MarketReport;
}

export async function* streamMarketAnalysis(
  message: string,
): AsyncGenerator<MarketSSEEvent> {
  const res = await fetch('/api/market-chat', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ message }),
  });

  if (!res.ok || !res.body) {
    throw new Error(`HTTP ${res.status}`);
  }

  const reader = res.body.getReader();
  const decoder = new TextDecoder();
  let buffer = '';

  while (true) {
    const { done, value } = await reader.read();
    if (done) break;

    buffer += decoder.decode(value, { stream: true });
    const lines = buffer.split('\n');
    buffer = lines.pop() ?? ''; // 마지막 불완전한 줄은 버퍼에 보관

    for (const line of lines) {
      if (line.startsWith('data: ')) {
        const data = line.slice(6).trim();
        if (data === '[DONE]') return;
        try {
          yield JSON.parse(data) as MarketSSEEvent;
        } catch {
          // 파싱 실패 무시
        }
      }
    }
  }
}
```

### 4-4. 프론트엔드 컴포넌트 명세

#### `apps/web/components/market/ChatInterface.tsx`

```typescript
'use client';

import { useState, useRef } from 'react';
import { streamMarketAnalysis, type MarketSSEEvent } from '@/lib/market-api';
import type { MarketReport } from '@repo/llm-core/contracts';

interface ChatMessage {
  role: 'user' | 'assistant';
  content: string;
}

interface ChatInterfaceProps {
  onReportGenerated: (report: MarketReport) => void;
}

// zustand 스토어로 채팅 히스토리 관리
// 단계별 로딩 표시: "질의 분석 중 → 그래프 탐색 중 → API 호출 중 → 보고서 작성 중"
// Tailwind CSS 채팅 버블 스타일링
// sonner toast로 에러 알림

export function ChatInterface({ onReportGenerated }: ChatInterfaceProps) {
  const [messages, setMessages] = useState<ChatMessage[]>([]);
  const [input, setInput] = useState('');
  const [isLoading, setIsLoading] = useState(false);
  const [currentStep, setCurrentStep] = useState<string>('');
  const abortRef = useRef<boolean>(false);

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    if (!input.trim() || isLoading) return;

    const userMessage = input.trim();
    setInput('');
    setMessages(prev => [...prev, { role: 'user', content: userMessage }]);
    setIsLoading(true);
    abortRef.current = false;

    try {
      for await (const event of streamMarketAnalysis(userMessage)) {
        if (abortRef.current) break;

        if (event.type === 'status' && event.message) {
          setCurrentStep(event.message);
        } else if (event.type === 'report' && event.report) {
          onReportGenerated(event.report);
          setMessages(prev => [
            ...prev,
            { role: 'assistant', content: '분석 보고서가 생성되었습니다. 우측에서 확인하세요.' },
          ]);
        } else if (event.type === 'error') {
          setMessages(prev => [
            ...prev,
            { role: 'assistant', content: `오류: ${event.message}` },
          ]);
        }
      }
    } finally {
      setIsLoading(false);
      setCurrentStep('');
    }
  };

  return (
    <div className="flex flex-col h-full">
      <div className="flex-1 overflow-y-auto p-4 space-y-4">
        {messages.map((msg, i) => (
          <div
            key={i}
            className={`flex ${msg.role === 'user' ? 'justify-end' : 'justify-start'}`}
          >
            <div
              className={`max-w-[80%] rounded-2xl px-4 py-2 ${
                msg.role === 'user'
                  ? 'bg-blue-600 text-white'
                  : 'bg-gray-100 text-gray-900'
              }`}
            >
              {msg.content}
            </div>
          </div>
        ))}
        {isLoading && currentStep && (
          <div className="flex justify-start">
            <div className="bg-gray-100 rounded-2xl px-4 py-2 text-gray-600 animate-pulse">
              {currentStep}
            </div>
          </div>
        )}
      </div>
      <form onSubmit={handleSubmit} className="p-4 border-t">
        <div className="flex gap-2">
          <input
            value={input}
            onChange={e => setInput(e.target.value)}
            placeholder="예: 연남동에 베이커리 창업하면 어떨까요?"
            className="flex-1 rounded-xl border px-4 py-2"
            disabled={isLoading}
          />
          <button
            type="submit"
            disabled={isLoading}
            className="bg-blue-600 text-white rounded-xl px-6 py-2 disabled:opacity-50"
          >
            분석
          </button>
        </div>
      </form>
    </div>
  );
}
```

#### `apps/web/components/market/ReportView.tsx`

- `MarketReport` 타입을 받아 카드 형태로 렌더링
- 종합 점수 게이지 (SVG 또는 Radix UI Progress)
- 6개 점수 항목 (종합, 경쟁 강도, 유동인구, 타겟층 매칭, 임대료 적정성, 접근성)
- 경쟁/인구/부동산 분석 섹션 카드
- 추천 사항 초록 뱃지, 리스크 빨간 뱃지
- `react-markdown`으로 analysisText 렌더링

#### `apps/web/components/market/MapView.tsx`

- Kakao Maps JavaScript SDK를 `next/script`로 로드
- 분석 반경 원(circle) 오버레이 표시
- 경쟁점포 커스텀 마커 (업종별 색상 구분)
- POI 마커 (지하철: 파란색, 학교: 노란색, 병원: 빨간색)
- 마커 클릭 시 InfoWindow로 상세 정보 표시
- 지도 로드 완료 전 스켈레톤 표시

#### `apps/web/components/market/ChartView.tsx`

```typescript
'use client';

// recharts 사용 (pnpm add recharts)
import {
  LineChart, Line, BarChart, Bar, AreaChart, Area,
  XAxis, YAxis, CartesianGrid, Tooltip, Legend, ResponsiveContainer,
} from 'recharts';
import type { MarketReport } from '@repo/llm-core/contracts';

interface ChartViewProps {
  report: MarketReport;
}

export function ChartView({ report }: ChartViewProps) {
  // 시간대별 유동인구 LineChart
  // 업종별 경쟁점포 수 BarChart
  // 임대료 추이 AreaChart

  return (
    <div className="space-y-6">
      <div>
        <h3 className="text-lg font-semibold mb-2">점수 현황</h3>
        <ResponsiveContainer width="100%" height={300}>
          <BarChart data={[
            { name: '경쟁 강도', value: report.scores.competition },
            { name: '유동인구', value: report.scores.footTraffic },
            { name: '타겟층', value: report.scores.targetMatch },
            { name: '임대료', value: report.scores.rentAffordability },
            { name: '접근성', value: report.scores.accessibility },
          ]}>
            <CartesianGrid strokeDasharray="3 3" />
            <XAxis dataKey="name" />
            <YAxis domain={[0, 100]} />
            <Tooltip />
            <Bar dataKey="value" fill="#3b82f6" radius={[4, 4, 0, 0]} />
          </BarChart>
        </ResponsiveContainer>
      </div>
    </div>
  );
}
```

#### `apps/web/app/market-analysis/page.tsx`

```typescript
'use client';

import { useState } from 'react';
import { ChatInterface } from '@/components/market/ChatInterface';
import { ReportView } from '@/components/market/ReportView';
import { MapView } from '@/components/market/MapView';
import { ChartView } from '@/components/market/ChartView';
import type { MarketReport } from '@repo/llm-core/contracts';

type TabType = 'report' | 'map' | 'chart';

export default function MarketAnalysisPage() {
  const [report, setReport] = useState<MarketReport | null>(null);
  const [activeTab, setActiveTab] = useState<TabType>('report');

  return (
    <div className="h-screen flex">
      {/* 좌측: 채팅 + 단계별 진행 상태 */}
      <div className="w-2/5 border-r flex flex-col">
        <div className="p-4 border-b">
          <h1 className="text-xl font-bold">골목상권 분석 비서</h1>
          <p className="text-sm text-gray-500">AI 기반 실시간 상권 분석</p>
        </div>
        <div className="flex-1 overflow-hidden">
          <ChatInterface onReportGenerated={setReport} />
        </div>
      </div>

      {/* 우측: 보고서 + 지도 탭 전환 */}
      <div className="w-3/5 flex flex-col">
        <div className="flex border-b">
          {(['report', 'map', 'chart'] as TabType[]).map(tab => (
            <button
              key={tab}
              onClick={() => setActiveTab(tab)}
              className={`px-6 py-3 text-sm font-medium ${
                activeTab === tab
                  ? 'border-b-2 border-blue-600 text-blue-600'
                  : 'text-gray-500'
              }`}
            >
              {tab === 'report' ? '분석 보고서' : tab === 'map' ? '지도' : '차트'}
            </button>
          ))}
        </div>

        <div className="flex-1 overflow-y-auto p-6">
          {!report ? (
            <div className="flex items-center justify-center h-full text-gray-400">
              좌측에서 분석 질의를 입력하세요
            </div>
          ) : (
            <>
              {activeTab === 'report' && <ReportView report={report} />}
              {activeTab === 'map' && <MapView report={report} />}
              {activeTab === 'chart' && <ChartView report={report} />}
            </>
          )}
        </div>
      </div>
    </div>
  );
}
```

---

## Phase 5: 테스트 및 검증

### 5-1. 테스트 파일 구조

```
apps/api/
└── test/
    ├── graph/
    │   └── cypher.queries.spec.ts    # Neo4j Cypher 쿼리 테스트
    ├── data-sources/
    │   ├── semas-store.client.spec.ts
    │   └── kakao-local.client.spec.ts
    └── rag/
        ├── query-parser.service.spec.ts
        ├── ontology-reasoner.service.spec.ts
        └── pipeline.e2e.spec.ts     # 전체 파이프라인 E2E
```

테스트 프레임워크: **Jest + ts-jest** (NestJS 기본 테스트 프레임워크)

NestJS 앱 테스트 설정:

```typescript
// apps/api/jest.config.ts
import type { Config } from 'jest';

const config: Config = {
  moduleFileExtensions: ['js', 'json', 'ts'],
  rootDir: 'src',
  testRegex: '.*\\.spec\\.ts$',
  transform: { '^.+\\.(t|j)s$': 'ts-jest' },
  collectCoverageFrom: ['**/*.(t|j)s'],
  coverageDirectory: '../coverage',
  testEnvironment: 'node',
  moduleNameMapper: {
    '^@repo/llm-core/(.*)$': '<rootDir>/../../packages/llm-core/src/$1',
  },
};

export default config;
```

### 5-2. 테스트 시나리오

```typescript
// apps/api/test/rag/pipeline.e2e.spec.ts

import { Test, TestingModule } from '@nestjs/testing';
import { RagService } from '../../src/rag/rag.service';
import { RagModule } from '../../src/rag/rag.module';
import { ConfigModule } from '@nestjs/config';

describe('Market Analysis Pipeline', () => {
  let ragService: RagService;

  beforeAll(async () => {
    const module: TestingModule = await Test.createTestingModule({
      imports: [
        ConfigModule.forRoot({ isGlobal: true }),
        RagModule,
      ],
    }).compile();

    ragService = module.get<RagService>(RagService);
  }, 60_000);

  it('창업분석: 연남동 비건 베이커리', async () => {
    const result = await ragService.run(
      '연남동에 비건 베이커리를 차리려고 하는데, 반경 1km 내에 경쟁업체 수랑 주말 20대 유동인구 좀 분석해 줘',
    );

    expect(result.intent).toBe('창업분석');
    expect(result.entities.region).toBe('연남동');
    expect(result.entities.businessType).toContain('베이커리');
    expect(result.expandedCategories).toContain('카페');
    expect(Object.keys(result.apiResults).length).toBeGreaterThanOrEqual(3);
    expect(result.report.competitionAnalysis.totalCompetitors).toBeGreaterThanOrEqual(0);
    expect(result.report.scores.overall).toBeGreaterThanOrEqual(0);
    expect(result.report.scores.overall).toBeLessThanOrEqual(100);
  }, 120_000);

  it('부동산분석: 성수동 상가 매물', async () => {
    const result = await ragService.run(
      '성수동 지하철역 주변 1층 상가 중에 월세 200만원 이하인 곳이 있어?',
    );

    expect(['부동산분석', '종합분석']).toContain(result.intent);
    expect(result.apiCalls.some(c => c.api === 'molitBuilding')).toBe(true);
    expect(result.apiCalls.some(c => c.api === 'molitRealtrade')).toBe(true);
    expect(result.entities.budgetMax).toBeLessThanOrEqual(2_000_000);
  }, 120_000);

  it('입지조건: 학원 창업 - 초등학교 근처', async () => {
    const result = await ragService.run(
      '서울에서 학원을 창업하려고 하는데, 초등학교 근처면서 학원이 적은 동네 추천해줘',
    );

    expect(result.locationConditions).toContainEqual(
      expect.objectContaining({ facility: '초등학교', maxDistanceM: 500 }),
    );
    expect(result.apiCalls.some(c => c.method === 'searchCategory')).toBe(true);
    expect(result.report.recommendations.length).toBeGreaterThan(0);
  }, 120_000);
});
```

#### 단위 테스트 예시 (Query Parser)

```typescript
// apps/api/test/rag/query-parser.service.spec.ts

import { Test } from '@nestjs/testing';
import { ConfigModule } from '@nestjs/config';
import { QueryParserService } from '../../src/rag/query-parser.service';

describe('QueryParserService', () => {
  let service: QueryParserService;

  beforeAll(async () => {
    const module = await Test.createTestingModule({
      imports: [ConfigModule.forRoot({ isGlobal: true })],
      providers: [QueryParserService],
    }).compile();
    service = module.get(QueryParserService);
  });

  it('창업분석 질의 파싱', async () => {
    const result = await service.parse({
      userQuery: '홍대 앞에 카페 창업하면 경쟁이 심할까?',
    });

    expect(result.intent).toBe('창업분석');
    expect(result.entities?.region).toContain('홍대');
    expect(result.entities?.businessType).toContain('카페');
  });

  it('부동산 질의 파싱', async () => {
    const result = await service.parse({
      userQuery: '강남역 근처 1층 상가 임대료 어때?',
    });

    expect(['부동산분석', '종합분석']).toContain(result.intent);
    expect(result.entities?.region).toContain('강남');
    expect(result.entities?.floorPreference).toBe(1);
  });
});
```

#### API 클라이언트 단위 테스트 예시

```typescript
// apps/api/test/data-sources/kakao-local.client.spec.ts

import { Test } from '@nestjs/testing';
import { ConfigModule } from '@nestjs/config';
import { KakaoLocalClient } from '../../src/data-sources/kakao-local.client';
import { ApiCacheService } from '../../src/cache/api-cache.service';

describe('KakaoLocalClient', () => {
  let client: KakaoLocalClient;

  beforeAll(async () => {
    const module = await Test.createTestingModule({
      imports: [ConfigModule.forRoot({ isGlobal: true })],
      providers: [KakaoLocalClient, ApiCacheService],
    }).compile();
    client = module.get(KakaoLocalClient);
  });

  it('연남동 지오코딩', async () => {
    const [lat, lng] = await client.geocode('서울 마포구 연남동');
    expect(lat).toBeCloseTo(37.56, 1);
    expect(lng).toBeCloseTo(126.92, 1);
  });

  it('반경 내 카페 검색', async () => {
    const pois = await client.searchCategory(37.5595, 126.9234, 'CE7', 500);
    expect(Array.isArray(pois)).toBe(true);
  });
});
```

---

## 핵심 주의사항 (Node.js 버전)

### 공공 API 관련

- **data.go.kr API 키**: `URLSearchParams`에 직접 문자열로 전달하면 자동 인코딩됨 (Python httpx와 동일)
- **서울 열린데이터광장**: `Accept: application/json` 헤더 명시 필수
- **EUC-KR 응답 처리**: `new TextDecoder('euc-kr').decode(await res.arrayBuffer())`
- **절대 decoded key를 URL에 직접 stringify 하지 말 것** (이중 인코딩 방지)
- **API 일일 호출 제한**: Redis 캐싱을 반드시 구현 (소상공인 API: 1,000회/일, 국토교통부: 500회/일)
- **타임아웃**: `AbortSignal.timeout(10_000)` 사용 (10초 타임아웃)

### Neo4j 관련

- **대량 데이터 삽입**: `UNWIND $items AS item MERGE (n:Node) SET n = item` 패턴 사용 (1,000건 배치)
- **좌표 기반 검색**: `point({latitude: $lat, longitude: $lng})`와 `point.distance()` 함수 사용
- **Integer 타입 변환**: neo4j-driver의 Integer 타입 주의: `result.records[0].get('count').toNumber()`로 변환
- **트랜잭션 패턴**: `driver.session().executeWrite(tx => tx.run(...))` 사용
- **세션 관리**: 쿼리 완료 후 반드시 `session.close()` 또는 `driver.close()` 호출

### LLM 관련

- **강제 Tool 호출**: `tool_choice: { type: 'tool', name: 'parse_query' }` 설정으로 항상 Tool Use 응답 강제
- **Hallucination 방지**: 시스템 프롬프트에 "주어진 데이터에만 기반" 지시를 반복 강조
- **토큰 절약**: `llmContext`가 16,000자 초과 시 우선순위 낮은 섹션 요약/제거
- **모델**: `claude-sonnet-4-6` 사용 (Query Parser: max_tokens 1024, Report Generator: max_tokens 4096)
- **Zod 검증**: `MarketReportSchema.parse()` 로 LLM 출력 반드시 검증

### 성능 관련

- **Redis 캐싱 TTL 전략**:
  - 상가 데이터: 7일 (604800초)
  - 유동인구: 24시간 (86400초)
  - 건축물/임대료: 30일 (2592000초)
  - 지오코딩: 90일 (7776000초)
- **병렬 실행 제한**: `p-limit(5)` 로 동시 API 호출 최대 5개
- **전체 응답 목표**: 15초 이내 (캐시 히트 시 5초 이내)
- **지오코딩 우선 실행**: 다른 API가 좌표에 의존하므로 1단계로 분리

### 모노레포 관련

- **공유 타입**: 항상 `packages/llm-core/src/contracts.ts`에 정의, 앱별 중복 정의 금지
- **NestJS 모듈 등록**: 새 모듈 생성 시 `apps/api/src/app.module.ts`에 반드시 import 추가
- **패키지 설치**: `pnpm --filter @apps/api add p-limit` (워크스페이스 지정)
- **TypeScript 경로 별칭**: `@repo/llm-core/*`는 `tsconfig.base.json`의 `paths`에 설정
- **Turborepo 캐시**: `turbo.json`의 `pipeline` 설정에 새 태스크 추가 시 캐시 키 고려

### NestJS SSE 관련

- `@Sse()` 데코레이터는 GET 방식에 최적화되어 있음
- POST + SSE 스트리밍은 Express `Response` 객체를 직접 제어하는 방식 사용
- `res.setHeader('X-Accel-Buffering', 'no')` 설정으로 nginx 버퍼링 비활성화
- Next.js 프록시 라우트에서 `export const runtime = 'nodejs'` 설정 필수 (Edge 런타임 미지원)

---

## 구현 순서 체크리스트 (Node.js Edition)

### Phase 1: 인프라 + 온톨로지

- [ ] `.env` 파일에 공공 API 키 추가 (`DATA_GO_KR_API_KEY`, `SEOUL_OPEN_API_KEY`, `KAKAO_REST_API_KEY`, `VWORLD_API_KEY`)
- [ ] `infra/docker-compose.yml` 확인 (Neo4j, Redis 이미 포함되어 있음)
- [ ] `packages/llm-core/src/contracts.ts`에 상권 분석 Zod 스키마 추가 (StoreSchema, CategorySchema, RegionSchema 등)
- [ ] `packages/llm-core/src/contracts.ts`에 PipelineAnnotation + MarketReportSchema 추가
- [ ] `apps/api/src/graph/schema/schema.service.ts` 구현 (온톨로지 스키마)
- [ ] `apps/api/src/graph/schema/seed.service.ts` 구현 (시드 데이터)
- [ ] `apps/api/src/graph/queries/cypher.queries.ts` 구현 (Cypher 쿼리 상수)
- [ ] `scripts/init-graph.ts` 작성 및 실행 (`npx tsx scripts/init-graph.ts`)
- [ ] **여기서 `pnpm infra:up` 후 Neo4j Browser(localhost:7474)로 스키마 확인**

### Phase 2: API 클라이언트

- [ ] `apps/api/src/cache/cache.module.ts` + `api-cache.service.ts` 구현 (ioredis 기반)
- [ ] `apps/api/src/data-sources/base.client.ts` 추상 클래스 구현
- [ ] `apps/api/src/data-sources/data-sources.module.ts` 생성
- [ ] `semas-store.client.ts` 구현 (소상공인 상가정보 API)
- [ ] `kakao-local.client.ts` 구현 (지오코딩 + 카테고리 검색)
- [ ] `seoul-floating.client.ts` 구현 (서울시 유동인구)
- [ ] `seoul-income.client.ts` 구현 (서울시 소득소비)
- [ ] `nts-business.client.ts` 구현 (국세청 사업자등록상태)
- [ ] `molit-building.client.ts` 구현 (국토교통부 건축물대장)
- [ ] `molit-realtrade.client.ts` 구현 (국토교통부 실거래가)
- [ ] `vworld-spatial.client.ts` 구현 (Vworld 공간정보)
- [ ] `apps/api/src/app.module.ts`에 `DataSourcesModule`, `CacheModule` 추가
- [ ] **여기서 각 API 클라이언트 Jest 단위 테스트 통과 확인**

### Phase 3: RAG 파이프라인

- [ ] `apps/api/src/rag/query-parser.service.ts` 구현
- [ ] `apps/api/src/rag/ontology-reasoner.service.ts` 구현
- [ ] `apps/api/src/rag/api-planner.service.ts` 구현
- [ ] `apps/api/src/rag/api-executor.service.ts` 구현
- [ ] `apps/api/src/rag/context-builder.service.ts` 구현
- [ ] `apps/api/src/rag/report-generator.service.ts` 구현
- [ ] `apps/api/src/rag/rag.service.ts`에 LangGraph 파이프라인 조립
- [ ] `apps/api/src/rag/rag.module.ts` 업데이트 (새 서비스들 등록)
- [ ] **여기서 전체 파이프라인 E2E 테스트 통과 확인** (`apps/api/test/rag/pipeline.e2e.spec.ts`)

### Phase 4: 프론트엔드

- [ ] `apps/api/src/rag/rag.controller.ts` SSE 엔드포인트 구현
- [ ] `apps/web/app/api/market-chat/route.ts` Next.js SSE 프록시 구현
- [ ] `apps/web/lib/market-api.ts` 스트리밍 유틸 구현
- [ ] `apps/web/components/market/ChatInterface.tsx` 구현
- [ ] `apps/web/components/market/ReportView.tsx` 구현
- [ ] `apps/web/components/market/MapView.tsx` 구현 (카카오맵 SDK 연동)
- [ ] `apps/web/components/market/ChartView.tsx` 구현 (recharts)
- [ ] `apps/web/app/market-analysis/page.tsx` 페이지 구현
- [ ] **전체 E2E 테스트 통과 확인**

---

## 추가 패키지 설치 명령어

```bash
# API 서버: 병렬 처리 제한
pnpm --filter @apps/api add p-limit

# 웹 프론트: 차트
pnpm --filter @apps/web add recharts

# 스크립트 실행용 (모노레포 루트에 개발 의존성으로 추가)
pnpm add -D tsx -w

# 스크립트 실행 예시
npx tsx scripts/init-graph.ts
npx tsx scripts/load-stores.ts
npx tsx scripts/load-poi.ts

# 테스트 실행
pnpm --filter @apps/api test
pnpm --filter @apps/api test:e2e

# Turborepo 전체 빌드
pnpm build

# 개발 서버 (모노레포 루트에서)
pnpm dev
```

### 타입 경로 별칭 설정 (`tsconfig.base.json`)

```json
{
  "compilerOptions": {
    "paths": {
      "@repo/llm-core/*": ["./packages/llm-core/src/*"]
    }
  }
}
```

### `packages/llm-core/src/index.ts` 내보내기 추가

```typescript
// packages/llm-core/src/index.ts
export * from './contracts';
export * from './graph';
export * from './langgraph';
export * from './vector';
export * from './server';
export * from './rdb';
```
