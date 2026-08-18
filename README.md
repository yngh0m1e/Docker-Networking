# Docker Networking Lab

Три независимых HTTP-сервиса с ограниченным сетевым взаимодействием.

## Сервисы

| Сервис     | Порт на хосте | Внутренний порт | Сеть   |
|------------|---------------|-----------------|--------|
| service-1  | 8081          | 80              | net12  |
| service-2  | 8082          | 80              | net12  |
| service-3  | 8083          | 80              | net3   |

## Схема сетей

Хост
├── :8081 → service-1
├── :8082 → service-2
└── :8083 → service-3
net12 (bridge)          net3 (bridge)
├── service-1           └── service-3
└── service-2

## Почему сервисы взаимодействуют именно так

- **service-1 и service-2** находятся в одной Docker-сети (`net12`).  
  Поэтому они могут обращаться друг к другу по имени контейнера (`http://service-2`, `http://service-1`).  
  У них общий DNS и есть сетевая связность.

- **service-3** находится в отдельной сети (`net3`).  
  Он **не может** обратиться к service-1 и service-2, потому что:
  - у него нет общего DNS с ними (имена не резолвятся);
  - Docker по умолчанию не маршрутизирует трафик между разными user-defined сетями.

- Доступ с хоста ко всем трём сервисам работает независимо от внутренних сетей за счёт публикации портов (`ports` в docker-compose).

## Запуск

```bash
docker compose up -d

# Доступ с хоста
curl http://localhost:8081
curl http://localhost:8082
curl http://localhost:8083

# service-1 → service-2 (должно работать)
docker exec service-1 curl -s http://service-2

# service-3 → service-1 / service-2 (должно НЕ работать)
docker exec service-3 curl http://service-1
docker exec service-3 curl http://service-2