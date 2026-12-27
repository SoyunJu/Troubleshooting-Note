# IntelliJ IDE 내 QClass 인식 오류 및 빌드 환경 부적합

## 1. 현상 (Symptom)

cannot find symbol: class QErrorLog 에러가 발생하며, Gradle 빌드는 성공함에도 불구하고 IDE 편집기에서 빨간 줄이 뜨고 컴파일이 중단됨.

## 2. 원인 분석 및 진단 (Diagnosis)

IDE 경로 미인식: Gradle이 build/generated 경로에 QClass 자바 파일을 생성했으나, IntelliJ가 해당 디렉터리를 소스 코드로 인식하지 않아 발생함.

Jakarta EE 전환: Spring Boot 3 버전 사용에 따라 jakarta.persistence 패키지를 지원하는 Querydsl 5.0의 특정 설정(classifier: 'jakarta')이 누락되어 클래스 로드에 간섭 발생.

## 3. 해결 조치 (Action Taken)

의존성 보정: build.gradle에 jakarta 분류자가 포함된 Querydsl 의존성을 명시하고, jakarta.annotation-api 등을 추가하여 환경 동기화.

소스 루트 수동 지정: build/generated/sources/annotationProcessor/... 폴더를 마우스 우클릭하여 **'Generated Sources Root'**로 강제 지정.

캐시 초기화: Invalidate Caches 기능을 사용하여 IDE의 내부 인덱스를 재구성함으로써 물리 파일과 프로젝트 구조 간의 싱크를 맞춤.

## 4. 결과 (Result)

QErrorLog 클래스 참조가 정상화되어 Querydsl을 이용한 동적 쿼리 작성이 가능해짐.

자동화 도구가 생성한 산출물(Artifact)의 경로를 IDE 환경에 맞게 수동 제어하는 환경 구성 역량 확보.
