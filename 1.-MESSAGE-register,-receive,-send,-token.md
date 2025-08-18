1. message 타입을 지정할 클래스에 ValueChangedMessage<T>을 상속받는다.
2. 해당 메시지타입클래스를 뷰모델에서 등록해 사용한다. weakreferencemessenger를 사용해 가비지 컬렉터에게 메모리릭을 맡긴다.
3. WeakReferenceMessenger.Default.Register의 제너릭타입 2번째가 token의 자료형이다. 해당 함수의 오버로딩을 사용해 토큰을 등록한다.
4. 현재 토큰은 viewmodel의 이름으로 처리하였으나 같은 뷰모델을 공유하는 뷰에대한 처리가 부족할것으로 생각됨
5. 또한 다른 뷰모델에서 토큰에대한 정보를 알 수 없어 어려움이 있다.
6. 구현은 브렌치: B_MESSAGE_REG_RECIV_SEND 참고