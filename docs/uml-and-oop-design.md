# UML 클래스 다이어그램 및 객체지향 설계

소스 기준 커밋 `f0db982`. 아래 도식은 `src/kiosk`의 실제 클래스 관계를 기능별로 나눈 것입니다. 필드와 메소드는 핵심 항목을 발췌했습니다. 기호 없는 메소드는 패키지 접근이며, 인터페이스 메소드는 public입니다. record의 필드는 자동으로 private final이 되고 접근 메소드를 제공합니다.

## 1. 상품과 옵션

```mermaid
classDiagram
    direction TB
    class MenuItem {
        <<abstract>>
        -String name
        -int price
        name() String
        price() int
        options() List~OptionGroup~
        validateOptions(List~Option~ selected) List~Option~
    }
    class Drink {
        -List~OptionGroup~ options
        options() List~OptionGroup~
    }
    class Bakery {
        options() List~OptionGroup~
    }
    class OptionGroup {
        <<record>>
        String label
        List~Option~ choices
    }
    class Option {
        <<record>>
        String label
        int surcharge
    }
    MenuItem <|-- Drink
    MenuItem <|-- Bakery
    Drink "1" --> "0..*" OptionGroup : 옵션 그룹
    OptionGroup "1" --> "1..*" Option : 선택지
```

- MenuItem은 상품명과 기본 가격을 보관하고 옵션 검증을 제공합니다.
- Drink는 상품별로 설정한 옵션 목록을 반환합니다. Bakery는 빈 목록을 반환합니다.
- OptionGroup은 온도·우유 같은 선택 항목을, Option은 HOT·오트밀크 같은 선택지와 추가금을 표현합니다.
- MenuCatalog는 상품 객체를 구성하고 두 화면에 음료·베이커리 목록을 제공합니다.
- 옵션 검증은 그룹 순서대로 한 개씩 선택했는지와 선택지의 값·추가금이 허용 목록에 포함되는지 확인합니다. 선택지 목록은 읽기 전용 복사본으로 보관합니다.

## 2. 장바구니

```mermaid
classDiagram
    direction TB
    class Cart {
        -List~CartItem~ items
        items() List~CartItem~
        add(MenuItem product, List~Option~ options, int quantity)
        changeQuantity(int index, int quantity)
        remove(int index)
        clear()
        total() long
    }
    class CartItem {
        <<record>>
        MenuItem product
        List~Option~ options
        int quantity
        subtotal() long
        description() String
    }
    class MenuItem {
        <<abstract>>
    }
    class Option {
        <<record>>
    }
    Cart "1" --> "0..*" CartItem : 항목 관리
    CartItem "*" --> "1" MenuItem : 주문 상품
    CartItem "1" --> "0..*" Option : 선택 옵션
```

일반 화살표는 참조를 뜻합니다. 주문 확정 후 OrderQuote도 CartItem을 참조할 수 있으므로 생명주기가 Cart에만 종속되는 합성 관계로 표시하지 않았습니다.

Cart.add()는 새 CartItem을 만들고 동일 상품·옵션이면 수량을 합칩니다. 현재 상품 비교는 MenuCatalog에서 재사용하는 객체의 동일성(`==`)을 기준으로 합니다. CartItem은 옵션과 1~99 수량을 검증하고, 옵션 추가금을 포함한 소계를 계산합니다. 수량 변경도 새 CartItem을 생성하므로 같은 검증이 적용됩니다.

## 3. 할인

```mermaid
classDiagram
    direction TB
    class DiscountPolicy {
        <<interface>>
        +label() String
        +discount(long total) long
    }
    class StudentDiscount {
        <<record>>
        String studentCardNumber
        isVerified() boolean
        +discount(long total) long
    }
    class CouponDiscount {
        <<record>>
        String code
        isValid() boolean
        +discount(long total) long
    }
    class DiscountService {
        select(DiscountType type, String code) Optional~DiscountPolicy~
        student(String number) Optional~DiscountPolicy~
        coupon(String code) Optional~DiscountPolicy~
    }
    DiscountPolicy <|.. StudentDiscount
    DiscountPolicy <|.. CouponDiscount
    DiscountService ..> StudentDiscount : 생성과 검증
    DiscountService ..> CouponDiscount : 생성과 검증
```

DiscountType은 NONE·STUDENT·COUPON을 표현하는 enum입니다. 서비스는 선택 종류에 맞는 정책을 만들고 입력을 확인합니다. 사용할 수 있는 정책은 Optional에 담아 반환하며, 사용할 정책이 없으면 빈 결과를 반환합니다. 두 구현 클래스는 label()도 구현합니다.

학생 할인은 시연용 등록 번호 확인 후 10%를 적용합니다. 쿠폰은 CAFE1000에 1,000원을 적용하며, 주문 금액을 넘는 할인은 방지합니다. 주문당 한 정책을 적용합니다.

## 4. 결제

```mermaid
classDiagram
    direction TB
    class PaymentMethod {
        <<interface>>
        +pay(long amount) PaymentResult
    }
    class CardPayment {
        +pay(long amount) PaymentResult
    }
    class CashPayment {
        <<record>>
        long received
        +pay(long amount) PaymentResult
    }
    class PaymentFactory {
        create(PaymentType type, String cashInput) PaymentMethod
    }
    class PaymentResult {
        <<record>>
        boolean approved
        String method
        long change
    }
    PaymentMethod <|.. CardPayment
    PaymentMethod <|.. CashPayment
    PaymentFactory ..> CardPayment : 생성
    PaymentFactory ..> CashPayment : 생성
    PaymentMethod ..> PaymentResult : 결과 반환
```

PaymentType은 CARD·CASH를 표현합니다. PaymentFactory는 현금 입력을 long으로 변환하고 문자·음수·범위 초과를 거부합니다. CashPayment 생성자에서도 음수를 거부합니다. 카드 결제는 모의 승인이고, 현금 결제는 부족 여부와 거스름돈을 계산합니다.

## 5. 주문 확정과 영수증

```mermaid
classDiagram
    direction TB
    class OrderService {
        -int nextNumber
        quote(Cart cart, OrderMode mode, DiscountPolicy policy) OrderQuote
        place(OrderQuote quote, PaymentMethod method) Optional~Order~
    }
    class OrderQuote {
        <<record>>
        List~CartItem~ items
        OrderMode mode
        long subtotal
        String discountLabel
        long discount
        total() long
    }
    class Order {
        <<record>>
        int number
        OrderQuote quote
        PaymentResult payment
    }
    class ReceiptFormatter {
        totals(OrderQuote quote) String
        format(Order order) String
    }
    OrderService ..> OrderQuote : 생성
    OrderService ..> Order : 성공 시 생성
    Order "1" --> "1" OrderQuote : 주문 내역
    ReceiptFormatter ..> Order : 입력으로 사용
```

OrderMode는 DINE_IN·TAKEOUT을 표현합니다. OrderQuote는 항목 목록의 복사본을 보관하며 주문 금액과 할인액 범위를 검증합니다. Order는 PaymentResult도 참조합니다. OrderService는 DiscountPolicy와 PaymentMethod 인터페이스에 의존합니다.

OrderService.place()는 성공 시에만 nextNumber를 증가시키고 Order를 반환합니다. 화면은 성공 후 Cart.clear()를 호출하고, Order를 ReceiptFormatter에 전달합니다. 장바구니를 비워도 주문 내역의 복사본으로 영수증을 작성할 수 있습니다.

## 6. 화면과 객체의 협력

| 화면에서 수행할 일 | 호출할 객체 | 실제 처리 |
|---|---|---|
| 상품 옵션 표시 | MenuItem.options() | 상품별 선택지 반환 |
| 상품 담기·변경 | Cart, CartItem, MenuItem | 항목 합산과 옵션·수량 검증 |
| 할인 종류·코드 전달 | DiscountService.select() | 정책 생성과 등록 정보 검증 |
| 결제 전 주문 구성 | OrderService.quote() | 합계와 할인액 계산, OrderQuote 생성 |
| 결제 객체 요청 | PaymentFactory.create() | 입력 검증과 카드·현금 객체 생성 |
| 결제 요청 | OrderService.place() | PaymentMethod.pay() 실행, 성공 주문 확정 |
| 영수증 표시 | ReceiptFormatter.format() | 공통 영수증 문자열 생성 |

KioskGui와 KioskApp은 위 객체들을 함께 사용합니다. GUI는 창과 버튼을, 콘솔은 텍스트 입출력을 담당합니다.

## 7. 결제 성공·실패 실행 순서

```mermaid
sequenceDiagram
    participant UI as KioskGui
    participant OS as OrderService
    participant PM as PaymentMethod
    participant RF as ReceiptFormatter
    UI->>OS: quote(cart, mode, policy)
    OS-->>UI: 검증된 OrderQuote
    UI->>OS: place(quote, method)
    OS->>PM: pay(quote.total())
    PM-->>OS: PaymentResult
    alt 결제 실패
        OS-->>UI: Optional.empty()
        Note over UI: 부족 안내 후 장바구니 유지
    else 결제 성공
        OS-->>UI: Optional.of(Order)
        Note over UI: cart.clear() 후 화면 갱신
        UI->>RF: format(order)
        RF-->>UI: 영수증 문자열
    end
```

## 8. OOP 4대 원리와 설계 이유

| 원리 | 실제 근거 | 적용 이유 |
|---|---|---|
| 은닉성 | Cart의 private 목록과 items() 복사본, CartItem·OrderQuote 생성자 검증 | 외부 직접 변경과 잘못된 주문 상태 방지 |
| 상속성 | Drink·Bakery가 MenuItem 상속, super(name, price) 호출 | 공통 상품 상태와 검증 재사용 |
| 다형성 | product.options(), policy.discount(), method.pay() | 부모·인터페이스 타입으로 실제 객체별 동작 실행 |
| 추상성 | 추상 MenuItem과 DiscountPolicy·PaymentMethod 인터페이스 | 상품·할인·결제의 공통 규약 표현 |

핵심 코드는 OrderService의 `method.pay(quote.total())`입니다. 서비스는 인터페이스에 결제를 요청하고, 실제 카드·현금 객체가 결과를 반환합니다.

## 9. 설계 개선 전후

| 초기 구조·문제 | 개선 | 이유 |
|---|---|---|
| 음료별 하위 클래스 구상 | 옵션을 생성자로 받는 Drink와 MenuCatalog | 공통 동작을 재사용하고 메뉴 구성을 관리 |
| 학생 여부 직접 선택 | 등록된 시연용 번호 검증 | 할인 조건을 코드로 확인 |
| 화면별 할인 처리 반복 | DiscountService와 DiscountType | 정책 생성·검증 책임 공통화 |
| 화면별 결제 객체 생성 | PaymentFactory와 PaymentType | 현금 입력 검증과 생성 로직 공통화 |
| 화면별 영수증 작성 | ReceiptFormatter | 두 화면에서 같은 출력 로직 사용 |
| 입력 화면 검증에 의존 | MenuItem·CartItem·OrderQuote 검증 | 다른 호출 경로에서도 상태 보호 |
| 콘솔만 제공 | Swing GUI에서 주문 객체 재사용 | 화면 추가 시 핵심 로직 공유 |

## 10. SOLID 관점에서의 검토

| 원칙 | 현재 적용·한계 |
|---|---|
| 단일 책임 | Cart는 장바구니, 정책은 할인, 팩터리는 생성, 포매터는 영수증을 담당 |
| 개방·폐쇄 | 주문 서비스는 결제 구현을 인터페이스로 사용. 새 종류 추가 시 enum·팩터리·화면 선택지는 수정 필요 |
| 리스코프 치환 | Drink·Bakery가 MenuItem의 옵션 목록 반환 규약을 지킴. 빈 목록을 허용하므로 베이커리도 같은 호출 경로 사용 가능 |
| 인터페이스 분리 | 할인과 결제를 별도 인터페이스로 두어 서로의 기능을 요구하지 않음 |
| 의존성 역전 | OrderService는 DiscountPolicy·PaymentMethod로 처리. 화면과 생성 서비스에는 구체 클래스 의존이 있음 |

## 11. 코드 변경과 검증 방법

- 메뉴와 추가금은 MenuCatalog를 확인합니다.
- 학생 할인율은 StudentDiscount를 확인합니다.
- 결제 종류 추가 시 PaymentMethod 구현, PaymentType, PaymentFactory와 화면 입력을 함께 검토합니다.
- 옵션 규칙 변경 시 MenuItem.validateOptions()와 주문 생성 경로를 확인합니다.
- 검증 후 OrderValidationTest를 실행하고 GUI에서 실제 주문을 재확인합니다.

관련 문서 [코드 이해 자료](code-understanding.md) · [README](../README.md)

이 문서의 UML은 핵심 구조를 설명하기 위해 분리·발췌했습니다. 일반 화살표는 객체 참조, 점선 화살표는 생성·호출 의존, 빈 삼각형 실선은 상속, 빈 삼각형 점선은 인터페이스 구현입니다.
