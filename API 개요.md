Psychics의 API는 크게 3가지로 구성되어있습니다.

* [Esper]
* Psychic
* Ability

# Epser

Psychic과 Ability에서 사용하는 org.bukkit.entity.Player 대응 객체입니다.

Psychic을 적용하거나 해제를 할 수 있고 능력치, 스탯을 가져올 수 있습니다.

See: [[능력치와 스탯계수]]

# Psychic

Esper 에게 적용된 능력객체입니다.

내부 속성으로 마나, Ability 목록을 가지고있으며 Ability에서 사용가능한 함수들이 있습니다.

# Ability

직접 작성해야하는 스킬 클래스입니다.

내부 속성으로 재사용 대기시간과 Psychic을 가지고 있습니다.

대부분 이 클래스를 시작으로 코드를 구성하며 코드 작성의 Main이라고 보시면 됩니다.