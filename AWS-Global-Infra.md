## Global infra

1. Region
    - AWS가 서비스를 제공하는 도시(City)
    - 서울: ap-northeast-2
2. Availability Zone
    - Region 내에 존재
    - 1개의 Region에 최소 2개의 AZ 제공
    - High availability 보장하기 위해 분리(개념적 데이터 센터, 물리적으로 한 개의 데이터 센터가 아님.)
3. Edge Location
    - Region과 AZ에 상관없이 설치
    - request에 대한 빠른 응답을 위해 사용(Ex. DNS service, CDN)
    - 빠른 응답이 필요할 때 Client에게 가장 가까운 Edge Location에서 처리
    - DNS → Route53, CDN → Cloud Front in AWS
    - Edge location 개수는 제한 X(서울에는 약 500여 개 이상)