Beatoraja Audio 설정 페이지에선 사운드 출력과 관련된 설정을 변경할 수 있습니다.

![audio](https://user-images.githubusercontent.com/110186517/184792873-70c744c6-34f3-4af9-9c22-4f15d47de44a.png)

**Audio Output**

OpenAL - OpenAL로 사운드를 출력합니다.

PortAudio - PortAudio로 사운드를 출력합니다.

PortAudio를 사용하는 것이 OpenAL을 사용하는 것 보다 레이턴시가 적기 때문에 PortAudio를 사용하는것을 권장합니다.


**Audio Driver Name**

출력에 사용할 오디오 장치를 선택합니다.

**Audio Buffer Size(KB)**

오디오 버퍼의 크기를 조절합니다. (16 ~ 1024KB)

오디오 버퍼의 크기가 적을 수록 일반적으로 지연시간이 줄어듭니다.

출력에 문제가 없는 경우, 오디오 버퍼의 크기를 줄이는것이 권장됩니다.

**Simultaneous Audio Size**

동시에 출력하는 오디오의 수를 설정합니다. 소리가 들리지 않는 경우, 이 크기를 늘리는 것이 권장됩니다.

**System Volume**

시스템 볼륭의 양을 조절합니다.

**Key Volume**

키음의 양을 조절합니다.

**BG Volume**

백그라운드 음악의 양을 조절합니다.

**Frequency Option**

**Fast-forward**

이 두 기능은 리플레이 재생 또는 연습 모드에서 음을 처리하는 방법에 대해 선택하는 옵션입니다.

FREQUENCY - 배속에 맞게 음을 조절하여 출력합니다.

UNPROCESSED - 배속 설정과 무관하게 음을 출력합니다.

UNPROCESSED로 설정을 한 경우, 노이즈가 발생하거나 음이 찢어지는 현상이 발생할 수 있기 때문에, 이 설정은 건드리지 않는 것이 좋습니다.
