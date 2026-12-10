# _site

Play 스토어 등록정보의 '개발자 웹사이트'로 쓸 정적 사이트. AdMob 앱 인증용 `app-ads.txt`를 도메인 루트에 두는 것이 목적이다. GitHub Pages 사용자 사이트(`<계정>.github.io` 저장소)에 이 디렉토리 내용을 그대로 올린다.

- `index.html`: 앱 목록, 앱별 개인정보처리방침(Notion) 링크, 공개 문의 이메일
- `app-ads.txt`: AdMob 계정을 만든 뒤 게시자 ID로 추가한다. AdMob 콘솔의 '앱 → app-ads.txt' 화면에 나오는 한 줄을 그대로 쓴다.
  ```
  google.com, pub-0000000000000000, DIRECT, f08c47fec0942fa0
  ```
- 새 앱을 내면 `index.html` 목록에 한 줄 추가한다.

## 연결 순서
1. 사이트 게시 → `https://<계정>.github.io/app-ads.txt`가 열리는지 확인
2. Play Console 각 앱의 스토어 설정 → 연락처 세부정보 → 웹사이트에 `https://<계정>.github.io` 입력
3. AdMob 앱 설정 → 앱 인증에서 확인 요청 (크롤링 최대 24시간)
