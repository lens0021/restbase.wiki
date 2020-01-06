## Travis 테스트를 로컬에서 비슷하게 하는 법

작성 시점에서 MySQL backend의 테스트 통과율이 별로 좋지 않습니다. travis.org를 반복적으로 이용하기에 한계가 있기에 로컬에서 travis 테스트를 비슷하게 진행하는 법을 적어놓습니다.

우선 MySQL 서버가 필요합니다. Docker를 이용한다고 가정합니다.
```sh
docker run \
  --rm \
  -p 3306:3306 \
  -e MYSQL_ROOT_PASSWORD=root \
  -e MYSQL_DATABASE=test_db \
  -e MYSQL_USER=mysql \
  -e MYSQL_PASSWORD=mysql \
  mysql:8
```