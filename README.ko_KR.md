# 누가 Starstruck을 받는가? 공개 이벤트 로그로 GitHub의 비공개 규칙을 역추적하다

> 작성 2026-06-16. 근거는 GitHub 프로필과 REST API, Wayback Machine, 그리고 GH Archive 공개 이벤트
> 로그(ClickHouse `github_events` 데이터셋)에서 나왔다.

<p align="center">🇺🇸 <a href="README.en_US.md">English (US)</a> / 🇰🇷 <b>한국어</b></p>

## 질문

GitHub의 Starstruck 업적은 "내가 만든 레포"가 별 16, 128, 512, 4096개를 넘으면 주어진다(기본, 브론즈,
실버, 골드). 그런데 그 레포가 개인 계정이 아니라 **조직(organization)** 밑에 있으면, 배지는 누가 받으며
애초에 카운트는 되는가? GitHub은 이를 문서화한 적이 없고, 대부분의 가이드는 같은 전제를 되풀이한다. 개인
레포만 카운트된다는 것이다.

그 전제는 틀렸다. 배지는 그 레포를 **만든 사람**을 따라간다. 만든 사람이 개인적으로 소유하지 않은 조직 안에
있어도 마찬가지다. 저자가 이를 우연히 알게 된 경위와, 공개 기록으로 어떻게 증명했는지를 아래에 적는다.

## 발단

저자는 줄곧 Starstruck이 개인 레포에서만 나온다고 믿어 왔다. 그러다 gorillamoe의 프로젝트 하나에 PR을
넣었고, 그의 프로필을 보다가 Starstruck 배지가 바로 그 레포를 가리키고 있는 것을 확인했다. 그 레포는 그의
개인 계정이 아니라 `mistweaverco` 조직 밑에 있었다. 저자가 배지에 대해 알던 것과 정면으로 어긋났고, 그래서
진짜 규칙을 찾아 나섰다. gorillamoe가 Case 01과 02인 이유가 이것이다. 그의 프로필이 이 질문의 출발점이었다.

## 답

핵심은 그 레포의 생성자냐 아니냐이지, 조직 owner나 member냐가 아니다.

- 개인적으로 소유하지 않은 조직 안에서 레포를 직접 만들었더라도, 조직이 소유한 상태로 임계치를 넘으면
  배지는 개인 프로필에 붙는다.
- 인기 레포를 만들지 않고 조직에 owner나 member로 들어가기만 하면 아무것도 받지 못한다. 그 간극이 답 없이
  오래 남아 있는 GitHub 기능 요청의 주제다.
- 배지는 생성자에게 묶인다. 한 번 받으면 나중에 레포가 이관돼도 그 사람 프로필에 남는다.

## 어떻게 증명했나

어려운 부분은 "조직에서 생성"과 "개인에서 만들어 이관"을 구분하고, 레포가 임계치를 넘는 바로 그 순간에 조직
소유였음을 보이는 것이다. 세 가지 소스를 함께 쓰면 결론이 난다. 이는
["Six Million (Suspected) Fake Stars on GitHub"](https://arxiv.org/abs/2412.13459) 연구진(ICSE 2026)과
[Dagster의 fake-star detector](https://github.com/dagster-io/fake-star-detector)가 쓰는 바로 그 GH Archive
포렌식을, 질문만 바꾸어 적용한 것이다.

1. 라이브 HTTP 리다이렉트 확인. GitHub은 이관 후 옛 경로에 영구 301 리다이렉트를 남긴다. 따라서
   `user/repo`가 리다이렉트 없이 404를 반환하면 그 레포는 거기 있었던 적이 거의 없다. 대조군으로,
   `GoogleCloudPlatform/kubernetes`나 `joyent/node` 같은 10년 된 이관도 지금까지 리다이렉트된다.
   리다이렉트가 그만큼 오래 유지된다는 뜻이다.
2. Wayback Machine. 스냅샷이 있으면 특정 시점·URL에 그 페이지가 살아 있었음을 증명하니, 존재를 입증하는
   증거로는 강하다. 반대로 부재를 입증하는 증거로는 약하다. 수집이 불완전하기 때문이다. 여기서는 조직 URL의
   과거 별 개수를 읽는 데 사용했다.
3. GH Archive 이벤트 로그, 결정타다. 모든 공개 이벤트(별은 `WatchEvent`, 레포 생성은 `CreateEvent` 등)는 그
   순간의 레포 이름과 함께 append-only로 기록되고, 이관이 일어나도 과거 이벤트는 다시 쓰이지 않는다. 따라서
   `CreateEvent (ref_type=repository)`는 레포가 어디서 누구 손에 처음 만들어졌는지를 보여주고, 별 하나하나는
   찍힐 당시 레포가 달고 있던 이름을 지닌다.

### 빠져나갈 구멍을 막는 증거

뻔한 반론이 있다. 생성자가 잠깐 개인 계정으로 이관해 거기서 임계치를 넘긴 뒤 다시 되돌렸다면 사실상 개인으로
받은 것 아니냐는 것이다. 이벤트 로그가 이를 배제한다. 4096개(골드)를 넘긴 `mistweaverco/bananas`를 보자.
돌파 구간 내내 매일의 별이 전부 `mistweaverco/bananas` 이름으로 기록돼 있다.

```
02-24: 104   02-25: 93   02-26: 163   02-27: 111
02-28: 45    03-01: 21   03-02: 28    03-03: 76
```

`gorillamoe/bananas`는 아카이브 전체에서 이벤트가 0건이고, 그 구간에 별을 받은 `*/bananas` 레포는 조직 것
하나뿐이었다. 이관 시나리오가 성립하려면 돌파를 만든 하루 약 100개의 별이 개인 이름으로 찍혀 있어야 하는데,
하나도 없다.

두 번째 예가 더 날카롭다. Chakra UI는 한때 같은 이름의 레포 두 개로 존재했다. 먼저 생긴 개인
`segunadebayo/chakra-ui`와 조직 `chakra-ui/chakra-ui`다. 조직 레포는 2019-09-04 14:33에 16개를 넘었고, 개인
레포는 그보다 약 19시간 뒤인 2019-09-05 09:52에 넘었다. 업적은 어느 레포든 마일스톤에 먼저 닿은 쪽이
가져가므로, 조직 레포가 19시간 차로 배지를 가져갔고, GitHub의 achievement-detail 페이지도 조직 레포만
가리킨다.

## 케이스

열세 명에 걸친 열네 개 레포다. 각자 조직 안에서 직접 만들었고, 각자 조직이 소유한 상태에서 생성자가
Starstruck 티어를 획득했다. 정확한 티어 돌파 시각과 레포별 검증은 [`cases/`](cases/README.md)에 있다. 모두
같은 다섯 가지 테스트를 통과한다. 조직 생성 `CreateEvent`, 티어를 가져갈 만큼 크지 않거나 아예 없는 개인
이름 트윈, 전부 조직 이름으로 기록된 티어 돌파, basename 전수 catch-all, 그리고 조직 레포를 가리키는 GitHub
achievement-detail 페이지다.

| #   | 생성자          | 조직 레포                       | 별   | 최고 티어 |
| --- | --------------- | ------------------------------- | ---- | --------- |
| 01  | gorillamoe      | mistweaverco/kulala.nvim        | 2.1k | 실버      |
| 02  | gorillamoe      | mistweaverco/bananas            | 6.2k | 골드      |
| 03  | jmikrut         | payloadcms/payload              | 43k  | 골드      |
| 04  | timothycarambat | Mintplex-Labs/anything-llm      | 62k  | 골드      |
| 05  | rubenfiszel     | windmill-labs/windmill          | 17k  | 골드      |
| 06  | Pocco81         | catppuccin/catppuccin           | 19k  | 골드      |
| 07  | cart            | bevyengine/bevy                 | 47k  | 골드      |
| 08  | Fenny           | gofiber/fiber                   | 40k  | 골드      |
| 09  | ishaan-jaff     | BerriAI/litellm                 | 51k  | 골드      |
| 10  | vigoux          | nvim-treesitter/nvim-treesitter | 14k  | 골드      |
| 11  | danielhanchen   | unslothai/unsloth               | 67k  | 골드      |
| 12  | eldadfux        | appwrite/appwrite               | 56k  | 골드      |
| 13  | segunadebayo    | chakra-ui/chakra-ui             | 40k  | 골드      |
| 14  | Rich-Harris     | gobblejs/gobble                 | 330  | 브론즈    |

케이스는 2014년부터 2024년까지 Rust, JavaScript/TypeScript, Go, Python, Neovim 플러그인에 걸쳐 있다. 한
사례에 기대지 않고 독립적으로 반복된다.

### 제외한 후보와 반례

두 후보는 기준을 통과하지 못해 [`cases/00-excluded.md`](cases/00-excluded.md)에 정리했다. `carllerche`는
배지가 `rust-lang/cargo`를 가리키는데, 그것은 그가 만든 레포가 아니다. `juliusmarminge`는
`t3-oss/create-t3-turbo`에 조직 생성 이벤트가 없으니, 조직에서 태어난 것이 아니라 이관된 것이다.

유명한 조직 레포 상당수는 조직 `CreateEvent` 자체가 나오지 않았다. 개인 계정에서 만들어 조직으로 이관했다는
뜻이고, 이는 다른 경로다. `oven-sh/bun`, `ollama/ollama`, `withastro/astro`, `biomejs/biome`,
`zed-industries/zed`, `vitejs/vite`, `langchain-ai/langchain`(옛 `hwchase17/langchain`) 등이 그렇다.

## 직접 해보기

같은 방법이 임의의 유저나 레포에 통한다. 첫 명령에 사람을 넣으면 그 사람 배지가 어떤 레포를 가리키는지
보이고, 나머지에 레포를 넣으면 그것이 어디서 만들어졌고 별마다 어떤 이름을 달고 있었는지 보인다.

```bash
# 이 유저의 Starstruck은 어떤 레포를 가리키나? 결과에 조직 owner가 나오면 조직 레포로 받은 배지다.
curl -s -H "Turbo-Frame: achievement-detail" -H "X-Requested-With: XMLHttpRequest" \
  "https://github.com/users/<USER>/achievements/starstruck/detail?hovercard=1" \
  | grep -oE '[A-Za-z0-9._-]+/[A-Za-z0-9._-]+'
```

```bash
ch() { curl -s 'https://play.clickhouse.com/?user=play&default_format=TabSeparatedWithNames' --data-binary "$1"; }

# 레포가 어디서 누구 손에 처음 만들어졌나? repo_name의 owner가 생성 위치, actor가 생성자다.
ch "SELECT created_at, repo_name, actor_login
    FROM github_events
    WHERE event_type='CreateEvent' AND ref_type='repository' AND repo_name='<ORG>/<REPO>'"

# 개인 사본이 존재한 적이 있거나 별을 받은 적이 있나?
ch "SELECT count() FROM github_events WHERE repo_name='<USER>/<REPO>'"

# 구간별 일별 별과 그 별이 기록된 이름.
ch "SELECT toDate(created_at) AS d, countIf(event_type='WatchEvent') AS stars
    FROM github_events
    WHERE repo_name='<ORG>/<REPO>' AND created_at BETWEEN '<from>' AND '<to>'
    GROUP BY d ORDER BY d"
```

```bash
# 이관 흔적: 404 + 리다이렉트 0이면 그 경로에 레포가 있었던 적이 없다는 뜻.
curl -s -L -o /dev/null -w "code=%{http_code} redirects=%{num_redirects}\n" "https://github.com/<USER>/<REPO>"
```

## 한계

- GitHub은 이 규칙을 문서화하지 않는다. "생성자가 받는다"는 것도 명세가 아니라 동작에서 역으로 도출한
  것이라, GitHub이 언제든 바꿀 수 있다.
- achievement-detail 페이지는 각 티어에 처음 닿은 레포 하나만 보여준다. 따라서 더 오래된 레포가 그 슬롯을
  이미 채웠다면 생성자의 대표 조직 레포가 보이지 않을 수 있다. Rich Harris가 가장 분명한 예다. 그는
  `sveltejs/svelte`를 조직에서 만들었지만, 그의 배지에는 더 오래된 레포들이 뜬다.
- Wayback 스냅샷이 없다는 것은 아무것도 증명하지 않는다. 여기서 결정적인 주장은 전부 GH Archive 이벤트
  기록과 GitHub 자체의 생성·배지 데이터에 기댄다.

## 라이선스

이 글은 [CC BY 4.0](LICENSE) 라이선스로 공개된다.

© 2026 Han Damin ([@miniex](https://github.com/miniex))
