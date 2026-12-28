# 여리고 미션

휴대폰 마이크와 카메라로 하는 수련회 미션 게임입니다. 소리, 사물, 표정 미션을 모두 통과하면 암호가 나옵니다.

- 게임 주소: https://kt95060714-png.github.io/jericho-mission/
- 기본 미션 바꾸기: `index.html`에서 `const DEFAULT` 부분을 고칩니다. 게임 안의 "진행자 설정"에서도 바꿀 수 있습니다.
- 영상과 소리는 휴대폰 안에서만 처리되고 어디로도 전송되지 않습니다.

| 파일 | 내용 |
|---|---|
| `index.html` | 게임 화면과 미션 |
| `human.js` | 얼굴·사물 인식 프로그램 ([Human](https://github.com/vladmandic/human) 3.3.6, MIT, `LICENSE-human.txt`) |
| `models.js` | 인식용 AI 모델 데이터 |
