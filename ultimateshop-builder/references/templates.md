# 템플릿

아래는 시작용 패턴이다.  
실제 서버를 볼 수 있으면 그 서버의 기존 스타일에 맞춰 조정한다.

## 1. 명령어로 여는 간단 상점

```yml
settings:
  menu: 'example-shop-menu'
  buy-more: true
  shop-name: 'Test Shop'
  hide-message: false
  secret-shop-items: true
  allow-favourite: true

items:
  A:
    price-mode: CLASSIC_ALL
    product-mode: CLASSIC_ALL
    display-item:
      material: BREAD
      name: '&eTest Bread'
    add-lore:
      - '&7Buy: {buy-price}'
      - '&7Sell: {sell-price}'
    products:
      1:
        material: BREAD
        amount: 1
    buy-prices:
      1:
        economy-plugin: Vault
        amount: '10'
        placeholder: '{amount}$'
        start-apply: 0
    sell-prices:
      1:
        economy-plugin: Vault
        amount: '6'
        placeholder: '{amount}$'
        start-apply: 0
```

Open with:

```text
/shop menu test
```

NPC example:

```text
/npc action bread_shop RIGHT_CLICK add player_command shop menu test
```

## 2. 일일 구매 제한이 있는 중간 상점

```yml
settings:
  menu: 'example-shop-menu'
  buy-more: true
  shop-name: 'Daily Bread Shop'
  hide-message: false
  secret-shop-items: true
  allow-favourite: true

items:
  A:
    price-mode: CLASSIC_ALL
    product-mode: CLASSIC_ALL
    display-item:
      material: BREAD
      name: '&eBread'
    add-lore:
      - '&7Buy: {buy-price}'
      - '&7Sell: {sell-price}'
      - '&7Daily buy limit: 10'
    products:
      1:
        material: BREAD
        amount: 1
    buy-prices:
      1:
        economy-plugin: Vault
        amount: '10'
        placeholder: '{amount}$'
        start-apply: 0
    sell-prices:
      1:
        economy-plugin: Vault
        amount: '6'
        placeholder: '{amount}$'
        start-apply: 0
    buy-limits:
      default: 10
    buy-times-reset-mode: 'TIMED'
    buy-times-reset-time: '00:00:00'
```

## 3. 고급 동적 가격 패턴

유저가 Placeholder 소스를 명확히 확인해준 경우에만 사용한다.

```yml
items:
  A:
    price-mode: CLASSIC_ALL
    product-mode: CLASSIC_ALL
    products:
      1:
        material: BREAD
        amount: 1
    buy-prices:
      1:
        economy-plugin: Vault
        amount: '%some_placeholder%'
        min-amount: '5'
        max-amount: '20'
        placeholder: '{amount}$'
```

이 패턴을 쓸 때는 항상 같이 적는다.

- 어떤 Placeholder가 반드시 존재해야 하는지
- 그 Placeholder를 어떻게 테스트하는지
- 파싱 실패 시 어떤 fallback을 둘지

## 4. 새 메뉴 파일 패턴

유저가 별도 GUI를 원할 때만 생성한다.

```yml
title: '{shop-name}'
size: 54
layout:
  - '000000000'
  - '0ABCDEFG0'
  - '000000000'
  - '000000000'
  - '000000000'
  - '0000Z0000'

buttons:
  0:
    display-item:
      material: BLACK_STAINED_GLASS_PANE
      name: ' '
  Z:
    display-item:
      material: BARRIER
      name: '&cClose'
    actions:
      1:
        type: close
```

## 생성 규칙

- 테스트 상점은 상품 1개 예제로 시작한다.
- 유저가 커스텀 레이아웃을 원하지 않으면 기존 menu ID를 재사용한다.
- 상품 ID는 `A`, `B`, `C`처럼 단순하게 둔다.
- 서버의 기존 화폐 placeholder 스타일을 알면 그것에 맞춘다.
