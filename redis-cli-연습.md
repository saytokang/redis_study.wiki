docker 환경에서 redis 구동. 

[docker compose file](https://github.com/saytokang/redis_study/wiki/redis-docker) 파일 사용

## docker 실행
```
cd {docker-compose.yml 파일 위치}
docker-compose up -d
```

## redis client 실행
> 2개의 terminal 각각을 open 하고 master, slave 연결한다. 
- redis master 연결
```
docker exec -it master redis-cli
```
- redis slave 연결
```
docker exec -it slave redis-cli
```

## 기본 command 연습
> master redis 에서 값 설정하면 slave 에서 해당 값이 조회 됨을 확인.
```
127.0.0.1:6379> set name "hong gil dong"
127.0.0.1:6379> get name
```
