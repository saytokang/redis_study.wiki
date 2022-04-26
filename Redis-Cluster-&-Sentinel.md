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
 

## 2. Cluster
* Cluster는 여러 redis 인스턴스에 데이터를 자동으로 sharding(데이터를 다수의 데이터베이스에 분산하여 저장)할 수 있도록 설계됐고, 네트워크 파티션이 발생하더라도 어느 정도의 가용성을 제공한다.
* Sentinel 과 달리 Cluster는 실행 가능한 하나의 프로세스만 필요로 한다.
* Cluster 상태가 안정적이게 되려면 최소 3개의 master가 필요하다.
* 모든 데이터는 master 단위로 sharding되고 slave단위로 복제된다.
* master 마다 최소 하나의 복제본을 두는 것을 추천한다. 복제본이 하나도 없을 경우 master노드가 작동이 안되면 해당 데이터를 잃게 된다.
* Sentinel과 달리 페일 오버(이상이 생겼을 때 예비 시스템으로 자동전환되는 기능)가 redis Cluster에서 발생한다면, slave가 master로 승격할 때까지, 문제가 발생한 master로 할당된 슬롯의 키는 사용할 수 없다.
* slave 승격이 즉각적이지 않기 때문에 페일오버 발생시 데이터를 사용 못할 수도 있다.
* COMMAND
> master node 추가
- redis-server --port [port] --cluster-enabled yes --cluster-config-file node-5000.conf --cluster-node-timeout 2000 --cluster-slave-validity-factor 10 --cluster-migration-barrier 1 --cluster-require-full-coverage yes --dbfilename dump-5000.rdb --daemonize yes
> cluster join
- CLUSTER MEET [host] [port]
> cluster node 확인
- CLUSTER NODES
> slave 복제본 추가
- CLUSTER REPLICATE [node-id]
> cluster create
- redis-cli --cluster create [host]:[port] [host]:[port] [host]:[port] [host]:[port] [host]:[port] [host]:[port] --cluster-replicas 1
> 노드 삭제
- CLUSTER FORGET [node-id]

* Cluster 구조

![image](https://user-images.githubusercontent.com/75706926/165254584-8bdc1b2d-3b0c-437a-9d4d-38644278ea8f.png)

- 서버 1에 문제가 생겨서 더 이상 통신이 되지 않는다면 자동으로 replica 노드 중 하나가 master가 되어 작업을 계속 할 수 있다. 
- 서버 2에 연결된 replica가 서버1의 master가 되었다고 가정한다. 그런데 서버2도 고장이 났다. 그래서 서버2 에 있던 master 노드 2개가 서버3으로 이동을 하게 된다.
- 서버 3이 3개의 master 노드가 되어 작업을 계속 할 수 있다.

