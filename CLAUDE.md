# 척추/관절 쇼츠 콘텐츠 - 이미지 레퍼런스 파이프라인

## 프로젝트 요약
유튜브 쇼츠/미드폼 의료 콘텐츠(척추/관절) 반자동 제작 파이프라인.
스크립트 → 기존 이미지 레퍼 선정 → Grok Imagine API 이미지 프롬프트 생성.

## 3단계 파이프라인

| 공정 | 내용 | 상태 |
|------|------|------|
| 공정 0 | 소스 이미지 분석 → JSON 레퍼카드 DB (1회성) | department 완료, rm_1 미착수 |
| 공정 1 | 스크립트 문장 → 레퍼카드 필터/랭킹 → 사람 선택 | 미착수 |
| 공정 2 | 선택된 레퍼 + 스크립트 → Grok API 프롬프트 생성 | 미착수 |

## 캐릭터
- **뼈순이(여)**: 노란 리본 머리띠 필수, 투명 젤라틴 바디, 3D Pixar/clay
- **뼈돌이(남)**: 검정 선글라스 + 콧수염 필수, 투명 젤라틴 바디, 3D Pixar/clay
- 공통: vertical 9:16, no text/speech bubble/clutter/gore

## 핵심 설계 원칙
1. **레퍼 1개 원칙** — 복수 레퍼 → Grok이 캐릭터/요소 혼합
2. **시각적 뼈대 vs 표층** — 구도/색감/레이아웃은 레퍼에서 강하게 전이(변경 어려움), 소품/표정/의상은 프롬프트로 제어 가능
3. **API vs Web** — Grok API는 웹보다 레퍼 충실도 높음, 벗어나려면 prefix 지시 필요
4. **반자동화** — 핵심 판단(adopted_reason, 최종 레퍼 선택)은 사람이, 나머지는 에이전트

## 시리즈 구조
```
department  → 과종합편 (28컷, 0-27)
rm_1        → 재활의학과 1탄 (33컷, 0-32)
rm_2        → 재활의학과 2탄 (25컷, 스크립트만)
bone2~bone7 → 이전 영상들 (레거시)
```

## 파일 구조
```
videowork/
├── CLAUDE.md                          ← 이 파일
├── 이미지메타데이터처리.md              ← 상세 설계 문서 (연출유형 정의, 분석 템플릿 등)
├── ref_cards_department.json          ← department 28컷 레퍼카드 (공정0 완료)
├── source_csv - department.tsv        ← department 소스 인덱스 (TSV)
├── source_csv - rm_1.csv              ← rm_1 소스 인덱스 (CSV, TSV 전환 필요)
├── source_csv - rm_2.csv              ← rm_2 소스 인덱스 (스크립트만)
├── department/                        ← department 이미지 (i0.png, i1.jpg ~ i27.jpg)
├── rm_1/                              ← rm_1 이미지 (i0.jpg ~ i32.jpg)
└── rm_2/                              ← rm_2 (이미지 없음)
```

## JSON 레퍼카드 구조 (공정 0 결과물)
```json
{
  "ref_id": "{series}_{filename}_{extension}",  // 예: department_i2_jpg
  "file": "i2.jpg",
  "file_path": "videowork/department/i2.jpg",
  "series": "department",
  "cut_number": 2,
  "adopted_reason": "",
  "used_for_with_path": [],
  "연출유형": null,
  "인물": {
    "인물수": null, "캐릭터종류": null, "의상유형": null,
    "인물시점": null, "샷사이즈": null, "구도": null,
    "감정톤": null, "행위": null
  },
  "배경": { "배경유형": null, "배경지배도": null, "배경역할": null },
  "소품": { "주요소품": null, "소품지배도": null },
  "색감": { "지배색": null, "조명방향": null, "명도톤": null },
  "텍스트": { "존재여부": null, "한글포함": null, "검수필요": null },
  "특수효과": null,
  "지배요소경고": null,
  "의미태그": [],
  "범용성": null,
  "레퍼강도": null,
  "similar_group": { "구도": [], "행위": [], "연출": [] },
  "기타": null
}
```

## TSV 컬럼 (소스 인덱스)
`cut_number | script | file | ext | img_prompt | vid_prompt | path | used_refer_with_path | used_for_with_path | adopted_reason | similar_group | use_case_hint`

- **used_refer_with_path**: 이 이미지를 만들 때 레퍼로 사용한 이미지 경로
- **used_for_with_path**: 이 이미지가 다른 이미지의 레퍼로 사용된 경로 (복수 가능)
- **adopted_reason**: 왜 이 레퍼를 선택했는지 (사람이 작성)
- **similar_group**: 시각적 유사 이미지 그룹 (구도/행위/연출 3범주)
- **use_case_hint**: 사용자가 나중에 채움
- TSV 사용 이유: CSV는 한글 스크립트의 쉼표와 충돌

## ref_id 규칙
`{series}_{filename}_{extension}` — 예: `department_i2_jpg`, `rm_1_i15_jpg`

## similar_group 3범주
- **구도**: 카메라앵글/레이아웃/프레임 구성이 유사
- **행위**: 캐릭터 동작/포즈가 유사
- **연출**: 연출유형/시각효과/정보 배치 방식이 유사
- 색감유사는 불필요 (프롬프트로 제어 가능)

## 주요 패턴 (department 분석 결과)
- 패널 앵커형(3-A) 가장 빈출
- cuts 17/19/22/24: 척추 패널 구도 거의 동일
- cuts 8/26: 인트로/엔딩 near-duplicate
- cuts 18/21: 정형/신경외과 분할 near-duplicate

## 미완료 작업
1. `이미지메타데이터처리.md` 업데이트 — 행위 필드, 레퍼강도, similar_group, ref_id, TSV 컬럼 정의 등 반영
2. rm_1 이미지 분석 (33컷) → `ref_cards_rm_1.json` 생성
3. rm_1 역방향 매핑 — `used_refer_with_path` 채우기
4. similar_group / 의미태그 통제어휘 정의
5. git 초기화 (cross-device 공유용)

## 주의사항
- MD 파일 불필요하게 반복 읽지 말 것 (토큰 낭비)
- 연출유형은 고정이 아님, 추가 가능 (복잡도 고려)
- 프롬프트는 문장 단위 (2문장 합치지 말 것)
- 이미지 파일명과 TSV 파일명 일치 확인 필수 (리넘버링 이력 있음)
