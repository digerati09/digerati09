
# 이재용 | Flutter Developer

정식 모바일 앱 출시 및 SWgo 해커톤 최우수상 경험을 가진 Flutter 앱 개발자입니다.

[![Portfolio](https://img.shields.io/badge/Portfolio-334155?style=flat-square&logo=notion&logoColor=white)](https://app.notion.com/p/ddb30ee6da23826d87b3014aac3b276d)
[![Email](https://img.shields.io/badge/Email-334155?style=flat-square&logo=gmail&logoColor=white)](mailto:ijaeyong4321@gmail.com)

## About Me

경북소프트웨어마이스터고등학교에 재학 중이며 Flutter와 Dart로 Android 및 iOS 앱을 개발합니다. 사용자 경험과 유지보수성을 고려하고, 로그와 재현 테스트를 기반으로 문제의 원인을 분석합니다.

## Tech Stack

**Mobile Development**

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)
![Riverpod](https://img.shields.io/badge/Riverpod-02569B?style=flat-square)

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

- **통화 일정 표시 오류:** 기존 시간 필드와 서버 일정 형식의 차이를 해결하기 위해 24시간제 변환 및 이전 필드 fallback을 적용했습니다. 단위 테스트 7개 통과.
- **알림 이동 오류:** 식별자가 누락될 수 있는 응답을 선택값으로 처리하고 상세 화면 이동 조건을 개선했습니다. 단위 테스트 10개 통과.
- **로그아웃 후 공유 데이터 잔존:** 세션과 부모님 목록 초기화 로직을 개선했습니다. 코드 흐름 검증 완료(실제 계정 전환 테스트 미실시).

[![Google Play](https://img.shields.io/badge/Google_Play-334155?style=flat-square&logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.kraft.banggeul)
[![App Store](https://img.shields.io/badge/App_Store-334155?style=flat-square&logo=appstore&logoColor=white)](https://apps.apple.com/kr/app/id6809143827)
[![Details](https://img.shields.io/badge/Project_Details-334155?style=flat-square&logo=notion&logoColor=white)](https://app.notion.com/p/ddb30ee6da23826d87b3014aac3b276d#639d0921328846d7a6a7fc634997d622)
[![Demo](https://img.shields.io/badge/90s_Demo-334155?style=flat-square)](https://app.notion.com/p/ddb30ee6da23826d87b3014aac3b276d#41a30ee6da238165b581d69aea4aeabb)

Flutter 저장소 비공개

### Phishing Defense

AI와의 대화 및 증거 수집을 통해 피싱 대응 방법을 학습하는 교육 앱입니다.

**2026.07.13 ~ 2026.07.14 (해커톤)** · Frontend / Design · 5인 팀 · 최우수상

**기술 스택:** Flutter, Dart, Figma, REST API

**담당 기능**

- UI/UX 설계 및 Flutter 앱 개발
- 로그인·회원가입 API 연동
- AI 채팅 및 중복 전송 방지
- 메시지 증거 저장 및 중복 선택 방지
- 음성 녹음 및 AI 응답 재생

**트러블슈팅 및 검증**

- **진행도 초기화:** 메모리에만 저장된 진행도를 서버 프로필 및 통계에서 다시 조회하도록 수정했습니다. 앱 재실행 후 170 XP 및 완료 1회 유지 확인.
- **별점 불일치:** 서버 점수와 별점의 불일치를 해결하기 위해 점수 기반 표시 기준을 통일했습니다. 84점·서버 별점 0개 입력 시 별 3개 표시 확인.
- **인증 만료:** 백엔드의 만료 토큰 응답(401/403)에 대한 갱신 처리를 개선했습니다. 로그인·세션 위젯 테스트 7개 통과.

[![Repository](https://img.shields.io/badge/Flutter_Repository-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/2026-gbsw-W/Phishing-Defense/tree/main/mobile)
[![Details](https://img.shields.io/badge/Project_Details-334155?style=flat-square&logo=notion&logoColor=white)](https://app.notion.com/p/ddb30ee6da23826d87b3014aac3b276d#43630ee6da2381e1bec4eecafb5f8f9f)

### DevLink

개발자의 기술 스택과 희망 역할을 기반으로 프로젝트 및 팀원을 추천하는 매칭 플랫폼입니다.

**2026.12 ~ 현재** · PO / Frontend · 2인 팀 · 개발 중

**기술 스택:** Flutter, Dart, Riverpod, REST API

**담당 기능 및 개발 범위**

- 서비스 기획 및 UI/UX 설계
- Feature-first 기반 프로젝트 구조 설계
- JWT 인증 및 개발자 프로필 관리
- 프로젝트 모집·검색·지원 기능
- 매칭 점수 및 추천 이유 제공

**개발 현황:** 프론트엔드 저장소에 위 기능 범위가 문서화되어 있으며, 기능별 완료 및 통합 테스트 여부는 확인 중입니다.

**개발 목표:** 모집 상태 및 지원 가능 여부의 서버 동기화와 배포 전 통합 테스트를 통해 서비스 안정성을 확보합니다.

[![Repository](https://img.shields.io/badge/Flutter_Repository-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/DevLink-KR/DevLink-FE)
[![Organization](https://img.shields.io/badge/Organization-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/DevLink-KR)

## Awards

**2026.07 · 2026 SWgo 해커톤 프로그램 최우수상** — Phishing Defense
