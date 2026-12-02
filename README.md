# Vue 3 디자인 시스템 시작 템플릿

`vue3-design-system-starter-2025` · 2025년 시작 · 공개 저장소.

Vue 3 컴포넌트와 공통 스타일을 만들기 위한 Backlight용 예제 프로젝트.
완성된 웹사이트가 아니라, 버튼·아이콘·디자인 기준을 개발하고 문서로 확인하는 기본 틀.

## 확인된 내용

- 2026-12-02 저장소 코드 기준 분석
- 기존 README와 소개 문서에 Vue 3·Backlight 시작 템플릿으로 명시
- 특정 고객사·서비스를 위한 완성 화면은 확인되지 않음
- 일반 웹사이트용 메인 HTML·페이지 라우터·실행 진입 파일 없음
- 저장소 이름의 임의 문자열과 생성 경위는 확인되지 않음

## 구성과 역할

| 위치 | 내용 |
| --- | --- |
| `button/src/Button.vue` | 기본·보조 버튼 예제 (`primary`, `secondary`) |
| `icon/src/Icon.vue` | 외부 Iconify 주소에서 아이콘을 불러오는 예제 |
| `colors/`, `typography/`, `spacing/` | 색상·글꼴·간격의 공통 값 |
| `elevation/`, `border-radius/`, `transition/`, `z-index/` | 그림자·모서리·전환·겹침 순서의 공통 값 |
| `theme/src/` | 공통 값 연결과 밝은·어두운 테마 설정 |
| 각 폴더의 `doc/` | 컴포넌트·스타일 설명 및 예제 |
| `button/stories/` | 버튼 상태별 표시 예제 |
| `button/test/` | 버튼 테스트 예제 |
| `doc-layout/` | 문서 화면의 공통 틀 |
| `studio.config.json`, `mdvue.config.js` | Backlight 문서 메뉴·화면 설정 |
| `index.ts` | Button·Icon 내보내기 |

공통 디자인 값은 SCSS와 CSS 사용자 정의 속성으로 구성됨.
문서 안의 Vue 예제와 표시 기능은 `@divriots/dockit-vue`, `@divriots/dockit-core`에 의존함.

## 실행 관련 안내

`package.json`에 등록된 실행 명령은 다음 한 가지임.

```sh
npm install
npm run serve
```

`serve`는 `npx backlight@latest serve … --open`을 실행하며, 지정된 Backlight 프로젝트를 사용함.
현재 Backlight 서비스 접근·프로젝트 권한·최신 도구와의 호환성은 미확인. 실행 성공을 보장하는 안내가 아님.
`--open` 옵션으로 브라우저가 열릴 수 있음.

- `npm run dev`, `npm run build`, `npm test` 명령은 등록돼 있지 않음
- 패키지 잠금 파일이 없어 `npm ci` 사용 불가
- 분석 과정에서 패키지 설치·미리보기·테스트 실행은 하지 않음

## 이어서 작업할 때 확인할 사항

- 기존 README의 Backlight 링크와 실행 명령에 지정된 프로젝트 ID가 서로 다름. 사용할 프로젝트 확인 필요
- 비활성 버튼 예제는 `variant="disabled"`로 작성됐으나, 컴포넌트는 `primary`·`secondary`만 허용함. 실제 사용 전 수정 여부 검토 필요
- 패키지 내보내기는 `index.js`, 타입은 `index.d.ts`를 가리키지만 저장소에는 `index.ts`만 있음. 외부 배포 전 생성 방법 확인 필요
- 아이콘 표시는 외부 Iconify 서비스 연결에 의존함

이번 정리는 README만 변경. 기존 컴포넌트·스타일·설정·테스트는 그대로 유지함.

## 라이선스와 출처

기존 README에 명시된 출처: [Backlight](https://backlight.dev/)용 Vue 3 starter, ‹div›RIOTS.
MIT 라이선스. 원문과 저작권 표기는 [LICENSE](LICENSE)에 보존됨.
