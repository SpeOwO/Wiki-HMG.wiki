# HDFS datanode 실행 됐는데 dead node로 나오는 현상

→ core-site.xml에서 defaultFS에 정의된 호스트+포트로 데이터 노드가 하트비트를 보내주는데, docker container를 생성할 때 포트 바인딩을 해주어야지 해당 포트로 데이터 노드가 하트비트를 보낼 수 있었다.

## 라고 생각했는데

- 해결!인 줄 알았는데 아무리 생각해도 docker compose나 docker run을 할 때 실행하는 포트 바인딩은 호스트os 포트와 container 내부 포트를 바인딩해주는 거라, 컨테이너 간의 통신을 수행할 때는 상관이 없을 거라고 생각했다.
- 따라서 다시 내가 해결하는 과정을 돌아보면서 요인을 하나씩 바꿔가면서 수행했다.

1. 일단 저렇게 해결이 됐다고 생각하고, 다시 docker compose up -d 하니 다시 dead node로 나왔다.
2. 했던 작업 중 다른 요인이 하나 더 있었다. 각 노드에 마운트 되어 있던 data 폴더를 삭제했다.
3. 전에 실행했던 기록이 남아 새로 클러스터를 구축할 때 중복되어 문제가 발생하는 것 같다. 
- 클러스터를 구축할 때 네임노드는 포맷을 수행하기 때문에 전에 마운트되어 있던 namenode dir 폴더도 포맷이 되어 상관없으나, 데이터 노드는 따로 포맷을 수행해주지 않아 남은 데이터에 영향을 받은 것 같다.

해결!

# Job submit해서 실행했음에도 spark WebUI에 Application 안 뜰 때

- spark-submit —master yarn —deploy-mode client examples/src/main/python/pi.py 하면… 마스터가 알아서 얀에 할당돼서 하둡 클러스터에서 일어나 Spark web ui에는 안 떴따.
- master를 spark://namenode:7077 로 해주니 정상적으로 complete application이 나왔다.