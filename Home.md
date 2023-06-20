#### docker build
`docker build -t kcchiuf/clickhouse:v23.5.3 .`

`docker build -t kcchiuf/clickhouse:v23.5.3 -f Dockerfile.alpine .`

#### docker run
`docker run -d --name my-clickhouse-server --ulimit nofile=262144:262144 kcchiuf/clickhouse:v23.5.3`

`docker run --name my-clickhouse-server --ulimit nofile=262144:262144 kcchiuf/clickhouse:v23.5.3`

#### docker push
`docker tag local-image:tagname new-repo:tagname`

`docker push new-repo:tagname`