## Before  
> GAN에 대해서는 제가 전공했던 주제분야이기도 하고, 주변인들에게도 많이 설명을 드렸기 때문에 그렇게까지 생소하지는 않은 것 같습니다. 만약 궁금하신 게 있다면 이 글을 읽으시기 전에 잠시 간단한 설명을 듣고 출발하시기를 추천드립니다.  

## Abstract & Introduction  
> GAN은 생성모델로써 굉장히 놀랄만한 결과들이 많이 도출되고 있지만, 활용되기에는 domain-specific하다는 단점이 있습니다. 또 Game theorem에 근거를 두고 있기 때문에 뉴럴넷으로 유도되는 근사함수가 수렴&안정되기까지 많은 수의 데이터를 필요로 합니다. 또한 ***multi-class distribution***을 배우는 것은 여전히 잘 되지 않고 있습니다.  
> 즉 GAN에서는 다음과 같은 문제를 푸는 것이 점차 중요해지고 있습니다.  


```적은 수의 image, 혹은 single-shot으로 GAN을 학습할 수 없는걸까?```  

> 물론 이미지를 texture 정보의 집합체로 보고 **texture generation**의 방법론으로 접근하는 시도도 있지만 유효하지 않습니다. 다음의 이미지를 통해 어떠한 문제점이 있는지를 감상하시죠.  

![Figure 1. Image texture Generation](https://hoya012.github.io/assets/img/iccv_review/8.PNG)  

## Multi-Scale architecture  
> 기본적으로 idea 자체는 우리가 이전에 조사했던 zero-shot super resolution과 유사합니다. 이미지 사이즈를 점층적으로 키워나가면서 정보를 얻어낸다는 말이거든요.  
> SinGAN의 목표는 single image의 internal information(distribution, 통계치 등으로 표현됨)을 배울 수 있는 unconditional generative model을 만드는 것입니다. 여기서 **unconditional**이 zssr과 다른 점인데, zssr에서는 input이 low-resolution이라는 condition이 주어졌었죠.  
> SinGAN은 input자체로 image를 넣을 수도 있지만, 아예 Noise, 그러니까 임의의 vector를 넣어서도 같은 작업을 할 수 있다는 겁니다. 구조적으로는 다음과 같습니다.  

![Figure 2. SinGAN's multi-scale pipeline](https://hoya012.github.io/assets/img/iccv_review/9.PNG)  

> 그림에서 x0가 훈련이미지이고, 한 단계씩 내려갈수록, r배씩(r>1) downsampling되는 방식을 취하고 있습니다. zssr과 기본적인 접근법은 유사함을 확인할 수 있습니다. 각 단계마다 Generator는 noise와 이전 단계에서 생성된 image를 input으로 **image generation**을 수행합니다. 같은 단계의 Discriminator는 downsampling된 GT와 생성된 image를 구분하도록 학습을 합니다. 예외적으로 가장 처음 단계에서만 noise를 이용하여 생성을 하게 됩니다.  

## Advantage  
> 이렇게 학습하는게 대체 왜 좋을까요? 이러한 학습을 ***coarse-to-fine***이라고 하는데, **coarse**한 *global**한 특징에 집중을 하여 생성하게 되고 위로 갈수록 **fine**한 영역에 집중하여 생성하게 됩니다. 오른쪽의 effective patch size의 비중이 달라지면서 coarse-to-fine해진다는 느낌을 이해하면 좋겠습니다. 참고로 각 Generator는 training image를 외울 수 있기 때문에 적은 capacity를 갖도록 설계하였습니다.  

## Training  
> 학습방법 자체는 기존 GAN과 유사한데, Adversarial loss와 Reconstruct loss로 구성되어 있고, Adversarial loss로 WGAN-GP loss를 사용했습니다. WGAN loss는 아예 수학적으로 데이터 분포의 거리를 기존과는 다르게 재해석해버린 distance거리로 생각하시면 되는데, 요즘 딥러닝에서는 WGAN을 기본적으로 사용한다고 보시면 될 것 같습니다. 학습법 자체는 그다지 신기하지 않습니다.  

## Experiment & Result  
> 이 논문은 Table로 dramatic한 score개선을 보여주는 것에 강점이 있지는 않습니다. 또한, GAN 자체가 응용력이 좋기 때문에 여러 task에 쓸 수 있는데, 여기에서는 우리의 주요 관심사인 super-resolution을 기준으로 찾아보도록 하겠습니다. 우선 single image를 학습한 뒤, 학습한 분포에서 random sampling한 vector로 generate한 image를 보겠습니다.  

![Figure 3. Image generation](https://hoya012.github.io/assets/img/iccv_review/14.PNG)  

### Single Image Super Resolution  
> Super Resolution 실험을 위해, recon-loss에 100의 weight를 주고, low-resolution image 한 장으로 학습 시킨뒤, test 시에는 upsampling한 image를 제일 마지막 Generator G0에 noise와 함께 입력해 줍니다. HR output을 얻기 위해, 이러한 작업을 k-step 반복 후, 결과비교를 위해 internal method인 DIP, ZSSR과 external method인 SRGAN, EDSR등과 결과를 비교합니다. 다음 그림으로 확인할 수 있습니다.  

![Figure 4. Single Image Super Resolution](https://hoya012.github.io/assets/img/iccv_review/15.PNG)  

> **결과는 경이적이네요, zssr하고도 비교가 안되는 높은 score를 가지고 있습니다. 무려 single image로 SOTA를 압도해냈습니다!**  

## For project  
> 저는 이 SinGAN만큼은 다같이 읽어봤으면 좋겠네요. 지금은 Super Resolution 한가지만 집중해서 보고 있지만, SinGAN자체가 기존에 흩어져있던 Generative model들의 application을 집중해준 느낌이 굉장히 강합니다. 당연히 각 application 들에 대한 충분한 이해와 그것을 뛰어넘는 성능을 가졌기 때문에 SinGAN 하나를 완벽히 리뷰하는 것 만으로도 딥러닝이란 것의 메타를 어느정도 파악하는데 도움을 주지 않을까 기대해봅니다.  