https://qiita.com/Hashimoto-Noriaki/items/15179fd5f403288a7ca4#%E3%82%B3%E3%83%B3%E3%83%86%E3%83%8A%E3%81%AE%E3%83%AD%E3%82%B0%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E5%AE%9F%E8%A1%8C%E6%8E%83%E9%99%A4

### docker 
```
docker network ls

NETWORK ID     NAME                            DRIVER    SCOPE
bac1dfd97304   article-share-app_app-network   bridge    local
38f03e6aae52   article-share-app_app-network   bridge    local

docker network rm  bac1dfd97304 
docker network rm  38f03e6aae52
```