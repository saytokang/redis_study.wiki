## 1. Sentinel
*  Sentinel은 기존의 redis master가 작동이 안되면 slave 중 하나를 master로 자동 승격할 수 있도록 설계된 분산 시스템이다.
*  master 인스턴스에서 문제가 발생하면 slave  인스턴스 중 하나가 master로 승격되어야 하고, 나머지 slave 인스턴스는 새로운 master에 대한 slave로 재구성한다.
*  master가 모든 데이터를 갖고 있고, slave는 master에 대한 복사본을 갖고 있어, Sentinel은 노드에 데이터를 분산하지 않는다. 즉, Sentinel은 분산 데이터 저장소가 아니다.
*  Sentinel은 redis-server와 분리된 프로세스이며, redis-server와는 다른 포트를 연다.
*  기존 레디스와 레디스 센티널의 주요 차이점은 레디스 센티널은 다른 인터페이스를 구현했다는 점이며, 센티널을 사용하려면 센티널을 지원하는 레디스 클라이언트를 따로 설치해야 한다.
*  Sentinel은 파니셔닝 상태에서는 데이터를 잃어버리게 된다.
  -> Sentinel은 높은 가용성과 자동 페일오버 문제를 해결하지만, 다중 레디스 인스턴스 간의 데이터 분산 문제는 해결하지 못한다.
*  Sentinel 구조

![image](https://user-images.githubusercontent.com/75706926/165244528-e7bac15a-128e-4f65-9cce-e3208e036253.png)
 