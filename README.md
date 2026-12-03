# Vue 3 디자인 시스템 시작 템플릿

2025년 프로젝트로 분류 · 공개 저장소.
Backlight용 Vue 3 예제. 버튼·아이콘과 색상·글꼴·간격 등 공통 디자인 기준을 만들기 위한 기본 틀.
특정 고객사·서비스의 완성 웹사이트가 아님.

## 대표 화면 확인 결과

- 저장소에 기존 대표 스크린샷 없음.
- 일반 웹사이트용 메인 HTML·페이지 라우터·독립 실행 진입 파일 없음.
- 문서와 Vue 예제는 Backlight 및 Dockit 패키지 환경에 의존.
- 현재 Backlight 프로젝트 접근 권한·도구 호환성·실행 성공 여부는 미확인.
- 이번에는 임의의 화면을 만들어 넣지 않음. 실행 환경 확인 후 실제 문서 화면을 캡처해 추가 가능.

## 주요 작업 파일·폴더

| 구분 | 바로가기 | 역할 |
| --- | --- | --- |
| 시작 안내 | [introduction/doc/index.md](introduction/doc/index.md) | 템플릿 소개 문서 |
| 버튼 구현 | [button/src/Button.vue](button/src/Button.vue) | primary·secondary 버튼 |
| 버튼 설명 | [button/doc/button.md](button/doc/button.md) | 사용법·상태 예제 |
| 버튼 표시 예제 | [button/stories](button/stories) | 상태별 Story 자료 |
| 버튼 테스트 | [button/test](button/test) | 테스트 예제. 실행 환경 별도 확인 |
| 아이콘 구현 | [icon/src/Icon.vue](icon/src/Icon.vue) | 외부 Iconify 연동 예제 |
| 색상 | [colors](colors) | 공통 색상 값·문서 |
| 글꼴 기준 | [typography](typography) | 타이포그래피 값·문서 |
| 간격 | [spacing](spacing) | 공통 간격 값 |
| 모서리·그림자 | [border-radius](border-radius) | 모서리 기준. 그림자는 elevation 폴더 |
| 그림자 | [elevation](elevation) | 공통 그림자 기준 |
| 전환 | [transition](transition) | 전환 효과 기준 |
| 겹침 순서 | [z-index](z-index) | z-index 기준 |
| 테마 | [theme/src](theme/src) | 공통 값 연결·밝은/어두운 테마 |
| 문서 화면 틀 | [doc-layout/src/Layout.vue](doc-layout/src/Layout.vue) | 문서 공통 레이아웃 |
| 컴포넌트 내보내기 | [index.ts](index.ts) | Button·Icon 내보내기 |
| 문서 메뉴 | [studio.config.json](studio.config.json) | Backlight 메뉴와 문서 설정 |
| 문서 표시 설정 | [mdvue.config.js](mdvue.config.js) | Vue 문서 화면 설정 |
| 실행 명령·의존성 | [package.json](package.json) | Backlight 실행 명령과 패키지 |
| 라이선스 | [LICENSE](LICENSE) | MIT 원문·저작권 표기 |

각 디자인 기준 폴더의 doc에는 설명과 예제, src에는 관련 구현 자료가 포함된 구조.
GitHub의 Vue·Markdown 링크는 소스·문서 확인용이며 실행 화면과 구분.

## 로컬 실행 방법과 확인 조건

일반 Vite·Nuxt 프로젝트처럼 바로 실행하는 구성이 아님.
기존 package.json의 serve 명령이 지정된 Backlight 프로젝트를 실행하는 방식.

1. Node.js와 npm 준비.
2. Code → Download ZIP 선택 후 압축 해제.
3. package.json이 있는 폴더를 VS Code로 열기.
4. package.json의 Backlight 프로젝트가 사용할 대상인지와 접근 권한부터 확인.
5. 실행 환경 확인 후 기존 명령 사용.

```sh
npm install
npm run serve
```

- serve는 npx backlight@latest serve와 지정 프로젝트 ID, --open 옵션을 사용.
- 최신 Backlight 도구를 내려받아 실행할 수 있으며 브라우저가 열릴 수 있음.
- 서비스 접근·권한·최신 도구 호환성은 미확인. 위 명령의 성공을 검증한 안내가 아님.
- 접속 주소는 실행 도구에서 표시된 주소 사용. 고정 로컬 주소나 공개 미리보기 링크는 제공하지 않음.
- 패키지 잠금 파일이 없어 npm ci 사용 불가.
- npm run dev·npm run build·npm test 명령은 등록돼 있지 않음.
- 파일 더블클릭·Live Server만으로 Vue 문서 환경을 재현할 수 없음.
- 실행을 위해 임의로 새 앱·빌드 설정·프레임워크를 추가하지 않음.

## 유지보수 시 확인할 사항

- 버튼 동작·마크업: button/src/Button.vue. 아이콘은 icon/src/Icon.vue.
- 공통 디자인 값: colors·typography·spacing 등 해당 폴더.
- 문서 예제·설명: 각 폴더의 doc. 표시 예제는 button/stories.
- 기존 안내에 Backlight 소개 링크와 실행 대상 ID 차이가 기록돼 있음. 사용할 프로젝트부터 확인.
- 비활성 버튼 예제는 variant="disabled"이지만 컴포넌트는 primary·secondary만 허용. 실제 사용 전 동작 검토 필요.
- package.json은 index.js·index.d.ts를 내보내기 대상으로 지정하지만 저장소에는 index.ts만 있음. 외부 배포 전 생성 방법 확인 필요.
- 아이콘 표시는 외부 Iconify 서비스 연결에 의존.
- 문서 예제는 @divriots/dockit-vue·@divriots/dockit-core에 의존.
- 이번 정리에서는 위 구현·설정 차이를 수정하지 않고 기존 파일 유지.

## 라이선스·출처

기존 README에 명시된 출처: Backlight용 Vue 3 starter, ‹div›RIOTS.
MIT 라이선스 원문과 저작권 표기는 LICENSE에 보존.

## 안내 정리 기록

2026-12-03: 주요 파일·폴더 링크, 로컬 실행 조건, 대표 화면을 바로 추가하기 어려운 이유 정리.
기존 컴포넌트·스타일·설정·테스트·브랜치·커밋 이력과 공개 설정 유지. 새 웹 배포 없음.
이번 변경은 README만 포함. 패키지 설치·Backlight 실행·화면 캡처·테스트는 수행하지 않음.
