# 이재용 | Flutter Developer

정식 모바일 앱 출시와 SWgo 해커톤 최우수상 경험을 가진 Flutter 앱 개발자입니다.

[![Notion 포트폴리오](https://img.shields.io/badge/Portfolio-334155?style=flat-square&logo=notion&logoColor=white)](https://app.notion.com/p/ddb30ee6da23826d87b3014aac3b276d)
[![이메일 문의](https://img.shields.io/badge/Email-334155?style=flat-square&logo=gmail&logoColor=white)](mailto:ijaeyong4321@gmail.com)

## About Me

경북소프트웨어마이스터고등학교 소프트웨어개발과에 재학 중이며, Flutter와 Dart를 기반으로 Android 및 iOS 앱을 개발합니다.

사용자 경험과 코드의 유지보수성을 고려하며, 로그 분석과 재현 테스트를 통해 문제의 근본적인 원인을 파악하고 해결합니다.

## Tech Stack

**Mobile Development**

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)

**State Management**

![setState](https://img.shields.io/badge/setState-02569B?style=flat-square)
![ChangeNotifier](https://img.shields.io/badge/ChangeNotifier-02569B?style=flat-square)

**API & Firebase**

![REST API](https://img.shields.io/badge/REST_API-334155?style=flat-square)
![Firebase Authentication](https://img.shields.io/badge/Firebase_Authentication-995000?style=flat-square&logo=firebase&logoColor=white)
![FCM](https://img.shields.io/badge/FCM-995000?style=flat-square&logo=firebase&logoColor=white)

**Backend & Database · Learning**

![Java](https://img.shields.io/badge/Java-995000?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-356B24?style=flat-square&logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

**Development & Collaboration**

![Android Studio](https://img.shields.io/badge/Android_Studio-176B45?style=flat-square&logo=androidstudio&logoColor=white)
![Xcode](https://img.shields.io/badge/Xcode-1261A8?style=flat-square&logo=xcode&logoColor=white)
![Git](https://img.shields.io/badge/Git-A83920?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-334155?style=flat-square&logo=github&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-6941A5?style=flat-square&logo=figma&logoColor=white)

## Selected Projects

| 프로젝트 | 역할 | 주요 성과 |
| :--- | :--- | :--- |
| AI방글이 | Flutter Developer | **정식 출시** |
| Phishing Defense | Frontend / Design | **해커톤 최우수상** |
| DevLink | PO / Frontend | **테스트 62개 통과** |

### AI방글이

AI 음성 통화와 돌봄 리포트를 통해 가족에게 부모님의 안부를 전달하는 서비스입니다.

**2026.08.19 ~ 현재** · Flutter Developer · 5인 팀 · 정식 출시

**기술 스택:** Flutter, Dart, REST API, Firebase Authentication, FCM

**담당 기능**

- 보호자 앱의 통화 일정 및 목소리 설정
- 일간·주간 돌봄 리포트 연동 및 오류 처리
- 사용자 인증 및 세션 관리
- FCM 푸시 알림과 알림 유형별 화면 이동
- 실기기 테스트 및 앱스토어 심사 대응

**트러블슈팅 및 검증**

- **통화 일정 표시 오류:** 기존 시간 필드와 서버 일정 객체의 형식 차이를 해결하기 위해 24시간제 변환 및 기존 필드 대체 처리를 적용했습니다. **단위 테스트 7개 통과.**
- **알림 이동 오류:** 누락 가능한 식별자를 널 허용 필드로 처리하고 상세 화면 이동 조건을 개선했습니다. **단위 테스트 10개 통과.**
- **로그아웃 후 공유 데이터 잔존:** 사용자 세션과 부모님 목록 초기화 로직을 개선했습니다. 코드 수준에서 동작을 확인했으며, 실제 계정 전환 테스트는 미실시 상태입니다.

[![AI방글이 Google Play 다운로드](https://img.shields.io/badge/Google_Play-334155?style=flat-square&logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.kraft.banggeul)
[![AI방글이 App Store 다운로드](https://img.shields.io/badge/App_Store-334155?style=flat-square&logo=appstore&logoColor=white)](https://apps.apple.com/kr/app/id6809143827)
[![AI방글이 상세 포트폴리오](https://img.shields.io/badge/Project_Details-334155?style=flat-square&logo=notion&logoColor=white)](https://app.notion.com/p/ddb30ee6da23826d87b3014aac3b276d#639d0921328846d7a6a7fc634997d622)
[![AI방글이 90초 시연 영상](https://img.shields.io/badge/90s_Demo-334155?style=flat-square)](https://app.notion.com/p/ddb30ee6da23826d87b3014aac3b276d#41a30ee6da238165b581d69aea4aeabb)

소스 코드 비공개

### Phishing Defense

AI와의 대화 및 증거 수집을 통해 피싱 대응 방법을 학습하는 교육 앱입니다.

**2026.07.13 ~ 2026.07.14 (해커톤)** · Frontend / Design · 5인 팀

**기술 스택:** Flutter, Dart, Figma, REST API, ChangeNotifier

**담당 기능**

- UI/UX 설계 및 Flutter 앱 개발
- 로그인·회원가입 API 연동
- AI 채팅 및 중복 메시지 전송 방지
- 메시지 증거 저장 및 중복 선택 방지
- 음성 녹음 및 AI 응답 재생

**트러블슈팅 및 검증**

- **진행도 초기화:** 앱 메모리에 저장된 진행도를 서버 프로필 및 통계에서 다시 조회하도록 개선했습니다. **앱 재실행 후 170 XP 및 완료 1회 유지 확인.**
- **별점 불일치:** 서버 점수와 별점의 불일치를 해결하기 위해 점수 기반 표시 기준을 통일했습니다. **84점 입력 시 별 3개 표시 확인.**
- **인증 만료:** 백엔드의 만료 토큰 응답(401/403)에 대한 세션 갱신 및 API 재요청 처리를 개선했습니다. **로그인·세션 위젯 테스트 7개 통과.**

[![Phishing Defense Flutter 소스 코드](https://img.shields.io/badge/Flutter_Repository-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/2026-gbsw-W/Phishing-Defense/tree/main/mobile)
[![Phishing Defense 상세 포트폴리오](https://img.shields.io/badge/Project_Details-334155?style=flat-square&logo=notion&logoColor=white)](https://app.notion.com/p/ddb30ee6da23826d87b3014aac3b276d#43630ee6da2381e1bec4eecafb5f8f9f)

### DevLink

개발자의 기술 스택과 희망 역할을 기반으로 프로젝트 및 팀원을 추천하는 매칭 플랫폼입니다.

**2026.12.07 ~ 현재** · PO / Frontend · 2인 팀 · 개발 중

**기술 스택:** Flutter, Dart, Firebase Authentication, REST API, setState, ChangeNotifier, SharedPreferences

**담당 기능**

- 서비스 기획 및 UI/UX 설계, Feature-first 기반 프로젝트 구조 설계
- Firebase 사용자 인증 및 세션 만료·복구 처리
- 프로젝트 모집·검색·상세 조회 및 추천 API 연동
- 프로젝트 지원, 지원 내역 조회 및 승인·거절 API 연동
- 모집 상태 동기화, 중복 지원 방지 및 계정별 관심 프로젝트 저장

**트러블슈팅 및 검증**

- **모집 상태 불일치:** 상세 정보를 다시 조회하여 최신 모집 상태와 지원 가능 여부를 반영하도록 개선했습니다.
- **비동기 응답 충돌:** 지원함 전환 시 이전 요청의 응답이 현재 화면의 상태를 덮어쓰지 않도록 처리했습니다.
- **API 오류 처리:** 요청 실패 및 API 미연결 상황에서 사용자 입력을 보존하고 오류를 안내하도록 구현했습니다.
- **반응형 UI:** 320px 및 1024px 화면의 글자 확대 대응과 소형 화면의 키보드 표시 상황을 위젯 테스트로 검증했습니다.

**테스트 및 코드 품질**

![DevLink 로컬 테스트 62개 통과](https://img.shields.io/badge/Tests-62%20Passed-238636?style=flat-square)
![DevLink 정적 분석 문제 0개](https://img.shields.io/badge/Analysis-No%20Issues-238636?style=flat-square)
![DevLink 포맷 검사 통과](https://img.shields.io/badge/Format-Passed-238636?style=flat-square)

| 검증 항목 | 결과 |
| :--- | :--- |
| flutter pub get | 의존성 설치 성공 |
| dart format | 53개 파일 검사, 변경 필요 0개 |
| flutter analyze | 문제 0개 |
| flutter test | 전체 62개 통과 |

- **검증 환경:** macOS 로컬 개발 환경, main 브랜치 작업 트리
- **검증 기록 확인일:** 2026.12.15
- **코드 버전:** 테스트 당시 로컬 작업 트리 (정확한 커밋 SHA 미기록)

위 결과는 로컬 코드의 정적 분석 및 자동화 테스트 결과이며, 실제 백엔드 서버 통합 테스트와는 구분됩니다.

**향후 개발 계획**

- 실제 백엔드 연동 환경에서 통합 테스트
- Android 및 iOS 실기기 검증
- 정식 배포 및 사용자 피드백 기반 서비스 개선

[![DevLink Flutter 프론트엔드 저장소](https://img.shields.io/badge/Flutter_Repository-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/DevLink-KR/DevLink-FE)
[![DevLink GitHub Organization](https://img.shields.io/badge/Organization-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/DevLink-KR)

## Awards

| 수상 시기 | 대회 | 수상 |
| :--- | :--- | :--- |
| 2026.07 | 2026 SWgo 해커톤 프로그램 | **최우수상** |
