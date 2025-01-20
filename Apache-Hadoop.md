## HADOOP

분산 처리를 위한 프레임워크

### 4가지 모듈

- Hadoop common
- HDFS
- Hadoop Yarn
- Hadoop MapReduce

### Hadoop component

- HDFS → Storage layer
- Hadoop Yarn → Resource Management Layer
- Hadoop MapReduce → Application Layer

HDFS 위에 Yarn 위에 MapReduce 구현

Moving Computation is cheaper than moving data

## Simple Coherency Model

HDFS application need a WORM(Write Once Read Many) access model

모든 HADOOP Idea는 Commodity Hardware에서 출발

NameNode ←→ DateNode

데이터 노드에 데이터를 저장하고 네임노드가 해당 데이터에 대한 메타데이터 관리, Replication 넘버 지정하면 그만큼 복제된 데이터를 분산 저장함

Data Locality로 인해 계산할 때마다 데이터를 이동시키는 것보다, 데이터가 있는 노드가 직접 컴퓨팅하는 것이 유리함

## Yarn

split up the functionalities of resource management and job scheduling/monitoring into separate daemons

- Resourse manager: job의 유효성 체크, 스케쥴러에게 자원 할당하게 넘겨줌
- Scheduler: 임의의 컨테이너를 Application Master에게 할당
- Application Master: slave node와관련된 정보를  Resourse manager에게 제공
- Node Manager: Resource Manager에게 자기 node의 리소스 상태를 보고함

## MapReduce

- 방대한 데이터를 패러럴하게 commodity hardware로 이루어진 수천 개의 cluster에서 fault-tolerance하게 처리하기 위한 소프트웨어 프레임워크
- splits the input data-set into independent chunks
- 맵하면 소트 앤 셔플하니까 속도 저하의 원인임. 맵을 줄이는 것이 관건