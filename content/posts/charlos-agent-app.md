---
title: "AI 에이전트가 화면을 만드는 앱과 텔레그램 채팅 동기화"
description: 텔레그램으로 쓰던 개인 AI 에이전트에 웹 앱을 붙였다. 스킬마다 손으로 만들던 화면을 스키마 기반 렌더러 하나로 바꾸고, 에이전트가 레이아웃까지 고르게 하고, 웹 채팅을 텔레그램과 같은 세션으로 묶은 기록.
date: 2026-11-30
tags: [nextjs, nestjs, sse, ai-agent, case-study]
keywords: [AI 에이전트 대시보드, Hermes agent, 텔레그램 봇 웹 연동, 제네릭 컬렉션 API, 스키마 기반 렌더링, generative UI, Server-Sent Events, EventSource 프록시, Next.js Route Handler, NestJS SSE, 채팅 동기화]
draft: true
aiDraft: true
---

Charlos 는 맥미니에서 도는 개인 AI 에이전트다([Hermes agent](https://github.com/NousResearch/hermes-agent) 위에 스킬을 얹었다). 원래는 텔레그램으로만 대화했고, 에이전트가 모은 데이터(가볼 곳, 장바구니, 뉴스 브리핑, 레시피)를 볼 화면이 필요해서 웹 앱을 만들었다. 프론트는 Next.js 16(App Router, React 19.2), 백엔드는 NestJS + Prisma + Supabase 다.

이 글은 처음 화면을 만든 시점부터 지금까지 구조가 세 번 바뀐 과정을 결과 위주로 정리한다.

1. 스킬마다 화면과 API 를 손으로 만들었다.
2. 에이전트가 데이터 구조를 등록하면 웹이 알아서 그리게 바꿨다.
3. 웹 채팅을 붙이되, 텔레그램과 같은 대화가 되게 했다.

![전체 구조: 텔레그램, Hermes 게이트웨이, NestJS 백엔드, Next.js 웹](/images/charlos/arch.webp)

글의 앱 스크린샷은 실제 앱을 영어 데모 데이터로 띄워 찍었다.

## 1단계: 스킬마다 손으로 만든 화면

6월 초(백엔드 6/7, 프론트 6/9)에 시작했다. 디자인은 별도 도구에서 HTML 핸드오프로 받았고, 프론트 저장소의 `AGENTS.md` 에 규칙을 적어 두었다. 핸드오프와 픽셀 단위로 같게 만들 것, 컴포넌트 하나에 `*.module.scss` 하나, 색·간격은 토큰으로만 쓸 것, Hermes 호출은 `src/lib/hermes/` 에만 둘 것.

백엔드는 도메인마다 모듈이었다. `places`, `food`, `cart`, `fridge`, `briefing` 이 각자 컨트롤러·서비스·DTO·테이블을 갖고, 에이전트 쪽에도 스킬이 하나씩(`shopping-list`, `food-tracker`, `saved-places` …) 있었다. 프론트에는 `/places`, `/diet`, `/groceries`, `/fridge`, `/briefing` 같은 화면이 하나씩 있었다.

동작은 했지만 새 스킬을 하나 만들 때마다 세 군데를 고쳐야 했다. 에이전트 스킬, 백엔드 모듈, 프론트 화면이다. 에이전트는 대화 중에 새 스킬을 만들 수 있는데, 그 결과를 보려면 매번 내가 코드를 써야 했다.

## 2단계: 데이터 구조를 받는 API 하나

7월 8일에 방향을 바꿨다. 에이전트가 "이런 모양의 데이터를 저장하겠다"고 등록하면, 백엔드는 그대로 받아 두고 웹은 그 구조를 보고 그린다.

### 컬렉션과 아이템

테이블은 두 개다. `collections` 에는 이름, 표시 이름, 아이콘, 스키마(필드 목록 + 기본 레이아웃)가 들어가고, `collection_items` 에는 아이템 데이터가 JSON 으로 들어간다. API 는 `/api/collections` CRUD 와 `/api/collections/:name/items` 뿐이다. 백엔드 커밋 하나(+1,075줄)로 들어갔다.

에이전트가 어떤 스키마를 만들어도 웹이 그릴 수 있어야 하므로, 필드 타입은 7개로 막았다.

```ts title="Hermes_BE/src/collections/schema.util.ts" {1,6-10}
export const FIELD_TYPES = ['text', 'link', 'image', 'tag', 'date', 'number', 'boolean'] as const;

if (typeof type !== 'string' || !(FIELD_TYPES as readonly string[]).includes(type)) {
  bad(
    `필드 "${key}" 의 type "${String(type)}" 은 허용되지 않습니다. ` +
      `허용 type: ${FIELD_TYPES.join(', ')}. 이 목록 중 하나로 수정해 재시도하세요.`,
    { allowed_types: [...FIELD_TYPES] },
  );
}
```

- 400 응답에 허용 값 목록을 항상 넣는다. 에이전트가 에러를 읽고 요청을 고쳐 다시 보내게 하려는 것이다. 에이전트 스킬 문서에도 "400 이 오면 `details.allowed_types` 를 읽고 고쳐서 재시도" 라고 적었다.
- 아이템에 스키마에 없는 key 가 오면 같은 방식으로 `allowed_keys` 를 담아 400 을 준다. 일부 key 가 빠진 건 허용한다.
- 스키마 수정은 필드 추가만 된다. 기존 필드를 지우거나 타입을 바꾸면 400 이다. 이미 저장된 아이템이 계속 그려져야 해서다.

### 변경을 웹에 밀어 주는 SSE

에이전트가 텔레그램에서 저장하면 열려 있는 웹 탭이 바로 바뀌어야 한다. 사용자는 나 한 명이고 프로세스도 하나라 외부 pub/sub 없이 연결된 `Response` 집합에 직접 쓴다.

```ts title="Hermes_BE/src/events/events.service.ts"
emit(event: ChangeEvent): void {
  const frame = `event: change\ndata: ${JSON.stringify(event)}\n\n`;
  for (const client of this.clients) {
    client.write(frame);
  }
}
```

- 컬렉션·아이템을 바꾸는 서비스 메서드가 끝날 때 `collection_created`, `items_created`, `item_updated` 같은 이벤트를 하나씩 emit 한다.
- 15초마다 `: ping` 코멘트를 보내 중간 프록시의 유휴 타임아웃을 막는다.

브라우저 `EventSource` 는 커스텀 헤더를 못 보내서 `x-api-key` 를 붙일 수 없다. 백엔드에 `?key=` 쿼리 인증을 열어 두긴 했지만, 웹에서는 쓰지 않는다. 대신 Next Route Handler 가 서버에서 키를 붙여 구독하고 스트림을 그대로 흘려보낸다. 키는 서버 env 에만 있고 클라이언트 번들에는 없다.

```ts title="Hermes/src/lib/hermes/backend.ts"
export async function proxyBackendStream(request: Request): Promise<Response> {
  const res = await fetch(`${BACKEND_URL}/api/events`, {
    headers: { 'x-api-key': apiKey(), accept: 'text/event-stream' },
    cache: 'no-store',
    // 브라우저가 EventSource 를 닫으면 업스트림 연결도 함께 끊는다.
    signal: request.signal,
  });
  return new Response(res.body, {
    status: res.status,
    headers: { 'content-type': 'text/event-stream; charset=utf-8', 'cache-control': 'no-cache, no-transform' },
  });
}
```

### 화면 7개를 지우고 라우트 하나로

같은 날 프론트도 바꿨다. 도메인별 화면을 지우고 `/c/[name]` 하나가 스키마를 보고 그린다. 커밋은 +1,134 / −4,220줄이었다.

- 앱 전역 `CollectionsProvider` 가 컬렉션 목록을 들고 SSE 를 구독한다. `collection_*` 이벤트면 탭 목록을 다시 받고, 아이템 이벤트는 열려 있는 탭이 받아 목록을 다시 읽는다. 연결이 끊기면 1초부터 30초까지 지수 백오프로 다시 붙는다.
- 필드 값은 `FieldValue` 하나가 타입별로 그린다. 모르는 타입이나 깨진 값은 문자열로 그린다. 백엔드가 화이트리스트를 지키더라도 프론트가 백엔드보다 오래된 경우가 있어서다.
- 에이전트 쪽 스킬도 7개를 보관 폴더로 옮기고 `collection-api`(저장 규약)와 `skill-factory`(새 스킬 만드는 법) 두 개로 줄였다.

이후로는 새 스킬에 프론트·백엔드 코드가 필요 없다. 텔레그램에서 "가볼 곳 저장하는 스킬 만들어줘" 라고 하면 에이전트가 컬렉션을 만들고, 웹에 탭이 생긴다.

## 3단계: 에이전트가 레이아웃까지 고른다

처음엔 모든 컬렉션이 테이블로 나왔다. 장바구니는 체크하며 지우는 목록이 맞고, 레시피는 순서가 있는 단계가 맞다. 그래서 스키마에 `default_view` 를 두고 레이아웃을 9개(`table`, `card`, `bento`, `checklist`, `feed`, `dashboard`, `board`, `steps`, `adaptive`)로 늘렸다.

![같은 렌더러가 스키마에 따라 다르게 그린 네 화면: checklist, bento, steps, adaptive](/images/charlos/views.webp)

### 필드 타입 순서로 역할 정하기

에이전트가 만든 스키마의 필드 이름은 매번 다르다. 그래서 각 레이아웃은 key 이름이 아니라 타입과 순서로 역할을 정한다.

```ts title="Hermes/src/features/collections/views/roles.ts"
/** 체크리스트: boolean=완료 토글, 첫 text=라벨, number(없으면 둘째 text)=수량 배지, tag=그룹. */
export function checklistRoles(collection: Collection) {
  const fields = collection.schema.fields;
  const done = firstOf(fields, 'boolean');
  const label = firstOf(fields, 'text') ?? fields[0];
  const badge =
    firstOf(fields, 'number') ?? fields.find((f) => f.type === 'text' && f !== label);
  const group = firstOf(fields, 'tag');
  return { done, label, badge, group };
}
```

- 보드는 첫 tag 가 상태 컬럼이고, 대시보드는 number 가 주인공이다. 대시보드에서 key 에 `goal`, `target`, `limit` 가 들어간 number 만 목표값으로 쓰는 것처럼, key 이름을 보는 건 꼭 필요한 곳에만 둔다.
- 스텝은 key 에 `step`, `instruction` 등이 들어간 text 를 줄바꿈으로 잘라 번호 타임라인으로 그린다. 목록에서 누르면 `/c/[name]/[id]` 상세로 간다. 이를 위해 백엔드에 단건 조회를 추가했다.

이 규약은 에이전트 쪽 `skill-factory` 스킬 문서의 표와 짝을 이룬다. "체크하며 지우는 목록이면 `checklist`, boolean 필드 1개 필수" 같은 식이다. 에이전트가 레이아웃을 고르고, 그 레이아웃에 필요한 필드를 스키마에 넣는다.

### 조건이 안 맞으면 카드로

에이전트 출력이 규약을 항상 지킨다는 보장은 없다. `dashboard` 를 골라 놓고 number 필드를 빠뜨리면 그릴 게 없으니, 화면이 비지 않게 카드 뷰로 떨어뜨린다.

```ts title="Hermes/src/features/collections/CollectionScreen.tsx"
const requested = asView(collection.schema.default_view);
const view: ViewType =
  (requested === 'dashboard' && !dashboardRoles(collection).hero) ||
  (requested === 'board' && !boardRoles(collection).status) ||
  (requested === 'steps' && !stepsRoles(collection).steps)
    ? 'card'
    : requested;
```

`asView` 는 모르는 값이면 `table` 을 돌려준다. 프론트가 모르는 레이아웃 이름이 와도 화면은 나온다.

### adaptive

7월 말에 `adaptive` 를 추가했다. 스키마 전체를 보고 히어로 카드, 수치 요약, 이미지 갤러리, 타임라인을 조합하는 뷰다. image 는 갤러리, number 는 요약 지표, date 는 타임라인, tag 는 칩이 된다. 새 스킬은 기본적으로 `adaptive` 를 쓰고, 상호작용이 분명할 때(체크, 칸반, 단계)만 고정 레이아웃을 고르게 했다.

## 4단계: 웹 채팅을 텔레그램과 같은 대화로

웹에는 채팅 화면도 있었지만 키워드에 따라 정해진 답을 주는 목업이었다. 이걸 실제 Hermes 에 붙이면서 조건을 두 개 정했다.

- 웹에서 보낸 메시지가 텔레그램에도 보일 것
- 같은 세션이어서 답이 같을 것. 텔레그램에서 하던 얘기를 웹에서 이어 갈 수 있어야 한다.

### 별도 API 대신 텔레그램 어댑터에 넣기

Hermes 에는 OpenAI 호환 `api_server` 플랫폼이 있어서 세션 채팅을 HTTP 로 부를 수 있다. 하지만 이 경로는 텔레그램 세션 잠금 밖에서 에이전트를 돌리고, 답을 텔레그램에 보내지 않는다. 결국 대화가 두 개로 갈라진다.

그래서 게이트웨이 프로세스 안에 작은 aiohttp 서버(`web_bridge.py`, `127.0.0.1:8650`, Bearer 토큰)를 띄웠다. 웹 메시지를 "텔레그램에서 온 메시지"로 만들어 이미 돌고 있는 텔레그램 어댑터에 넣는다.

```py title="hermes-agent/web_bridge.py" {1,4-6,13}
echo = await adapter.send(chat_id, ECHO_PREFIX + text)  # "🖥 웹: …"
echo_id = echo.message_id if getattr(echo, "success", False) else None

source = adapter.build_source(
    chat_id=chat_id, chat_type="dm", user_id=chat_id, message_id=echo_id,
)
event = MessageEvent(
    text=text,
    message_type=MessageType.TEXT,
    source=source,
    message_id=echo_id,
)
await adapter.handle_message(event)
return web.json_response({"ok": True, "echo_message_id": echo_id}, status=202)
```

- 텔레그램 봇은 사용자 이름으로 메시지를 보낼 수 없다. 그래서 봇이 `🖥 웹: …` 으로 에코를 먼저 보내고, 그 메시지 id 를 이벤트의 `message_id` 로 쓴다.
- `handle_message` 는 텔레그램 메시지가 지나가는 경로와 같다. 허용 사용자 검사, 세션 잠금, 답하는 중에 온 메시지 처리, `/new` 같은 명령, 메모리, 스킬이 모두 그대로 적용되고, 답은 원래대로 텔레그램에 스트리밍된다.
- 게이트웨이 코어는 `gateway/run.py` 의 `start_gateway()` 에 시작·종료 호출 두 줄만 넣었고, 나머지는 코어 밖 파일 하나다.

### 답은 대화 기록에서 읽는다

게이트웨이는 대화를 `state.db`(SQLite)의 `messages` 테이블에 쓴다. 웹은 여기서 읽는다.

- `GET /web/history` 는 텔레그램 DM 세션들의 user/assistant 메시지를 합쳐 최근 50개를 준다. `/new` 로 세션이 바뀌어도 이전 대화가 이어서 보인다.
- `GET /web/events` 는 1초마다 새 행을 확인해 SSE `message` 로 보낸다. `runner._running_agents` 를 보고 `status`(`idle`/`thinking`/`blocked`)도 보낸다. 승인 요청이나 되묻기를 기다리는 동안은 `blocked` 이고, 웹에는 "텔레그램에서 버튼으로 답해 주세요" 가 뜬다.
- 텔레그램에서 직접 보낸 메시지도 같은 테이블에 들어가므로 웹에 그대로 나온다. 웹에서 보낸 메시지에는 출처 표시만 따로 붙인다.

![웹 채팅 한 번의 흐름: 브라우저부터 state.db 까지](/images/charlos/seq.webp)

웹 쪽은 2단계 SSE 와 같은 패턴이다. Route Handler 3개(`/api/hermes/chat`, `history`, `stream`)가 서버에서 토큰을 붙여 중계하고, 클라이언트는 보낸 메시지를 먼저 화면에 띄운 뒤 대화 기록에 같은 내용이 오면 교체한다. 다시 연결할 때는 마지막으로 받은 id 다음부터 받는다.

![웹 채팅에서 스킬을 만든 순간: 전송, thinking, 답변, 새 탭](/images/charlos/chat.webp)

### `/new` 를 보내면 웹이 영원히 기다렸다

붙이고 나서 처음 걸린 문제다. 웹에서 `/new` 를 보내면 텔레그램에는 "Session reset!" 이 오는데 웹은 로딩만 돌았다.

슬래시 명령은 에이전트를 거치지 않고 게이트웨이가 바로 답한다. 그 답은 텔레그램으로만 나가고 `state.db` 에 남지 않는다. 크론 알림처럼 어댑터로 바로 나가는 메시지도 마찬가지다. 웹은 대화 기록만 보고 있었으니 그 답을 받을 길이 없었다.

그래서 브리지가 이 채팅방에 한해 어댑터의 `send` 와 `handle_message` 를 감싼다.

```py title="hermes-agent/web_bridge.py"
async def send(*args, **kwargs):
    result = await orig_send(*args, **kwargs)
    target = kwargs.get("chat_id", args[0] if args else None)
    content = kwargs.get("content", args[1] if len(args) > 1 else "")
    if (
        str(target) == chat_id
        and isinstance(content, str)
        and not content.startswith(ECHO_PREFIX)
        and getattr(result, "success", True)
        # Streamed agent replies land in state.db; capture only what doesn't.
        and (time.monotonic() < command_window["until"] or not agent_running())
    ):
        _add_side("assistant", content, "telegram")
    return result
```

- 들어오는 쪽은 `/` 로 시작하는 메시지를 기록하고, 15초 동안 "명령 응답 창"을 연다.
- 나가는 쪽은 에이전트가 안 돌고 있을 때나 명령 응답 창 안일 때만 기록한다. 에이전트 답은 스트리밍 중에 이미 `state.db` 로 가기 때문이다.
- 이렇게 모은 것은 사이드 로그(`s1`, `s2` …)에 쌓고 같은 SSE 로 보낸다. 대화 기록과 순번이 따로라 재연결 위치도 `after`, `after_side` 두 개로 이어받는다.
- 사이드 항목은 2초 기다렸다 보낸다. 그사이 대화 기록에 같은 내용이 180초 안에 있으면 중복으로 보고 버린다. 크론 결과처럼 대화 기록에도 들어가는 경우가 있어서다.
- 어댑터 객체는 재연결 때 바뀔 수 있어서 5초마다 다시 감싼다. 이미 감쌌으면 넘어간다.

### 모바일에서 마지막 답이 입력창 뒤로 숨었다

폰에서 써 보니 마지막 답이 잘렸다. 입력창이 `position: fixed` 로 하단 내비 위에 떠 있었고, 그 위 빠른 질문 칩까지 합치면 약 220px 였다. 대화 목록의 하단 여백은 160px 라서 마지막 말풍선이 가려졌고, 스크롤도 문서 전체 기준이라 새 메시지에서 맨 아래로 안 갔다.

채팅 화면을 데스크톱과 같은 구조로 바꿨다. `height: 100dvh` 컬럼 안에서 대화 목록만 `overflow-y: auto` 로 스크롤하고 입력창은 그 아래에 둔다. 메시지나 상태가 바뀌면 목록의 `scrollTop` 을 끝으로 보내고, `visualViewport` 의 `resize`(키보드가 올라올 때)에도 다시 맞춘다. 칩은 지웠다.

## 결과

- 새 스킬에 필요한 코드는 0줄이다. 에이전트가 컬렉션을 만들고 레이아웃을 고르면 웹에 탭이 생긴다. 지금 컬렉션 9개가 checklist, bento, steps, adaptive 로 나뉘어 돈다.
- 손으로 만든 화면 7개와 도메인 모듈들을 걷어 냈다. 프론트 커밋 하나에서 순감 약 3,100줄이다.
- 웹 채팅과 텔레그램은 같은 세션이다. 웹에서 보내면 텔레그램에 에코와 답이 가고, 텔레그램에서 보내면 웹에 바로 나온다. `/new` 같은 명령의 답도 양쪽에 똑같이 보인다.
- 웹은 맥미니에서 돌고, 폰에서는 Tailscale 로 들어간다.

## 남은 과제

- 웹 답변이 한 번에 뜬다. 텔레그램처럼 토큰 단위로 흘리려면 게이트웨이의 스트림 콜백을 브리지로 꺼내야 한다.
- 승인 요청과 되묻기는 아직 텔레그램 버튼으로만 답할 수 있다.
- `adaptive` 안에 컬렉션 이름으로 분기하는 전용 화면(가볼 곳, 리서치, 코인 시세 등)이 남아 있다. 스키마만으로 그만큼 그리는 데까지는 못 갔다.
- 브리지는 `state.db` 를 1초마다 폴링한다. 사용자 한 명이라 충분하지만, 게이트웨이가 쓰는 시점에 이벤트를 내는 쪽이 맞다.
- 웹 앱 자체에는 로그인이 없다. 3001 포트에 닿기만 하면 에이전트에게 말을 걸 수 있어서, 공개 저장소로 바꾸기 전에 바인딩 주소를 좁히고 최소한의 인증을 붙이려고 한다.
- 게이트웨이 코어에 넣은 두 줄은 hermes-agent 를 업데이트하면 다시 넣어야 한다.
