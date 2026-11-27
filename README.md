# 김판순 단장님 사진 아래 안내 문구 삭제 - 최종 패치

이 패치는 메인 및 스승 소개 상세페이지의 사진 관련 불필요한 설명을 삭제합니다.

## 업로드할 파일
1. 저장소 최상위 `index.html` 교체
2. 저장소 최상위 `script.js` 교체
3. 저장소 최상위에 `script-master-clean-20261127.js` 새로 업로드

메인 HTML이 신규 스크립트 파일명을 참조하여 브라우저의 예전 script.js 캐시를 우회합니다. `assets/kim.jpg`는 그대로 유지합니다.

GitHub Pages의 Actions 배포가 완료된 후 `https://changwon00123.github.io/namename/#about/master` 확인.

브라우저 확인: 개발자 도구 네트워크 탭에서 `script-master-clean-20261127.js`가 200 응답이어야 합니다.
