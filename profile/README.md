![묘식단 · 매일의 식단부터 건강검진까지, 우리 고양이의 건강을 한곳에서](https://raw.githubusercontent.com/MyoSicdan/.github/main/profile/images/cover.png)

# 묘식단을 만드는 두 사람

고양이가 오늘 물을 얼마나 마셨는지 기억하기는 쉽지 않습니다. 병원에서 지난 한 달의 변화를 설명하기는 더 어렵습니다. 저희는 보호자가 **평소에 짧게 기록하고, 필요할 때 모아 볼 수 있는 앱**을 만들었습니다.

| 급여 계획 | 주간·월간 기록 | 건강 리포트 |
|:---:|:---:|:---:|
| ![사료별 급여량과 시간대](https://raw.githubusercontent.com/MyoSicdan/.github/main/profile/images/food.jpg) | ![주별 보기와 월별 보기를 전환하는 실제 시연](https://raw.githubusercontent.com/MyoSicdan/.github/main/profile/images/daily.gif) | ![열량과 체중을 함께 비교하는 그래프](https://raw.githubusercontent.com/MyoSicdan/.github/main/profile/images/report.jpg) |
| 고양이에게 맞는 양을 계산해 끼니별로 나눕니다. | 식사와 음수, 배변·배뇨의 변화를 기간별로 확인합니다. | 먹은 열량과 체중이 어떻게 달라졌는지 비교합니다. |

## 진료 전후에도 이어지는 기록

- **진료 전** · 최근 30일 또는 60일의 생활 기록을 PDF로 모아 공유합니다.
- **검사 후** · 검사표 사진에서 읽은 수치를 원본과 비교하고 수정한 뒤 저장합니다.
- **집에서** · 약마다 복약 시간을 정하면 휴대폰에서 알림을 받을 수 있습니다.

## 어떻게 만들었나요?

React Native와 TypeScript로 iOS와 Android 화면을 구현했습니다. Firebase에서 고양이별 기록을 관리하고 Google Cloud Document AI로 검사표를 읽습니다. 열량과 체중 추세는 앱이 계산하며, 지원되는 iOS 기기에서는 Apple Foundation Models로 요약 문장을 다듬습니다.

**2026 캡스톤 프로젝트** · 참여 개발자 [@jjominu](https://github.com/jjominu) · [@kkkkkasp0](https://github.com/kkkkkasp0)

위 화면은 개발 중 촬영한 iOS 시연입니다. 앱은 스토어에 출시하지 않았으며 건강 정보는 보호자의 기록 관리를 위한 참고 자료입니다.
