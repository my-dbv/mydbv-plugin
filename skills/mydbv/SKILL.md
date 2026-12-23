---
name: mydbv
description: mydbv CLI로 MySQL·MariaDB·PostgreSQL 스키마 모델 파일(.mydbv)을 읽고, 검사하고, 고친다. 사용자가 .mydbv 모델의 테이블·컬럼·인덱스·관계(FK, Virtual FK)·주석·그룹·색·레이아웃 배치·이름 규칙을 읽거나 추가·변경·삭제해 달라고 할 때, 레이아웃 그림(PNG·SVG)을 만들 때, 접속 프로필(팀의 mydbv.json, 앱의 이 Mac 접속)을 만들거나 고칠 때, 모델 검사 결과(V001~V035)를 보고 빠른 수정이나 무시를 할 때, 모델에서 DDL(MySQL, MariaDB 또는 PostgreSQL)을 만들 때, DB(Supabase 같은 호스팅 PostgreSQL 포함)에 접속 프로필을 만들고 구조를 가져올 때, DDL 파일·마이그레이션 폴더에서 구조를 가져와 모델과 비교·반영할 때, DB를 모델에 맞추는 마이그레이션 스크립트(ALTER)를 만들 때(실행은 하지 않음), 관련 테이블을 그룹으로 묶고 배치를 정리할 때, 바뀌는 모습을 앱에서 보여 줄 때(GUI 모드), 앱 화면을 사용자처럼 다룰 때(메뉴·단축키 동작, 찾기, 선택, 보기 옮기기, `mydbv ui`), Git 병합 충돌이 난 .mydbv 파일을 풀고 남은 충돌을 고를 때, 두 버전의 모델을 비교(PR 리뷰)할 때 사용한다.
---

# mydbv CLI

mydbv는 MySQL·MariaDB·PostgreSQL 스키마를 다이어그램으로 설계하는 macOS 앱이다. 모델마다 대상 DB(`target`: mysql | mariadb | postgres)가 하나이고, 새 모델은 `mydbv new FILE --target postgres`(MariaDB는 `--target mariadb`)처럼 정하고, 테이블이 없는 동안은 `mydbv -f FILE model set --target postgres`로, 테이블이 있으면 `mydbv -f FILE convert postgres`(바꾸거나 지운 것을 `also:`로 하나씩 알려 줌, 실행 전에 사용자에게 확인)로 바꾼다. PostgreSQL 모델의 "데이터베이스"는 PostgreSQL 스키마다. MariaDB 모델은 MySQL 계열이라 MySQL과 같은 부가 정보(`mysql` 칸)와 `mysql:` 타입을 쓰고, MySQL ↔ MariaDB `convert`는 `target`만 바꾼다(MariaDB에 없는 `NOT ENFORCED` 체크·함수식 인덱스 키는 지우지 않고 V033 오류로 남음). 모델은 JSON 파일 하나(`.mydbv`)이고 팀이 Git으로 함께 고친다. `mydbv` CLI는 앱과 **같은 core 명령**으로 모델을 고치므로 결과(이름 규칙, ID, 연쇄 처리, 검사)가 앱과 같다.

## 설치

앱 번들 안에 CLI가 있다(`mydbv.app/Contents/Helpers/mydbv`). 앱 메뉴 "명령줄 도구 설치…"가 `~/.local/bin/mydbv` 링크를 만든다. Homebrew cask로 설치하면 함께 연결된다. 개발 빌드는 저장소에서 `cargo build -p mydbv-cli`로 만든 `target/debug/mydbv`를 쓴다.

이 스킬은 mydbv 0.12.0 기준이다(플러그인 버전 = 앱 버전). 버전 사이 스크립트(`diff --script`), 되돌리기(`revert`), 검사 V034·V035는 0.12.0부터, 그룹의 DDL(`ddl --group`), 그룹 고르기(`ui select --group`), 고른 것을 따르는 `ui run fit_all`은 0.11.0부터, 모델 스타일(`style set --look`, `settings`의 `style.look`)은 0.10.0부터, `settings`의 `ddlDefaults.keys`는 0.9.1부터(0.9.0은 `export`로 본다), DDL의 키 쓰는 방식(`ddl --keys`, `ddl-defaults set --keys`)은 0.9.0부터, 자동 정렬 `--style fit`(`--view`)은 0.8.0부터, 마이그레이션 스크립트(`import --into … --script`)와 설명 빼고 비교(`--compare-comments`)는 0.7.0부터, MariaDB(`--target mariadb`, `--db mariadb`)와 테이블의 `systemVersioning`은 0.6.0부터다. `mydbv --version`이 더 낮으면 앱을 업데이트하도록 안내한다(앱의 "업데이트 확인…" 또는 `brew upgrade --cask mydbv`).

## 먼저 `mydbv schema`

```bash
mydbv schema
```

모든 명령의 인자·옵션·기본값·선택지, `apply`가 받는 편집 명령(`op`)과 인자, `--json` 출력 모양, 검사 코드, 종료 코드를 JSON 하나로 준다. 파서와 core의 표에서 만들어지므로 이 문서보다 정확하다. 플래그가 헷갈리면 추측하지 말고 schema를 본다. 이 문서는 할 수 있는 것과 작업 순서만 다룬다.

## 할 수 있는 것과 없는 것

**할 수 있다:** 모델 전체나 일부를 이름 기반 문서로 읽고 고쳐 돌려주기(`export`, `put`: DB 구조, 그룹·색·레이아웃 자리, 설정, 무시 목록), 모델 읽기(`ls`, `show`, `settings`, `check`, `textconv`, `ddl`), 레이아웃 그림 만들기(`image`), 접속 프로필 관리(`profile`), 컬럼 추천 후보 보기(`column suggest`), 앱에서 하는 모든 모델 편집(하위 명령 또는 `apply`로 여러 개를 한 번에), 컬럼 타입 추천(`column add --suggest`), 검사 결과의 빠른 수정(`fix`)과 사유를 남기는 무시(`ignore`), DB·DDL 파일에서 가져오기(`import`), DB를 모델에 맞추는 마이그레이션 스크립트 만들기(`import --script`), Git 충돌 풀기(`resolve`)와 남은 충돌 고르기(`conflict`), 두 버전 비교와 그 사이의 마이그레이션 스크립트(`diff`, `diff --script`), 앱에서 열기(`open`), 빈 모델 파일 만들기(`new`), 시험용 모델 만들기(`sample`).

**하지 않는다:**

- **DB를 바꾸지 않는다.** mydbv는 DB에 카탈로그(MySQL·MariaDB information_schema, PostgreSQL pg_catalog) SELECT만 한다. 모델을 DB에 반영하거나 사용자가 쓴 SQL을 실행하는 기능은 없다. DB를 모델에 맞추는 마이그레이션 스크립트(`import --into … --script`)와 DDL은 글자로 만들기만 한다. 실행은 사용자의 일이니, 사용자가 시키지 않으면 다른 도구로도 실행하지 않는다.
- **DB 비밀번호를 다루지 않는다.** 접속은 프로필(팀의 `mydbv.json`, 또는 앱의 이 Mac 접속 `connections.json`)로만 하고, 비밀번호는 MyConfig 토큰(`myconfig run`)이나 앱의 키체인에만 있다. 비밀번호를 대화로 받거나, 명령줄·환경 변수 출력·평문 파일에 쓰지 않는다. 사용자가 비밀번호를 알지만 설정 파일에 없으면(메모·Markdown 등) `myconfig ask`로 사용자가 MyConfig 앱에 입력하게 해서 `.env`에 토큰으로 받는다(아래 "DB에 처음 접속해서 가져오기").
- 충돌(`conflicts`)이 남은 파일, 충돌 표식이 있는 파일, 더 새 `formatVersion` 파일은 고치지 않는다. 먼저 `mydbv resolve FILE`로 풀고, 남은 충돌은 `mydbv conflict take`(또는 앱)로 고른다.
- 파일을 손으로 고치지 않는다. 정규 형식(줄 배치, 키 순서)이 Git 병합을 지키므로 항상 CLI로 고치고, 손으로 고쳤다면 `mydbv fmt FILE`로 정리한다.
- 오류는 무시할 수 없다(`ignore`는 경고·정보만). 오류가 새로 생기는 편집은 쓰지 않는다(종료 코드 1). `--allow-errors`는 사용자가 원할 때만 쓴다.

## 대상 가리키기

| 대상 | 예 |
|---|---|
| 데이터베이스 | `shop` |
| 테이블 | `shop.orders`, 하나로 정해지면 `orders` |
| 컬럼 | `shop.orders.user_id`, `orders.user_id` |
| 인덱스·관계·체크 | `orders:orders_ix01` |
| 그룹·레이아웃 | `group:주문`, `layout:Main` |
| ID | `t_5h2j8k4m6z`, 검사 결과의 대상(`t_…/c_…`, `t_…:이름`) |

이름이 여럿에 맞으면 실행하지 않고 후보를 보여 준다(종료 코드 2). 후보 중 하나로 다시 한다.

## 일하는 방식: 값은 문서로, 동작은 명령으로

모델에 적히는 **값**(테이블·컬럼·키·인덱스·관계·체크·주석, 그룹·색, 레이아웃의 자리·컬럼 수준, 설정, 무시 목록)은 하나하나 명령으로 고치지 않고 **공통 모델 문서**로 읽고 돌려준다. 명령은 값을 적는 것이 아니라 **계산하거나 바깥과 주고받는 동작**에만 쓴다.

| 하고 싶은 것 | 쓰는 것 |
|---|---|
| 모델의 값 읽기·고치기(여러 개를 한 번에) | `export` → 문서 고치기 → `put --check` → `put` |
| 자동 정렬, 겹친 것만 풀기, 여러 테이블·그룹 함께 옮기기 | `layout arrange`, `layout tidy`, `layout shift` |
| 이름 규칙대로 이름 바꾸기 | `naming apply` |
| 검사, 빠른 수정 | `check`, `fix` |
| 컬럼 타입 추천 | `column suggest`(후보 목록), `column add --suggest` |
| DB·DDL 파일에서 가져오기, 접속 프로필 | `import`, `profile` |
| DB를 모델에 맞추는 ALTER 만들기(실행 안 함) | `import --into FILE --script` |
| 병합 충돌 | `resolve`, `conflict` |
| DDL, 그림(PNG·SVG), 두 버전 비교 | `ddl`, `image`, `diff` |
| 지난 버전 뒤로 바뀐 것을 골라 되돌리기 | `revert` |
| 새 파일, 앱에서 열기 | `new`, `open` |

## 공통 모델로 읽고 고치기

모델 전체나 일부를 **이름으로 된 JSON 문서 하나**로 읽고, 고쳐서 그대로 돌려준다. 필드 이름은 편집 명령의 인자 이름과 같다.

1. 읽는다. 표준 출력을 파일(`doc.json`)로 받는다. 문서에 파일의 `hash`가 들어 있다.

   ```bash
   mydbv -f shop.mydbv export                          # the whole model
   mydbv -f shop.mydbv export orders layout:Main       # only these parts (a table, a layout, group:NAME, a database)
   ```

2. 바꿀 내용을 사용자에게 제안하고, 문서를 고친다.
3. 미리 본다. 만들어질 편집 명령(`--plan`), 바뀔 줄과 새 오류(`--check`)를 사용자에게 보여 준다. 파일은 바뀌지 않는다.

   ```bash
   mydbv -f shop.mydbv put doc.json --plan
   mydbv -f shop.mydbv put doc.json --check --json
   ```

4. 쓴다. 읽은 뒤 파일이 바뀌었으면 쓰지 않는다(종료 코드 4): 다시 `export`해서 고친다. 문서에서 `hash`를 빼면 그 사이 바뀐 것 위에 쓴다(사용자가 원할 때만).

   ```bash
   mydbv -f shop.mydbv put doc.json --json
   mydbv check shop.mydbv --json
   ```

규칙:

- **바꿀 것만 담은 작은 문서면 된다.** 모든 테이블에 주석을 다는 것도 `{"databases": {"DB": {"tables": {"T": {"comment": "…"}}}}}`처럼 테이블 이름과 `comment`만 준다. 전체를 읽어 돌려줄 필요는 없다(`columns`·`ignored`만 주면 전체 목록이다). `export`로 먼저 읽는 것은 무엇을 쓸지 정하고 `hash`를 얻기 위해서다.
- **없으면 그대로, `null`이면 지운다.** 테이블, 인덱스, 관계, 체크, 그룹, 레이아웃, 레이아웃의 테이블(`null`은 그 레이아웃에서 빼기), 테이블의 `group`·`color`(`null`은 없음).
- 테이블의 **`columns`는 주면 전체 목록이고 순서다.** 빠진 컬럼은 지워진다. 컬럼은 읽은 목록을 고쳐서 통째로 돌려준다. 컬럼마다 준 필드만 바뀌므로, 컬럼 주석만 달 때는 모든 컬럼을 읽은 순서대로 `{"name": …, "comment": …}`만 담아 줘도 된다(`put --plan`이 `column.set` 주석만 내는지 확인).
- `ignored`(사유를 남겨 숨긴 검사 결과)도 주면 전체 목록이다. 빠진 것은 다시 보이고, 오류는 넣을 수 없다. `subject`는 읽기용 이름이다.
- 이름을 바꿀 때는 `id`를 두고 키(이름)만 바꾼다. 인덱스·관계·체크도 `id`(`t_…:이름`)가 있어 같은 방법으로 바꾼다. 같은 문서 안의 다른 곳(관계, 키, 레이아웃)은 옛 이름 그대로여도 된다.
- 다른 테이블의 컬럼 `id`를 이 테이블의 `columns`에 두면 그 컬럼이 옮겨 온다(옛 테이블의 키·관계에서는 빠진다).
- **전체 바꾸기**: 대상 없이 `export`한 문서를 고쳐 `put --prune`으로 주면, 문서에 없는 것(테이블, 인덱스, 관계, 체크, 그룹, 레이아웃, 레이아웃의 테이블)이 지워진다. 일부만 담은 문서에는 쓰지 않는다(거부된다).
- 새 컬럼은 `type`, 새 인덱스는 `columns`, 새 관계는 `to`·`columns`, 새 체크는 `expr`가 필요하다. 기본값 없애기는 `"default": {"none": true}`.
- 기본값인 필드(`false`, 빈 주석)는 `export`에 나오지 않는다. 끄려면 `false`를 직접 쓴다.
- 색은 테이블과 그룹마다 하나(레이아웃마다가 아님): `gray red orange yellow green teal blue purple pink transparent`.
- 그룹은 자기 자리가 없다. 그룹을 옮기려면 그 테이블들의 `at`을 바꾸거나 `layout shift --group`을 쓴다.
- 예: 색·주석·그룹·자리를 한 번에

```json
{ "databases": { "shop": { "tables": {
    "users": { "comment": "회원", "color": "teal", "group": "회원" },
    "coupons": { "group": null }
  } } },
  "groups": { "회원": { "color": "green" } },
  "layouts": { "Main": { "tables": { "shop.users": { "at": [40, 420] }, "member.coupons": null } } } }
```

## 동작 명령

```bash
mydbv -f shop.mydbv layout arrange Main --style layers --keep-inside
mydbv -f shop.mydbv layout tidy Main
mydbv -f shop.mydbv layout shift Main --group 회원 --by -40,0
mydbv -f shop.mydbv column suggest orders coupon_code --json     # every suggestion, each with the column.add that takes it
mydbv -f shop.mydbv column paste orders --from columns.tsv --check  # columns from a spreadsheet or a list, as the app pastes them
mydbv -f shop.mydbv put doc.json --prune --check                 # the whole model is the document: what it leaves out goes
mydbv -f shop.mydbv image --out main.png --layout Main           # drawn by the app (macOS), as File > Export Picture
mydbv -f shop.mydbv image --out main.svg --look dark --outlines
mydbv -f shop.mydbv profile ls --json                            # the team's connection profiles (key names only)
mydbv -f shop.mydbv profile set dev --settings-file config/application.yaml --key url=spring.datasource.url --link
mydbv -f shop.mydbv profile set pg --settings-file .env --key host=DB_HOST --key port=DB_PORT --db postgres   # host/port only: say which database (else 5432 is PostgreSQL, others MySQL)
mydbv -f shop.mydbv profile local dev --settings-file ../secrets/app.yaml   # this Mac's own path (the app's local.json)
mydbv -f shop.mydbv import --profile dev --into shop.mydbv --base app:dev         # compare with the baseline the app keeps
```

- `image`는 MyDbv 앱이 화면 없이 그린다(앱의 그림 내보내기와 같은 모양). 앱이 없으면 종료 코드 2.
- `profile`은 `mydbv.json`의 접속 프로필을 고친다. 설정 파일의 **키 이름**만 적고 값은 적지 않는다. 이 Mac만의 경로(`profile local`)와 이 Mac 전용 접속으로 옮기기(`profile move-to-mac`)는 앱 데이터를 고친다. 키체인 프로필과 키체인에 든 값은 앱에서만.
- `import --base app:KEY`는 앱이 남긴 지난 가져오기 기준으로 비교하고, `--apply`면 새 기준을 남긴다(KEY: 팀 프로필 id, 이 Mac 접속은 `mac:ID`, 키체인 접속은 `keychain:ID`. 개발 빌드 앱의 기준은 `app-dev:KEY`).

## 그룹으로 묶고 배치 정리하기

가져온 직후의 배치는 기본 정렬(`clusters`)이라 `layout arrange`만 다시 하면 바뀌지 않는다("no change"). 관계가 몰리는 테이블(예: `users`)이 있으면 선이 얽히므로 이렇게 정리한다.

1. **그룹으로 묶는다.** FK로 이어진 묶음과 이름 앞부분(`public_*`, `todo_*`, `admin_crawl_*`)으로 나눈다. 그룹 이름과 색을 공통 모델 문서 하나로 준다. 그룹은 레이아웃에서 상자가 되고, 정렬이 그룹 단위로 자리를 잡는다.

   ```json
   { "groups": { "회원": { "color": "teal" }, "공개 팩": { "color": "orange" } },
     "databases": { "public": { "tables": {
       "users": { "group": "회원" }, "feedback": { "group": "회원" },
       "public_packs": { "group": "공개 팩" }, "public_items": { "group": "공개 팩" } } } } }
   ```

   ```bash
   mydbv -f app.mydbv put groups.json --check
   mydbv -f app.mydbv put groups.json --gui
   ```

2. **정렬 방식을 사본에서 비교한다.** 모델을 복사해 방식마다 정렬하고 그림으로 본 뒤, 고른 것만 실제 파일에 한다. 사본과 그림은 지운다.

   ```bash
   mydbv layout arrange Main -f try.mydbv --style layers-lr --no-gui
   mydbv -f try.mydbv image --out try.png
   mydbv layout arrange Main -f app.mydbv --style layers-lr --gui
   ```

   - `clusters`(기본): 관계 묶음끼리 가깝게. 테이블 수가 적거나 고르게 이어진 모델.
   - `layers-lr`: 참조 방향대로 왼쪽에서 오른쪽. 여러 테이블이 가리키는 중심 테이블이 있을 때 가장 읽기 쉽다.
   - `layers`: 위에서 아래. 중심 테이블이 맨 위에 오고 선이 세로로 길어진다.
   - `grid`: 관계와 상관없이 줄 맞춤.
   - `fit`: 전체를 한 화면에 볼 때 가장 크게 보이도록 빽빽하게. 창 크기를 `--view 1440x900`처럼 준다(없으면 1440x900). 한눈에 보거나 그림으로 뽑을 때 좋고, 선은 `clusters`보다 더 엇갈린다. 이 명령은 레이아웃이 키만·이름만이어도 "모두"의 자리를 바꾼다. 앱 창이 열려 있으면 `ui run layout_arrange_fit`이 그 창의 크기와 잰 글자 크기로 맞추고, 키만·이름만을 보고 있으면 그 보기의 배치만 바꾼다("모두"의 자리는 그대로).
   - 그룹 안 배치를 손으로 맞췄으면 `--keep-inside`로 그룹 자리만 옮긴다. 겹친 것만 풀려면 `layout tidy`.
   - 그림을 직접 보고 고른 이유(어느 테이블이 어디로 갔는지)를 사용자에게 알린다. 그림을 보지 못했으면 보지 못했다고 말한다.
3. **키만·이름만 배치는 따로 둔다.** 레이아웃 좌표는 "모두"일 때의 자리이고, 키만·이름만은 그 좌표에서 세로 빈틈만 당겨 보인다. 그래서 `layout arrange`는 "모두" 크기로 놓고 이름만에서는 가로로 넓게 흩어진다. "모두" 배치를 건드리지 않고 이름만 배치를 맞추려면, 앱을 쓸 수 있을 때는 `ui run columns_names layout_arrange_fit`이 가장 쉽다(저장은 `ui run save`). 앱 없이 하거나 자리를 직접 정하려면 테이블마다 그 모드의 이동 간격(`layout.offset`)을 준다. 정렬한 테이블은 이 간격이 지워지므로 간격은 정렬 뒤에 준다.
   - 지금 자리는 `image --out x.svg`에서 읽는다. 이름만 블록은 높이 78의 `rect`이고, 바로 뒤의 굵은 `text`가 테이블 이름이다. 좌표는 모델 좌표와 같다.
   - 목표 자리를 그룹마다 격자로 정한다(중심 테이블을 가운데에, 같은 그룹은 붙여서, 열 간격은 블록 최대 폭 240에 여유를 둔 280 정도). 간격은 목표 자리에서 지금 자리를 뺀 값이다. `layout.columns`와 모든 `layout.offset`을 `apply` 하나로 사본에 적용하고 다시 그려 확인한 뒤, 같은 ops를 실제 파일에 `--gui`로 준다.

   ```bash
   mydbv layout columns Main names -f try.mydbv --no-gui
   mydbv layout offset Main public.users --mode names --by 60,94 -f try.mydbv --no-gui
   mydbv -f app.mydbv apply names-ops.json --gui
   ```

## 조각으로 읽고 쓰기 (필요할 때)

값 하나를 빨리 보거나 고칠 때는 요약 읽기와 하위 명령을 써도 된다. 고칠 때는 `--check`로 미리 보고 `--if-hash`로 쓴다.

```bash
mydbv -f shop.mydbv show orders --json             # one object, with pos (its place in each layout) and "hash"
mydbv -f shop.mydbv show layout:Main --json        # each table's place: at, columns, keys, names, group, color, roughSize
mydbv -f shop.mydbv ls columns --json              # every column of the model, with its table and comment
mydbv -f shop.mydbv settings --json
mydbv -f shop.mydbv column add orders paid_at --type datetime --after status --check --json
mydbv -f shop.mydbv column add orders paid_at --type datetime --after status --if-hash 3f1c2a --json
mydbv -f shop.mydbv apply ops.json --check --json
```

`apply`는 편집 명령(`op`, `mydbv schema`의 `editOps`) 목록을 한 번에 실행한다. `put --plan`이 만든 목록도 그대로 받는다.

## 자주 쓰는 명령

새 모델은 `new`로 만든다. 앱의 "새 모델"과 같은 파일(데이터베이스 하나, 레이아웃 `Main`)이 나오고, 이미 있는 파일에는 쓰지 않는다(종료 코드 2). 데이터베이스 이름을 주지 않으면 파일 이름에서 만든다(영문 소문자·숫자·`_`, 남는 것이 없으면 `main`). `--json`의 `hash`를 다음 편집의 `--if-hash`로 쓴다.

```bash
mydbv new shop.mydbv --database shop
mydbv new models/billing.mydbv --name "Billing" --database billing --json
```

```bash
mydbv -f shop.mydbv ls tables shop
mydbv -f shop.mydbv ls columns shop.orders --json
mydbv -f shop.mydbv table add shop.payments --comment "결제"
mydbv -f shop.mydbv column add payments user_id --suggest --check
mydbv -f shop.mydbv column set orders.status --type "varchar(30)" --not-null
mydbv -f shop.mydbv pk set payments id
mydbv -f shop.mydbv index add orders user_id created_at:desc
mydbv -f shop.mydbv rel add orders.user_id --to users.id --on-delete restrict
mydbv -f shop.mydbv rel add orders.status --to coupons.code --virtual
mydbv -f shop.mydbv ck add orders --expr "status <> ''"
mydbv -f shop.mydbv group add-tables group:주문 orders payments
mydbv -f shop.mydbv layout add Billing
mydbv -f shop.mydbv layout show layout:Billing orders payments   # put tables in a layout; hide takes them out (their places there go)
mydbv -f shop.mydbv layout copy layout:Billing "Billing 2"         # settings and every place, as the next tab
mydbv -f shop.mydbv layout move layout:Billing --to 1             # tab order; a table added with no --layout goes to the first tab
mydbv -f shop.mydbv layout columns layout:Billing keys
mydbv -f shop.mydbv layout arrange layout:Billing
mydbv -f shop.mydbv layout offset layout:Billing orders --mode keys --by 0,-40   # a hand move for keys only; no --by puts it back
mydbv -f shop.mydbv naming set --index "{table}_ix{nn}"
mydbv -f shop.mydbv naming apply orders:idx_user
mydbv -f shop.mydbv ddl-defaults set --create-database true --drop false
mydbv -f shop.mydbv style set --look metro                         # diagram style for everyone; MyDbv 0.9.1 and older cannot open the file: ask the user first. --no-look: each Mac's own; a Mac set to "Always mine" in the app ignores the model style
mydbv ddl shop.mydbv --table orders --out orders.sql
```

- 타입은 파일 표기(`bigint`, `varchar(20)`, `decimal(10,2)`, `datetime(3)`)와 모델 DB의 이름 별칭을 받는다: MySQL·MariaDB는 `int`, `bool`, `tinyint(1)`, `timestamp`(= timestamptz), PostgreSQL은 `int4`, `float8`, `double precision`, `numeric(12,2)`, `character varying(20)`, `timestamp`(= datetime, 시간대 없음), `jsonb`, `bytea`. 그 밖의 DB 전용 타입은 모델 DB의 접두사로 쓴다: `mysql:enum('a','b')`, `postgres:text[]`, `postgres:inet`. MariaDB 모델도 `mysql:` 접두사다(`mysql:uuid`, `mysql:inet6`). 다른 DB의 접두사·부가 정보는 편집이 거부한다(어떤 칸이 되는지는 `mydbv schema`의 `dialects`). PostgreSQL 전용: `column set … --identity-always`·`identityAlways`, `index add/set`의 `using`(gin, gist…)·`where`(부분 인덱스)·`--include a,b`·`--nulls-not-distinct`, `table set --partition-by "RANGE (created_at)"`, enum·domain 타입(`type add shop.order_status --enum new,paid`, `type add member.email --domain "varchar(320)" --not-null --domain-check "email_ck=VALUE ~ '@'"`; 컬럼은 `--type postgres:order_status`; 이름을 바꾸면 쓰는 컬럼이 따라옴, 쓰는 컬럼이 있으면 지울 수 없음), 시퀀스(`sequence add shop.invoice_no --type integer --start 1000`), 목록은 `ls types`·`ls sequences`.
- 이름을 주지 않은 인덱스·FK·체크는 모델의 이름 규칙으로 이름이 붙고, 결과의 `named`에 나온다.
- 데이터베이스가 다른 테이블 사이의 관계는 Virtual FK만 된다.
- `column add --suggest`는 모델의 FK 대상, 같은 이름 컬럼, 모델에서 찾은 규칙으로 타입·NOT NULL·기본값·주석을 채우고 무엇을 골랐는지 알려 준다. 준 플래그가 이긴다. FK 대상이면 관계 만들기 명령도 알려 주지만 만들지는 않는다.

## DDL 만들기

`mydbv ddl FILE`은 모델의 DB(MySQL, MariaDB, PostgreSQL)에 맞는 CREATE DDL을 쓴다. 옵션을 주지 않으면 모델의 DDL 기본값(`ddl-defaults`)을 따른다. DDL은 DB에 실행하지 않는다. 실행은 사용자가 한다.

```bash
mydbv ddl shop.mydbv --out shop.sql
mydbv ddl shop.mydbv --table orders --table payments --out part.sql
mydbv ddl shop.mydbv --group 주문 --out order.sql                  # a group's tables (or --database NAME)
mydbv ddl shop.mydbv --by-table --section-comments --align       # each table with its indexes, comment blocks, lined-up types
mydbv ddl shop.mydbv --quote when-needed --qualify always --no-comments
mydbv ddl shop.mydbv --portable                                  # MySQL: no unsigned, original types, generated, ON UPDATE, FULLTEXT, prefixes, collations
mydbv ddl shop.mydbv --mysql-cosmetic                            # MySQL: also ENGINE, ROW_FORMAT, database charsets
mydbv ddl shop.mydbv --keys index                                # unique keys and indexes as CREATE INDEX (default: table)
```

- 같은 모델은 언제나 같은 DDL이 나온다(화면 언어와 무관, DDL 안 주석도 영어).
- UNIQUE와 인덱스를 쓰는 자리는 `--keys`(모델에 두려면 `ddl-defaults set --keys …`): `table`(기본, `CREATE TABLE` 안에 `UNIQUE KEY`·`KEY`, PostgreSQL은 `CONSTRAINT … UNIQUE`), `constraint`(MySQL 계열, 안에 `CONSTRAINT … UNIQUE`), `alter`(테이블 뒤 `ALTER TABLE … ADD CONSTRAINT`), `index`(모두 `CREATE INDEX`). PK는 늘 테이블 안이고, 그 방식으로 쓸 수 없는 PostgreSQL 인덱스(식, 부분, btree 아님)는 `CREATE INDEX`로 나온다. 어느 방식이든 DB에 생기는 것은 같다. PostgreSQL 모델에는 `constraint`가 없다(`table`과 같은 출력이라 `ddl-defaults set`이 거부). **모델에 `table`이 아닌 방식을 저장하면 MyDbv 0.8.1 이하가 그 파일을 열지 못하므로** 사용자에게 먼저 묻는다. 이번 출력만 바꾸려면 `ddl --keys`를 쓴다(파일은 그대로).
- 검사 오류(V023~V026)가 있는 글자는 DDL에 넣지 않고 `/* unsafe text left out: run mydbv check */`로 바꿔 DB가 그 문장을 거부하게 한다. 먼저 `mydbv check`로 고친다.
- MariaDB 모델은 보이지 않는 인덱스를 `IGNORED`로, 기록 남기기 테이블을 `WITH SYSTEM VERSIONING`으로 쓴다. MariaDB에 없는 문법은 빼지 않고 그대로 쓰고 V033으로 알린다. PostgreSQL 모델은 `CREATE SCHEMA`·`COMMENT ON`·타입·시퀀스를 쓴다.

## 팀 저장소의 검사 (CI, 커밋 전)

팀 모델 저장소는 `mydbv check`를 필수 검사로 건다. 오류가 있으면 종료 코드 1이다.

```bash
mydbv check models/shop.mydbv --strict            # also fail when the file is not in the canonical format
mydbv check models/shop.mydbv --staged --strict   # what is staged for the next commit (a pre-commit hook)
```

- `--strict`가 형식 때문에 실패하면 `mydbv fmt FILE`로 정리한다(내용은 바뀌지 않는다).
- 사용자가 커밋 전 검사를 원하면 `.git/hooks/pre-commit`에 `--staged --strict`를 넣는 것을 제안한다. 대신 설치하지 않는다.

## 검사 결과 다루기

`mydbv check FILE --json`의 `issues`는 `code`, `severity`, `target`(ID 경로), `subject`(이름), `message`를 준다.

```bash
mydbv check shop.mydbv --json
mydbv -f shop.mydbv fix V006 orders:orders_fk01 --list --json
mydbv -f shop.mydbv fix V006 orders:orders_fk01 --option 0 --check --json
mydbv -f shop.mydbv ignore V010 coupons --reason "로그 테이블이라 키가 없음"
mydbv -f shop.mydbv unignore V010 coupons
```

- 빠른 수정이 있는 코드: V006(어느 쪽 타입에 맞출지), V012(64자로 줄이기), V013·V018(규칙 이름으로), V019(같은 이름 컬럼의 타입 맞추기), V020(모델의 규칙에 맞추기), V021(Virtual FK로), V022(중복 ID), V034(PostgreSQL: FK 컬럼에 인덱스 만들기), V035(다른 키와 겹치는 인덱스 지우기), V027(다른 DB 전용 부가 정보 지우기. 다른 DB의 타입은 빠른 수정이 없으니 맞는 타입을 사용자와 정해 고친다). `--list`로 고를 수 있는 것을 먼저 보여 주고, 사용자가 고른 `--option`으로 한다.
- 무시는 팀 전체에 보인다(모델 파일의 `ignored`). 사유를 사용자에게 받는다.
- V033(MariaDB 모델의 `NOT ENFORCED` 체크·함수식 인덱스 키 파트)은 그 DDL이 MariaDB에서 실패한다는 뜻이다. DDL은 그대로 쓰므로, 어느 것인지 사용자에게 보여 주고 어떻게 고칠지 묻는다.
- MariaDB 모델의 콜레이션: MySQL의 `_0900_` 콜레이션은 MariaDB 11.4부터라 V032 경고(10.11이면 DDL 실패), MariaDB에 아예 없는 것(`utf8mb4_ja_0900_as_cs` 등)은 V033 오류. MariaDB에 있는 콜레이션(`utf8mb4_uca1400_ai_ci`, `utf8mb4_unicode_ci` 등)으로 바꿀지 사용자에게 묻는다. MariaDB의 체크 이름은 테이블 안에서만 유일하면 된다(V013).
- MariaDB의 기록 남기기 테이블(`WITH SYSTEM VERSIONING`)은 테이블의 `systemVersioning`이다: `mydbv -f FILE table set shop.orders --system-versioning true`. 기간 컬럼을 이름으로 둔 테이블은 그 두 컬럼이 생성식 `ROW START`·`ROW END`이고, DDL이 `PERIOD FOR SYSTEM_TIME`을 다시 쓴다. MySQL 모델에서는 쓸 수 없다(V033). `uuid`(10.7)·`inet4`(10.10) 타입과 `_uca1400_` 콜레이션(10.10)은 10.6에서 DDL이 실패한다는 V032 경고가 난다.
- V018(이름 규칙과 다름)을 규칙 이름으로 바꾸면 DB에 있는 이름과 달라져 다음 가져오기에서 이름 변경 후보로 나온다. DB에서 가져온 이름이면 바꾸기 전에 사용자에게 묻는다.
- V023~V026(DDL에 그대로 나가는 타입 원문, 이름의 제어 문자, MySQL 부가 정보, 식)은 남이 만든 모델이 DDL에 다른 문장이나 주석을 넣으려는 것일 수 있다. 무시하거나 그 DDL을 실행하라고 하지 말고, 어느 값인지 사용자에게 보여 주고 고칠지 묻는다. DDL은 그 자리에 `/* unsafe text left out: run mydbv check */`를 써서 MySQL이 거부하게 한다.

## DB에 처음 접속해서 가져오기

접속 프로필을 만들고, 접속을 확인하고, 빈 모델에 가져온다. 프로필은 두 곳에 둘 수 있다. 팀이 함께 쓰는 접속은 저장소의 `mydbv.json`(`--profiles` 없이)에, 이 Mac에서만 쓰는 접속은 앱 데이터의 `connections.json`(`--profiles`로 그 파일의 절대 경로)에 둔다. 앱 데이터 폴더는 `~/Library/Application Support/io.myiam.apps.mydbv`이고, 개발 빌드 앱은 `….dev`를 쓴다.

1. **설정 파일.** 접속 값이 든 설정 파일(`.env`, Spring `application.yaml` 등)이 있으면 그것을 쓴다. 비밀번호가 설정 파일에 없으면(사용자만 알거나 메모·Markdown에 있음) `.env`를 만들어 주소·사용자처럼 비밀이 아닌 값은 직접 적고, 비밀번호는 `myconfig ask`로 받는다. 사용자가 MyConfig 앱에 입력하고 파일에는 토큰만 들어간다. 이 파일은 프로필이 가리키므로 지워지지 않는 곳(임시 폴더가 아닌 곳)에 둔다.

   ```bash
   # db.env: DB_URL=postgresql://db.example.com:5432/postgres?sslmode=require, DB_USER=app_reader (plain text)
   # MariaDB: DB_URL=mariadb://db.example.com:3306/shop (mysql:// and jdbc:mariadb:// work too; the server says which database it is)
   myconfig ask db.env --key DB_PASSWORD --prompt "The database password"
   ```

2. **프로필.** 설정 파일의 **키 이름**만 적는다. 어떤 키가 있는지 모르면 `mydbv import --from-file FILE --format env --list-keys`로 키 이름(과 MyConfig 토큰인지)만 본다. 값은 나오지 않는다. 경로는 절대 경로로. PostgreSQL이면 `--db postgres`, MariaDB면 `--db mariadb`, 가져올 스키마는 `--schemas`. MySQL과 MariaDB 중 어느 쪽인지는 접속한 서버가 정하고, MySQL 모델에 MariaDB 구조를 가져오면(반대도) 거부된다. 그때는 사용자에게 확인한 뒤 `mydbv -f FILE convert mariadb`로 모델의 DB를 먼저 바꾼다.

   ```bash
   mydbv profile set app-db --profiles "$HOME/Library/Application Support/io.myiam.apps.mydbv/connections.json" --name "App DB" --source myconfig --format env --settings-file /Users/me/work/db.env --key url=DB_URL --key user=DB_USER --key password=DB_PASSWORD --schemas public --db postgres
   mydbv profile show app-db --profiles "$HOME/Library/Application Support/io.myiam.apps.mydbv/connections.json"
   ```

   `profile show`의 `usable`이 `true`인지 본다.

3. **접속 확인.** `--test`는 서버 버전과 스키마마다 테이블 수만 보여 준다. 처음 `myconfig run`은 MyConfig 승인(Touch ID)을 기다린다. 사용자에게 MyConfig 앱을 보라고 알린다.

   ```bash
   mydbv import --profile app-db --profiles "$HOME/Library/Application Support/io.myiam.apps.mydbv/connections.json" --test
   ```

4. **가져오기.** 새 모델을 만들어 프로필을 연결하고, 비교해서 반영한다. `--base app:mac:ID`(이 Mac 접속. 팀 프로필은 `app:ID`, 개발 빌드 앱은 `app-dev:…`)는 앱이 두는 지난 가져오기 기준과 비교하고, 반영하면 새 기준을 남겨서 다음에 앱에서 가져올 때 이어진다. 처음에는 기준이 없다고 알린다.

   ```bash
   mydbv new app.mydbv --target postgres --database public --gui
   mydbv profile link app-db -f app.mydbv --profiles "$HOME/Library/Application Support/io.myiam.apps.mydbv/connections.json"
   mydbv import --profile app-db --profiles "$HOME/Library/Application Support/io.myiam.apps.mydbv/connections.json" --into app.mydbv --apply --base app:mac:app-db --gui
   mydbv check app.mydbv
   ```

   기존 모델에 가져올 때는 `--apply` 없이 `--into`로 바뀐 목록을 먼저 사용자에게 보여 준다(아래 "가져오기와 충돌"). 가져온 직후의 V018~V020(정보)은 DB에 있는 이름·타입이 모델 규칙과 다르다는 뜻이다. 고치면 DB와 달라지므로 사용자에게 묻기 전에는 고치지 않는다.

- 프로필 없이 한 번만 접속할 때는 `myconfig run --all-keys --env db.env -- mydbv import --env --test`처럼 쓴다. `--env`는 `MYDBV_DB_URL`·`MYDBV_DB_USER`·`MYDBV_DB_PASSWORD`를 읽는다. `myconfig run`은 토큰이 있는 키만 넘기므로 평문 키(주소, 사용자)도 넘기려면 `--all-keys`가 필요하다. 프로필(`--profile`)은 이것을 스스로 한다.
- 실제 DB에서 가져온 모델 파일은 사용자의 것이다. 다른 저장소(예: 이 도구의 `testdata/`)에 넣지 않고, 사용자가 정한 곳에 둔다.

**Supabase(호스팅 PostgreSQL)**

- 프로젝트 이름·`ref`·지역은 로그인된 `supabase projects list`로 알 수 있다. DB 비밀번호는 거기에 없다. 앱 백엔드의 `SUPABASE_URL`·service role key는 REST용이라 카탈로그에 닿지 않는다.
- 주소는 **Session pooler**: `postgresql://aws-N-REGION.pooler.supabase.com:5432/postgres?sslmode=require`, 사용자는 `postgres.REF`. 직접 주소 `db.REF.supabase.co`는 IPv6 전용이라 안 되는 망이 많다.
- pooler 묶음(`aws-0`, `aws-1` …)은 프로젝트마다 다르다. `tenant/user postgres.REF not found`이면 다른 번호로 바꿔 본다. 정확한 주소는 대시보드의 Connect에 있다.
- `auth`·`storage`·`realtime`·`cron`·`vault` 같은 Supabase 스키마가 함께 보이므로 `--schemas public`(앱이 쓰는 스키마)으로 좁힌다.

## 가져오기와 충돌

```bash
mydbv import --sql migrations --into shop.mydbv --json
mydbv import --sql migrations --into shop.mydbv --apply --check
mydbv import --sql schema.sql --db postgres --out pg.mydbv   # pg_dump --schema-only too; --db when there is no model to say
mydbv import --sql dump.sql --db mariadb --out maria.mydbv    # mariadb-dump --no-data
mydbv import --profile dev --into shop.mydbv
mydbv resolve shop.mydbv --json
```

- `--into`만 주면 비교만 한다. 고른 변경(`[+]`)은 삭제를 빼고 기본으로 골라진다. `--apply`(또는 `--select KEY…`)로 반영하기 전에 목록을 사용자에게 보여 준다.
- `--sql` 파일이 UTF-8이 아니어도 된다: EUC-KR(CP949), Shift_JIS, GB18030, Big5, UTF-16을 알아보고 표준 오류에 `read as EUC-KR`처럼 알린다. 미리 변환하지 말고, 무엇으로 읽었는지와 가져온 이름·주석이 깨지지 않았는지 확인한다.
- DB에서 이름이 바뀐 테이블·컬럼은 삭제 + 추가로 보인다. 같은 것이면 `--rename FROM=TO`(`db.table`, `db.table.column`)로 이어 주어 ID·관계·배치를 지킨다. 어느 것이 이름 변경인지는 사용자에게 묻는다.

  ```bash
  mydbv import --profile dev --into shop.mydbv --rename shop.member=shop.members --rename shop.orders.uid=shop.orders.user_id
  mydbv import --profile dev --into shop.mydbv --compare-cosmetic   # also ENGINE, ROW_FORMAT, charsets
  ```

- **마이그레이션 스크립트**: `--script`는 거꾸로 DB를 모델에 맞추는 SQL을 표준 출력에 쓴다(파일로 두려면 셸에서 `> migration.sql`). 모델 파일도 DB도 바꾸지 않는다.

  ```bash
  mydbv import --profile dev --into shop.mydbv --base app:dev --script
  mydbv import --profile dev --into shop.mydbv --script --select columnRemoved:shop.orders.note --json
  ```

  - `--base`를 주면 지난 가져오기 뒤 **모델에서** 고친 것만 들어간다. 없으면 다른 것 모두라서 DB에서만 바뀐 값도 모델 값으로 되돌린다. 기준이 있으면 꼭 준다.
  - 삭제(`…Added` 키: DB에만 있는 것)는 `--select`로 이름을 댈 때만 들어간다. 데이터가 사라지므로 사용자에게 먼저 묻는다.
  - 쓰는 모양은 모델의 DDL 기본값에 `--quote`·`--qualify`·`--no-use`·`--align`·`--mysql-cosmetic`·`--no-cautions`·`--no-transaction`을 얹는다. Flyway처럼 트랜잭션을 스스로 여는 도구로 실행할 PostgreSQL 스크립트에는 `--no-transaction`.
  - `-- CAUTION:` 줄과 표준 오류의 "not chosen", "left out"을 사용자에게 전한다. 이름이 바뀐 것이면 `--rename`을 함께 준다(아니면 빈 컬럼이 새로 생긴다).
- **설명(주석)**: 모델 설정 `compareComments`가 꺼져 있으면(`mydbv settings --json`) 설명만 다른 것은 비교에 나오지 않고, 양쪽 설명은 그대로 남는다. 이번만 다르게 보려면 `--compare-comments true|false`. 설정은 `mydbv -f FILE model set --compare-comments false`로 바꾸되, 끈 파일은 MyDbv 0.6.0 이하가 열지 못하므로 사용자에게 먼저 묻는다. DB에만 설명이 없는 항목은 `reason: emptyComment`로 나오고 저절로 골라지지 않는다.
- 모델에 담지 않는 것(뷰, MariaDB 시퀀스, PostgreSQL의 뷰·파티션 하위 테이블·외부 테이블·배타 제약)은 가져오지 않고 "left out"으로 알린다. 사용자에게 무엇이 빠졌는지 전한다.
- 모델의 `DEFAULT NULL`과 DB의 기본값 없음, 모델의 `uuid`와 MySQL·MariaDB의 `char(36)`, MariaDB의 `RESTRICT`와 `NO ACTION`, 같은 식을 다르게 적은 것(`lower`↔`lcase`, 괄호·형 변환)은 바뀐 것으로 나오지 않는다.
- `--profile`은 `mydbv.json`의 접속 프로필을 쓴다(이 Mac 접속은 `--profiles` 앱 `connections.json` 절대 경로와 함께). MyConfig 승인 창이 뜰 수 있다. 종료 코드 3이면 MyConfig 앱이 잠겼거나 승인이 거절된 것이니 사용자에게 알린다.
- `resolve`는 Git 인덱스의 세 버전을 구조 병합한다. 남은 충돌이 있으면 종료 코드 1이고 `conflicts`에 남는다. `git add`는 사용자가 한다.
- 파일에 충돌 표식이 없으면(사용자가 손으로 병합했을 수 있음) `resolve`는 쓰지 않고 종료 코드 2로 멈춘다. `--force`는 사용자가 원할 때만 쓴다(원래 파일은 `FILE.orig`로 남는다).
- `--profile`·`--from-file`은 설정 파일의 `${NAME}`이나 키가 가리키는 환경 변수를 `--allow-env NAME`으로 허락한 것만 읽는다. 허락할 이름은 사용자에게 받는다(설정 파일이 고른 이름을 그대로 허락하지 않는다).

남은 충돌은 하나씩 고른다. `conflict ls`로 공통 조상(`base`)·현재(`ours`)·들어오는 쪽(`theirs`) 값을 사용자에게 보여 주고, **어느 쪽을 쓸지는 사용자가 정한다**.

```bash
mydbv -f shop.mydbv conflict ls --json
mydbv -f shop.mydbv conflict take tables/t_5h2j8k4m6z/columns/c_4r5t6y7w8k/type --side theirs --check
mydbv -f shop.mydbv conflict take tables/t_5h2j8k4m6z/columns/c_4r5t6y7w8k/type --side value --value '"varchar(40)"'
mydbv -f shop.mydbv conflict take --all --side ours
```

- 종류가 `validation`(병합 뒤 생긴 검사 오류)인 충돌은 `take`로 처리됨 표시만 한다. 오류는 다른 편집 명령으로 고친다.
- 충돌이 모두 없어지면 `mydbv check`로 확인하고, 사용자가 `git add`한다.

## 앱 화면 조작 (`mydbv ui`)

사용자가 앱에서 하는 일을 대신 보여 주거나 할 때 쓴다(ADR-0018): 메뉴·단축키·명령 팔레트의 모든 동작, 키, 글자 입력, 테이블 고르기, 보기 옮기기, 레이아웃 탭. 모델 파일(`-f`)이 앱에 열려 있지 않으면 앱에서 연다. 명령마다 창의 상태(레이아웃, 컬럼 수준, 카메라, 선택, 열린 패널·대화상자, 포커스, 저장 안 됨, 알림)를 돌려주므로, 다음 단계는 그것을 보고 정한다.

```bash
mydbv ui actions --json                          # every action id, its group, scope and keys (no app needed)
mydbv -f app.mydbv ui state --json               # what the window shows now
mydbv -f app.mydbv ui run columns_names fit_all  # actions, as their menu items run them
mydbv -f app.mydbv ui select public.users --json # choose and show; --column users.email, --relation orders:orders_fk01
mydbv -f app.mydbv ui select --group 주문         # a group by itself; then ui run fit_all fills the view with it, ui run ddl starts on its tables
mydbv -f app.mydbv ui camera --zoom 1.5 --center 800,600
mydbv -f app.mydbv ui camera --fit selection      # or all; the action fit_all goes by what is chosen, if anything
mydbv -f app.mydbv ui layout Main
mydbv -f app.mydbv ui find users --go            # open Find, type, Enter
mydbv -f app.mydbv ui key Escape                 # keys as the menus write them; an action's key runs it
mydbv -f app.mydbv ui type "audit_log"           # into the field with the focus
mydbv -f app.mydbv ui do steps.json --json       # several steps in one request
mydbv -f app.mydbv ui select public.users
mydbv -f app.mydbv ui run show_comments           # the comments of the chosen table, beside it (0.8.0)
mydbv -f app.mydbv ui select --column orders.user_id
mydbv -f app.mydbv ui run follow_relation         # to the table at the other end; follow_back returns
mydbv -f app.mydbv ui run db_tabs                 # each table's database name over it (D, two or more databases); again hides them
mydbv -f app.mydbv ui run save
```

- **모델을 바꾸는 일은 편집 명령이나 `put`으로 한다.** `ui`는 보여 주기와 화면에서만 되는 일(보기, 선택, 찾기, 대화상자 열기)에 쓴다. 편집 명령도 열린 창이 받아 되돌리기 한 칸이 되므로(ADR-0017) 같은 효과가 난다.
- `ui` 단계로 만든 편집(`ui run layout_arrange`, `ui key Backspace` …)은 사람이 한 편집처럼 저장되지 않은 채 남고, 그동안 편집 명령은 종료 코드 4로 거부된다. 끝나면 `ui run save`를 하거나 사용자에게 알린다.
- 창에 사용자의 저장하지 않은 변경이 있어 편집 명령이 거부되면 아래 "저장하지 않은 변경이 있을 때"대로 저장할지 묻고, 사용자가 저장하라고 하면 저장한 뒤 이어서 한다. 저장하지 않겠다고 하면, 사용자가 요청한 보기 바꾸기·정렬은 `ui run columns_names layout_arrange_layers_lr`처럼 창에서 할 수 있다. 끝나면 저장되지 않은 채라는 것과 ⌘S·⌘Z를 알린다.
- `do`의 단계: `{"do": "action", "action": ID}`, `{"do": "key", "keys": "Cmd+F"}`, `{"do": "type", "text": "…"}`, `{"do": "select", "tables": […], "column": "t.c", "relation": "t:name", "add": true}`(그룹은 `{"do": "select", "group": "주문"}`로 따로), `{"do": "camera", "fit": "all", "zoom": 1, "center": [x, y]}`, `{"do": "layout", "name": "Main"}`, `{"do": "wait", "ms": 200}`. 대화상자를 열고 바로 입력할 때는 사이에 `wait`를 둔다.
- 결과의 `steps[].ok`가 false면 `message`에 까닭이 있다(고른 것이 없어 동작이 받지 않음, 포커스 있는 입력란 없음, 모르는 이름). 그 단계 뒤의 상태를 보고 다시 한다. 하지 못한 단계가 있으면 종료 코드 1.
- 조작하는 동안 창에는 "명령줄에서 조작하는 중" 표시와 멈추기 단추가 뜬다. 사용자가 멈추면 다시 허용할 때까지 `ui`와 편집이 모두 종료 코드 3("the user stopped command-line control")으로 거부된다. 다시 시도하지 말고 사용자에게 알린다.
- 다루는 것은 문서 창이다. DDL·모델 설정·DB와 비교(가져오기·마이그레이션 스크립트) 창은 동작(`ddl`, `model_settings`, `import_db`, `migration_script`)으로 열 수 있지만 그 안은 다루지 않는다. `cut`·`copy`·`paste`는 앱이 막으면 하지 못한다(단계 결과로 알림).
- "the MyDbv app did not answer … or its setting \"Accept command-line requests\" is off"(종료 코드 2)이면 앱이 꺼져 있거나 사용자가 앱 설정 › 일반의 "명령줄 요청 받기"를 끈 것이다. 켜 달라고 사용자에게 부탁한다(대신 켜지 않는다). 꺼져 있는 동안 편집 명령은 앱을 거치지 않고 파일을 쓴다.
- `state.open`에 `update`가 있으면 앱이 새 버전을 설치할지 묻고 있는 것이다. 사용자가 "나중에"나 "설치하고 다시 시작"을 고를 때까지 `ui run`은 거부된다. 대신 고르지 말고 사용자에게 알린다.
- `--front`는 창을 앞으로 가져와 포커스를 가져간다. 사용자가 다른 일을 하고 있으면 쓰지 않는다.
- 앱의 "새 모델"(⌘N)은 처음 저장할 때까지 파일이 없는 창이다(제목 "새 모델.mydbv"). 파일이 없으니 `-f`로 가리킬 수 없다. CLI로 다뤄야 하면 사용자에게 먼저 저장해 달라고 하거나, `mydbv new FILE --gui`로 파일이 있는 새 창을 연다.
- 테이블 주석은 확대 50% 이상에서만 글자로 보이고, 그 아래(10% 이상)에서는 낱말 모양의 흐린 막대로 보인다. 사용자가 주석이 안 보인다고 하면 `ui state`의 `camera.zoom`을 보고 알려 준다(`ui camera --zoom 0.6`). 컬럼 주석은 테이블 안에 늘 그려 두지 않고 필요할 때 띄운다(0.8.0부터): 사용자는 컬럼에 마우스를 올리거나(말풍선) 테이블 위에서 ⌥를 누르거나 I를 누르고, 테이블 편집 창과 찾기 결과에도 보인다. CLI로는 테이블을 고르고 `show_comments`(I)를 실행하면 모든 컬럼의 설명 판이 그 테이블 옆에 뜬다(다시 실행하거나 `ui key Escape`로 닫음).
- 관계를 따라가며 보여 줄 때는 컬럼을 고르고 `follow_relation`(G)으로 반대쪽 테이블로 간다. 다시 실행하면 다음 곳, `follow_back`(⇧G)은 온 길을 되돌아간다.

## 비교와 그 밖의 명령

```bash
mydbv diff old.mydbv shop.mydbv
mydbv diff old.mydbv shop.mydbv --json --exit-code
mydbv diff old.mydbv shop.mydbv --script
mydbv -f shop.mydbv revert --from old.mydbv shop.orders.status --check
mydbv open shop.mydbv
mydbv --gui new models/billing.mydbv
mydbv --gui -f models/billing.mydbv table add invoices --layout Main
mydbv sample --tables 300 --seed 1 --out big.mydbv
```

- `diff`는 두 파일을 ID로 맞춰 이름으로 보여 준다(추가 `+`, 삭제 `-`, 이름 변경·변경·이동 `~`). 레이아웃 위 테이블 이동은 개수만 나오고 `--positions`면 하나씩 나온다. 브랜치와 비교할 때는 `git difftool -y -x "mydbv diff" main -- shop.mydbv`.
- `diff --script`는 앞 버전으로 만든 DB를 뒤 버전에 맞추는 ALTER를 쓴다(실행하지 않음). 이름 변경은 ID로 알아 `RENAME`으로 쓴다. 지난 커밋과 비교하려면 `git show HEAD~1:shop.mydbv > old.mydbv`로 꺼낸다. 삭제는 넣지 않고 표준 오류에 `not chosen:`으로 알린다. 넣으려면 사용자에게 확인한 뒤 `--select`에 **넣을 키를 모두** 적는다(추천대로 고른 것도 함께). 새 데이터베이스의 `CREATE DATABASE`와 데이터베이스 이름 변경은 쓰지 않으니 따로 알린다.
- `revert --from OLD`는 OLD 뒤로 바뀐 것을 골라 되돌린다. 고르는 값은 `mydbv diff OLD FILE`이 보여 주는 이름(그 대상의 변경 모두)이나 `diff --json`의 `key`(변경 하나)이고, `--all`이면 모두다. 되돌리는 데 필요한 다른 변경도 함께 되돌리고 `also:`로 알린다. 먼저 `--check`로 무엇이 바뀌는지 보고, `--all`은 사용자가 원할 때만 쓴다. 사용자가 파일 전체를 되돌려 달라고 하지 않았으면 `git checkout` 대신 이것으로 필요한 것만 되돌린다.
- `open`은 macOS의 MyDbv 앱에서 연다. 앱이 없으면 종료 코드 2.
- **앱에 열린 파일은 그 창이 받는다**(ADR-0017): 고치는 파일이 MyDbv 앱에 열려 있으면 편집 명령은 파일을 쓰지 않고 그 창에 보낸다. 창은 앱에서 한 편집처럼 바꾸고(도구 막대의 모두·키만·이름만도 같이), 바뀐 테이블에 효과와 알림을 보이고, 저장한다. 사용자는 앱에서 되돌리기 한 번으로 되돌릴 수 있다. `--json` 결과의 `app: true`가 창이 받았다는 뜻이다. `--gui`를 붙이지 않아도 그렇다.
  - 종료 코드 4에 "the MyDbv app has unsaved changes"이면 그 창에 사용자의 저장하지 않은 변경이 있거나, 창이 복구 사본을 되살릴지 묻고 있어 아무것도 쓰지 않은 것이다. 묻지 않고 저장하거나 `--no-gui`로 덮어쓰지 않는다. 아래 "저장하지 않은 변경이 있을 때"대로 한다.
  - **저장하지 않은 변경이 있을 때** (종료 코드 4, "the MyDbv app has unsaved changes"):
    1. `mydbv -f FILE ui state --json`으로 창을 본다(`--front`는 쓰지 않는다).
    2. `unsaved`가 `true`면 사용자에게 묻는다(질문 도구가 있으면 그것으로). 앱 창에 저장하지 않은 변경이 있어 작업을 하지 못했다는 것, 저장하면 그 변경도 함께 파일에 들어간다는 것을 알리고 "저장하고 계속"과 "앱에서 직접 정리(저장 ⌘S·되돌리기 ⌘Z) 뒤 알려 주기" 중에서 고르게 한다.
    3. "저장하고 계속"이면 `mydbv -f FILE ui run save --json`을 하고 결과의 `state.unsaved`가 `false`인지 본다. 저장되면 하던 작업을 **처음부터** 다시 한다. 파일에 사용자의 변경이 들어왔으므로 `export`(또는 `show`)로 다시 읽어 새 `hash`를 받고, `put --plan`·`--check`를 다시 보여 준다. 사용자의 변경과 같은 테이블·컬럼을 고치게 되면 그것도 알린다.
    4. 저장되지 않았으면(`steps[].ok`가 `false`이거나 `unsaved`가 그대로) `message`와 열린 대화상자(`state.open`)를 사용자에게 알리고 기다린다. 사용자가 직접 정리하겠다고 해도 기다렸다가, 알려 주면 처음부터 다시 한다.
    5. `unsaved`가 `false`인데 거부됐으면 창이 복구 사본을 되살릴지 묻고 있는 것이다. 저장으로 풀리지 않는다. 사용자가 앱에서 고르게 하고(대신 고르지 않는다) 기다린다.
    6. 사용자가 "앞으로는 묻지 말고 저장"이라고 하면 그 대화 동안은 묻지 않고 3을 하고, 저장했다고 알린다.
  - `--no-gui`(또는 `MYDBV_GUI=0`)는 앱을 전혀 건드리지 않는다(파일을 쓰고, 열린 창은 파일을 다시 읽어 되돌리기가 이어지지 않는다). 사용자가 원할 때만 쓴다.
- **GUI 모드**: 사용자가 바뀌는 모습을 앱에서 보고 싶어 하면 명령에 `--gui`를 붙인다(또는 환경에 `MYDBV_GUI=1`). 열린 창은 바뀐 곳으로 카메라를 옮겨 보여 주고, 열려 있지 않은 파일은 쓴 뒤 앱에서 연다(`new`는 창을 앞으로, 편집은 터미널 포커스를 뺏지 않게 뒤에서). `--check`와 읽기 명령은 열지 않고, 앱이 없어도 명령은 성공한다(표준 오류에 한 줄).
  - 자리가 바뀐 테이블(`layout arrange`·`tidy`·`shift`, `put`의 `at`)은 그룹 상자·선과 함께 새 자리로 0.65초 미끄러져 가고, 바뀐 곳의 빛은 도착한 뒤 돈다. 사용자가 앱 설정 › 모양 › 효과를 껐거나 macOS "동작 줄이기"를 켰으면 움직임 없이 바로 바뀐다. 그룹으로 묶기만 하면 자리가 그대로라 움직임은 없다(상자만 생김).
  - `open`은 파일을 열기만 한다. 가져오기·정렬·그룹이 화면에 나타나는 모습을 보여 주려면 `new --gui`로 빈 창을 먼저 띄우고, 그다음 쓰는 명령(`import --apply`, `put`, `layout arrange` …)마다 `--gui`를 붙인다.
  - 창이 터미널에 가려 있으면 효과를 놓치므로, 사용자가 보려 하면 창이 보이게 해 달라고 알린다. 효과가 실제로 보였는지는 사용자만 안다. 확인하지 못했으면 그렇게 말한다.
  - 열려 있지 않은 파일을 열 때(`--gui`, `open`, `ui`)는 먼저 명령줄 요청을 받는 앱(소켓 `cli.sock`)에 연다. `pnpm tauri dev`로 뜬 개발 앱도 된다. 창이 파일을 읽은 뒤 답하므로 바로 이어지는 편집이 그 창에 닿는다. 받는 앱이 없을 때만 앱을 찾아 띄운다: `MYDBV_APP`(앱 번들 경로), 이 CLI를 품은 번들, `/Applications`·`~/Applications` 순. 개발 빌드는 `target/debug/mydbv`가 개발 앱 데이터(`….dev`)의 소켓을 쓴다. 번들로 띄워야 하면 `pnpm tauri build --debug --bundles app`으로 만든 `app/src-tauri/target/debug/bundle/macos/MyDbv.app`을 `MYDBV_APP`로 준다. 개발 빌드 앱 둘이 함께 뜨면 먼저 뜬 쪽만 CLI 요청을 받는다.
  - 앱 코드를 바꾼 뒤 이미 열린 창은 예전 화면 코드(다이어그램 엔진은 Worker)를 쓸 수 있다. 새 동작을 보여 주려면 창을 닫고(`ui run close_window`, 저장하지 않은 변경이 없을 때만) 다시 연다(`mydbv open FILE`).
- 테이블을 여러 개 만들 때는 `apply` 하나로 넣는다. 한 변경에서 넣은 테이블끼리 FK 묶음으로 배치되고(하나씩 넣으면 줄 단위로만 놓인다), GUI 모드에서는 한 번에 보인다.

- `sample`은 성능 측정이나 시험용으로 만든 모델이다. 실제 스키마가 아니다.

## 종료 코드

| 코드 | 뜻 | 다음 행동 |
|---|---|---|
| 0 | 성공 | |
| 1 | 검사 실패, 충돌 남음, 오류가 새로 생겨 쓰지 않음 | `newErrors`나 `issues`를 사용자에게 보여 준다 |
| 2 | 사용법 오류, 대상 없음·여럿 | `mydbv schema`를 보고 고친다. 후보가 있으면 하나로 다시 |
| 3 | 접속·승인 필요, 또는 사용자가 앱 창에서 명령줄 조작을 멈춤 | 사용자에게 MyConfig 앱이나 DB 접속을 확인하게 한다. 멈춤이면 다시 허용할 때까지 기다린다 |
| 4 | 그 사이 파일이 바뀜, 또는 파일을 연 앱 창에 저장하지 않은 변경이 있음 | 다시 읽고(`show`) 처음부터. 앱 창 때문이면 저장할지 사용자에게 묻고, 저장하면 다시 읽고 처음부터("저장하지 않은 변경이 있을 때") |
| 5 | 읽을 수 없는 파일 | 충돌 표식이면 `resolve` |
| 6 | 더 새 `formatVersion` | mydbv를 업데이트하도록 안내 |
