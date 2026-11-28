# morimarketing.github.io

모리마케팅(MORI MARKETING) 리뷰 체험단 웹앱의 **화면(정적 HTML)** 입니다.

| 화면 | 주소 |
| --- | --- |
| 리뷰어 | <https://morimarketing.github.io/> |
| 관리자 | <https://morimarketing.github.io/?page=admin> |
| 업체 | 관리자 화면 **[업체링크 복사]** → `?page=client&cid=…&t=…` |

- 서버는 Google Apps Script 웹앱(`/exec`, JSON API)이고, 이 저장소에는 화면만 있습니다.
  관리자 PIN·Gemini 키·시트 ID 같은 값은 프론트엔드에 두지 않습니다.
- `index.html` 은 `moaad-gas/Index.html`(Apps Script 템플릿)을 `moaad-gas/build_static.py` 로 변환한 결과물입니다.
  직접 고치지 말고 원본을 고친 뒤 다시 생성해 올립니다.
- GitHub Pages: `main` 브랜치 루트, `.nojekyll` 포함(빌드 처리 없이 그대로 서빙).
- 이전 화면 주소(<https://moaad-kr.github.io/>, <https://sujin-baby.github.io/moaad/>)도 같은 내용으로 계속 동작합니다.
