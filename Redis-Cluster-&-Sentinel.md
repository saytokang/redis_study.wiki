## 1. Sentinel
- Sentinel은 기존의 redis master가 작동이 안되면 slave 중 하나를 master로 자동 승격할 수 있도록 설계된 분산 시스템이다.
- master 인스턴스에서 문제가 발생하면 slave  인스턴스 중 하나가 master로 승격되어야 하고, 나머지 slave 인스턴스는 새로운 master에 대한 slave로 재구성한다.
- master가 모든 데이터를 갖고 있고, slave는 master에 대한 복사본을 갖고 있어, Sentinel은 노드에 데이터를 분산하지 않는다. 즉, Sentinel은 분산 데이터 저장소가 아니다.
- Sentinel은 redis-server와 분리된 프로세스이며, redis-server와는 다른 포트를 연다.
- (.. 진행중)