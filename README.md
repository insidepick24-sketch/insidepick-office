# 인사이드픽 협업 오피스

뮤대리(Muse·기획) · 피클이(제작) · 차차(최종 승인)가 같은 오피스를 실시간으로 보는 페이지입니다.

화면은 세 탭으로 나뉩니다.
- `🏢 오피스 평면도` — 대표실·기획분석실·제작 스튜디오·업로드·성과 라운지에 실시간 건수와 최근 작업 말풍선을 표시(대표실을 누르면 승인대기 목록으로 이동)
- `💬 사내 채팅방` — 협업 메모를 메신저 형태로. 보내는 사람은 `차차`/`피클이`/`뮤대리` 중 선택(기본 차차), 저장되는 author 값은 기존과 같은 `CY2`/`피클`/`뮤즈`
- `📋 작업 보드` — 상태별 작업 카드, 승인, 업로드 결과·성과 메모 기록

- 협업 오피스: https://insidepick24-sketch.github.io/insidepick-office/
- 공유 DB(Firebase Realtime Database): `https://insidepick-office-default-rtdb.asia-southeast1.firebasedatabase.app`
- 뮤즈 연동 가이드(복사용): [muse-prompt.txt](./muse-prompt.txt)

## 구성
- `index.html` — 단일 파일 협업 오피스. Firebase REST(`/studio.json`)로 읽고, 상태 변경·승인·메모·새 작업을 바로 씁니다.
- `muse-prompt.txt` — 뮤즈에게 그대로 붙여 넣을 연동 프롬프트(DB 주소, 데이터 구조, 읽기/쓰기 예시).

## 데이터
`/studio/tasks/<id>` — id, title, platform, topic, hook_3s, script, status, upload_result, performance_memo, updated_by, updated_at
`/studio/memos/<id>` — author(`CY2` / `피클` / `뮤즈`), message, created_at

상태 흐름: 기획중(뮤즈) → 승인대기(CY2) → 제작중(피클) → 업로드준비완료 → 업로드완료

개인정보·비밀번호·API 키는 저장하지 않습니다. 작업·주제·대본·상태·업로드 결과·성과 메모만 넣습니다.
