---
layout: document
title: 개인정보처리방침
description: 공수비서의 기기 저장, 선택적 백업과 공유, 광고 및 이용 통계 처리를 안내합니다.
locale: ko-KR
locale_label: 한국어
language_gateway_url: /apps/gongsu-calculator/privacy/
permalink: /apps/gongsu-calculator/privacy/ko-kr/
app_name: 공수비서
app_url: /apps/gongsu-calculator/
app_icon: /assets/images/gongsu-calculator-icon.png
document_type: privacy
document_label: 개인정보처리방침
support_url: /apps/gongsu-calculator/support/ko-kr/
privacy_url: /apps/gongsu-calculator/privacy/ko-kr/
updated_at: 2026년 12월 12일
---

**시행일 2026년 12월 12일**

DDak Labs는 공수비서 Android 앱에서 어떤 정보를 왜 처리하고 어떻게 보관·삭제하는지 안내합니다. 달력과 정산은 회원가입 없이 사용할 수 있습니다. Google Drive 백업과 이용 통계 공유는 각각 선택할 수 있습니다.

## 기기에 저장하는 정보

근무를 기록하고 정산하기 위해 근무일, 공수, 현장·지급처 이름, 단가 이력, 수당·공제, 메모, 입금액과 배정 내역, 화면 설정을 휴대폰의 앱 전용 저장소에 보관합니다. 복원 직전에는 현재 장부의 안전 사본도 기기에 저장합니다. DDak Labs는 장부를 자체 서버로 수집하거나 원격으로 열람하지 않습니다.

## Google 계정과 Drive 데이터

- **계정 확인**에 Google 로그인을 사용합니다. Google은 계정 식별자, 이메일 주소, 이름과 프로필 사진 등 기본 프로필 정보를 앱에 제공할 수 있습니다. 앱은 선택한 계정의 이메일로 백업 계정을 표시하고 같은 계정인지 확인합니다. 이름과 사진은 장부에 저장하지 않습니다.
- **자동 백업**을 연결하면 장부가 변경될 때 장부 전체와 설정을 이용자 Google Drive의 공수비서 전용 공간에 전송합니다. 앱은 백업할 때마다 새 사본을 만들고 다시 내려받아 내용이 일치하는지 확인합니다. 기기에는 계정 이메일과 마지막 백업 시각, 근무 건수, 입금 합계, 변경 여부 확인값 등 백업 상태를 보관합니다.
- **복원**을 위해 전용 공간에서 사본의 파일 식별자·이름·생성 시각을 조회하고 선택한 사본을 읽습니다. 다른 Drive 문서와 사진에는 접근하지 않습니다. [Google Drive 앱 전용 공간 안내](https://developers.google.com/workspace/drive/api/guides/appdata)
- **정보 보호와 이용 제한**을 위해 Google과의 통신에는 HTTPS를 사용합니다. Google API에서 받은 정보는 계정 확인과 백업·복원에만 사용합니다. 이를 판매하거나 광고·이용 통계에 쓰지 않습니다. Google API에서 받은 정보를 다른 앱으로 이전하거나 사용할 때는 제한적 사용 요건을 포함한 [Google API 서비스 사용자 데이터 정책](https://developers.google.com/terms/api-services-user-data-policy?hl=ko)을 따릅니다.

## 직접 선택한 파일과 공유

- **백업 파일 저장**으로 만든 JSON 파일에는 장부와 설정 전체가 들어 있습니다. 앱은 백업 파일 자체를 별도로 암호화하지 않습니다. 금액 숨기기를 켜도 원본 금액이 들어가므로 본인만 열 수 있는 폴더를 선택하세요. 클라우드 폴더에 저장하면 선택한 서비스로 전송됩니다.
- **가져오기**에서 선택한 엑셀 또는 CSV 파일은 기기에서 읽습니다. 가져온 기록도 장부에 저장하면 이후 백업에 포함됩니다.
- **공수표 보내기**를 누르면 선택한 지급처·현장·기간의 기록으로 파일을 만듭니다. 단가·금액·메모는 포함 항목 설정에 따라 표시됩니다. 공유 창에서 선택한 앱과 수신자에게 전달되므로 미리보기와 수신자를 확인하세요.

## 월간 요약의 광고

앱은 정산에서 여는 월간 요약 화면에 Google AdMob의 비개인 맞춤 광고를 요청합니다. Google은 광고 제공과 측정, 부정 사용 방지를 위해 IP 주소와 대략적인 지역, 앱·기기 또는 광고 식별자, 광고 노출·클릭, 진단·성능 정보를 처리할 수 있습니다. 공수비서는 현장명, 임금, 입금액과 메모를 광고 요청에 넣지 않습니다.

Google의 사용자 메시지 플랫폼을 통해 적용되는 광고 개인정보 선택을 확인합니다. **설정 → 광고 개인정보 선택**에서 해당 기기·지역에 제공되는 선택을 다시 열 수 있습니다. [Google 광고 SDK의 데이터 처리](https://developers.google.com/admob/android/privacy/play-data-disclosure) · [Google 개인정보처리방침](https://policies.google.com/privacy?hl=ko)

## 선택적 이용 통계

기기에는 기능별 사용 횟수, 첫 저장 시각과 근무일, 재사용 여부 등이 남습니다. **설정 → 익명 사용 통계 공유**는 기본적으로 꺼져 있습니다. 켜면 입력과 복원 기능을 개선하기 위해 첫 저장, 첫 저장 다음 날부터 7일 이내 재저장 여부, 입금 기록, 월간 요약 열기, 복원 성공·실패 등의 이벤트와 앱 구분값을 Google Firebase Analytics에 전송합니다. 근무 날짜, 현장 이름, 급여·입금 금액, 메모, Google 계정 이메일은 이벤트에 넣지 않습니다.

분석 SDK는 앱 인스턴스 식별자와 기기·앱 정보, 세션 정보를 처리할 수 있습니다. 설정에서 통계 공유를 끄면 이후 수집을 중지합니다. [Firebase Android SDK 데이터 처리 안내](https://firebase.google.com/docs/android/play-data-disclosure)

## 보관 기간과 삭제 방법

- **기기 기록**은 앱에서 직접 수정하거나 삭제할 수 있습니다. Android 설정에서 앱 저장공간을 지우거나 앱을 삭제하면 기기의 장부와 설정, 안전 사본, 로컬 통계가 삭제됩니다.
- **Drive 연결 해제**는 설정의 백업·복원·가져오기에서 할 수 있습니다. 연결을 해제하면 자동 백업이 중단되고 앱에 저장한 연결 계정과 백업 상태가 초기화됩니다. [Google 계정의 연결 관리](https://myaccount.google.com/connections)에서 공수비서의 접근 권한도 취소할 수 있습니다.
- **Drive 사본**은 이전 버전까지 별도로 남습니다. 기기에서 기록을 삭제하거나 연결을 해제해도 자동으로 지워지지 않습니다. 사본 전체를 지우려면 컴퓨터에서 Google Drive 설정의 앱 관리로 이동해 공수비서의 옵션에서 숨겨진 앱 데이터를 삭제하세요. 필요한 사본은 삭제 전에 따로 보관하세요.
- **직접 저장하거나 공유한 파일**은 저장한 폴더나 수신 앱에서 별도로 삭제하세요. 이미 전송한 파일은 수신자가 별도로 보관할 수 있습니다.

Google 서비스 이용 시 정보는 서비스에 따라 해외 서버에서 처리될 수 있습니다. Google의 처리 목적과 보관 기간은 각 서비스의 설정과 [Google 데이터 보유 정책](https://policies.google.com/technologies/retention?hl=ko)에 따릅니다.

## 개인정보 문의와 권리 행사

DDak Labs의 개인정보 담당자에게 [ddaklabs@gmail.com](mailto:ddaklabs@gmail.com)으로 열람·정정·삭제·처리정지 또는 동의 철회를 요청할 수 있습니다. 문의에 답변하고 후속 조치를 하기 위해 발신 이메일 주소와 문의 내용을 사용합니다. 처리가 끝나면 해당 정보를 삭제하며 법령에 보관 의무가 있는 경우 해당 기간 동안 보관합니다. 문의에 장부 파일이나 개인 급여 내역을 첨부하지 마세요.

처리방침을 변경할 때는 변경 내용과 시행일을 이 페이지에 공지합니다.
