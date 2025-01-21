## RUN

- 새로운 레이어에서 커맨드를 실행
- 소프트웨어 패키지 설치할 때 사용
- 도커파일을 빌드하는 시점에서 실행됨

## CMD

- 이미지를 컨테이너로 launching할 때 실행됨
- 디폴트 커맨드와 파라미터가 있지만 Overrided 될 수 있음

## ENTRYPOINT

- 이미지를 컨테이너로 launching할 때 항상 실행됨
- 항상 실행되기 때문에 디폴트 실행 명령어로 주로 사용됨


## CMD Overrided

도대체 CMD가 Overrided 되는 상황이 뭐가 있을까 했는데
docker-compose.yaml로 docker image를 사용하는 경우 command를 사용하여 override할 수 있었다,