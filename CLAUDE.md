# WITHTECH 차양 3D 사이트

- `basketball-arch.html`: 농구장 3D (탭 "농구장 3D"). `index.html`은 이 페이지로 바로 넘어가는 주소일 뿐.
- `color.html`: 나의 3D 만들기 (도면 PDF·엑셀·DXF·DWG를 읽어 3D 차양을 만들고 색을 입힘). `dwg/libredwg-web.wasm`은 DWG 읽기용.
- 같은 색상표가 claude.ai 아티팩트(https://claude.ai/artifact/NJwjDhodmvbuUbMWFZHeWw)로도 있음. 색상표를 고치면 두 군데 다 반영. 홈페이지 쪽 `color.html`에는 맨 위 탭(`<nav class="wt-tabs">`)이 더 들어가 있음.
- 사이트 수정은 사장님 요청이 있을 때 Claude로만 함. `main`에 바로 올리면 GitHub Pages로 배포됨.

## 차양 구조 규칙 (사장님 지시)

농구장 모델(`basketball-arch.html`)은 아래 규칙의 예외. 나머지(나의 3D 만들기)에는 모두 적용.

- 트러스는 구조계산상 4m가 넘는 방향에만 넣음. 짧은 쪽(예: 폭 3600)에는 넣지 않고 긴 쪽(예: 길이 5400)을 따라 넣음.
- 트러스 사재는 M자(/\/\) 반복이 아니라, 가운데를 기준으로 Z자: 왼쪽 칸은 모두 `\`, 오른쪽 칸은 모두 `/`, 칸마다 세로재. 칸 간격은 트러스 높이와 비슷하게.
- 트러스 가운데(기둥과 기둥 사이 중간)에는 양끝 기둥 위에 있는 가로살(단면 방향 기둥보)과 같은 가로살이 하나 더 들어감.
