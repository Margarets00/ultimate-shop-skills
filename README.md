# ultimate-shop-skills

UltimateShop 관련 AI 스킬 모음 저장소.

현재 포함된 스킬:

- `ultimateshop-builder`
  - UltimateShop 상점을 질의응답으로 설계하고
  - `간단 상점 / 중간 상점 / 고급 상점`으로 분류한 뒤
  - YAML 초안과 적용 절차를 생성하는 스킬

## 구조

```text
ultimateshop-builder/
  SKILL.md
  references/
    modes.md
    questionnaire.md
    templates.md
    ultimateshop-notes.md
```

## 설치 방식

이 저장소를 받은 뒤, AI에게 아래처럼 설치를 요청하면 된다.

```text
이 저장소의 `ultimateshop-builder` 스킬을 내 로컬 AI 스킬 폴더에 설치해줘. `SKILL.md`와 `references` 구조를 그대로 유지해줘.
```

설치 후 테스트 예시:

```text
UltimateShop용 새 상점을 하나 만들고 싶어. 인터뷰부터 시작해줘.
```

레퍼런스 기반 테스트 예시:

```text
fish 상점처럼 만들고 싶은데, 빵하고 사과만 팔고 일일 구매 제한 추가해줘.
```

Nexo 아이템 테스트 예시:

```text
플레이어가 Nexo 커스텀 아이템을 판매할 수 있는 상점을 만들고 싶어.
```
