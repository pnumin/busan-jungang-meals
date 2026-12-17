# 부산중앙고등학교 급식표

[급식 웹앱 열기](https://pnumin.github.io/busan-jungang-meals/)

날짜를 선택하면 부산중앙고등학교의 급식 메뉴와 열량을 조회하고, 나이스 식단에 표시된 알레르기 번호를 식재료 이름으로 보여줍니다.

- 학교 코드는 부산광역시교육청 `C10`, 부산중앙고등학교 `7150107`입니다.
- 조회에는 [나이스 급식식단정보 오픈 API](https://open.neis.go.kr/portal/data/service/selectServicePage.do?infId=OPEN17320190722180924242823&infSeq=2)의 인증키 없는 샘플 호출을 사용합니다.
- 알레르기 표기가 비어 있는 경우도 있으므로 식사 전 학교 안내를 확인하세요.

`index.html`을 열어 로컬에서 실행할 수 있습니다. 급식 조회에는 인터넷 연결이 필요합니다. GitHub Pages는 `main` 브랜치의 루트에서 파일을 게시합니다.
