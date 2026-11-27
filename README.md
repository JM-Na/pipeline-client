# 확신없는 랜덤 명언 v2

명언 한 건을 읽고 새 명언과 작성자를 등록하는 React 클라이언트입니다. [화면과 API 호출](src/App.js) · [CodeBuild 빌드 설정](buildspec.yml)

## 로컬 실행

`npm ci`로 의존성을 설치합니다. 프로젝트 루트에 `.env.local`을 만들고 `REACT_APP_EC2_IP`에 브라우저에서 접근할 수 있는 백엔드 기본 URL을 지정한 뒤 `npm start`로 실행합니다. 예를 들어 백엔드가 로컬 8080 포트라면 다음과 같이 설정합니다.

```dotenv
REACT_APP_EC2_IP=http://localhost:8080
```

## 백엔드와 주고받는 값

| 요청 | 화면 동작 |
| --- | --- |
| `GET /api/text` | 처음 열 때 응답의 `text`를 `by`로 나눠 명언과 작성자를 표시합니다. |
| `POST /api/text` | 폼의 `text`와 `username`을 JSON으로 보냅니다. 제출 후 입력란을 비우며, 기존 표시 내용은 다음 조회 때 바뀝니다. |

백엔드는 별도로 실행해야 합니다. 배포용 정적 파일은 `npm run build`로 생성합니다. CodeBuild 설정도 같은 빌드 스크립트를 실행한 후 `build/` 디렉터리를 산출물로 사용합니다.
