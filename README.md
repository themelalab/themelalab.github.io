# MELA Lab — GitHub Pages 운영 가이드

Multifunctional Energy Landscapes and Adaptation · Texas Tech University

## 1. 처음 배포하기 (GitHub 웹사이트만 사용)

1. `themelalab` GitHub 계정에 로그인합니다. 실제 username이 다르면 아래 주소와 repository 이름에서 바꿔 주세요.
2. https://github.com/new 에서 **Owner: themelalab**, **Repository name: themelalab.github.io**, **Public**을 선택합니다. 새 repository에 README를 추가하여 `main` 브랜치를 생성해도 됩니다.
3. 배포용 ZIP을 압축 해제합니다. ZIP 자체는 업로드하지 않습니다. 압축을 푼 폴더 안의 파일과 하위 폴더를 선택합니다.
4. Repository의 **Code → Add file → Upload files**에서 파일과 폴더를 드래그하여 업로드합니다. `index.html`이 repository 최상위에 있어야 합니다. Mac Finder에서는 `Command + Shift + .`로 숨김 파일을 표시하고 `.nojekyll`도 포함합니다. 누락되면 GitHub의 Add file → Create new file에서 `.nojekyll`이라는 빈 파일을 만든 뒤 커밋합니다.
5. **Commit changes**를 눌러 `main`에 저장합니다.
6. **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: main → Folder: /(root) → Save**.
7. Settings → Pages에서 배포 상태와 Visit site를 확인합니다. 예상 주소는 https://themelalab.github.io/ 입니다. 배포 오류가 나면 Actions 탭의 Pages build/deploy 로그를 확인합니다.

이미 해당 repository가 있다면 새로 생성하지 말고 기존 파일을 먼저 백업한 뒤 새 파일을 업로드합니다. GitHub Free의 공개 저장소는 누구나 파일과 웹사이트를 볼 수 있으므로 개인 정보나 미공개 연구자료를 업로드하지 않습니다.

공식 GitHub 가이드:
- https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site
- https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## 2. 어떤 파일을 수정해야 하나요?

| 파일 | 역할 |
|---|---|
| `assets/js/site-data.js` | 연구실 이름, 소개, 연구 방향, 방법론, 프로젝트, 구성원, 논문, 수업, 뉴스, 연락처 |
| `assets/images/` | 실제 사진, 연구 결과 이미지, 프로필, 학생 작품 |
| `assets/css/styles.css` | 글꼴, 크기, 색상, 여백, 반응형 레이아웃 |
| `assets/js/main.js` | 화면을 만드는 로직 (콘텐츠 수정 시에는 건드리지 않아도 됨) |
| 각 메뉴 폴더의 `index.html` | 메뉴별 HTML 진입 파일 |

GitHub에서 `assets → js → site-data.js`로 이동하고 연필 아이콘(Edit this file)을 누릅니다. 수정 후 Commit changes를 누르면 Pages가 자동으로 다시 배포합니다. 큰 수정은 먼저 컴퓨터에서 테스트하세요. `site-data.js`에서 따옴표, 괄호, 항목 사이 쉼표를 유지해야 합니다. 코드 문법이 잘못되면 페이지가 비어 보일 수 있습니다.

## 3. 사진 변경

예: PV–green roof 실제 사진을 `assets/images/pv-green-roof-01.jpg`에 업로드합니다. GitHub에서 `assets/images` 폴더를 연 후 Add file → Upload files를 사용합니다. 파일명을 공백 없는 영문으로 지정합니다. `site-data.js`의 해당 항목에서 다음처럼 변경합니다.

```js
"image": "assets/images/pv-green-roof-01.jpg",
"alt": "PV–green roof field experiment at [site]",
```

홈 메인 사진은 `hero.image`, `hero.alt`, `hero.credit`를 모두 바꾸면 됩니다. 사진은 긴 가로 비율(약 3:1)이 좋고 카드 사진은 3:2가 적합합니다. 자르면 안 되는 지도나 다이어그램에는 `"fit": "contain"`을 추가하세요. 이미지는 되도록 웹용 JPG/WebP로 압축하세요. 임시 SVG는 실제 연구 결과가 아닙니다. 기존 이미지 파일은 그대로 두고 새로운 파일명으로 올려도 됩니다.

## 4. 새 구성원 추가

`people` 배열에 기존 PI 항목 뒤에 쉼표를 넣고 다음 객체를 추가합니다. 아래는 입력 예시이며 실제 구성원 정보가 아닙니다. `id`는 겹치지 않는 영문으로 사용합니다. `group`이 같으면 자동으로 한 그룹에 모입니다. 사진과 공개 동의를 확인하세요.

```js
{
  "id": "student-first-last",
  "name": "First Last",
  "role": "Graduate Research Assistant",
  "group": "Graduate Researchers",
  "image": "assets/images/student-first-last.jpg",
  "alt": "Portrait of First Last",
  "bio": "Degree program and research interests.",
  "links": []
}
```

CV나 Google Scholar 링크는 `links`에 `{"label": "Google Scholar", "url": "https://..."}` 형식으로 추가합니다.

## 5. 스튜디오 작품 및 연구 사진 갤러리 추가

`teaching`에서 `id: studio-2026` 항목을 찾습니다. `gallery: []` 대신 다음과 같은 배열을 사용하세요. `research`나 `news`의 개별 상세 페이지도 동일한 방법입니다. 각 학생의 저작권과 게시 동의를 확인하고 크레딧을 적어 주세요.

```js
"gallery": [
  {
    "image": "assets/images/studio-2026-masterplan.jpg",
    "alt": "Master plan for the Lake Fort Phantom Hill studio",
    "caption": "Final master plan",
    "credit": "Student: [Name] · Fall 2026",
    "fit": "contain"
  },
  {
    "image": "assets/images/studio-2026-review.jpg",
    "alt": "Students presenting their work at the final review",
    "caption": "Final review",
    "credit": "Photo: [Photographer]"
  }
]
```

새 학기에는 `teaching` 배열에 기존 객체를 복제한 후 `id`, `title`, `course`, `term`, `category`, `location`, `image`, `alt`, `summary`, `body`, `gallery`를 변경합니다. Home에는 배열 앞의 두 수업이 표시되므로 새 학기를 맨 앞에 배치하세요.

## 6. 뉴스 추가

`news` 배열에 새 객체를 추가하면 자동으로 날짜순 정렬되며 최신 세 개가 Home에 표시됩니다.

```js
{
  "id": "unique-news-id",
  "title": "News headline",
  "date": "2026-12-15",
  "category": "Teaching",
  "image": "assets/images/event.jpg",
  "alt": "Description of the event photograph",
  "summary": "One-sentence news summary.",
  "body": "Full story, with verified dates and names.",
  "gallery": []
}
```

`date`는 YYYY-MM-DD, 필요하면 `dateLabel`로 실제 표시 문구를 지정합니다. 예정된 행사는 완료된 행사처럼 작성하지 않습니다.

## 7. 논문 추가

`publications: []` 배열에 다음 구조의 객체를 추가합니다. 정확한 제목, 저자, 출판 연도, 저널 및 DOI를 확인합니다. 연도순으로 자동 정렬됩니다.

```js
{
  "title": "Actual publication title",
  "authors": "Author, A., Author, B.",
  "year": 2026,
  "venue": "Journal name",
  "type": "Journal article",
  "doi": "https://doi.org/actual-doi"
}
```

## 8. 이 버전에서 확인할 사항

- 2026년 7월 18일 LAYERS Lab HTML의 소개, 연구축, 연구 소개, PI 이력, Teaching 및 연락처 내용을 복원했습니다. 7월 19일의 방법론 수정 기록을 반영했습니다. 이전 사이트의 마지막 사용자 승인본 전체를 확인할 수 없어 정확히 동일한 최종본이라고 단정하지 않습니다. 상세 프로젝트 본문은 기존 문안을 기반으로 확장했습니다.
- 12월에 확정한 MELA Lab 이름, Minimal Sans 스타일, 순백색 배경, 7개 메뉴, 다크 모드를 유지했습니다. Facilities는 없습니다.
- Fall 2026 수업과 필드트립 기록을 추가했습니다. 실제 논문 목록, 학생 구성원과 사진은 임의로 생성하지 않았습니다. 이메일은 새 Google 계정 이름을 기준으로 넣었으니 정확한 주소인지 확인하세요. 실제 사진은 준비되면 교체합니다.
- `draft: true`인 동안 상단에 미리보기 알림이 나타납니다. 문안 검토 및 사진 교체가 완료되면 `false`로 바꿉니다. 이미지 `alt`에 placeholder라고 표시한 경우 이미지 자리표시자 라벨이 유지되므로 실제 사진과 함께 alt도 수정하세요.
- 별도로 제공되는 단일 HTML 미리보기는 배포할 필요가 없습니다. ZIP을 압축 해제한 뒤 `index.html`을 열어도 확인할 수 있습니다. 실제 사이트는 JavaScript로 렌더링하는 정적 사이트로 CMS와 검색엔진용 사전 렌더링은 포함하지 않습니다.
