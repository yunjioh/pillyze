# 영양제 루틴 로컬 화면

`index.html`을 브라우저에서 열면 실행됩니다. 설치나 빌드가 필요 없습니다.

- `styles.css`에서 화면 스타일을 수정합니다.
- `app.js`에서 영양제 목록과 동작을 수정합니다.
- `assets/`에는 화면에 사용된 상품 및 메뉴 이미지가 있습니다.
- 섭취 기록과 루틴 수정은 브라우저의 로컬 저장소에 저장됩니다.
- Pretendard가 설치된 환경에서는 해당 글꼴을 사용합니다.

초기 날짜와 데이터는 첨부 화면에 맞춘 예시입니다. 분석·랭킹·추천 메뉴는 로컬 미리보기로 동작합니다.

## Mixpanel 유저 테스트

1. Mixpanel에서 프로젝트를 만든 뒤 프로젝트 설정의 **Project Token**을 확인합니다. API Secret은 사용하지 않습니다.
2. 화면을 실행하고 주소 뒤에 `?mixpanel=setup`을 붙입니다. 토큰을 입력하고 **동의하고 기록 시작**을 선택합니다. 이 설정은 해당 브라우저에 저장됩니다.
3. 여러 테스터에게 같은 설정을 배포하려면 `app.js` 또는 단일 파일의 `MIXPANEL_PROJECT_TOKEN`에 Project Token을 입력합니다. 첫 방문 시 동의 화면이 표시됩니다.
4. Mixpanel의 Events에서 이벤트를 확인합니다. 기록을 중지하려면 같은 설정 화면에서 **기록 중지**를 선택합니다.

화면 진입, 날짜 선택, 섭취 체크, 검색 열기, 루틴 추가·삭제, 메뉴 이동을 기록합니다. 영양제 이름, 검색어, 선택 날짜는 이벤트 속성에 포함하지 않습니다. SDK는 동의 후 인터넷에서 로드됩니다.

SDK Autocapture를 활성화했습니다. Autocapture 페이지 조회와 `track_pageview`는 비활성화해 중복 조회를 방지합니다. 기존 수동 이벤트와 세션 리플레이 설정은 유지합니다. 루틴 목록과 대화상자에는 민감한 요소 정보 보호를 위해 `mp-sensitive`를 적용했습니다.

로컬 HTTP 실행 예시는 `py -m http.server 8000`입니다. 이후 `http://localhost:8000/?mixpanel=setup`을 엽니다. EU 또는 India 프로젝트는 `MIXPANEL_API_HOST`를 각각 `https://api-eu.mixpanel.com`, `https://api-in.mixpanel.com`으로 변경합니다.
