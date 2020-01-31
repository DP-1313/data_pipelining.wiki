## Abstract  
> Deep Learning은 Super-Resolution(이하 SR) 분야에서 드라마틱한 성과를 보여왔다. 그러나 이러한 훈련방법들은 domain 혹은 task에 specific한 large-scale Low-Resolution(LR) to High-Resolution(HR) paired training set을 요구해왔다. 그러나 Real-world에 이러한 데이터 셋은 존재하지 않는다.   
 이 논문에서는 single image의 internal information에 집중하는 "Image-Specific CNN"을 제안한다. 제안된 method를 사용하면, external image dataset 없이, single image로부터 생성해낸 작은 규모의 데이터셋 만으로도 고해상도의 이미지를 생성해 낼 수 있다. Image-Specific CNN은 굉장히 가벼울 뿐만 아니라, Supervised method의 최신성능(SOTA, State-Of-The-Art)를 압도하는 성능을 낼 수 있다. 17년 기준으로, this is the first unsupervised CNN-based SR method.
 

## Introduction  
> Single Image로 SR을 하는 작업은 deep learning based methods를 기반으로 큰 성능향상을 보여왔다.  

## The Power of Internal Images Statistics
> Patch based SR method와 Supervised CNN SR method 의 Quality 비교에서, 전자가 더 나은 것을 발견한 것이 이 연구의 시작점이다.    
![Figure 1. Comparison of SR methods](https://www.researchgate.net/profile/Assaf_Shocher/publication/321902002/figure/fig1/AS:573116550049792@1513653041304/Internal-predictive-power-of-image-specific-information-Simple-unsupervised-internal-SR.png)

## Experiments  
### 1. Score table  
||Supervised|Unsupervised|
|:------:|:---:|:---:|
|PSNR|9999|9999|
|SSIM|8888|8888|  
  
### 2. Results(Ideal vs Non-Ideal)