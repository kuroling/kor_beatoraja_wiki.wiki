Beatoraja IR 설정 페이지에선 IR(Internet Ranking)과 관련된 설정을 변경할 수 있습니다.

![IR](https://user-images.githubusercontent.com/110186517/184801759-fe1ad2c5-2dce-4afc-afb4-7d746a1c749e.png)

**IR**

Beatoraja에서 설정할 IR을 선택합니다. Beatoraja는 다음 IR을 지원합니다.

- **[mocha](https://mocha-repository.info/)**
- **[MinIR](https://www.gaftalk.com/minir/)**

IR을 사용하기 위해서는, 사용하려는 IR에 회원가입을 해야 합니다.

**Set Primary**

mocha 또는 MinIR 중, 어느 하나를 Main IR로 사용할 수 있습니다. (둘 다 설정한 경우, Main IR로 설정하지 않은 IR도 같이 사용합니다.)

**User ID**

선택한 IR에서 사용하는 ID를 입력합니다. (ID는 email 주소 형태로 입력해야 합니다.)

**Password**

선택한 IR에서 사용하는 비밀번호를 입력합니다.

**Send to IR**

IR로 기록을 보낼 방법을 설정합니다.

- Always : 항상 전송합니다

- Finish Songs : 플레이가 완료된 경우만 전송합니다.

- Update Scores : 점수가 갱신된 경우만 전송합니다.

**Get Rival Score from IR**

IR에 등록된 라이벌의 점수를 가지고 옵니다.

이 기능을 활성화 한 경우, 비토라자 시작 후 라이벌 페이지가 생성되어 점수 확인이 가능합니다.

**Import Score from IR**

IR에서 점수를 가지고 옵니다.

***

**참고 사항**

**[stella](https://stellabms.xyz/)** 에 연동을 하는 경우, MinIR에 가입을 해야 합니다.

mocha와 MinIR을 동시에 사용할 수 있습니다. mocha와 MinIR 각각의 UserID와 Password를 설정한 경우, 양쪽을 동시에 사용할 수 있습니다.

Betaoraja에 포함되어 배포되는 MinIR jar 파일의 버전이 낮아 연동이 되지 않는 경우가 있습니다. 이 경우, MinIR 홈페이지에서 별도로 다운로드 후 사용해야 합니다.