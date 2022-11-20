# 11월 20일(일)

### Softwave용 추가 API 설계 회의 : rjeong, nheo, jiyun, hakim, wochae, salee2

#### 일반전 업데이트 내용 소프트웨이브에 가져갈지 ?

- 가져가기로 결정
  - 추가된 기능 예쁨
  - API 바뀐 부분 및 리펙토링된 코드 많음
  - 사람들이 베타 및 시즌1 기록도 볼 수 있도록
  - 일반전 모드는 냅두는데 요청을 보내지 않는 방식

#### 깃헙 레포 분리

- 프론트와 백 커밋이 둘 다 보이면 개발할때 불편할 수 있음
- 레포 분리해서 개발 후 마지막에 합치는걸로
- 프론트 : [42arcade.gg.client](https://github.com/42organization/42arcade.gg.client) 의 메인 브랜치 fork한 [42gg_softwave_client](https://github.com/42organization/42gg_softwave_client)에서 개발

#### 기존 API 설계 문서 하단에에 Softwave용 추가

- [API설계 (figma)](https://www.figma.com/file/7404xnl7AFjr8vEmNDU6V0/42gg---API-%EC%84%A4%EA%B3%84?node-id=0%3A1&t=A8YEykGABaMqWKYJ-1)
  - api 바뀌는 부분은 쌈무그린 배경 / 아닌부분은 재사용

#### 기능 관련 추가 논의된 내용

- 42gg 팀원 상대 고르기 새로고침 횟수 제한
  - 프론트에서 횟수 제한 : 취소누르고 다시 등록하면 횟수 초기화되서 다시 고를 수 있음
  - 백에서 남은 횟수 저장 : 횟수를 모두 소진하면 취소하고 다시 등록해도 마지막에 보여졌던 3명을 저장했다가 다시 보여줘야함

- 42gg 팀원은 동시에 여러 경기가 잡히는데 문제가 없는가 ?
  - 42gg팀원들 = admin
  - admin은 다음경기 알람 등 뜨지 않게 백에서 막음

- 매치페이지로 넘어갈 때 탁구 슬롯 보이기 전 42gg / 같이 온 사람과 함께치기 선택 모달 추가 의견
  - 매치페이지로 이동시 42gg와 치기 체크박스 체크 여부가 모달 선택에 따라 달라짐
  - 일단 나머지 개발 후 시간이 남으면 추가 고려