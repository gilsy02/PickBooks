# Claude in Chrome 작업 지시: 픽북스 YES24 중계 서버 배포

## 목표
픽북스 앱의 YES24 중계 서버(Cloudflare Workers)를 배포하고, 그 주소를 GitHub에 등록한 뒤 앱을 다시 빌드한다.
작업은 내(사용자) 브라우저에서, 이미 로그인된 내 계정으로만 한다.

## 반드시 지킬 규칙
1. 토큰, Account ID, YES24 키 같은 비밀값은 채팅 답변, 요약, 메모 어디에도 적지 않는다. 화면에서 복사해 정해진 입력칸에 붙여 넣기만 한다.
2. 아래 순서를 건너뛰지 않는다. 각 단계가 끝날 때마다 "N단계 완료: (무엇을 했는지 한 줄)"로 짧게 보고한다.
3. 화면이 설명과 다르거나, 로그인·결제·본인 인증·약관 동의 화면이 나오면 멈추고 무엇이 보이는지 나에게 묻는다.
4. 이미 있는 것은 삭제하거나 덮어쓰지 않는다. 같은 이름의 Secret이나 Variable이 이미 있으면 멈추고 묻는다.
5. 유료 플랜 선택, 결제 수단 등록, 도메인 구매는 하지 않는다. Workers 무료(Free) 플랜만 쓴다.
6. 작업에 필요 없는 탭이나 페이지는 열지 않는다.

## 1단계. Cloudflare Workers 서브도메인 확인
1. 새 탭에서 https://dash.cloudflare.com 을 연다. 이미 로그인되어 있어야 한다. 로그인 화면이 나오면 멈추고 묻는다.
2. 계정이 여러 개면 028413c@gmail.com 계정을 고른다.
3. 왼쪽 메뉴에서 "Workers & Pages"를 연다. 보이지 않으면 "Compute" 또는 "Compute (Workers)" 아래를 찾는다.
4. workers.dev 서브도메인(하위 주소 이름)을 정하라는 화면이 나오면 `pickbooks` 를 입력한다. 이미 쓰는 이름이라 거절되면 `pickbooks-app` 으로 다시 시도한다. 또 거절되면 멈추고 묻는다.
5. 서브도메인을 정하라는 화면이 나오지 않으면 이미 정해져 있는 것이다. 다음으로 넘어간다.

## 2단계. Account ID 확인
1. Workers & Pages 화면(또는 계정 홈) 오른쪽에서 "Account ID"를 찾는다.
2. 값 옆의 복사 버튼으로 클립보드에 복사할 수 있는지만 확인한다. 값을 채팅에 적지 않는다.

## 3단계. GitHub Secret 2개 등록 (CLOUDFLARE_ACCOUNT_ID)
1. 새 탭에서 https://github.com/gilsy02/PickBooks/settings/secrets/actions 를 연다. GitHub 로그인이 필요하면 멈추고 묻는다.
2. 현재 등록된 Secret 이름 목록을 확인한다. 이미 ANDROID_ 로 시작하는 4개가 있어야 정상이다. 이것들은 건드리지 않는다.
3. "New repository secret"을 누른다.
4. Name 칸에 `CLOUDFLARE_ACCOUNT_ID` 를 입력한다.
5. Cloudflare 탭으로 돌아가 Account ID를 복사하고, GitHub 탭의 Secret 칸에 붙여 넣는다. 앞뒤 공백이 없게 한다.
6. "Add secret"을 누른다.

## 4단계. Cloudflare API 토큰 만들고 등록 (CLOUDFLARE_API_TOKEN)
1. Cloudflare 탭에서 오른쪽 위 사람 아이콘 → "My Profile" → "API Tokens"로 간다.
2. "Create Token"을 누른다.
3. 템플릿 목록에서 "Edit Cloudflare Workers"의 "Use template"을 누른다.
4. 설정:
   - Token name: `pickbooks-github-deploy`
   - Permissions: 템플릿 기본값 그대로 둔다.
   - Account Resources: Include → 028413c@gmail.com 의 계정
   - Zone Resources: Include → All zones
   - 그 밖의 항목(IP 제한, TTL)은 비워 둔다.
5. "Continue to summary" → "Create Token"을 누른다.
6. 화면에 토큰이 한 번만 표시된다. 복사 버튼으로 복사한다. 이 화면은 GitHub 등록이 끝날 때까지 닫지 않는다.
7. GitHub 탭에서 "New repository secret" → Name: `CLOUDFLARE_API_TOKEN` → Secret: 방금 복사한 토큰 붙여 넣기 → "Add secret".

## 5단계. YES24 키 등록 (YES24_API_KEY)
1. 새 탭에서 https://developers.yes24.com 을 연다. 로그인이 필요하면 멈추고 묻는다.
2. 발급된 API Key를 보여 주는 메뉴(API Key, 내 정보, 이용 현황 등)를 찾는다.
3. 키를 복사한다. 새 키를 발급하거나 기존 키를 폐기·재발급하는 버튼은 누르지 않는다. 키가 없으면 멈추고 묻는다.
4. GitHub 탭에서 "New repository secret" → Name: `YES24_API_KEY` → Secret: 복사한 키 → "Add secret".
5. Secret 목록에 CLOUDFLARE_ACCOUNT_ID, CLOUDFLARE_API_TOKEN, YES24_API_KEY 3개가 새로 보이는지 확인하고 보고한다.

## 6단계. 중계 서버 배포 실행
1. https://github.com/gilsy02/PickBooks/actions 를 연다.
2. 왼쪽 워크플로 목록에서 "deploy-yes24-proxy"를 누른다.
3. 오른쪽 "Run workflow" → 브랜치는 기본값(`ccr-20070d0a-gukew2`) 그대로 → 초록색 "Run workflow"를 누른다.
4. 목록에 새 실행이 생기면 눌러서 진행을 본다. 보통 1~2분 걸린다.
5. 결과:
   - 초록 체크(성공)면 다음 단계로.
   - 빨간 X(실패)면 실패한 단계 이름과 마지막 오류 문구 몇 줄을 그대로 보고하고 멈춘다. 오류 문구에 비밀값이 보이면 그 부분은 가리고 보고한다.
   - "CLOUDFLARE_API_TOKEN 이 없어 배포를 건너뜀"이 보이면 4단계 Secret 이름 오타를 확인하고 보고한다.

## 7단계. 서버 주소 확인
1. Cloudflare 탭에서 Workers & Pages 목록을 새로고침한다.
2. `pickbooks-yes24-proxy` 를 누른다.
3. "Domains & Routes" 또는 개요 화면에서 `https://pickbooks-yes24-proxy.<서브도메인>.workers.dev` 형태의 주소를 찾는다.
4. 이 주소는 비밀값이 아니므로 채팅에 적어 보고해도 된다.
5. 확인용으로 새 탭에서 그 주소 뒤에 `/v1/goods/itemList?query=test` 를 붙여 연다. `FORBIDDEN` 이 들어간 짧은 응답이 나오면 서버가 정상 작동하는 것이다(앱이 아닌 브라우저 접근은 막도록 만들어져 있음). 결과를 보고한다.

## 8단계. 서버 주소를 GitHub Variable로 등록
1. https://github.com/gilsy02/PickBooks/settings/variables/actions 를 연다.
2. "New repository variable"을 누른다.
3. Name: `YES24_PROXY_URL`
4. Value: 7단계의 주소. 반드시 `https://` 로 시작하고, 끝에 `/` 나 경로를 붙이지 않는다.
5. "Add variable"을 누른다.

## 9단계. 앱 다시 빌드
1. https://github.com/gilsy02/PickBooks/actions 에서 왼쪽 "build" 워크플로를 누른다.
2. "Run workflow" → 기본 브랜치 그대로 → "Run workflow".
3. 새 실행의 android 작업이 초록 체크가 될 때까지 기다린다(약 5~8분). 아이폰(ios) 작업은 더 오래 걸릴 수 있으며 기다리지 않아도 된다.
4. android 결과(성공/실패)를 보고한다. 실패면 6단계와 같은 방식으로 오류를 보고한다.

## 마지막 보고 형식
- 1~9단계 각각: 완료 / 건너뜀(이유) / 멈춤(이유)
- 서버 주소(7단계)
- 7단계 확인 응답 내용
- build 실행 결과
- 비밀값은 어디에도 적지 않았음을 확인하는 한 줄
