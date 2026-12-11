# ResearchLens AI | v1.0.5

연구 목적 기반 논문 검색·평가, PDF 원문 근거 추출, 선택적 Excel 연구 데이터 축적을 지원하는 웹 연구 도구입니다. 별도의 AI API 없이 AI Skill과 HTML Dashboard를 JSON으로 연결합니다.

[Dashboard 실행](https://kobk09-oss.github.io/ResearchLens_AI_Submission/) · [Skill 설치 ZIP](downloads/research-lens-ai.zip) · [상세 사용 설명서](docs/user_guide.md) · [권한 및 제한사항](docs/disclosure.md)

## 실행 방법

1. 위 Dashboard 링크를 열거나 이 저장소의 `index.html`을 실행합니다. 로컬 서버는 저장소 폴더에서 `python -m http.server 8000`을 실행한 뒤 `http://localhost:8000`으로 접속합니다.
2. Skill 설치 ZIP을 지원하는 AI 플랫폼에 업로드하고 새 채팅에서 ResearchLens AI Skill을 선택합니다.
3. Dashboard에서 키워드, 연구 목적, 검색 조건을 설정하고 생성된 요청문을 AI 채팅에 전달합니다. Local JSON을 기본 실습 경로로 권장합니다.
4. AI가 생성한 Search JSON을 Dashboard에 불러와 논문 평가와 기술 비교를 확인합니다.
5. 직접 확보한 PDF/SI를 분석 요청문과 함께 AI에 첨부하고 Analysis JSON을 불러옵니다.
6. 필요한 근거를 선택하고 메모를 입력하여 Excel을 저장합니다.

## 필요한 것

- 패키지: [requirements.txt](requirements.txt). 별도 Python 패키지 설치 불필요. 인터넷 연결 및 최신 브라우저 필요.
- AI: 웹 검색 및 파일 분석/생성을 지원하는 AI 환경. Skill 지원 여부는 계정별로 다릅니다.
- API 키: 별도 AI API 키 불필요. Google Drive는 선택 사항이며 기존 AI 연결 앱과 Dashboard OAuth 읽기 인증을 사용합니다. 공개 OAuth Client ID는 설정되어 있으나 테스트 사용자 제한이 있을 수 있습니다. 인증 실패 시 Local JSON을 사용하세요.
- 원문: 사용 권한이 있는 PDF/SI를 직접 확보합니다. 구독 PDF와 개인 인증 정보는 공개 저장소에 포함하지 않습니다.

## 시험해 보기

| 입력 (`examples/`) | 기대 결과 |
|---|---|
| [phase1_search.txt](examples/phase1_search.txt) | 실제 문헌 DOI, 관련성 평가, 기술 비교용 Search JSON |
| [phase2_analysis.txt](examples/phase2_analysis.txt) + [예제 논문 DOI](examples/README.md)에서 직접 확보한 PDF | 원문 위치 및 근거 유형을 포함한 Analysis JSON |
| [phase3_checklist.md](examples/phase3_checklist.md) + Phase 2 결과 | 선택 근거 및 메모가 포함된 Excel, 기존 파일 누적 확인 |

### 실습 순서

1. **Phase 1:** `examples/phase1_search.txt`의 키워드와 연구 목적을 입력하고 Full Process, MDPI 제외, 5편, Local JSON을 선택합니다. 요청문을 AI 채팅에 전달하고 결과 JSON을 Dashboard에 불러와 순위, DOI, 평가 근거 및 기술 비교를 확인합니다.
2. **Phase 2:** [예제 논문 DOI](examples/README.md)에서 사용 권한이 있는 두 PDF를 확보합니다. Phase 1 없이도 시작할 수 있습니다. `examples/phase2_analysis.txt`의 분석 요청을 사용하고 생성된 요청문과 PDF를 AI 채팅에 전달합니다. Analysis JSON을 불러와 반응식, 운전 조건, 회수율, 누락 데이터 및 원문 위치를 확인합니다.
3. **Phase 3:** 필요한 근거를 선택하고 `examples/phase3_checklist.md`를 참고해 연구자 메모를 입력합니다. Excel을 다운로드하고 Literature Library 및 Research Evidence 시트를 확인합니다. 기존 Excel을 다시 불러와 추가 근거 누적 및 중복 처리를 시험합니다.

위 예시는 재현용 입력이며 검증된 논문 데이터나 실행 결과를 가장하지 않습니다. 실제 결과는 AI 환경과 원문 접근 범위에 따라 달라집니다. 상세 실습은 [사용 설명서](docs/user_guide.md)의 8절을 참고하세요.

## 수업 키워드

- Dispersion: 여러 출판사와 논문에 분산된 연구 근거를 구조화하여 통합합니다.
- Democratization: 별도 AI API 키나 코딩 없이 웹 Dashboard에서 검색 옵션과 결과를 확인합니다.
- Automation: 요청 생성, AI 검색·분석, JSON 전달, Excel 축적을 지원하며 외부 저장 승인과 최종 근거 선택은 연구자가 수행합니다.

---

작성자: 2025020511 고보경

이 저장소는 교수님 템플릿 기반 제출본입니다. OAuth Client ID와 승인된 JavaScript Origin은 기존 설정을 유지합니다.

[개인정보처리방침](https://kobk09-oss.github.io/ResearchLens_AI_Submission/privacy.html)
