# Release Notes

버전 규칙: **CalVer (YYYY.MM.DD)** — 예: `v2025.10.01`  
PR/커밋 번호는 그냥 평문으로 쓰면 자동 링크됩니다. 예) `#58`, `3f2a1b7`

## 📅 버전 히스토리 (개요표)
| 버전 | 날짜 | 핵심 변경 | PR |
|---|---|---|---|
| v2025.10.01 | 2025-10-01 | 템플릿 도입, 로컬 테스트 표준화, 배포 설정 정리, README 확장, 리소스 동기화 | #<PR_NUMBER> |

> 이전 이력은 필요한 시점에 추가해주세요. (예: 초기 공개, 구조 개편 등)

---

## v2025.10.01 (2025-10-01)
### Added
- `.github` 템플릿 추가  
  - Issue: `bug_report.yml`, `feature_request.yml`, `task.yml`  
  - PR: `pull_request_template.md`  
  - `config.yml`(blank issue 비활성화, Discussions 링크)

- `local_test/README.md` 추가  
  - CSV/JSON 산출물 **미추적 정책** 명시

### Changed
- `requirements.txt`에 `beautifulsoup4` 추가
- Render 전용 문서 정리 (`render.yaml` 불필요로 제거)
- `README.md` 업데이트  
  - 최신 파일 구조/빠른 실행/파일 정책  
  - `v2025.10.01` 변경사항 섹션 추가
- `res/urls.txt` 카테고리 기준으로 재정렬/동기화

### Notes
- 헬스 로직은 **긍정/중립/부정 키워드 기반 3단계 분류** 방향으로 고도화 진행 중  
  (도메인별 텍스트 길이 오버라이드로 False Positive 최소화)


### v2025.09.30 - 프로젝트 구조 정리
- **res 디렉토리 도입**: 설정 파일을 `res/`로 이동하여 체계적 관리
- **Firebase Functions 제거**: 미사용 디렉토리 완전 삭제
- **politeping 제거**: Render 배포에서 사용하지 않는 디렉토리 제거
- **CSV 경로 표준화**: 결과 파일은 `local_test/csv/`, 샘플은 `local_test/samples/`
- **문서 개선**: 프로젝트 구조 및 리소스 파일 위치 명시

### v2025.9.29 - 지능형 3단계 건강 상태 시스템
- **3단계 상태 도입**: Healthy/Degraded/Unhealthy로 세분화
- **중립 키워드 시스템**: 계획된 유지보수/업데이트 정보 구분
- **메타 태그 지원**: description, og:title/description을 제목 대안으로 인정
- **도메인별 설정**: `min_text_length_overrides`로 사이트별 맞춤 임계값
- **False Positive 대폭 감소**: 정부사이트 특성 반영한 판정 로직
- **향상된 리포팅**: 3단계 상태별 통계 및 상세 분석 결과

---

## 새 버전 추가 템플릿
아래 블록을 복사해 새 섹션 최상단에 붙여넣고, 개요표에도 행을 추가하세요.

```markdown
## vYYYY.MM.DD (YYYY-MM-DD)
### Added
- 

### Changed
- 

### Fixed
- 

### Notes
- 

### References
- PR: #<PR_NUMBER>
- 주요 커밋: <SHORT_SHA_1>, <SHORT_SHA_2>
````

## 운영 팁

* 릴리스 절차(선택):

  1. PR 병합 → `git tag vYYYY.MM.DD` → `git push --tags`
  2. GitHub Releases에서 태그를 사용해 릴리스 노트 간단 요약
  3. 이 페이지([[Release-Notes]])에 상세 이력 추가
* 커밋/PR 자동 링크: `#123`, `3f2a1b7` 형식을 **백틱 없이** 본문에 기입

```