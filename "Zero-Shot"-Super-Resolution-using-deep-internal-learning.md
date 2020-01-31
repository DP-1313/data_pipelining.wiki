## Abstract  
> Deep Learning은 Super-Resolution(이하 SR) 분야에서 드라마틱한 성과를 보여왔다. 그러나 이러한 훈련방법들은 domain 혹은 task에 specific한 large-scale Low-Resolution(LR) to High-Resolution(HR) paired training set을 요구해왔다. 그러나 Real-world에 이러한 데이터 셋은 존재하지 않는다.   
 이 논문에서는 single image의 internal information에 집중하는 "Image-Specific CNN"을 제안한다. 제안된 method를 사용하면, external image dataset 없이, single image로부터 생성해낸 작은 규모의 데이터셋 만으로도 고해상도의 이미지를 생성해 낼 수 있다. Image-Specific CNN은 굉장히 가벼울 뿐만 아니라, Supervised method의 최신성능(SOTA, State-Of-The-Art)를 압도하는 성능을 낼 수 있다. 17년 기준으로, this is the first unsupervised CNN-based SR method.
 
이하의 내용은 불필요한 내용을 자르고 핵심적인 내용만 작성합니다.


## Motivation  
> Single Image로 SR(SISR)을 하는 작업은 deep learning based methods를 기반으로 큰 성능향상을 보여왔다. 일반적으로 Supervised method 기반의 SISR 알고리즘들은 굉장히 Deep한 Architecture를 가지고 있기 때문에 LR-HR pair로 구성된 큰 규모의 dataset을 사용했다. 앞서 언급한대로, 이러한 데이터셋은 쉽게 존재하지 않는다. 또한 명확하게 정의된 degradation process를 inverse하는 것을 목표로 하고 있기 때문에, 임의의 image에 적용된 noise가 degrade와는 다른 노이즈가 적용된 상태라면 성능이 크게 떨어지는 효과가 있다.  
ZSSR은 이러한 문제를 해결한 first unsupervised method로써 contribution을 가지고 있다.


## The Power of Internal Images Statistics
> Patch based SR method와 Supervised CNN SR method 의 Quality 비교에서, 전자가 더 나은 것을 발견한 것이 이 연구의 시작점이다. Figure 1은 image를 patch단위로 잘라 적당한 kernel method를 통해 SR한 것과, Supervised-CNN method를 통해 SR한 것의 차이를 보여주고 있다. 전자가 더 단순무식한 방법인데 어째서 결과가 더 잘 나오는 걸까?  
이는 기존 SR의 방법론들이 Super-Resolution이라는 task에 대해 제대로 이해하지 못한 채로 deep-learning 방법론을 적용하였기 때문이다. large-scale dataset으로 CNN을 학습하여 image상의 object feature를 잘 찾아낼 수 있도록 하자는 방법은, 적어도 classification에서는 잘 동작하였다. 그러나 저자들은 SR task는 convert하기 원하는 image 그 자체의 문제인데, 전혀 다른 properties를 갖는 다른 image로부터 얻는 information은 original image에서 얻은 image와 큰 차이가 있음을 발견했다. Mathematical 하게는 Entropy 개념으로 접근할 수 있는데, 수식적으로 너무 복잡하니 생략하도록 하겠다. 그렇다면 어떻게 internal information of image에 집중할 수 있을까?

  
![Figure 1. Comparison of SR methods](https://www.researchgate.net/profile/Assaf_Shocher/publication/321902002/figure/fig1/AS:573116550049792@1513653041304/Internal-predictive-power-of-image-specific-information-Simple-unsupervised-internal-SR.png)

## Image-Specific CNN  
> Image-Specific CNN은 강력한 predictive power과 low entropy of internal image-specific information을 가지는 것이 특징이다. 여기서 predictive power는 이미지를 큰 사이즈로 늘렸을 때, 생기는 aliasing(빈공간)을 predict하는 능력을 의미한다. internal image-specific information은 픽셀의 총 갯수와는 다르게 이미지 내의 성분들이 가지는 정보량, 그러니까 이미지의 context를 의미한다.  

## Training
> 먼저, Test image I를 준비한다. 이 이미지에 일반적인 down-scaling factor(bicubic 등의 kernel)을 적용하여 low-resolution image I(s)를 생성한다. I(s)를 only convolution layer로 이루어진 small size CNN에 입력하여 upsampling하여 생성된 이미지를 원래의 이미지와 비교하여 Error-Backpropagation 한다. 이와 같은 과정을 점진적으로 반복하면, 해당 CNN은 single-image-specific한 정보를 학습하게 된다. Figure 2를 참조하면 좋다.  

![](https://www.researchgate.net/profile/Assaf_Shocher/publication/321902002/figure/fig2/AS:705197219250185@1545143527775/Image-Specific-CNN-Zero-Shot-SR-a-Externally-supervised-SR-CNNs-are-pre-trained-on.ppm)

## Experiments  
### 1. Score table  

![Comparison of SR results for the 'ideal' case(bicubic downsampling](https://i.imgur.com/IvNOkX2.png)
  
### 2. Results(Ideal vs Non-Ideal)

![data](https://d3i71xaburhd42.cloudfront.net/7a0feeee49ac7692257fb21041e25511bc45192a/3-Figure2-1.png)