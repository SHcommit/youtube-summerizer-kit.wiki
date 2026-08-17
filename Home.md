# YouTube Summarizer Kit (`chew`) Wiki
YouTube Summarizer Kit (`chew`) 프로젝트의 기술 아키텍처, 성능 벤치마크 보고서 및 커스텀 가이드 모음입니다.
---
## 주요 문서 목차 (Wiki Index)
### 1. 성능 및 벤치마크 (Performance & Benchmarks)
- [[Performance-Analysis]] : **30분 ➔ 1분 50초 (16.3배 속도 향상)** 성능 최적화 및 비교 분석 보고서
- [[Trace-Report]] : OpenTelemetry Jaeger 기반 실시간 스판 실행 지표 분석
### 2. 아키텍처 및 시스템 설계 (Architecture & Design)
- [[Architecture-Guide]] : 포트와 어댑터(Ports & Adapters / 육각형 아키텍처) 9개 레이어 설계 문서
- [[Knowledge-Pack-Spec]] : 데이터 재사용 및 식별자(SHA-256) 호환성 규격
### 3. 사용자 가이드 및 커스텀 (User Guide & Customization)
- [[Configuration-Guide]] : `CHEW.md` 전역 설정 및 `.chew/profiles/` 목적별 문체 커스텀 가이드
- [[Depth-Intensity-Guide]] : 3단계 요약 강도(`quick`, `detailed`, `deep`) 활용법
---
## 관련 링크
- [GitHub Repository 메인](https://github.com/SHcommit/youtube-summerizer-kit)
- [개발 기여 가이드 (CONTRIBUTING.md)](https://github.com/SHcommit/youtube-summerizer-kit/blob/develop/CONTRIBUTING.md)
- [변경 이력 (CHANGELOG.md)](https://github.com/SHcommit/youtube-summerizer-kit/blob/develop/CHANGELOG.md)
