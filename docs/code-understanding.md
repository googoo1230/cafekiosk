# 코드 구조와 주문 흐름 이해하기

이 문서는 GUI에서 상품을 고른 뒤 결제를 마칠 때까지 어떤 객체가 어떤 일을 하는지 설명합니다. 카페라테 HOT·오트밀크 한 잔 주문을 예로 듭니다.

## 1. 먼저 볼 클래스

| 구분 | 클래스 | 역할 |
|---|---|---|
| 화면 | KioskGui | 버튼과 창을 표시하고 입력을 받음 |
| 콘솔 | KioskApp | 숫자·문자 입력으로 같은 주문 로직 사용 |
| 메뉴 구성 | MenuCatalog | 판매 상품, 가격, 옵션 설정 |
| 상품 | MenuItem, Drink, Bakery | 공통 상품 상태와 유형별 옵션 제공 |
| 옵션 | OptionGroup, Option | 우유 같은 옵션 그룹과 오트밀크 같은 선택지 표현 |
| 장바구니 | Cart, CartItem | 전체 목록과 개별 주문 항목 관리 |
| 할인 | DiscountType, DiscountService, DiscountPolicy | 할인 종류 표현, 등록 정보 검증, 할인 계산 규약 |
| 할인 구현 | StudentDiscount, CouponDiscount | 학생 10%, 쿠폰 1,000원 할인 |
| 결제 생성 | PaymentType, PaymentFactory | 결제 종류 선택, 현금 입력 검증, 객체 생성 |
| 결제 구현 | PaymentMethod, CardPayment, CashPayment, PaymentResult | 결제 규약, 모의 승인·거스름돈, 결과 보관 |
| 주문 | OrderService, OrderQuote, OrderMode, Order | 결제 금액 구성, 이용 방식, 성공 주문 확정 |
| 출력 | ReceiptFormatter | 공통 결제 요약과 영수증 문자열 생성 |

## 2. 화면과 주문 객체의 관계

```mermaid
flowchart TD
    G["KioskGui"]
    M["MenuItem · 상품"]
    C["Cart · 장바구니"]
    D["DiscountService · 할인 확인"]
    P["PaymentFactory · 결제 생성"]
    O["OrderService · 주문"]
    R["ReceiptFormatter · 영수증"]
    G --> M
    G --> C
    G --> D
    G --> P
    G --> O
    G --> R
```

실제 호출은 KioskGui가 조정합니다. OrderService는 할인·결제 인터페이스를 사용하고, GUI가 성공 결과인 Order를 ReceiptFormatter에 전달합니다.

## 3. 상품 버튼을 누르면

[KioskGui.java](../src/kiosk/KioskGui.java)의 `addProduct(product)`가 선택한 상품의 `options()`를 읽어 옵션 창을 만듭니다.

[MenuItem.java](../src/kiosk/MenuItem.java)는 추상 클래스입니다.

```java
private final String name;
private final int price;
abstract List<OptionGroup> options();
```

- private은 외부에서 필드를 직접 읽거나 바꾸지 못하게 합니다. 이름·가격은 접근 메소드로 읽습니다.
- final은 객체 생성 후 필드에 다른 값을 다시 대입하지 못하게 합니다.
- abstract 메소드는 하위 클래스가 구현할 규약을 정합니다.

Drink와 Bakery는 `super(name, price)`로 부모 생성자를 호출하고 상품명·가격 관리를 재사용합니다. Drink.options()는 설정된 음료 옵션을, Bakery.options()는 빈 목록을 반환합니다.

`MenuItem product`라는 같은 부모 타입에 `product.options()`를 호출해도 실제 객체의 구현이 실행됩니다. 이것이 상품 구조에서 사용한 다형성입니다.

## 4. 옵션과 수량을 담으면

GUI가 `cart.add(product, options, quantity)`를 호출합니다. [Cart.java](../src/kiosk/Cart.java)는 먼저 CartItem을 생성합니다.

```java
CartItem added = new CartItem(product, options, quantity);
```

[CartItem.java](../src/kiosk/CartItem.java)는 상품·옵션·수량을 보관하는 record입니다. record는 필드와 접근 메소드 등을 자동으로 만들어 줍니다. `product()`, `options()`, `quantity()`로 값을 읽습니다.

생성자에서 다음 검사를 수행합니다.

```java
options = product.validateOptions(options);
if (quantity < 1 || quantity > 99) {
    throw new IllegalArgumentException(...);
}
```

위 예외 문장의 메시지는 설명을 위해 생략했습니다. 실제 코드에는 안내 문구가 들어 있습니다.

`MenuItem.validateOptions()`는 옵션 그룹 수와 선택 수가 같은지, 그룹 순서대로 허용된 선택지를 골랐는지 검사합니다. 검증 후 선택 목록의 읽기 전용 복사본을 보관합니다.

카페라테 HOT·오트밀크 1개는 기본 4,500원에 오트밀크 500원을 더해 5,000원입니다.

```java
return (product.price() + surcharge) * quantity;
```

이 계산은 CartItem.subtotal()이 담당합니다.

## 5. 같은 상품을 다시 담으면

Cart.add()는 기존 항목을 순회하며 상품과 옵션을 비교합니다.

```java
if (current.product() == product
        && current.options().equals(added.options())) {
    changeQuantity(i, current.quantity() + quantity);
    return;
}
```

현재 MenuCatalog는 동일 상품 객체를 계속 재사용하므로 `==`로 같은 상품 객체인지 확인합니다. 별도로 생성한 동일 이름 상품까지 합치는 구조는 아니므로, 메뉴를 동적으로 생성하도록 바꿀 경우 상품 식별자 비교를 검토해야 합니다.

상품과 옵션이 같으면 수량을 합치고, 옵션이 다르면 새 항목으로 담습니다. 수량 합산 후 99개를 넘으면 CartItem 검증에서 거부됩니다.

수량 변경에서도 새 객체를 만듭니다.

```java
items.set(index,
        new CartItem(item.product(), item.options(), quantity));
```

따라서 변경된 수량에도 같은 검증이 적용됩니다.

Cart.total()은 각 CartItem.subtotal()을 합산합니다.

```java
items.stream().mapToLong(CartItem::subtotal).sum()
```

`CartItem::subtotal`은 각 항목의 subtotal() 메소드를 호출한다는 뜻입니다.

Cart.items()는 `List.copyOf(items)`를 반환하므로 외부에서 반환된 목록을 직접 추가·삭제할 수 없습니다. 실제 변경은 Cart의 메소드를 통해 수행합니다.

## 6. 학생·쿠폰 할인을 선택하면

[DiscountType.java](../src/kiosk/DiscountType.java)는 `NONE`, `STUDENT`, `COUPON`이라는 선택 종류를 정의하는 enum입니다.

GUI는 할인 종류와 입력 코드를 [DiscountService.java](../src/kiosk/DiscountService.java)에 전달합니다.

```java
discounts.select(type, code)
```

서비스는 선택 종류에 따라 StudentDiscount 또는 CouponDiscount를 만들고 등록 정보를 확인합니다. 결과 타입은 `Optional<DiscountPolicy>`입니다.

| 반환값 | 의미 |
|---|---|
| Optional.of(policy) | 사용할 할인 정책이 있음 |
| Optional.empty() | 사용할 할인 정책이 없음 |

Optional은 결과가 있을 수도, 없을 수도 있음을 표현합니다. GUI는 코드 입력을 취소하면 진행을 중단하고, 잘못된 코드에는 정상가 진행 여부를 묻습니다.

시연용 학생증은 `DEMO2026001`, `DEMO2026002`이며 학생 할인은 10%입니다. `CAFE1000`은 1,000원 쿠폰입니다. 한 주문에 한 종류를 적용합니다.

## 7. 결제 전 금액을 구성하면

[OrderService.java](../src/kiosk/OrderService.java)의 quote()가 빈 장바구니를 거부하고 총액과 할인액을 구합니다.

```java
OrderQuote quote =
        orders.quote(cart, orderMode, policy);
```

[OrderQuote.java](../src/kiosk/OrderQuote.java)는 결제 전 주문 내역을 보관합니다.

| 값 | 예시 |
|---|---|
| 상품 목록 | 카페라테 HOT·오트밀크 1개 |
| 이용 방식 | 테이크아웃 |
| 할인 전 금액 | 5,000원 |
| 할인액 | 학생 할인 500원 |
| total() | 최종 결제 4,500원 |

생성 시 주문 금액이 0 이상인지, 할인액이 0부터 주문 금액 사이인지 확인합니다. 항목 목록도 복사해 보관합니다. 따라서 장바구니를 비워도 이미 만든 주문 내역은 유지됩니다.

## 8. 결제를 요청하면

[PaymentFactory.java](../src/kiosk/PaymentFactory.java)의 create()가 카드·현금 결제 객체를 생성합니다.

```java
PaymentMethod method =
        payments.create(paymentType, cashInput);
```

현금은 문자를 long 정수로 변환하고 음수와 범위 초과 등을 거부합니다. CashPayment 생성자에서도 음수 금액을 검증합니다.

OrderService.place()는 인터페이스 타입의 method에 같은 메소드를 호출합니다.

```java
PaymentResult payment = method.pay(quote.total());
```

CardPayment는 모의 승인을, CashPayment는 금액 부족과 거스름돈을 처리합니다. 현금 5,000원으로 4,500원을 결제하면 500원을 반환합니다.

결제 실패 시 Optional.empty()를 반환합니다. 성공하면 다음 문장이 실행됩니다.

```java
new Order(nextNumber++, quote, payment)
```

nextNumber++는 현재 번호를 사용한 뒤 1 증가시킵니다. 실패한 결제는 이 문장까지 도달하지 않으므로 번호가 증가하지 않습니다. 주문번호는 프로그램 실행 중에만 관리합니다.

## 9. 성공 후 영수증을 표시하면

GUI는 성공한 Order를 얻고 장바구니를 비운 뒤 화면을 갱신합니다. Order가 참조하는 OrderQuote는 상품 내역의 복사본을 가지고 있습니다.

```java
receipts.format(order)
```

[ReceiptFormatter.java](../src/kiosk/ReceiptFormatter.java)는 주문번호, 이용 방식, 상품 내역, 할인액, 결제 금액과 거스름돈을 문자열로 만듭니다. GUI는 이 문자열을 창에 표시하며, 표시 영역 너비에 맞춰 하이픈 구분선 길이를 조절합니다.

## 10. OOP 원리와 코드 연결

| 원리 | 실제 적용 | 이유 |
|---|---|---|
| 은닉성 | Cart.items(), CartItem 생성자, OrderQuote 생성자 | 내부 목록 보호와 잘못된 상태 차단 |
| 상속성 | Drink·Bakery extends MenuItem | 이름·가격 관리와 공통 검증 재사용 |
| 다형성 | product.options(), method.pay() | 실제 상품·결제 객체별 동작 실행 |
| 추상성 | MenuItem, DiscountPolicy, PaymentMethod | 상품·할인·결제의 공통 규약 정의 |

## 11. 읽어 볼 순서와 발표 연습

1. KioskGui.addProduct()에서 Cart.add()로 이동합니다.
2. CartItem 생성자와 MenuItem.validateOptions()를 확인합니다.
3. CartItem.subtotal()과 Cart.total()로 가격 계산을 따라갑니다.
4. KioskGui.checkout()에서 DiscountService.select()와 OrderService.quote()를 확인합니다.
5. KioskGui.pay()에서 PaymentFactory.create()와 OrderService.place()를 확인합니다.
6. ReceiptFormatter.format()으로 영수증이 만들어지는 과정을 확인합니다.

### 질문과 답변

**내부 목록 대신 복사본을 반환하는 이유는?**

외부에서 장바구니 목록을 직접 변경하지 못하게 하고, Cart가 제공하는 메소드를 통해 상태를 관리하기 위해서입니다.

**현금이 부족할 때 주문이 유지되는 이유는?**

place()가 빈 결과를 반환하면 GUI가 안내 후 메소드 실행을 종료합니다. 성공 경로의 cart.clear()까지 도달하지 않습니다.

**PaymentMethod를 사용하는 이유는?**

OrderService가 공통 pay() 규약으로 결제를 요청하고, 카드·현금 객체가 각자의 처리를 수행하도록 하기 위해서입니다.

**오트밀크 추가금이나 학생 할인율을 바꾸려면?**

MenuCatalog의 옵션 추가금과 StudentDiscount의 RATE를 확인합니다. 변경 후 GUI와 공통 테스트의 예상 금액을 함께 검토합니다.

### 실행 흐름 발표 예시

고객이 옵션을 선택하면 CartItem이 옵션과 수량을 검증하고, Cart가 항목을 관리합니다. 결제 단계에서는 DiscountService가 할인 정보를 확인하고 OrderService가 결제 금액을 구성합니다. PaymentFactory가 만든 결제 객체로 결제를 요청하며, 성공하면 주문번호를 발급하고 GUI가 ReceiptFormatter로 영수증을 작성합니다.
