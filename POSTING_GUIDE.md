# 새 글 올리기

## 노션에서 자동으로 올리기

노션의 **게시용 상위 페이지 바로 아래**에 글마다 하위 페이지를 만듭니다. 페이지 제목은 `2026-11-23-my-post.md`처럼 `YYYY-MM-DD-english-slug.md` 형식으로 적습니다. 페이지 아이콘을 **✅**로 설정한 글만 자동 게시됩니다. 아이콘이 없거나 다른 이모지인 글은 건너뜁니다. ✅를 제거해도 이미 게시된 글은 삭제하지 않고 동기화만 멈춥니다.

각 글의 첫 `제목 1` 블록을 블로그 제목으로 사용합니다. 없으면 파일명에서 제목을 만듭니다. 날짜는 파일명에서 가져오고 게시 시각은 한국 시간 정오입니다. 카테고리와 태그는 기본적으로 비워 둡니다. 본문 맨 앞에 노션 구분선과 `title:`, `date:`, `categories:`, `tags:`, `thumbnail:` 일반 문단을 작성하면 해당 값을 글 설정으로 읽고 본문에서는 제거합니다. `date`는 파일명의 날짜와 같아야 합니다.

노션 콜아웃은 블로그의 콜아웃 카드로 변환됩니다. 본문에서 밑줄 친 글자는 설명 카드를 적용할 용어입니다. 별도의 **회색 글자색 + 기울기** 문단을 `용어: 설명` 형식으로 적으면, 같은 글의 밑줄 용어와 정확히 일치시켜 카드 설명으로 사용합니다. 설명 문단은 블로그 본문에서 사라지고 밑줄도 표시되지 않습니다. 한 문단에 밑줄 용어가 여러 개 있어도 각각 연결됩니다. 설명 안에 문자 그대로 `\n`을 쓰면 카드에서 줄바꿈으로 표시됩니다.

노션의 일반 **표 블록**은 블로그에서도 표로 변환합니다. 첫 행을 헤더로 표시하거나 첫 열을 행 제목으로 표시한 설정도 반영합니다.

노션에서 글자에 링크를 달면 블로그에서도 해당 글자에 링크가 적용됩니다. 빈 문단은 본문 간격으로 유지하고, 노션 토글은 접었다 펼 수 있는 블록으로 변환합니다. 글자 배경색도 해당 범위에 적용됩니다. 콜아웃은 제목 없이 본문만 표시하는 것이 기본입니다. `제목`, `---`, `내용`을 순서대로 입력하거나 제목 아래 구분선 블록과 본문 블록을 두면 제목과 내용을 나눠 카드로 표시합니다.

동기화를 설정하려면 Notion 통합에 게시용 상위 페이지의 접근 권한을 주고, GitHub 저장소의 **Settings → Secrets and variables → Actions**에 `NOTION_TOKEN`은 Secret으로, `NOTION_PARENT_PAGE_ID`는 Variable로 등록합니다. `.github/workflows/notion-sync.yml`을 기본 브랜치에 올린 뒤 Actions의 **Sync Notion posts → Run workflow**로 처음 실행합니다. 이후 30분 간격으로 확인합니다. 동기화 작업이 끝나면 Pages 배포 작업이 실행됩니다. 저장소의 Actions 설정에서 워크플로에 쓰기 권한이 허용되어야 합니다.

지원하지 않는 블록, 설명이 없는 밑줄, 밑줄과 일치하지 않는 설명이 있으면 해당 글은 업데이트하지 않고 Actions 로그에 오류를 남깁니다. 생성된 글만 자동으로 덮어쓰며 같은 이름의 수동 작성 글은 보호합니다.

이 블로그의 글은 Jekyll이 `_posts` 폴더의 Markdown(`.md`) 파일을 읽어 만듭니다. GitHub 웹사이트에서 파일을 새로 만들거나 완성한 `.md` 파일을 업로드해도 됩니다. `main` 브랜치에 저장하면 GitHub Pages 배포 작업이 자동으로 실행됩니다.

1. [`_drafts/post-template.md`](_drafts/post-template.md)의 내용을 복사합니다.
2. GitHub 저장소의 `_posts` 폴더에서 **Add file → Create new file**을 누릅니다. 이미 작성한 파일이 있다면 **Upload files**를 선택합니다.
3. 파일 이름을 `YYYY-MM-DD-english-slug.md` 형식으로 정합니다. 예: `2026-11-12-my-first-project.md`. 날짜는 본문의 `date`와 같게 입력하고, 영어 slug는 다른 글과 겹치지 않게 합니다. 이 예시의 글 주소는 `/posts/my-first-project/`입니다.
4. `title`, `date`, `description`, `categories`, `tags`와 본문을 실제 내용으로 바꿉니다. `date`는 `2026-11-12 12:00:00 +0900`처럼 한국 시간대를 포함합니다. 미래 시각으로 적으면 게시 전까지 보이지 않을 수 있습니다.
5. **Commit changes**를 눌러 `main` 브랜치에 저장합니다. 배포가 끝나면 블로그의 홈, 해당 카테고리, 태그, 아카이브에서 글을 확인합니다.

## 카테고리와 태그

사건 보드의 기존 분류를 사용하려면 `categories`에는 아래 이름 중 하나를 **정확히** 적습니다. 철자나 공백이 다르면 다른 분류로 처리됩니다.

| 카테고리 | 기존 태그 예시 |
| --- | --- |
| `Development` | `programming` |
| `CTF & Wargame` | `ctf` |
| `Bug Bounty` | `bug-bounty` |
| `Tech Notes` | `notes` |
| `Research & Conference` | `research` |
| `Activities & Certifications` | `activities` |

태그는 여러 개를 적을 수 있습니다. 예: `tags: [programming, notes]`. 새 태그를 쓰면 태그 목록에 새 티켓이 생깁니다.

`description`은 선택 사항입니다. 글 상세의 보고서 제목 아래에 표시됩니다. `layout`은 적지 않아도 기본값인 `case-report`가 적용됩니다. 본문의 첫 번째 `# 제목`은 기존 글과 같은 형식이며, 파일 맨 위의 `title`이 보고서 제목으로 표시됩니다.

## 본문 사진 두 장을 가로로 배치하기

**Notion에서 게시하는 경우:** 코드 블록에 HTML을 입력하면 웹페이지에도 코드로 표시됩니다. 사진 두 장을 **Notion 이미지 블록으로 연속해서** 넣으세요. 각 이미지 블록의 `캡션 추가`에 설명을 입력하면 사진 바로 아래 캡션으로 표시됩니다. 두 이미지 사이에 일반 문단이나 빈 문단을 넣으면 한 쌍으로 묶이지 않습니다. 동기화하면 데스크톱에서 좌우로, 좁은 화면에서는 세로로 표시됩니다.

**Markdown 파일을 직접 올리는 경우:** 사진 파일 두 개를 `assets/img/posts/`에 올린 뒤, 본문에 아래 HTML을 넣으세요.

```html
<div class="post-image-pair">
  <figure>
    <img src="/assets/img/posts/first.png" alt="첫 번째 사진 설명" loading="lazy">
    <figcaption>왼쪽 사진 설명</figcaption>
  </figure>
  <figure>
    <img src="/assets/img/posts/second.png" alt="두 번째 사진 설명" loading="lazy">
    <figcaption>오른쪽 사진 설명</figcaption>
  </figure>
</div>
```

`first.png`와 `second.png`를 실제 파일 이름으로 바꾸세요. 두 사진 아래에 하나의 설명만 넣으려면 각 `figcaption`을 지우고 `</div>` 다음에 일반 문단으로 적으면 됩니다.

## 썸네일 넣기

1. 대표 이미지를 저장소의 `assets/img/posts/` 폴더에 업로드합니다. 예: `my-project-cover.jpg`.
2. 글 맨 위의 YAML 영역에 `thumbnail: "/assets/img/posts/my-project-cover.jpg"`를 추가합니다.
3. 저장하면 홈의 파일 카드와 아카이브의 연도별 카드에 이미지가 표시됩니다. 글 본문에도 같은 이미지를 넣고 싶다면 원하는 위치에 `![이미지 설명](/assets/img/posts/my-project-cover.jpg)`를 별도로 적습니다.

`thumbnail`은 선택 사항입니다. 이미지를 지정하지 않은 글은 기존처럼 글자 중심 카드로 표시됩니다. 파일 이름의 대소문자와 확장자까지 실제 업로드한 이미지와 같아야 합니다.

## 문장에 용어 메모 붙이기

글에서 설명하고 싶은 단어나 짧은 문장에 아래 형식을 넣습니다. `text`는 본문에 보이는 글자이고 `note`는 커서를 올리거나 탭했을 때 나타나는 설명입니다.

```liquid
{% include annotation.html text="Segmentation fault" note="허용되지 않은 메모리 접근으로 프로그램이 종료될 때 나타나는 오류입니다." %}
```

메모는 독자가 올리거나 키보드로 선택했을 때 열립니다. 휴대폰에서는 표시된 글자를 탭하면 볼 수 있습니다. 블로그 화면에서 직접 드래그해 메모를 저장하는 편집기는 없으므로, 글을 작성할 때 설명할 부분을 이 문법으로 감싸 주세요.
