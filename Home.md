# 📚 프론트엔드 코드 컨벤션

> 이 문서는 플러그 플랫폼의 프론트엔드 개발 시 일관성과 유지보수성을 높이기 위한 코드 컨벤션 가이드입니다.

| 제목 | 설명 |
|------|------|
| [01. 패키지 작성 및 구조 컨벤션](https://github.com/pluxity/plug-platform/wiki/01.-%ED%8C%A8%ED%82%A4%EC%A7%80-%EC%9E%91%EC%84%B1-%EB%B0%8F-%EA%B5%AC%EC%A1%B0-%EC%BB%A8%EB%B2%A4%EC%85%98) | 모노레포 환경에서의 `packages/`, `apps/` 구조 및 작성 방식 정의 |
| [02. UI 컴포넌트 코드 컨벤션](https://github.com/pluxity/plug-platform/wiki/02.-UI-%EC%BB%B4%ED%8F%AC%EB%84%8C%ED%8A%B8-%EC%BD%94%EB%93%9C-%EC%BB%A8%EB%B2%A4%EC%85%98) | 디자인 시스템 기반 UI 컴포넌트의 구조, 네이밍, 타입, 스타일 가이드 |
| [03. 상태 및 데이터 관리 컨벤션](https://github.com/pluxity/plug-platform/wiki/03.-%EC%83%81%ED%83%9C-%EB%B0%8F-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EA%B4%80%EB%A6%AC-%EC%BB%A8%EB%B2%A4%EC%85%98) | 클라이언트 상태, 서버 상태, 액션/Mutation, 캐싱 전략 및 SWR 설정 기준 |
| [04. 라우팅 및 보호 라우트 컨벤션](https://github.com/pluxity/plug-platform/wiki/04.-%EB%9D%BC%EC%9A%B0%ED%8C%85-%EB%B0%8F-%EB%B3%B4%ED%98%B8-%EB%9D%BC%EC%9A%B0%ED%8A%B8-%EC%BB%A8%EB%B2%A4%EC%85%98) | React Router 기반의 경로 구조, 라우터 분리 및 ProtectedRoute 설계 가이드 |
| [05. 타입 설계 컨벤션](https://github.com/pluxity/plug-platform/wiki/05.-%ED%83%80%EC%9E%85-%EC%84%A4%EA%B3%84-%EC%BB%A8%EB%B2%A4%EC%85%98) | domain, response, store, 컴포넌트 별로 타입을 구분하고 설계하는 방식 |
| [06. PWA, SEO, 접근성, 웹 성능 컨벤션](https://github.com/pluxity/plug-platform/wiki/06.-PWA,-SEO,-%EC%A0%91%EA%B7%BC%EC%84%B1,-%EC%9B%B9-%EC%84%B1%EB%8A%A5-%EC%BB%A8%EB%B2%A4%EC%85%98) | Lighthouse 기준 대응, preload, lazy load, manifest 구성, 접근성 체크 |
| [07. i18n 다국어 전략](https://github.com/pluxity/plug-platform/wiki/07.-i18n-%EB%8B%A4%EA%B5%AD%EC%96%B4-%EC%A0%84%EB%9E%B5) | 언어 코드, 번역 키 네이밍, fallback, SSR 대응까지 고려한 다국어 전략 |
| [08. 에러 처리 및 UX 컨벤션](https://github.com/pluxity/plug-platform/wiki/08.-%EC%97%90%EB%9F%AC-%EC%B2%98%EB%A6%AC-%EB%B0%8F-UX-%EC%BB%A8%EB%B2%A4%EC%85%98) | 토스트 메시지, 에러 메시지 관리, 에러 바운더리 및 UX 가이드 포함 |
| [09. 코드 스타일 컨벤션](https://github.com/pluxity/plug-platform/wiki/09.-%EC%BD%94%EB%93%9C-%EC%8A%A4%ED%83%80%EC%9D%BC-%EC%BB%A8%EB%B2%A4%EC%85%98) | import 순서, eslint/prettier 설정, naming 룰, 주석, husky, JSDoc 등 |
| [10. 커밋 메시지 & PR 템플릿](https://github.com/pluxity/plug-platform/wiki/10.-%EC%BB%A4%EB%B0%8B-%EB%A9%94%EC%8B%9C%EC%A7%80-&-PR-%ED%85%9C%ED%94%8C%EB%A6%BF) | Conventional Commit 포맷, PR 체크리스트, 리뷰 라벨링 규칙 정의 |