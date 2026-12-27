# Troubleshooting Note

개인 프로젝트 [LogCollector](https://github.com/SoyunJu/LogCollector)를 만들며 겪은 문제와 해결 과정을 기록합니다.
모든 기록은 **현상 → 원인 분석 → 해결 → 결과** 순서입니다.

```mermaid
timeline
    title 2026년 1월 기록
    1월 1일 : Docker Desktop 가상화 인식 오류
    1월 2일 : QClass 인식 오류
            : 로그 요약 추출
            : JPAQueryFactory 주입 실패
    1월 3일 : 해시 기반 중복 집계
    1월 4일 : 테스트 결과 가독성
            : GitHub Push Protection
```

## Backend

| 날짜 | 기록 | 핵심 |
|---|---|---|
| 01-02 | [대용량 로그 가독성 개선](backend/260102-log-summary-extraction.md) | 에러 시점부터 최대 30줄만 추출, 응답 전용 DTO 분리 |
| 01-03 | [해시 기반 로그 중복 판별과 집계](backend/260103-log-deduplication-hash.md) | SHA-256 해시로 같은 에러를 묶고 반복 횟수만 갱신 |

## Database

| 날짜 | 기록 | 핵심 |
|---|---|---|
| 01-02 | [JPAQueryFactory 빈 주입 실패](database/260102-jpaqueryfactory-bean.md) | 설정 클래스에서 빈으로 등록, 동적 검색 조건 구성 |

## Infra

| 날짜 | 기록 | 핵심 |
|---|---|---|
| 01-01 | [Docker Desktop 가상화 인식 오류](infra/260101-docker-virtualization-issue.md) | BIOS 업데이트 후 SVM Mode 재활성화 |
| 01-02 | [IntelliJ QClass 인식 오류](infra/260102-intellij-qclass-not-found.md) | jakarta용 Querydsl 의존성, 생성 소스 폴더 지정 |

## QA

| 날짜 | 기록 | 핵심 |
|---|---|---|
| 01-04 | [테스트 결과 가독성 향상](qa/260104-test-report-readability.md) | 로그 집계 과정을 표로 출력 |

## Security

| 날짜 | 기록 | 핵심 |
|---|---|---|
| 01-04 | [GitHub Push Protection 대응](security/260104-github-push-protection.md) | 커밋된 API 키 제거, 비밀값 파일 분리 |
