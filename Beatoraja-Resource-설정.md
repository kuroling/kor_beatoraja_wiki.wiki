Beatoraja Resource 설정에선 Beatoraja에서 사용할 곡이 들어있는 경로 및 난이도표를 설정할 수 있습니다.

![2](https://github.com/kuroling/kor_beatoraja_wiki/assets/110186517/6eeb8b93-aa28-4fc2-a5dd-158154b6bda9)

**BMS Path**

\+ 버튼을 통해 Beatoraja에서 사용할 곡이 들어 있는 경로를 지정할 수 있습니다.

기존에 추가된 경로를 선택한 후, - 버튼을 통해 추가한 경로를 제거할 수 있습니다.

**Table URL**

빈칸에 사용할 난이도표의 링크를 입력한 후, + 버튼을 눌러 난이도표를 추가할 수 있습니다.

기존에 추가된 난이도표를 선택한 후, - 버튼을 눌러 난이도표를 제거할 수 있습니다.

위 아래 방향 버튼을 눌러 난이도표의 정렬 순서를 변경할 수 있습니다.

 - 현재 비토라자 구동기에서 발광 / 통상 난이도표가 ribbit.xyz로 설정되어 있어 불러오지 못하는 현상이 있습니다. 다음 링크로 변경하여 사용 가능합니다.

    발광 : https://darksabun.github.io/table/archive/insane1/

    통상 : https://darksabun.github.io/table/archive/normal1/

**Check table status**

선택한 난이도표를 정상적으로 불러올 수 있는지 확인합니다.

**Load new tables**

새로 추가한 난이도표를 불러옵니다.

**Load selected tables**

선택한 난이도표를 불러옵니다.

**Reload all tables**

모든 난이도표를 다시 불러옵니다.

**Update Song Database when starting**

시작 시 곡 데이터베이스를 업데이트 합니다.

**Update Song Database when starting**

시작 시 곡 데이터베이스를 업데이트 합니다.

**Update BMS database**

BMS 데이터베이스를 수동으로 업데이트 합니다. 채보가 변경되었거나 BMS Path를 수정한 경우, 이 버튼을 눌러 업데이트 하기 바랍니다.

곡의 수에 따라 이 작업은 매우 오래 걸릴 수 있습니다.

**Rebuild BMS Database**

BMS 데이터베이스를 재구성합니다.

곡의 수에 따라 이 작업은 매우 오래 걸릴 수 있습니다.


***

0.8.5 이전(~0.8.4 버전)

![Resource](https://user-images.githubusercontent.com/110186517/184793184-f579667a-ae86-406b-a2df-7ae1e457f5c9.png)

**BMS Path**

\+ 버튼을 통해 Beatoraja에서 사용할 곡이 들어 있는 경로를 지정할 수 있습니다.

기존에 추가된 경로를 선택한 후, - 버튼을 통해 추가한 경로를 제거할 수 있습니다.

**Table URL**

빈칸에 사용할 난이도표의 링크를 입력한 후, + 버튼을 눌러 난이도표를 추가할 수 있습니다.

기존에 추가된 난이도표를 선택한 후, - 버튼을 눌러 난이도표를 제거할 수 있습니다.

Beatoraja에 기본적으로 포함된 난이도표에 대해서는, 아래를 참고하시기 바랍니다.

**Update Song Database when starting**

시작 시 곡 데이터베이스를 업데이트 합니다.

**Update BMS database**

BMS 데이터베이스를 수동으로 업데이트 합니다. 채보가 변경되었거나 BMS Path를 수정한 경우, 이 버튼을 눌러 업데이트 하기 바랍니다.

**Load diffculty table**

난이도표를 업데이트 합니다.

**Rebuild BMS Database**

BMS 데이터베이스를 재구성합니다. 


***

**Beatoraja 기본 내장 난이도표**

다음 난이도표가 기본적으로 포함되어 있습니다

- 통상 난이도표
- 발광 난이도표
- 2통상 난이도표
- 2발광 난이도표
- DP 통상 난이도표
- DP 발광 난이도표
- LN 난이도표
- 발광 PMS 난이도표
- 24키 난이도표
- GLAssist

***

알려진 오류

**BMS Path의 ipfs는 기본 경로로, 지워지지 않습니다.**

**폴더 설정 시, BMS 곡 폴더와 하위 폴더를 구분하지 못해 곡을 추가한 후 정상적으로 표시되지 않는 현상이 있습니다.**

    BMS
    |-> Event
          |-> song A
          '-> song B
    |-> song C
    |-> song D
    '-> song E

이런 형태의 구조를 가진 BMS 폴더를 경로에 추가한 경우, Event 하위 폴더의 곡을 로드하지 못합니다.

이 경우

    BMS
    |-> Event
          |-> song A
          '-> song B
    '-> ETC
          |-> song C
          |-> song D
          '-> song E

이런 형태로 구조를 바꿔주시기 바랍니다.