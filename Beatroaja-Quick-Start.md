윈도우 환경에서 Beatoraja를 빠르게 시작하기 위한 방법을 안내합니다.

***

**Beatoraja 다운로드**

1. [mocha-ir](https://mocha-repository.info/download.php)에서 제공되는 최신 [Beatoraja (jre 버전)](https://mocha-repository.info/download/beatoraja0.8.6-jre-win64.zip)를 다운로드 합니다.

2. 다운로드 한 zip 파일의 압축을 풉니다.

3. 압축을 푼 폴더 안의 beatoraja.exe 파일을 제거한 후, 이 파일을 통해 [beatoraja.bat](https://github.com/kuroling/kor_beatoraja_wiki/blob/main/beatoraja%20bat/beatoraja-jre64.bat) 파일을 생성합니다.

4. beatoraja.bat 파일을 실행합니다.

***

**Beatoraja 중요 설정 바꾸기**

1. Video 탭의 다음 설정을 변경합니다.

    Display Mode (WINDOW / BORDERLESS / FULLSCREEN) 는 원하는 설정으로 변경합니다.

    Resoultion은 본인 모니터에 맞는 해상도로 변경합니다.

    Max FPS는 0 또는 1000 으로 설정합니다.

     - **Beatoraja 실행 시 랙이 발생하면 1000으로 실행**

2. Audio 탭의 다음 설정을 변경합니다.

    Audio Output을 OpenAL에서 PortAudio로 변경 후, 출력할 장치를 Audio Driver Name에서 선택합니다.

    Audio Buffer Size를 기본 설정에서 128 등으로 낮춰서 실행합니다. (재생에 문제가 없는 수준으로 낮춰줍니다.)

3. Input 탭의 다음 설정을 변경합니다.

    Minimum input duration(ms)를 16에서 35로 변경합니다.

     - **채터링 방지설정**

4. Resources 탭에서 다운로드한 BMS 폴더를 추가합니다.

    + 버튼을 눌러 추가하거나, 드래그 해서 추가할 수 있습니다.

    추가 후 Update BMS database를 눌러줍니다.

    - **폴더의 양이 많은 경우, database 업데이트에 시간이 오래걸릴 수 있습니다.**

5. Play Option 탭의 다음 설정을 변경합니다.

    Enable Lanecover 체크를 해제합니다. (플레이 시 위쪽을 가리는 기능입니다. 필요한 사람은 그대로 체크)

    Green Number를 변경합니다. (해당 값 만큼 노트가 화면에 출력됩니다.(단위 : ms))

    BMS를 처음 하시는 분이라면, Notes Display Timing Auto Adjust를 체크합니다.

    스크롤을 내리면 하단에 있는 Guage Auto Shift를 BEST CLEAR로 변경합니다.

6. Skin을 설정합니다.

    추가로 받은 스킨이 있다면 등록합시다.

    기본 스킨을 사용하는 경우, Category에서 MUSIC SELECT를 선택한 후, 언어를 변경합니다. (영어 / 일본어 / 중국어)

7. Play를 눌러 Beatoraja를 실행합니다.

    