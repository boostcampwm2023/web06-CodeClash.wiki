- array를 map 혹은 filter를 이용하여 나열할 시, 각 요소에 문자열 혹은 숫자인 key 값을 넣어줘야 한다.
- 키는 각 구성 요소가 어떤 배열 항목에 해당하는지 React에게 알려주므로 나중에 일치 시킬 수 있다. 
- 배열 항목이 이동(예: 정렬로 인해)되거나 삽입되거나 삭제될 수 있는 경우 이는 중요하다. 
- `key`는 React가 정확히 무슨 일이 일어났는지 추론하고 DOM 트리를 올바르게 업데이트하는 데 도움이 된다.
- 리액트 공식 문서에서 키에 대한 규칙을 다음과 같이 정의하고 있다.
- 키에 대한 규칙

    - 키는 형제 컴포넌트 중 유일해야 한다. 하지만, 
    - 키는 변경되어서는 안 된다.
- React에 키가 필요한 이유
    - 폴더의 파일 이름과 배열의 JSX 키는 비슷한 용도로 사용된다. 이를 통해 형제 간에 항목을 고유하게 식별할 수 있다. 
    - 잘 선택된 키는 배열 내의 위치보다 더 많은 정보를 제공한다. 
    - 재정렬로 인해 `key`의 위치가 변경 되더라도 React는 해당 항목을 전체 수명 동안 식별할 수 있도록 한다.
- 주의
    - `key`를 지정하지 않으면 React가 index를 `key`로 사용한다. 
    - 그러나 항목을 삽입하거나 삭제하거나 배열이 재정렬되면 항목을 렌더링하는 순서는 시간이 지남에 따라 변경됩니다. 
    - 인덱스를 키로 사용하면 미묘하고 혼란스러운 버그가 발생하는 경우가 많습니다.
    - 마찬가지로 `key={Math.random()}`를 사용하여 즉석에서 키를 생성하면 안 된다. 
    - 이로 인해 렌더 간에 키가 일치하지 않아 매번 모든 구성 요소와 DOM이 다시 생성된다. 
    - 속도가 느릴 뿐만 아니라 목록 항목 내의 사용자 입력도 손실된다. 대신 데이터를 기반으로 안정적인 ID를 사용해야 한다.
    - `key`는 props으로 수신되지 않는다. 이는 React 자체에서 힌트로만 사용된다. 컴포넌트에 ID가 필요한 경우 별도의 prop으로 전달해야 한다.
- 적용
    - 다음은 코드 내 적용 예시이다.
    - roomId는 서버로부터 받은 데이터로, 해싱된 고유한 값을 갖는다.
    - 따라서, 새로운 방이 생성되거나 제거될 때, key 값은 보전되므로 불필요한 리렌더링을 방지할 수 있다.
```tsx
// RoomListBox.tsx
  return (
    <div className="h-full flex flex-col flex-grow gap-4 border-[3px] border-white rounded-lg bg-skyblue p-4 ">
      <div className="skew-x-right bg-black rounded-sm text-white px-2 py-1">
        <div className="skew-x-left">방 리스트</div>
      </div>
      <div className="flex flex-col overflow-scroll p-1">
        {gameRoomList
          ?.sort(compareState)
          .map(({ roomId, roomName, capacity, userCount, state }) => (
            <LobbyRoomListItem
              key={roomId}
              roomId={roomId}
              capacity={capacity}
              roomName={roomName}
              userCount={userCount}
              state={state}
              onClick={() => handleEnterRoom(roomId)}
            />
          ))}
      </div>
    </div>
  );
```


- 참고 - [Rendering Lists – React](https://react.dev/learn/rendering-lists#rules-of-keys)