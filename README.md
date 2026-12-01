# Zuviland 랜딩 섹션 (English)

GitHub Pages: https://kimain1404-design.github.io/juviland-en/

| 섹션 | 폴더 | 배포 주소 | 라이브클래스 코드 |
|---|---|---|---|
| main-section01 – Global Farming Talent Career Pass | `main-section01/` | https://kimain1404-design.github.io/juviland-en/main-section01/ | `main-section01/main-section01-liveklass.html` |
| main-section04 – 6-Stage Career Roadmap | `main-section04/` | https://kimain1404-design.github.io/juviland-en/main-section04/ | `main-section04/main-section04-liveklass.html` |
| main-section05 – A better tomorrow, step by step | `main-section05/` | https://kimain1404-design.github.io/juviland-en/main-section05/ | `main-section05/main-section05-liveklass.html` |

폴더·파일 이름 규칙은 한국어판(`juviland`)과 같습니다. 저장소 맨 위의 `.nojekyll`은 지우지 마세요.

## SEO (검색 노출)

한국어판과 같은 방식입니다. 모든 섹션 `index.html`에 `<meta name="robots" content="noindex, indexifembedded">`가 들어 있습니다.

- `noindex`: `github.io` 주소가 검색 결과에 따로 뜨지 않게 합니다.
- `indexifembedded`: 라이브클래스 페이지에 iframe으로 삽입됐을 때 그 페이지 내용으로 색인되게 합니다 (현재 Google만 지원).
- 새 섹션을 만들 때도 `<head>`에 같은 줄을 넣어 주세요.
