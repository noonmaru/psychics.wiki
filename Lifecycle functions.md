이 페이지에서는 Ability의 생명주기 함수에 대해 다룹니다.

# onInitialize
객체가 생성 후 호출됩니다.

내부 속성을 초기화하거나 사전구성을 필요로 할때 사용하세요.

# onAttach
Psychic이 Esper에게 적용 후 호출됩니다.

Ability가 적용되는 시기에 Player나 Esper의 함수가 필요한 경우 사용하세요.

# onDetach
Psychic이 Esper에게서 제거 후 호출됩니다.

더 이상 객체가 사용되지 않으므로 관련 데이터를 제거하세요.

# onEnable
Psychic이 활성화 후 호출됩니다.

능력을 사용 가능한 상태이므로 대부분의 사전설정은 이 함수에서 작업하게됩니다.

# onDisable
Psychic이 비활성화 후 호출됩니다.

능력 제거가 아닌 비활성화입니다.

모든 데이터를 제거하는 onDetach 와 달리 onEnable 에서 구성된 데이터를 제거할 때 사용하세요.