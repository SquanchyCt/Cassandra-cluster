## Настройка сети
docker network create -d bridge --subnet=192.168.1.0/24 --gateway=192.168.1.1 -o parent=eth0 cassandra_net - создаем сеть для контейнеров с именем macvlan_net

## Создание контейнеров Ubuntu
docker run -dit --name ubuntuA --network cassandra_net --ip 192.168.1.197 -v /var/run/docker.sock:/var/run/docker.sock ubuntu:24.04 - создание контейнера в фоновом, интерактивном режиме с именем ubuntuA и ip адресом 192.168.1.197
docker run -dit --name ubuntuB --network cassandra_net --ip 192.168.1.198 -v /var/run/docker.sock:/var/run/docker.sock ubuntu:24.04 - создание контейнера в фоновом, интерактивном режиме с именем ubuntuA и ip адресом 192.168.1.198

## Настройка контейнера UbuntuA
docker exec -it ubuntuA bash - заходим в контейнер
# Установка docker в контейнере
sudo apt update

sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin - установка docker пакетов, предварительно настроев apt купозиторий с официального сайта Docker 

mkdir cassandra-cluster - создаем каталог для docker-compose
cd cassandra-cluster - заходим в каталог для docker-compose
nano Dockerfile.cassandra - создаем dockerfile с кодом из репозитория
nano docker-compose.yml - создаем compose и помещаем в него код из репозитория, сохраняем и выходим(ctrl+o, enter, ctrl+x)
docker exec -it cassandra1 cqlsh - заходим в первую ноду
SELECT cluster_name FROM system.local - убеждаемся, что контейнер находится в кластере

docker compose build - билдим compose
docker compose up -d - поднимаем контейнеры из compose

## Настройка контейнера UbuntuB
apt update
apt install -y python3-pip pipx
pipx ensurepath
export PATH=$PATH:/root/.local/bin
pipx install cqlsh
cqlsh --version
cqlsh 192.168.1.200

## Настройка SSH на UbuntuB
apt update
apt install -y openssh-client - установка ssh клиента

ping 192.168.1.200 - проверяем соединение между контейнерами
ssh root@192.168.1.200 - подключаемся

## Результаты
![результат](image.png)