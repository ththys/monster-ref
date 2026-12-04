# 레퍼런스 아카이브 (Claude Code용)

개인 레퍼런스 아카이브. 게임의 몬스터·PC·전투 시스템 레퍼런스를 태그로 묶어 훑고, 시스템 확장 구조·패치 타임라인·게임 정리 글·아이디어 보드로 봅니다. 로그인 안 한 방문자에게는 자기소개서 페이지가 보입니다.

- 사이트: https://ththys.github.io/monster-ref/ (GitHub Pages, `main` 루트, `.nojekyll`)
- 저장소: https://github.com/ththys/monster-ref — **공개**. 이메일·이름·직장·직업 등 개인을 알 수 있는 정보를 커밋하지 말 것 (관리자 이메일은 Firebase 콘솔에만)
- Firebase 프로젝트 `monster-ref` (Firestore + Auth) · Cloudinary cloud `evqhgyll`, preset `monster_ref`(Unsigned)
- 같은 Firebase 프로젝트를 **디자인 위키**(별도 저장소 `ththys/design-wiki`, 다른 세션이 관리)가 같이 씀 → 이 저장소에서 위키는 건드리지 않음. 단 **Firestore 규칙은 한 파일**이라 위키 부분을 지우면 안 됨

## 사용자와 소통

- 한국어로 짧게 요청함. 답은 **쉬운 한국어, 기술 용어 없이**. 작업 끝나면 바뀐 점을 쉬운 말로 + **Ctrl+Shift+R 강력 새로고침** 안내 (폰은 주소 끝 `?v=숫자`)
- 콘솔(Firebase·Cloudinary)에서 사용자가 해야 하는 일은 **붙여 넣을 내용을 통째로** 준다. 규칙은 일부가 아니라 **전체 파일**로 ("일부만 끼워 넣기 못 하겠다"고 한 적 있음)
- **인수인계 문서(CLAUDE.md·HANDOFF.md)는 사용자가 요청할 때만** 고친다

## 실행·테스트·배포

1. `git pull` → `index.html` 수정 (빌드 없음)
2. 문법: `node -e "const s=require('fs').readFileSync('index.html','utf8');[...s.matchAll(/<script>([\s\S]*?)<\/script>/g)].forEach(x=>new Function(x[1]));console.log('ok')"`
3. 테스트: `python tests/smoke_test.py` (Playwright, 로컬 저장 모드, 약 75개 항목, 마지막 줄 `OK`, 4~6분). **새 기능은 확인 항목을 추가**
4. 커밋 메시지: 한국어 한 줄
5. `git push` → 배포 확인: `gh api "repos/ththys/monster-ref/actions/runs?per_page=1" --jq '.workflow_runs[0]|.head_sha+" "+.status+" "+(.conclusion//"")'` (HEAD 해시가 completed success일 때까지. 가끔 대기열에 오래 걸리면 새 커밋을 올리면 풀림)
6. 로컬로 보기: 빈 `config.js`(`window.REF_CONFIG={}`)를 둔 폴더에 `index.html`을 복사해 `python -m http.server` → 브라우저 저장 모드

## 파일

| 파일 | 내용 |
|---|---|
| `index.html` | 앱 전체 (약 5,000줄, HTML+CSS+JS). 외부: Google Fonts, Firebase compat SDK 10.12.2(gstatic), JSZip 3.10.1(백업 때만) |
| `config.js` | `window.REF_CONFIG` — firebase 웹 설정(공개돼도 되는 값), `cloudinary[]`(새 업로드는 **마지막** 계정), `portfolio.title`, `editors`(비워 둠) |
| `firestore.rules` | 규칙 **견본** (아카이브+위키 전체, 관리자 이메일은 자리표시자). 실제는 콘솔 |
| `tests/smoke_test.py` | 스모크 테스트 |
| `README.md` | 처음 설정 순서 (예전 화면 기준, 오래됨) |

## 동작 구조

- **저장 모드**: `config.js`에 Firebase 있으면 클라우드, 없으면 localStorage(`monster-ref-v1`). 테스트는 로컬 모드. `store` 객체(update/set/add/remove/restore/purge/bulk)가 두 모드를 감쌈
- **로그인**: 관리자 로그인 창에서 구글 또는 이메일·비밀번호. 권한은 규칙의 `isAdmin()` 이메일 목록. 관리자가 아니면 자동 로그아웃
- **화면 분리**: 로그인 안 함 → 방문자 화면(자기소개서 + 내용 있을 때만 포트폴리오). 관리자 → 아카이브
- **이미지·영상**: Cloudinary Unsigned 업로드(`cloudUpload` 한 곳). 이미지 10MB / 영상 100MB. **올리기 전 `stripMeta`가 사진의 촬영 정보(EXIF·XMP·PNG 텍스트, 위치 포함)를 지움**(회전 정보가 있는 JPEG만 다시 저장). 카드·목록은 640px 변환본(크레딧 절약), **크게 볼 때는 원본 파일**(`mediaHTML(m,w,true)` → `fullMedia`/`u.orig`). 10MB 넘는 움짤·모든 움직이는 WEBP는 브라우저에서 MP4로 바꿔 올림(WEBP 원본은 `media.orig`)
- **휴지통**: 삭제 = `deletedAt` 표시(`store.remove`). 4주(`TRASH_DAYS=28`) 보관, 지나면 열 때 자동 완전 삭제. `#trash`에서 되살리기·완전 삭제
- **Ctrl+S**: 열려 있는 입력 창(`#scrim form`)을 저장. 창이 없으면 브라우저 "페이지 저장"만 막음
- **다크/라이트**: 상단 버튼, `monster-ref-theme`
- 바깥(어두운 배경)에서 마우스를 **놓기만** 하면 창이 안 닫힘(누른 곳이 배경일 때만 닫힘)

### Firestore 데이터

| 위치 | 내용 |
|---|---|
| `monsters/{id}` | 레퍼런스 전부. `kind`: 없음=몬스터, `pc`, `system`, `game`, `idea`, `term`(용어집), `def`(예전 공통 메모, 화면엔 안 보임). 삭제하면 `deletedAt`. **규칙을 안 바꾸려고 한 컬렉션에 몰아넣음** |
| `monsters/_prefs` | `kind:"prefs"` — **관리자만 보는 설정**: `careers`(경력기술서), `archiveSort`, `tlOrder`(패치 칸 순서) 등. 스냅숏에서 빼서 `priv`로 |
| `site/profile` | **로그인 없이 공개 API로도 누구나 읽힘** → 방문자 화면에 보이는 칸만(`PUB_KEYS`: name, headline, intro, contacts, workLayout, aboutBlocks, about, portBlocks, portText, updatedAt). `saveProfile`이 공개/비공개를 자동으로 나눠 저장, 화면에선 `profile`로 합쳐 씀 |
| `portfolio/{id}` | 예전 작업물 카드. 지금 화면에선 안 씀 |

필드 (요약)
- 몬스터: `game, version, name, nameEn, hooks[], theme[], levels[], looks[], weapons[], systems[{name,label,note}], pcs[{name,label,note}](대응 PC 도구), guide, link, image|media, order, createdAt, updatedAt`
- PC: 몬스터와 같은 틀 + `roles[]`(역할), `styles[]`(전투 방식), `traits[]`(특징, 용어집과 연결). 화면 이름: `hooks`=**핵심 이미지**, `theme`=**컨셉**, `guide`=**운용**, `pcs`=**대응 몬스터**. **외형(looks) 칸 없음**(불러올 때 theme로 합침). `levels`는 예전 데이터가 있을 때만 보임
- 시스템: `kind:"system", game, name, nameEn, cats[], keywords[], parents[](같은 게임), ext, similar[], guide, link, variants[{src,diff,image|media}](연출 변형), solo(연출 비교에 넣기), gallery[](여러 장), media`
- 게임 정리: `kind:"game", game, oneLine, html(gwSanitize), guide(본문 글자), keywords[], mentions[], link, image|media`
- 아이디어: `kind:"idea", type:"pattern"|"image", name, game, keywords[], html(블로그 본문), guide, gallery[](예전), link, image|media`
- 용어: `kind:"term", name(표준 용어), aliases[{word, game, rel:"same"|"similar"}], note`
- `media`: `{cloud, rt:"image"|"video", id, fmt, anim, bytes, orig?}`
- 글쓰기 본문 그림: `<figure class="gimg sz-xs|s|m|l" data-w="퍼센트"? data-media|data-image>` — `gwFill`로 채움, `data-w`(끌어서 정한 너비)가 있으면 그 값, 작은 그림은 옆으로 나란히(float)

localStorage: `monster-ref-v1`, `-defs`, `-profile`, `-works`, `-sort`, `-sysgroup`, `-sologroup`, `-nav-open`, `-theme`, `-tlshow`, `-tlview`, `-tlorder`, `monster-ref-draft:<id>`(글쓰기 임시 저장)

## 화면 (주소 `#해시`)

| 해시 | 화면 (사용자가 부르는 이름) |
|---|---|
| `#home` (기본) | 홈 — 종류별 개수, 전체 검색, 최근 12개, 아이디어 무작위, 이미지 저장 공간 |
| `#monsters` `#systems` `#pcs` | 몬스터 표 / 전투 확장 시스템별 / 대응 PC 도구별 |
| `#pc` `#pc-systems` `#pc-counters` | PC 레퍼런스 |
| `#patches` | **패치 타임라인** (게임 메뉴, 예전 `#timeline`·`#pc-timeline`은 여기로). 게임 하나 골라 몬스터·PC·전투 확장 시스템·대응 PC 도구를 한 화면에. 가로(간트, 기본: 몬스터 한 줄·PC 한 줄에 버전 칸마다 이름표) / 세로 표 전환. 칸 머리 끌어서 순서 바꾸기(게임마다 기억), 우클릭으로 그 버전에 몬스터·PC 추가, 이름표 우클릭(보기·편집·복제·삭제). PC 없는 게임은 PC 줄 숨김 |
| `#sysref` | 시스템 및 확장 (표) |
| `#sysref-games` `#sysref-cats` | 게임별 / 분류별 |
| `#sysref-tree` | 확장 구조 (게임 하나씩, 우클릭·끌어 놓기 편집) |
| `#sysref-all` | 톺아보기 (모든 게임 합쳐서) |
| `#sysref-solo` | **연출 비교** (solo 표시한 시스템을 목록으로, 큰 화면에서 넘겨 보기, 최대 3개 나란히) |
| `#games` | 게임 정리 (블로그식 글쓰기 `openGameForm`, 보기 `openGameNote`) |
| `#ideas` `#ideas-pattern` `#ideas-image` | 아이디어 보드 (글이 있으면 블로그 글 보기, 사진 한 장뿐이면 큰 화면) |
| `#terms` | 용어집 (게임마다 다른 말을 표준 용어로 묶기, 특징 칸에 올리면 표준 용어 카드) |
| `#trash` | 휴지통 |
| `#portfolio` `#works` | 자기소개서 / 포트폴리오 편집 |

왼쪽 메뉴 묶음은 기본 접힘, 지금 화면 묶음만 펼침. 맨 위 제목 "레퍼런스 아카이브" = 홈.

## 사용자가 정한 규칙 (뒤집지 말 것)

1. **시스템 확장은 같은 게임 안에서만**. 다른 게임과 합쳐 보는 건 톺아보기에서만
2. **시스템은 고유**: 이름·영문 이름은 그냥 입력칸(다른 시스템 이름 불러오기·자동완성 없음). 같은 게임·같은 이름이면 저장 막음(`sysDup`)
3. **몬스터·PC ↔ 시스템 연동은 같은 게임끼리만**, 몬스터·PC의 전투 확장 시스템엔 메모를 따로 안 씀(시스템 레퍼런스 내용을 보여 줌)
4. 기본 시스템 추가(`+ 레퍼런스 추가`, 분류·키워드)와 확장 추가(행의 `+ 확장`, 부모·확장 포인트, 분류 없음)는 **다른 창**
5. 하위 시스템은 기본 접힘
6. 표 행에는 편집/삭제만(시스템은 `+ 확장`도). 복사·복제는 편집 창 안에만
7. 게임 이름은 드롭다운 + "새 게임 직접 입력". 다른 칸은 입력 + 자동완성. **칸 아래 칩 깔기는 거절됨**
8. 시스템에는 버전 칸 없음
9. 방문자 화면은 직접 쓴 글+이미지(구글 슬라이드 아님)
10. **무료 운영** (Firebase Spark, Cloudinary Free, GitHub Pages)
11. 태그는 **가나다순**(`tagSort`), 부모 목록은 정렬 안 함
12. 연출만 다르면 확장이 아니라 `variants`(연출 변형)
13. PC는 **외형 칸 없음**(컨셉에 같이), "공략"이 아니라 **운용**, "후킹 이미지"가 아니라 **핵심 이미지**
14. 패치 타임라인은 **게임 기준으로 몬스터·PC를 같이**, **가로(간트) 기본**. 엔티티마다 한 줄씩 길게 늘어놓는 방식은 거절됨
15. 영상 링크는 새 탭이 아니라 **화면 위 플레이어**로, 이미지 모서리 배지로(행이 안 늘어나게)
16. 아이디어·게임 정리는 **블로그처럼 글·사진을 섞어 쭉 쓰기**. 사진 넘기기 방식은 거절됨. 사진 크기는 **끌어서** 조절
17. 삭제는 **휴지통 4주 보관** 뒤 완전 삭제
18. 공개 문서(`site/profile`)에는 **방문자 화면에 보이는 칸만**. 올리는 사진은 촬영 정보 지우기
19. 크게 볼 때는 **원본 화질** (전송량 크레딧이 조금 더 드는 건 사용자가 알고 있음)

## 주의할 점

- 새 CSS 클래스는 **검색 후** 사용 (`.car`·`.drop`·`.trbar` 충돌 전례)
- 창에 없는 칸을 저장하면 값이 지워짐 → `tagsOr()/textOr()`, 없는 칸 읽기는 `fv(id)`
- 템플릿 리터럴 안 조건부 칸 `${조건?`…`:``}` 경계 주의. 선언 전 변수 사용(TDZ)으로 저장이 조용히 실패한 적 있음 → 저장 실패 토스트면 콘솔부터
- contenteditable: 사진 넣기 직전 `saveSel()`, @목록은 진짜 포커스가 떠났을 때만 닫기, 테스트에서 한글은 IME 흉내(`insert_text`)로
- 스냅숏에서 `def`와 `_prefs`는 먼저 걸러 냄(`kindOf`가 몬스터로 보지 않게)
- 스크립트 안 함수·변수는 페이지 전역에서 안 보임(테스트의 `pg.evaluate`로 직접 못 부름) → 화면·localStorage로 확인
- 브라우저 `confirm()`은 막힐 수 있음 → 새 확인창은 화면 안 창으로
- 크게 볼 때 원본을 쓰는 곳에서 `data:` URL·옛 이미지(`m.image`)도 계속 동작해야 함

이어받을 땐 HANDOFF.md를 먼저 읽는다.
