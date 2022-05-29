과제의 목적 : 네트워크 실습

# IP address(Internet Protocol address)
컴퓨터 네트워크에서 장치들이 서로를 인식하고 통신을 하기 위해서 사용하는 특수한 번호.<br>
오늘날 주로 사용되고 있는 IP주소는 IP 버전 4(IPv4)주소이나, 주소가 부족해짐에 따라 길이를 늘린 IP버전 6(IPv6) 주소가 점점 널리 사용되는 추세다.
<br><br>

## IP version 4 주소
일반적으로 사용하는 IP 주소, 이 주소의 범위는 32비트로 보통 0~255 사이의 십진수 넷을 쓰고 . 으로 구분하여 나타낸다.(0.0.0.0 ~ 255.255.255.255)

# 네트워크 클래스
IPv4에서 IP 주소의 첫 번째 구조 변화를 나타낸다.<br>
원래 32비트 IPv4 주소는 호스트가 연결되어있는 특정 네트워크를 가리키는 단순히 8비트의 네트워크 영역과 해당 네트워크 내에서 호스트의 주소를 가리키는 나머지 영역으로 단순하게 구분되어 있었다.

## 클래스
<img width="394" alt="image" src="https://user-images.githubusercontent.com/63245869/170850682-56d5a327-ba92-45e3-a09b-5d985c11bf61.png">

이로 인해 아래와 같은 네트워크 및 주소를 가능하게 한다.<br>
<img width="359" alt="image" src="https://user-images.githubusercontent.com/63245869/170850837-afe37721-18e1-48f6-897f-f63b6b610a94.png"><br>
오늘날 IP 주소와 함께 널리 사용되는 IP주소 넷마스크는 필요없었는데, 이는 마스크의 길이가 순전히 IP 주소로부터 판별 가능했기 때문이다. 즉, 누구라도 IP의 첫 몇 비트만 보면 어떠한 클래스에 속하는지 알 수 있었기 때문이다.(utf-8이랑 비슷해 보임)<br>
어떤 주소가 다른 주소와 동일한 물리 네트워크에 속해있는지를 판단하는 이러한 간단한 방법은 효율적으로 동작했다. 각각의 주소에 대해 네트워크의 번호를 추출해내고, 주소의 나머지 부분은 무시되었다. 네트워크 번호가 동일하다면 두 주소는 동일한 네트워크로 보내어지게 되는 것이다.

### 클래스의 변경
하지만 이러한 첫 번째의 변화는 오래가지 못했다. IP주소 부족은 여전히 계속되었다. 가장 큰 문제는 대부분의 사이트들은 "Class C"에 들어가기에는 너무 컸고, 대신 "Class B"를 할당받았다. 인터넷의 빠른 발전과 함께, 클래스 B의 가능한 주소는 급속도로 소진되어 갔다. 이러한 문제 및 다른 여러 문제를 해결하기 위해 1993년 경부터 네트워크 클래스는 사이더에 의해 대체되었다.

## 유용한 표
### 클래스 범위<br>
<img width="499" alt="image" src="https://user-images.githubusercontent.com/63245869/170851092-2f7c8fb0-54fd-4ce8-be14-1d71565f1e0c.png"><br>


### 특수범위<br>
<img width="829" alt="image" src="https://user-images.githubusercontent.com/63245869/170851139-3428c6de-4645-4ebd-82cf-078d81e3c8e7.png"><br>

 
# 부분망
부분망(Subnetwork)또는 부분망 마스크(IP Subnet Mask), IP서브넷은 인터넷 프로토콜 스위트의 가시적인 부분이다.

## IPv4 부분망 구하기
부분망을 구하는 과정은 한 주소의 네트워크 및 부분망 부분과 호스트 식별자를 구분하는 일을 포함한다.이는 IP주소 및 (부분)망 마스크 간 AND 비트 연산을 통해 수행한다. 이를 통해 네트워크 주소나 접두사(prefix)가 만들어지며 나머지는 호스트 식별자가 된다. <br>
<img width="576" alt="image" src="https://user-images.githubusercontent.com/63245869/170851588-d6588c71-6960-46ab-b7d1-fdfe47949ad4.png">




https://ko.wikipedia.org/wiki/IP_주소 <br>
https://ko.wikipedia.org/wiki/네트워크_클래스 <br>
https://ko.wikipedia.org/wiki/부분망 <br>
https://ko.wikipedia.org/wiki/사이더_(네트워킹) <br>
