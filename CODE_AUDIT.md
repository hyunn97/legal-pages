# Quit-Tabacco 코드 조사 기록

조사 기준일: 2026-07-28
조사 대상: `../Quit-Tabacco`의 현재 작업 트리(브랜치 `next-version`)
원칙: 앱 저장소에는 쓰기 작업을 하지 않고 현재 파일을 읽기 전용으로 조사함

> 대상 앱 작업 트리에는 커밋되지 않은 수정 및 신규 파일이 다수 있었습니다.
> 따라서 아래 결과는 마지막 커밋만이 아니라 조사 시점의 실제 작업 트리를
> 기준으로 합니다.

## 확인한 기능과 데이터 흐름

### 로컬 저장

- Hive 로컬 저장소 사용
- 금연 설정 및 기록: 담배 유형, 가격, 액상 구매 주기, 하루 흡연량, 금연 결심일,
  일별·누적 기록, 연속 기간
- 절약·목표 기록: 절약액, 총 사용액, 목표명·금액·카테고리·이미지 식별자,
  사용처·금액·일자·메모
- 앱 설정: 진동, 소리, 자동 적립, 흡연 상태, 담배 표현 방식, 버튼 누적 횟수
- Android manifest에서 OS 자동 앱 백업 비활성화

주요 근거:

- `lib/storage/hive_storage.dart`
- `lib/storage/storage_keys.dart`
- `lib/hive_models/hive_smoke_model.dart`
- `lib/hive_models/hive_usage_note.dart`
- `lib/domain/daily_quit_record.dart`
- `lib/domain/saving_goal.dart`

### Firebase 로그인 및 Firestore 백업

- Google Sign-In으로 Firebase Authentication 로그인
- 로그인 이용자의 UID 아래 `users/{uid}/backups/current` 한 문서에 백업
- 저장과 복원 모두 사용자가 설정 화면에서 직접 실행
- 저장 시 기존 원격 백업을 덮어쓰고, 복원 시 현재 로컬 기록을 덮어씀
- 설정 화면에서 로그인한 Google 계정 이메일을 표시
- 로그아웃 기능은 있으나 Firebase 계정 삭제 및 원격 백업 삭제 UI는 없음
- Firestore 보안 규칙은 인증 이용자 본인의 UID 경로만 접근 허용

주요 근거:

- `lib/services/firebase_backup_sync_service.dart`
- `lib/services/local_backup_service.dart`
- `lib/domain/app_backup.dart`
- `lib/home_page/setting_page.dart`
- `firestore.rules`

주의할 점:

- 조사 시점의 `AppBackup.toMap()`은 `soundEnabled`를 저장하지만
  `firestore.rules`의 허용 키 목록에는 `soundEnabled`가 없습니다. 저장소의
  규칙이 그대로 배포되어 있다면 새 백업 쓰기가 거부될 가능성이 있습니다.
  실제 배포 규칙과 기능 정상 작동 여부는 Firebase Console 확인이 필요합니다.

### Firebase Analytics

- `firebase_analytics` 의존성과 Android 네이티브 Analytics 의존성이 있음
- 앱 시작 시 Firebase가 초기화됨
- 분석 수집을 비활성화하는 설정을 찾지 못함
- `logEvent`, `setUserId`, 사용자 정의 속성 호출은 찾지 못함
- 따라서 SDK 자동 수집 이벤트·속성은 처리될 수 있으나 별도 사용자 정의
  이벤트는 코드에서 확인되지 않음

주요 근거:

- `pubspec.yaml`
- `android/app/build.gradle`
- `lib/app/app_bootstrap.dart`

### AdMob

- 앱 시작 시 Google Mobile Ads SDK 초기화
- “신체 변화” 화면에 실제 광고 단위 ID를 사용한 배너 광고 요청
- 기본 `AdRequest()` 사용
- 광고는 2분마다 다시 요청하도록 구현
- UMP 동의 SDK, 비개인화 광고 파라미터, 광고 ID 수집 차단 설정은 찾지 못함

주요 근거:

- `lib/app/app_bootstrap.dart`
- `lib/second_pages/body_change_page.dart`
- `android/app/src/main/AndroidManifest.xml`

### Google Play 업데이트

- `in_app_update`를 사용해 Android 업데이트 가능 여부를 확인하고 즉시 업데이트
  또는 Play 스토어 이동을 제공
- 이는 Google Play 결제 기능이 아님

주요 근거:

- `lib/services/app_update_service.dart`
- `pubspec.yaml`

## 코드에서 확인되지 않은 기능

다음 SDK, 의존성 또는 구현은 조사한 현재 작업 트리에서 찾지 못했습니다.

- RevenueCat
- Google Play Billing / 인앱 결제
- 유료 상품, 구독, 구매 복원
- Firebase Crashlytics
- Firebase Cloud Messaging
- 서버 측 별도 API
- 앱 자체 쿠키

RevenueCat 운영 설정에는 향후 판매할 `Premium Lifetime` 상품과 entitlement가
등록되어 있다는 운영자 확인을 받았습니다. 이는 앱 코드에서 확인된 현재 기능이
아니며, Google Play의 비소모성 일회성 영구 이용권으로 연동할 예정인 기능입니다.

Google UMP도 현재 코드에는 구현되어 있지 않습니다. 다음 앱 업데이트에서
지역·동의 상태 확인, 필요한 경우 광고 요청 전 동의 화면 표시, 설정 화면의
개인정보 선택 재진입, 맞춤형·비맞춤형·제한된 광고 분기를 구현할 예정이라는
운영 정책을 확인했습니다. 실제 구현과 AdMob 콘솔 메시지 설정 확인 전에는 현재
기능으로 간주하지 않습니다.

## 운영 환경에서 추가 확인이 필요한 항목

- 사업자등록증상 정확한 상호와 판매자 정보
- Analytics 데이터 보유기간 2개월 설정의 실제 적용 여부
- Firestore 데이터베이스 리전과 실제 배포된 보안 규칙
- Google 서비스 국외 이전 고지에 필요한 국가·시점·방법·보유기간
- UMP 앱 구현 및 AdMob 개인정보 메시지 설정
- Premium Lifetime 및 RevenueCat 앱 연동 구현
- GitHub Pages 공고일과 Premium Lifetime 포함 앱 업데이트 시행일

`soundEnabled`가 Firestore 허용 키 목록에 없는 문제는 앱 저장소에서 별도로
수정하고 실제 배포 규칙을 확인해야 합니다. legal-pages 작업에서는 앱 저장소를
수정하지 않았습니다.
