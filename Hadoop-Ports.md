<p>내가 포트포워딩을 명시적으로 해야 하는 포트</p>
<p>클라이언트-노드 간에 통신이 필요한 경우 포트 바인딩 해줘야 함</p>
<p>ex)클라이언트-네임노드 간의 RPC 포트인 8020</p>

Field | Port Name | Port number
-- | -- | --
HDFS | NameNode IPC | 9000/9820
HDFS | NameNode RPC | 8020
HDFS | NameNode http WebUI | 9870
HDFS | Secondary NameNode WebUI | 9868
HDFS | DataNode DataTransfer | 9866
HDFS | DataNode IPC | 9867
HDFS | DataNode WebUI | 9864
YARN | Resource Manager RPC | 8032
YARN | Resource Manager WebUI | 8088
YARN | Resource Manager Admin RPC | 8030
YARN | Node Manager IPC | 8040
YARN | Node Manager WebUI | 8042
MapReduce | Application Master WebUI | 8090
MapReduce | Job history Server RPC | 10020
MapReduce | Job history Server WebUI | 19888


<!-- notionvc: 5fb840d2-e5a2-4c52-a10a-98ccc9c32ed7 -->