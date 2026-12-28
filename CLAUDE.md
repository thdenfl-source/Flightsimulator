# Flightsimulator — Claude 작업 지침

## 저장소 구분 (요청을 받으면 먼저 확인)
사용자는 두 저장소를 목적별로 나눠 쓴다. 요청이 **어느 저장소의 일인지 먼저 가린다.**

| 저장소 | 목적 | 해당 작업 예 |
|---|---|---|
| **thdenfl-source/Flightsimulator** (이 저장소) | **절차 훈련** | AIP 절차·공항 자료, CDU·FPL, HOVER PAGE, SHIP 접근 훈련 등 |
| **thdenfl-source/shinesong** | **모든 걸 합친 종합 시뮬레이터** | 조이스틱 직접 조종(SIM 모드), 비행 모델(토크·NR), 3D 조종석 시야·CHIN BUBBLE, 함정 착함 등 |

- 이 저장소는 **shinesong 의 사본**이다 — 같은 파일을 쓰고 기능도 모두 같다. 판(js/00-edition.js)은 시작 비밀번호만 가른다.
- 요청한 기능이 이 저장소에 없으면 shinesong 에 있는지 확인하고 그쪽에서 작업한다
  (사용자가 저장소를 잘못 짚어 말하는 일이 있다).
- **이 저장소의 앱 파일은 직접 고치지 않는다.** shinesong 에서 고친 뒤 이리로 복사된다(아래).
- **자동 복사**(shinesong `.github/workflows/sync-fs.yml`): shinesong main 에 머지되면 앱 파일이 이 저장소 main 에
  곧바로 들어온다(커밋 작성자 `shinesong-sync` · 캐시 번호 꼬리 `.sN`). 그러면 이 저장소에 복사 PR 을 따로 올리지 않는다.
  못 넣으면 `auto-sync/<커밋>` PR 이 열린다 — 그때만 여기서 머지한다.

## 두 저장소는 같은 코드다 — shinesong 에서만 고친다
- 앱 파일(js · index.html · sw.js · tests · data · vendor · 그림)은 **두 저장소가 같고 기능도 모두 같다.**
  `js/00-edition.js` 가 주소에 `flightsimulator` 가 들어 있으면 **절차 훈련판(proc)** — 다른 것은 **시작 비밀번호뿐**(비밀번호는 SHA-256 해시로만 둔다 — js/00-gate.js · 평문은 코드 · 검사 · 문서 어디에도 적지 않는다).
  (예전의 사이클릭 피치 · 롤 잠금 `CYCLIC_LOCK` 은 이제 두 판 모두 꺼져 있다 — 검사 proccyc 만 잠가 본다.)
- **고칠 일은 shinesong 에서 한다.** 머지되면 이 저장소로 자동 복사된다(위). 자동 복사가 돌지 않을 때만(FS_SYNC_TOKEN 없음 —
  shinesong docs/OPERATIONS.md) shinesong 에서 `node tools/sync-fs.mjs ../flightsimulator` 로 복사해 PR 을 하나 더 올린다
  (`.git` · `.github` · `.nojekyll` · `.gitignore` · `CLAUDE.md` · `node_modules` · `package-lock.json` 은 이 저장소 것을 둔다).
- SIM 기능은 SIM 파일(14-simmode · 15-heli3d · 16-sound) 안에 두고, 다른 파일에서 부를 때는 '있으면 부른다'로 짠다.
- 검사: 두 판 모두 모든 검사를 돌린다. 절차 훈련판을 shinesong 에서 미리 보려면 `EDITION=proc node tests/run.mjs` · 주소 `?edition=proc`.

## 항상 따를 규칙

### 작업 단위 완료 시 Push + PR 생성
**하나의 작업 단위(기능/수정 요청)가 끝났을 때** 아래 순서를 실행한다:

1. 변경 파일을 `git add` → `git commit` (의미 있는 단위로 커밋)
2. `git push -u origin claude/keen-darwin-9c4ek`
3. GitHub MCP(`mcp__github__create_pull_request`)로 PR 생성
   - owner: `thdenfl-source`
   - repo: `Flightsimulator`
   - head: `claude/keen-darwin-9c4ek`
   - base: `main`
4. **PR 머지 — 사용자가 Claude 에게 맡겼다(2026-12-28 "니가 머지해").** shinesong 과 같은 규칙이다.
   - GitHub 검사(문법 · 캐시 번호 · 회귀 테스트)가 **모두 통과**하고 충돌이 없을 때만 머지한다.
     `gh api -X PUT repos/thdenfl-source/Flightsimulator/pulls/<번호>/merge -f merge_method=merge -f sha=<head>`
   - Cloudflare 'Workers Builds: flightsimulator' 는 GitHub Pages 배포와 따로 도는 Cloudflare 빌드다 — 이것만 빨강이면(`mergeable_state` unstable) 머지해도 된다.
     (2026-12-27 부터 main 에서도 실패한다 — 빌드 기록은 Cloudflare 대시보드에서만 보인다 · 머지 보고에 상태를 함께 알린다)
   - 사용자 토큰(gh)으로 머지하면 Actions 가 정상으로 돈다(예전 메모 'API 로 머지하면 안 돈다'는 GITHUB_TOKEN 으로 머지할 때 이야기).
   - 머지가 막히면 **한 번만 다시** 해 보고, 그래도 안 되면 까닭을 적어 사용자에게 알린다(우회하지 않는다).
   - 머지가 끝나면 **언제나 알린다** — 머지한 PR · 배포 결과.

#### PR 분할 기준 (남발 방지)
- **한 작업 요청 = 1 PR** 을 원칙으로 한다. 같은 요청에 대한 후속 미세 수정
  (오타·색상·굵기 조정 등)은 **새 PR을 만들지 말고 같은 브랜치에 커밋을 추가**한다.
- 직전 PR이 아직 머지되지 않았다면, 이어지는 수정은 그 PR에 커밋을 쌓는다.
- 서로 무관한 별개 기능일 때만 새 PR로 분리한다.

#### 후속 커밋 주의 (반영 누락 방지)
- 새 커밋을 푸시하기 전, **직전 PR이 이미 머지·종료됐는지 먼저 확인**한다.
  머지됐으면 **반드시 새 PR을 만든다.** (브랜치에만 쌓으면 main에 안 들어감)

### 캐시 버전 · 검사
- 캐시 번호(`sw.js` CACHE · `index.html` `?v=`)는 shinesong 번호를 가져온다(복사본이므로) — 자동 복사는 꼬리 `.sN` 을 붙여 배포마다 새 번호가 되게 한다.
- 검사는 `node tests/run.mjs` — 이 경로에서는 절차 훈련판으로 돌고 모든 검사를 돌린다(기능이 같으므로).
