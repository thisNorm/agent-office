# AgentOffice 로컬 API

`npm run ai`는 `127.0.0.1:7002`에서 실행됩니다. 기본 설정에서 앱의 채팅 API를 이용할 수 있으며, 파일과 터미널은 각각 별도의 설정으로 활성화합니다.

## 파일 API

PowerShell에서 허용할 작업 폴더와 파일 토큰을 설정한 후 서버를 실행합니다.

```powershell
$env:AGENT_OFFICE_ALLOWED_ROOTS = 'C:\work\my-project'
$env:AGENT_OFFICE_FILE_TOKEN = node -p "require('node:crypto').randomBytes(32).toString('hex')"
npm run ai
```

`/api/files/roots`, `/api/files/list`, `/api/files/read` 요청에 `Authorization: Bearer <파일 토큰>` 헤더를 보냅니다. 여러 폴더의 구분자는 Windows에서 `;`, macOS와 Linux에서 `:`입니다. 상대 경로는 첫 번째 폴더를 기준으로 해석합니다. 허용 폴더와 상위 디렉터리의 변경 권한은 신뢰할 수 있는 로컬 사용자에게만 부여하세요.

## 터미널 API

터미널이 필요하면 서버를 실행하기 전에 `AGENT_OFFICE_TERMINAL_TOKEN`에 별도로 생성한 토큰을 설정합니다. `/api/terminal/run`은 이 토큰만 받으며 허용 폴더에서 셸을 시작합니다. 명령에는 서버 프로세스 계정의 권한이 적용되므로 터미널 토큰은 해당 계정을 관리하는 사람에게만 제공하세요.
