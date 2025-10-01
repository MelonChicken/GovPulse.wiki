# GovPulse

정부 웹사이트 가용성과 품질을 모니터링하는 FastAPI 기반 프로젝트입니다.  
👉 [[Release-Notes]] (버전 기록)

## 주요 기능
- 정부/공공 사이트 헬스 모니터링 (HTTP 상태, 콘텐츠 키워드, 페이지 품질)
- 키워드 기반 Healthy/Degraded/Unhealthy 분류
- 로컬 테스트 & 결과 CSV 산출
- 이슈/PR 템플릿으로 표준화된 협업 워크플로

## 빠른 시작
```bash
# 1) 클론
git clone https://github.com/MelonChicken/GovPulse.git
cd GovPulse

# 2) 의존성 설치 (Python 3.11+ 권장)
pip install -r requirements.txt

# 3) 서버 실행 (로컬)
uvicorn main:app --host 0.0.0.0 --port 8000 --reload

# 4) 오프라인 헬스체크 실행 (CSV 산출)
python healthcheck.py

# 5) 테스트
pytest
````

## 디렉터리 구조 (요약)

```
.github/                 # 이슈/PR 템플릿
local_test/
  ├─ README.md
  ├─ samples/            # 샘플 입력
  └─ csv/                # 결과물 (git 미추적, .gitkeep 포함)
res/
  ├─ urls.txt            # 모니터링 타깃 목록(카테고리별)
  └─ keywords.json       # 키워드/임계치 설정
tests/
main.py                  # FastAPI 엔트리
healthcheck.py           # 오프라인 헬스체크 스크립트
requirements.txt
README.md
```

## 헬스 판정 로직 (개요)

* **Healthy (🟢)**: 200 응답 + 부정 키워드 없음 + (복구/정상 키워드 감지 시 가점)
* **Degraded (🟡)**: 200 응답 + 공지/예정 등 중립 키워드 감지
* **Unhealthy (🔴)**: 200 이외 상태 or 장애/오류 키워드 or 중대한 페이지 품질 이슈
* 도메인 특성에 따른 **텍스트 길이 임계치 오버라이드** 지원 (예: 간결한 랜딩 페이지)

키워드/임계치 등은 `res/keywords.json`에서 관리합니다.

## 산출물 & 파일 정책

* `local_test/csv/` 하위 결과물은 **git 미추적**
* 템플릿/문서는 커밋하여 워크플로를 표준화

## 기여 가이드

1. 이슈 생성 → 템플릿에 맞춰 정보 기입
2. 브랜치 생성 후 작업 → PR 템플릿으로 제출
3. 로컬 실행/테스트/CSV 산출 확인
4. [[Release-Notes]]에 변경 요약 추가 (선택)


## 📄 라이선스 및 이용 정책

### 소스코드 라이선스 (MIT)
본 저장소의 **소스코드**는 [MIT License](LICENSE)로 배포됩니다.
상업적 사용을 포함한 광범위한 사용이 허용됩니다.

### 호스티드 서비스 약관
배포된 서비스 (https://govpulse.onrender.com) 이용 시 다음 문서가 적용됩니다:
- **[legal/NOTICE](legal/NOTICE)** - 법적 고지
- **[legal/SERVICE_TERMS.md](legal/SERVICE_TERMS.md)** - 서비스 이용약관
- **[legal/AUP.md](legal/AUP.md)** - 허용/금지 사용 정책 (Acceptable Use Policy)

이 약관은 **호스티드 서비스 이용에만 적용**되며, 오픈소스 라이선스(MIT)는 변경하지 않습니다.

### 운영 원칙
본 서비스는 공공 웹페이지(.go.kr)의 공개 엔드포인트에 대해 HEAD/경량 GET 요청으로 현재 응답 상태를 표시합니다.

**준수 사항**:
- 인증이 필요한 페이지·비공개 영역은 점검하지 않음
- 페이지 본문/개인정보를 저장하지 않음
- robots.txt 완전 준수
- 기관/운영자의 모니터링 제외 요청 즉시 반영

**문의 및 제외 요청**:
- Email: m.l02n23@gmail.com
- Issue: https://github.com/MelonChicken/GovPulse/issues

자세한 내용은 [`legal/`](legal/) 디렉토리의 문서를 참조하세요.

## 링크

* Repo: [https://github.com/MelonChicken/GovPulse](https://github.com/MelonChicken/GovPulse)
* Issues: [https://github.com/MelonChicken/GovPulse/issues](https://github.com/MelonChicken/GovPulse/issues)