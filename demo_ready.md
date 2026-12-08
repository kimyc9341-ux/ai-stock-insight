# 🎯 데모데이 발표 3중 안전망 & 준비 완료 카드 (`demo_ready.md`)

- **공개 주소**: `https://kimyc9341-ux.github.io/ai-stock-insight/` (GitHub Pages)
- **백엔드 API**: `https://ai-stock-insight-6e94.onrender.com` (Render FastAPI)
- **A2A 공개 명함**: `.well-known/agent-card.json` (비밀값 0건)

---

## 1. 비상 로컬 실행 명령 (인터넷/서버 흔들릴 때 10초 백업)
```bash
python -m http.server 8000
```
브라우저에서 `http://localhost:8000/index.html` 접속 (백엔드까지 띄우려면 `uvicorn api_server:app --port 8000`).

---

## 2. 오후 3분 발표 시연 동선 (클릭 3단계)
1. **홈 화면**: 검색창 아래 **`삼성전자`** 원클릭 예시 버튼 클릭 → 실시간 시세·재무·뉴스·AI 3단 리포트 확인
2. **계좌 응급실**: 상단 **`🚨 내 계좌 진단`** 클릭 → 손실 종목 물타기 후 예상 평단가 계산 시연
3. **보안통제실**: 관리자 메뉴 **`🛡️ 보안통제실`** → 시스템 자가 점검 & 감사 로그 확인

---

## 3. A2A 공방전 요약 (발표용 2줄)
- **1~2라운드**: 투자자 검증단 3인방(주린이·트레이더·보안 감사관)이 적발한 **빈 입력 무반응, 예시 버튼 부재, 하단 고지 누락**을 최소 범위로 방어해 통과(`COMPLETED`)했습니다.
- **독립 교차 검증**: 별도 상위 모델 감사관이 찾아낸 **Render 콜드스타트 16초 vs 45초 타임아웃 불일치**까지 즉시 해결했습니다.

---

## 4. 관객이 꼭 눌러 봤으면 하는 버튼 1개
- 검색창 바로 아래 **`삼성전자`** 원클릭 체험 버튼 *(또는 **`🚨 내 계좌 진단`**)*

---

## 5. 발표 전 최종 체크리스트
- [ ] 수정된 `index.html` · `.well-known/agent-card.json` GitHub `main` 푸시 완료
- [ ] 발표 5분 전 `https://ai-stock-insight-6e94.onrender.com/health` 미리 열어 Render 서버 깨우기
- [ ] 캡처 3장(① 첫 화면 ② 대표 실행 결과 ③ 수정 전후 화면) 확보
