# Beatender · 비텐더

**어떤 칵테일을 만들어야 낯선 이웃의 마음을 열 수 있을까요?**

마을을 탐험하고 퍼즐을 풀어 모은 재료로 주민들이 좋아하는 칵테일을 만드는 힐링 어드벤처입니다.

**Unity · C#**　|　팀 프로젝트 · 개발 중　|　[민태훈](https://github.com/taehuni) · 칵테일 제조와 리듬 입력 구현

<p align="center">
  <a href="https://www.instagram.com/beat_bartender/reel/DgXtF0yhJ4V/"><img src="assets/beatender.jpg" width="27%" alt="비텐더 게임 소개 영상 보기"></a>
  &nbsp;
  <a href="https://www.instagram.com/beat_bartender/reel/DgrWflbBD4L/"><img src="assets/space-bar.jpg" width="27%" alt="칵테일 바 Space Bar 내부 소개 영상 보기"></a>
</p>
<p align="center">
  <a href="https://www.instagram.com/beat_bartender/reel/DgXtF0yhJ4V/">게임 소개 영상</a>　·　<a href="https://www.instagram.com/beat_bartender/reel/DgrWflbBD4L/">Space Bar 둘러보기</a>
</p>

## 제가 구현한 플레이 흐름

손님과 대화를 마치면 시점이 작업대로 옮겨갑니다. 플레이어는 재료를 드래그해 옮기고, 도구를 바꿔 가며 양을 재고 칵테일을 젓습니다. 완성한 한 잔을 손님에게 건네면 제조 과정에 따라 연출과 대사가 달라집니다.

### 첫 잔은 안내를 따라, 다음 잔은 직접

처음부터 모든 도구를 보여 주면 어떤 도구를 언제 써야 할지 알기 어렵습니다. 첫 잔을 만드는 튜토리얼에서는 레시피 카드와 함께 재료 준비, 계량, 젓기 순서에 맞춰 다음 조작을 안내하도록 구현했습니다. 자유롭게 칵테일을 만들 때는 플레이어가 직접 도구를 선택하고 교체할 수 있습니다.

### 음악에 맞춰 저었는데 첫 입력이 빠지는 문제

음악을 듣고 첫 박자를 예상해 누르면 젓기 동작이 시작되기 직전에 입력이 들어올 수 있습니다. 이때 동작이 시작된 뒤부터 입력을 받으면 첫 박자를 놓친 것으로 처리됩니다.

그래서 **젓기 시작 직전에도 짧게 입력을 받도록** 판정 구간을 조정했습니다. 도구마다 기록한 리듬 판정은 한 잔 단위로 모아, 칵테일을 건넬 때 손님의 반응에 반영했습니다.

## 팀 활동

팀은 인하대학교의 창업 지원을 받았습니다. 현재는 [공식 Instagram @beat_bartender](https://www.instagram.com/beat_bartender/)에서 게임과 제작 과정을 소개하고 있습니다.

이 저장소는 개인 기여를 정리한 포트폴리오입니다. 팀의 Unity 프로젝트와 소스 코드는 비공개로 관리합니다.
