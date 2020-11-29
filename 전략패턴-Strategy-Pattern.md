### 전략패턴이란?

전략(어떤 목적을 달성하기 위한 알고리즘) 을 쉽게 바꿀 수 있도록 도와주는 디자인 패턴

ex) 게임 프로그래밍에서 게임 캐릭터가 자신이 처한 상황에 따라 공격이나 행동하는 방식을 바꾸고 싶을 때

<img src="https://user-images.githubusercontent.com/37240495/100540533-2a7df580-3281-11eb-9c1b-5d8309b35340.png" width="600"></img>

전략패턴을 그림으로 나타내면 위와 같다.

Context는 Strategy를 의존하고 있고, Strategy를 구현한 여러개의 클래스가 존재한다. Context 입장에서 Strategy가 여러가지라고 하더라도, 필요에 따라 의존을 변경하기 쉽다.

- `Strategy`: 인터페이스나 추상 클래스로 외부에서 동일한 방식으로 알고리즘을 호출하는 방법을 명시
- `ConcreateStrategy1, 2, 3`: 스트래티지 패턴에서 명시한 알고리즘을 실제로 구현한 클래스
- `Context`: 스트래티지 패턴을 이용하는 역할 수행. 필요에 따라 동적으로 구체적인 전략을 바꿀 수 있도록 setter 메서드 제공

### 언제 사용할까?

의존하는 객체가 자주 바뀌는 경우

"바뀌는 부분은 따로 뽑아서 **캡슐화**시킨다. 그렇게 하면 나중에 바뀌지 않는 부분에는 영향을 미치지 않은 채로 그 부분만 고치거나 확장할 수 있다"

### 적용 예시 ([참고링크](https://siyoon210.tistory.com/97))

Soldier(군인)이라는 클래스와 Gun(총)이라는 클래스가 있고, Soldier클래스는 Gun클래스를 의존하고 있다고 가정해봅시다. 이런 경우를 코드로 간략하게 나타내면 아래와 같습니다.

```jsx
class Soldier{
    . . .
    const gun = new Gun();
    . . .
}
```

하지만 Soldier입장에서, 사용하는 무기가 Gun이 아닌 다른 경우가 존재 할 수 도 있습니다. 예를 들어, Sword(검)이라던지, Bow(활) 같은 경우입니다. 그럼 매번 의존하는 무기가 변경 될 때 마다 코드를 변경 해주어야 합니다.

- Soldier의 무기가 Sword로 변경 되어야 하는 경우

    ```jsx
    class Soldier{
        . . .
        const sword = new Sword();
        . . .
    }
    ```

- Soldier의 무기가 Bow로 변경 되어야 하는 경우

    ```jsx
    class Soldier{
        . . .
        const bow = new Bow();
        . . .
    }
    ```

무기의 종류가 바뀔 때 마다, Solider 클래스의 수정이 수반 되어야 합니다. 이런 경우 전략 패턴을 적용하게 되면 Solider의 코드 변경 없이 다른 무기를 의존하게 할 수 있습니다.

각 무기들이 공통된 메소드만을 가지고 있을 때, 이를 Weapon(무기)라는 인터페이스로 두고 각 무기들은 Weapon을 구현한 클래스로 만들 수 있습니다. 이런식으로 구현하면 Soldier 입장에서 참조 타입을 Weapon으로 받을 수 있습니다.

```jsx
class Soldier{
    . . .
    const weapon = new Gun();
    . . .
}
```

여기서 Gun()이라는 클래스의 생성자가 들어가기 때문에, 자주 바뀌는 무기로부터 완전히 코드가 자유롭지 못합니다. 이를 해결 하기 위해서 Weapon 객체를 생성하고 Soldier에게 전달 해주는 Client 객체를 따로 만들어 줍니다. 

```jsx
class Client{
    . . .
    const weapon = new gun();
    const soldier = new Soldier(weapon);
}

```

```jsx
class Soldier{
    private weapon;

    public Soldier(weapon){
        this.weapon = weapon; 
    }
}

```

이런 식으로 객체를 생성하고 의존 관계를 주입하는 객체가 별도로 존재 한다면 Soldier는 무기를 직접 생성 하지 않고 외부로 부터 주입만 받게 됩니다. 이젠 Soldier의 코드 수정 없이 의존하는 무기들을 변경 할 수 있습니다.

#### 참고 자료 
- [https://velog.io/@y_dragonrise/디자인-패턴-전략-패턴Strategy-Pattern](https://velog.io/@y_dragonrise/%EB%94%94%EC%9E%90%EC%9D%B8-%ED%8C%A8%ED%84%B4-%EC%A0%84%EB%9E%B5-%ED%8C%A8%ED%84%B4Strategy-Pattern)
- [https://scorpio-mercury.tistory.com/21](https://scorpio-mercury.tistory.com/21)
- [https://siyoon210.tistory.com/97](https://siyoon210.tistory.com/97)