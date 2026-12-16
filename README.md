# 인사이드픽 협업 오피스

뮤즈(기획) · 피클(제작) · CY2(최종 승인)가 같은 작업 보드를 실시간으로 보는 페이지입니다.

- 협업 오피스: https://insidepick24-sketch.github.io/insidepick-office/
- 공유 DB(Firebase Realtime Database): `https://insidepick-office-default-rtdb.asia-southeast1.firebasedatabase.app`
- 뮤즈 연동 가이드(복사용): [muse-prompt.txt](./muse-prompt.txt)

## 구성
- `index.html` — 단일 파일 협업 오피스. Firebase REST(`/studio.json`)로 읽고, 상태 변경·승인·메모·새 작업을 바로 씁니다.
- `muse-prompt.txt` — 뮤즈에게 그대로 붙여 넣을 연동 프롬프트(DB 주소, 데이터 구조, 읽기/쓰기 예시).

## 데이터
`/studio/tasks/<id>` — id, title, platform, topic, hook_3s, script, status, upload_result, performance_memo, updated_by, updated_at
`/studio/memos/<id>` — author, message, created_at

상태 흐름: 기획중(뮤즈) → 승인대기(CY2) → 제작중(피클) → 업로드준비완료 → 업로드완료

개인정보·비밀번호·API 키는 저장하지 않습니다. 작업·주제·대본·상태·업로드 결과·성과 메모만 넣습니다.
