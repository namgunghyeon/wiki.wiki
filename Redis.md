# Redis정리
## 1.Redis란
Remote Dictionary server
휘발성이면서 영속성을 가진 key-value 형 스토어로 String, Hash, List, Sets, Sotred Set, Btimap, Hyperloglogs등 다양한 데이터 구조를 저장할 수 있어, data structure server라고 부르기도 한다.

메모리에 데이터를 쓰는 In Memoery 데이터베이스 및 NoSQL로 분류되며, 메모리에 데이터를 저장하고 있어 빠른 읽기 쓰기 서비를 제공한다.

## 2.설치
레디스 다운 및 설치
```
sudo apt-get update
sudo apt-get install build-essential
sudo apt-get install tcl8.5
sudo apt-get install make

wget http://download.redis.io/releases/redis-3.2.5.tar.gz
tar xzf redis-3.2.5.tar.gz
cd redis-3.2.5

make
```
서버 실행
```
sudo ./redis-server /home/ubuntu/redis-3.2.5/redis.conf
```

클라이언트 접속
```
sudo ./redis-cli -h 127.0.0.1
```





## 3.자료구조
##### String

##### List

##### Hash

##### Set

##### Sorted Set

##### Bitmaps

## 4.Cluster 구성

## 5.Pub/Sub




출처 :
http://redis.io
http://www.joinc.co.kr/w/man/12/REDIS/IntroDataType
