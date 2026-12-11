# ResearchLens AI | v1.0.5

ResearchLens AI는 연구 목적 기반의 논문 검색 및 평가, PDF 원문 기반의 상세 연구 데이터 추출, 선택적 Excel 연구 데이터베이스 구축을 지원하는 웹 기반 연구 도구입니다.

별도의 AI API 키 없이 AI Skill, HTML Dashboard 및 Google Drive Connector를 JSON 기반으로 연결하여 반복적인 문헌 조사와 연구 데이터 정리 작업을 지원합니다.

## [ResearchLens AI Dashboard 실행](https://kobk09-oss.github.io/ResearchLens_AI_Submission/)

- [Skill 설치 ZIP 다운로드](downloads/research-lens-ai.zip)
- [상세 사용 설명서](docs/user_guide.md)
- [권한 및 제한사항](docs/disclosure.md)
- [개인정보처리방침](https://kobk09-oss.github.io/ResearchLens_AI_Submission/privacy.html)

## 실행 방법

### 1. Dashboard 실행 및 Skill 설치

1. 위의 ResearchLens AI Dashboard 실행 링크를 클릭합니다.
2. Skill 설치 ZIP 파일을 다운로드합니다.
3. Skill 설치를 지원하는 AI 플랫폼에 ZIP 파일을 업로드합니다.
4. 새로운 AI 채팅에서 ResearchLens AI Skill을 사용할 수 있는 상태인지 확인합니다.

Dashboard는 별도의 프로그램 설치 없이 웹 브라우저에서 실행할 수 있습니다.

로컬 환경에서 실행하려면 저장소를 다운로드한 후 `index.html`을 실행하거나, 저장소 폴더에서 다음 명령어를 실행합니다.

    python -m http.server 8000

이후 웹 브라우저에서 `http://localhost:8000`으로 접속합니다.

### 2. Google Drive Plugin 연결 (선택 사항)

ResearchLens AI는 Local JSON과 Google Drive 두 가지 저장 방식을 지원합니다.

Google Drive를 사용하려면 ChatGPT의 Google Drive Plugin 연결과 Dashboard의 Google OAuth 인증을 각각 진행해야 합니다.

#### 2-1. ChatGPT에서 Google Drive Plugin 연결

1. ChatGPT에 로그인합니다.
2. Settings(설정) → Plugins(플러그인)으로 이동합니다.
3. Google Drive를 검색합니다.
4. Connect(연결)를 선택합니다.
5. 본인의 Google 계정으로 로그인합니다.
6. 필요한 접근 권한을 확인하고 승인합니다.
7. ResearchLens AI를 실행할 채팅에서 Google Drive Plugin을 사용할 수 있는지 확인합니다.

#### 2-2. Google Drive 저장 폴더 설정

1. 본인의 Google Drive에 연구 결과를 저장할 폴더를 생성합니다.
   - 예: `ResearchLens_AI_Results`
2. 생성한 폴더의 링크를 복사합니다.
3. Dashboard의 Storage Mode에서 Google Drive를 선택합니다.
4. Destination Folder에 복사한 폴더 링크를 입력합니다.
5. AI가 제시하는 저장 위치와 파일명을 확인합니다.
6. 사용자가 파일 저장을 승인하면 AI가 해당 폴더에 새로운 JSON 파일을 저장합니다.

Google Drive 폴더를 외부에 공개하거나 다른 사용자에게 공유할 필요는 없습니다.

#### 2-3. Dashboard에서 Google Drive 연결

1. ResearchLens AI Dashboard를 실행합니다.
2. Google Drive 연결 버튼을 클릭합니다.
3. 연구 결과를 저장한 Google 계정으로 로그인합니다.
4. Google Drive 읽기 권한을 확인하고 승인합니다.
5. 저장된 Search JSON 또는 Analysis JSON을 선택하여 불러옵니다.

#### 2-4. Connector의 역할 및 접근 권한

| 구분 | ChatGPT Google Drive Plugin | Dashboard Google OAuth |
|---|---|---|
| 주요 역할 | 연구 결과 JSON 저장 | 저장된 JSON 불러오기 |
| 연결 위치 | ChatGPT Settings → Plugins | ResearchLens AI Dashboard |
| 접근 권한 | Plugin이 지원하는 권한 범위 | 읽기 전용 |
| 사용자 승인 | 파일 저장 전 명시적 승인 | Google 계정 연결 및 권한 승인 |
| 필수 여부 | 선택 사항 | 선택 사항 |

Dashboard는 Google Drive 읽기 전용 권한(`drive.readonly`)을 사용하며 Google Drive의 파일을 수정하거나 삭제하지 않습니다.

Google OAuth 앱은 프로덕션 단계로 게시되어 있으나, Google의 공식 검증 전에는 인증 경고 및 사용자 수 제한이 적용될 수 있습니다.

Google Drive Plugin의 사용 가능 여부와 파일 쓰기 지원 여부는 사용자의 계정 및 연결 환경에 따라 달라질 수 있습니다.

Google Drive 연결이 불가능한 경우 Local JSON을 선택하면 동일한 연구 Workflow를 수행할 수 있습니다.

### 3. Phase 1 — Objective-driven Literature Discovery

연구 목적에 적합한 논문을 검색하고 관련성 및 기술적 활용 가능성을 평가하는 단계입니다.

1. Research Keywords를 입력합니다.
2. Research Objective를 입력합니다.
3. Search Mode를 선택합니다.
4. 제외할 출판사와 검색할 논문 수를 설정합니다.
5. Storage Mode를 선택합니다.
6. Dashboard에서 생성된 요청문을 복사하여 AI 채팅에 전달합니다.
7. AI가 생성한 Search JSON을 Dashboard에 불러옵니다.
8. 검색된 논문의 순위, DOI, 평가 근거 및 기술 비교 결과를 확인합니다.

검색 조건은 연구 목적에 따라 수정할 수 있으며, 특정 연구 분야에 한정되지 않습니다.

### 4. Phase 2 — Objective-driven Evidence Extraction

선택한 논문의 PDF 원문에서 연구 목적에 필요한 상세 기술 정보를 추출하는 단계입니다.

1. Phase 1에서 분석할 논문을 선택합니다.
2. DOI 또는 출판사 페이지를 통해 PDF 및 Supplementary Information을 직접 확보합니다.
3. 필요한 경우 Additional Analysis Request를 입력합니다.
4. Dashboard에서 생성된 분석 요청문을 복사합니다.
5. AI 채팅에 분석 요청문과 PDF/SI를 함께 전달합니다.
6. AI가 생성한 Analysis JSON을 Dashboard에 불러옵니다.
7. 추출된 연구 데이터, 원문 위치, 근거 유형 및 누락 정보를 확인합니다.

Phase 1을 수행하지 않고 이미 확보한 논문을 대상으로 Phase 2부터 독립적으로 실행할 수도 있습니다.

논문 원문은 저작권 및 기관별 접근 권한을 고려하여 사용자가 직접 확보하며, Dashboard는 출판사 로그인 정보나 개인 인증 정보를 수집하지 않습니다.

### 5. Phase 3 — Selective Research Evidence Library

분석된 연구 데이터 중 실제 연구에 활용할 정보를 선택하고 Excel 데이터베이스로 축적하는 단계입니다.

1. Phase 2에서 분석한 연구 데이터를 확인합니다.
2. 연구에 필요한 근거를 선택합니다.
3. 필요한 경우 Researcher Note를 입력합니다.
4. 새로운 Excel 파일을 생성하거나 기존 Excel 파일을 불러옵니다.
5. 선택한 연구 데이터를 Excel에 저장합니다.

Excel은 다음 두 개의 Worksheet로 구성됩니다.

| Worksheet | 주요 내용 |
|---|---|
| Literature Library | 논문 제목, DOI 등 문헌 정보 |
| Research Evidence | 선택한 연구 데이터, 원문 근거, 연구자 메모 |

기존 Excel 파일을 불러와 새로운 연구 데이터를 누적할 수 있으며, 중복 문헌과 근거를 확인하여 반복 저장을 방지하도록 구성되어 있습니다.

## 필요한 것

- 패키지: `requirements.txt` 참고. 별도의 Python 패키지 설치는 필요하지 않습니다.
- 실행 환경: 인터넷 연결 및 최신 웹 브라우저.
- AI 환경: 웹 검색, PDF 분석 및 JSON 파일 생성을 지원하는 AI 플랫폼.
- AI Skill: ResearchLens AI Skill ZIP 파일.
- API 키: 별도의 AI API 키 발급 및 입력이 필요하지 않습니다.
- Google Drive: 선택 사항. ChatGPT Google Drive Plugin 및 Dashboard Google OAuth 연결이 필요합니다.
- 논문 원문: 사용 권한이 있는 PDF 및 Supplementary Information을 직접 확보해야 합니다.

Google Drive를 사용하지 않는 경우 Local JSON 방식으로 모든 Phase를 실행할 수 있습니다.

공개 저장소에는 개인 인증 정보, API Secret 및 구독 논문 PDF를 포함하지 않습니다.

## 시험해 보기

| 입력 (`examples/`) | 기대 결과 |
|---|---|
| [phase1_search.txt](examples/phase1_search.txt) | 논문 DOI, 관련성 평가, 기술 비교 정보가 포함된 Search JSON |
| [phase2_analysis.txt](examples/phase2_analysis.txt) | PDF 원문 기반 연구 데이터 및 원문 위치가 포함된 Analysis JSON |
| [README.md](examples/README.md) | Phase 2 비교 분석용 논문 2편의 DOI 및 원문 확보 안내 |
| [phase3_checklist.md](examples/phase3_checklist.md) | 선택한 연구 데이터 및 연구자 메모가 포함된 Excel 데이터베이스 |

### Test 1. Phase 1 — 논문 검색 및 비교

다음 조건을 Dashboard에 입력합니다.

| 항목 | 입력값 |
|---|---|
| Research Keywords | LFP battery hydrometallurgical recycling |
| Research Objective | Identify hydrometallurgical recycling processes for spent LFP batteries, focusing on reaction equations, reagents, operating conditions, solid-to-liquid ratios, and lithium and iron recovery yields for process simulation. |
| Search Mode | Full Process |
| Excluded Publishers | MDPI |
| Number of Papers | 5 |
| Storage Mode | Local JSON 또는 Google Drive |

실행 절차:

1. Dashboard에 위 검색 조건을 입력합니다.
2. 생성된 요청문을 복사하여 AI 채팅에 전달합니다.
3. AI가 생성한 Search JSON을 저장합니다.
4. Dashboard에서 Search JSON을 불러옵니다.
5. 검색된 논문의 순위, DOI, 평가 근거 및 기술 비교 정보를 확인합니다.

기대 결과:

- 연구 목적에 부합하는 논문 검색
- 논문별 관련성 및 기술적 활용 가능성 평가
- DOI 및 출처 확인
- 논문 간 기술 비교
- Phase 2 분석 대상 논문 선택

### Test 2. Phase 2 — PDF 기반 상세 연구 데이터 추출

다음 두 편의 논문을 비교 분석용 예제로 사용할 수 있습니다.

#### Paper 1

Study on metal recovery process and kinetics of oxidative leaching from spent LiFePO4 Li-batteries

DOI: https://doi.org/10.1016/j.cjche.2023.12.022

#### Paper 2

A closed-loop coupling process of leaching and solvent extraction for Li2CO3 and FePO4 recovery from spent LiFePO4

DOI: https://doi.org/10.1016/j.susmat.2024.e00827

저작권 및 출판사 접근 권한을 고려하여 PDF 파일은 공개 저장소에 포함하지 않았습니다. 위 DOI를 통해 사용 권한이 있는 원문을 직접 확보합니다.

Additional Analysis Request에 다음 내용을 입력합니다.

> Extract detailed reaction equations and operating conditions for each unit operation, including reagent concentration, temperature, pressure, reaction time, solid-to-liquid ratio, and recovery yield. Distinguish experimentally reported values from calculated or assumed values. Identify missing parameters required for process simulation and provide the exact source location for each extracted value.

실행 절차:

1. 예제 논문의 PDF를 직접 확보합니다.
2. Phase 2에서 분석할 논문과 연구 목적을 설정합니다.
3. Additional Analysis Request를 입력합니다.
4. 생성된 분석 요청문과 PDF를 AI 채팅에 전달합니다.
5. AI가 생성한 Analysis JSON을 저장합니다.
6. Dashboard에서 Analysis JSON을 불러옵니다.

기대 결과:

- 공정별 화학반응식 추출
- 반응물 및 시약 정보 추출
- 온도, 압력, 반응 시간 등 운전 조건 정리
- Solid-to-Liquid Ratio 및 회수율 정리
- 실험 보고값, 계산값 및 가정값 구분
- 페이지, Section, Table 및 Figure 등 원문 근거 확인
- 공정 모델링에 필요한 누락 데이터 확인

논문에 보고되지 않은 정보는 임의로 생성하지 않고 누락 정보 또는 추가 검증 대상으로 표시합니다.

### Test 3. Phase 3 — Excel 연구 데이터베이스 구축

Phase 2에서 생성한 Analysis JSON을 사용합니다.

Researcher Note 입력 예시:

> Selected as reference data for Aspen Plus process modeling. Reaction stoichiometry and electrolyte speciation require further validation.

실행 절차:

1. Phase 2에서 추출한 연구 데이터를 확인합니다.
2. 실제 연구에 활용할 데이터를 선택합니다.
3. Researcher Note를 입력합니다.
4. 새로운 Excel 파일을 생성합니다.
5. Literature Library 및 Research Evidence Worksheet를 확인합니다.
6. 기존 Excel 파일을 다시 불러와 추가 데이터를 누적합니다.
7. 동일한 문헌 및 연구 근거에 대한 중복 처리를 확인합니다.

기대 결과:

- 선택한 연구 데이터의 Excel 저장
- 논문 정보와 상세 연구 근거의 연결
- 연구자 메모 저장
- 기존 연구 데이터베이스에 새로운 데이터 누적
- 중복 문헌 및 연구 근거 관리

위 예제는 사용자가 직접 기능을 시험하기 위한 재현용 입력입니다. 실제 검색 및 분석 결과는 AI 실행 환경과 원문 접근 범위에 따라 달라질 수 있습니다.

보다 상세한 사용 방법은 [사용 설명서](docs/user_guide.md)의 8절을 참고합니다.

## 수업 키워드

- **Dispersion:** 여러 출판사와 논문에 분산된 연구 정보를 구조화된 JSON 및 Excel 데이터로 통합하여 활용할 수 있도록 합니다.

- **Democratization:** 별도의 AI API 키나 프로그래밍 지식 없이 웹 Dashboard에서 연구 목적, 검색 조건 및 분석 요청을 설정하고 결과를 확인할 수 있도록 합니다.

- **Automation:** 논문 검색 요청 생성, AI 기반 문헌 평가, PDF 근거 추출, JSON 기반 데이터 전달 및 Excel 연구 데이터 축적을 지원합니다. 외부 저장 승인, 원문 확보 및 최종 연구 근거 선택은 연구자가 수행하는 Human-in-the-loop 구조를 적용합니다.

---

작성자: 2025020511 고보경
[개인정보처리방침](https://kobk09-oss.github.io/ResearchLens_AI_Submission/privacy.html)
