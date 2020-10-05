이 페이지는 Ability에서 Event를 수신하는 방법에 대해서 다룹니다.

# 개요
Bukkit plugin을 다뤄보신분들은 Event listener의 개념을 알고계실겁니다.

Event listener는 특정 사건이 발생할 때 (블록 설치, 블록 파괴, 플레이어 접속 등) 해당 정보를 수신하여 처리합니다.

Psychics에서도 이와 비슷한 기능을 제공합니다.

Tap의 EntityEventManager 클래스를 활용하여 능력 사용자의 Event를 수신 할 수 있습니다.

# Listener 클래스 제작하기
[[Hello Ability!]]에서 만든 Ability 클래스를 열어서 Listener를 만들어보세요.

Bukkit의 Listener제작 방법과 동일합니다.

[[images/Event_1.png]]

```kotlin
class MyAbilityListener : Listener {
    @EventHandler
    fun onPlayerInteract(event: PlayerInteractEvent) {
        if (event.action == Action.LEFT_CLICK_AIR) {
            event.player.sendMessage("능력 사용자가 왼손을 휘둘렀다.")
        }
    }
}
```

# Listener 등록하기
MyAbilityListener 를 제작 후 등록해야 Event를 수신받을 수 있습니다.

Ability 클래스에서 onEnable함수를 Override하고 psychic에 registerEvents 함수로 MyAbilityListener 전달하세요.

[[images/Event_2.png]]

**ps**. psychic은 Ability 인스턴스를 소유하고있는 Psychic 인스턴스입니다. 뒷 페이지에서 다시 설명하겠습니다.

# Test
다시 빌드하여 서버에 적용해봅시다.

> 참조 [[작성하기]]

psychic파일은 다음과 같이 작성했습니다.


#### myfirstpsychic.yml
```
abilities:
  myfirstability:
    ability: .myability
```

[[images/Event_3.png]]

myfirstpsychic이 정상적으로 로딩됐습니다.

이제 마인크래프트로 서버에 접속해서 `psychics attach <player> myfirstpsychic` 명령으로 능력을 적용해봅시다.

[[images/Event_4.png]]

왼손을 휘두를때 메시지가 나오는것을 볼 수 있습니다.