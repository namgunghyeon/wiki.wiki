cassandra_nodejs-driver_v1.0.0-beta1

https://github.com/datastax/nodejs-driver/tree/v1.0.0-beta1

[Diagram](https://github.com/namgunghyeon/wiki/tree/master/images/cassandra-analysis/node)

**Class Diagram**
 - ![image](https://github.com/namgunghyeon/wiki/blob/master/images/cassandra-analysis/node/noe-class-diagram.png?raw=true)

**Flow Chart**
 - Client Connection Flow
![image](https://github.com/namgunghyeon/wiki/blob/master/images/cassandra-analysis/node/node-init-flow.png?raw=true)

 - Execute Flow
![image](https://github.com/namgunghyeon/wiki/blob/master/images/cassandra-analysis/node/node-execute-flow.png?raw=true)

***쿼리 요청 기본 흐름***

1. connection 연결 체크
2. 쿼리 전송을 위한  요청 writer생성
3. 실제 전송을 하는 requstHandler 생성
4. 요청된 쿼리를 Cassandra로 전송
5. Cassandra 서버로 부터 결과를 전송 받음
6. 전송 받은 결과를 전달 callback
    - (4번일 때 요청에 대한 callback를 (streamId, callback)저장, 6번에 찾아서 callback으로 리턴)