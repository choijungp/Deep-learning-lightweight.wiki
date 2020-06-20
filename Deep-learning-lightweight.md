제 4회 산학연계 SW프로젝트
-----------------------------------
* Mobilenet + Resnet (이다연)
* Peleenet + Shufflenet (임미옥)
* Peleenet + Depthwise Convolution (전효희)
* Grouped Fully Convolutional Layer (최정인)
-----------------------------------
* Mobilenet + Resnet (이다연)


- Mobilenet에 Resnet의 bottleneck과 shortcut 기법을 적용하여 연산량을 줄이면서도 정확도를 크게 떨어뜨리지 않도록 하는 방향으로 개발함

* Peleenet + Shufflenet (임미옥)

- Peleenet에 shufflenet의 Group conv + Channel shuffle을 적용하여 연산량을 줄이는 	방법

* Peleenet + Depthwise Convolution (전효희)

- Depthwise convolution은 채널별로 convolution을 진행(depthwise convolution) 한 결과로 다시 1x1 convolution(pointwise convolution)을 진행하는 방식으로 기존의 convolution을 대체하여 연산량 줄이는 방법

* Grouped Fully Convolutional Layer (최정인)

- Fully connected layer에서 발생하는 연산량을 줄이기 위하여 Fully connected layer를 Grouped Fully Convolutional Layer로 적용해줌
