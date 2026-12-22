# Inference Korea Meetup 2027 — GitHub Pages & 이벤터스 패키지

- **주제:** 인퍼런스와 오픈소스 커뮤니티의 성장
- **일시:** 2027년 1월 23일 (토) 15:00 ~ 18:15 (14:40 ~ 15:00 사전 입장 및 디스코드 그룹 소개)
- **신청 기간:** 2026년 12월 23일 (수) ~ 2027년 1월 10일 (일)
- **장소:** 래블업 주식회사 8층 (서울특별시 강남구 선릉로 577, 선정릉역 4번 출구 근처)
- **모집 인원:** 약 40명
- **Discord:** https://discord.gg/Hmn392P7Ks
- **공식 해시태그:** `#인퍼런스코리아` `#InferenceKorea`
- 참고 구조: [Langcon2026 이벤터스](https://event-us.kr/langcon/event/121081) 및 [Langcon2026 GitHub Pages](https://songys.github.io/2026Langcon/) (스탭 섹션 제외)

---

## 폴더 구성

```text
meetup/
├── index.html               # GitHub Pages 메인 (포스터, 행사 소개, 행사 정보, 장소 후원)
├── schedule.html            # 발표 안내 (오프닝 + 6개 세션 타임테이블, 스탭 섹션 제외)
├── history.html             # 이전 모임 (10/27 MLxcel 밋업, 11/21 모델 경량화 세미나, 10주 스터디)
├── faq.html                 # 자주하는 질문
├── styles.css               # 공통 다크 테마 스타일시트
├── images/
│   ├── poster.png           # 이벤터스 커버·SNS 공유용 하늘 배경 PNG 포스터 (1600×900)
│   ├── poster.svg           # 다크 테마 SVG 예비 시안
│   └── speakers/            # 연사별 프로필 사진 (7명)
└── eventus/
    ├── eventus_setup.md     # 이벤터스 개설 폼 입력 체크리스트
    ├── eventus_detail.html  # 이벤터스 상세 소개 에디터용 HTML
    └── preview.html         # 이벤터스 상세 소개 브라우저 미리보기 + 복사 버튼
```

---

## 남은 업데이트 항목 체크리스트

1. **발표 주제 확정 완료** (`schedule.html`, `eventus/eventus_detail.html`, `eventus/preview.html`)
   - [x] 15:30 - 16:00 이진원 (하이퍼엑셀 CTO) — Inference 시대의 AI 반도체
   - [x] 17:45 - 18:15 조원익 (삼성전자 AI센터 책임연구원(Staff Engineer)) — 언어 모델은 정말 글자를 '보고 들을' 수 있을까? 어떻게? (가제)
2. **이벤터스 모집 설정** (`index.html`, `eventus/eventus_setup.md`)
   - [x] 신청 기간 확정 (`2026.12.23(수) ~ 2027.01.10(일)`)
   - [ ] 참가비 확정
   - [ ] 이벤터스 행사 개설 후 `https://event-us.kr/langcon/event/EVENT_ID`를 실제 URL로 교체
3. **GitHub Pages 배포 및 상호 링크 연결**
   - [x] GitHub Pages 배포 (`https://songys.github.io/2027InferenceKorea/`) 및 `og:image` 절대 경로 반영

---

## 로컬 미리보기 & GitHub Pages 배포 방법

### 1) 로컬에서 바로 확인
```bash
cd meetup
python3 -m http.server 8000
```
- GitHub Pages 미리보기: `http://localhost:8000/`
- 이벤터스 상세 소개 미리보기: `http://localhost:8000/eventus/preview.html`

### 2) GitHub Pages 배포 (신규 레포지토리 기준)
1. GitHub에서 새 레포지토리 생성 (예: `2027InferenceKorea` 또는 `InferenceKoreaMeetup`)
2. `meetup/` 폴더 안의 웹 파일(`index.html`, `schedule.html`, `history.html`, `faq.html`, `styles.css`, `images/`)을 해당 레포지토리 루트에 push
3. GitHub 레포지토리 **Settings → Pages → Branch: `main` / `/ (root)`** 선택 후 저장
4. `https://songys.github.io/<레포지토리명>/` 접속 확인
