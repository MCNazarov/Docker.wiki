
## Запуск контейнера на выполнение одной команды

`docker run ubuntu echo 'hello from ubuntu'`

## Запуск контейнера в интерактивном режиме

`docker run -it ubuntu`

## Создание собственного образа и запуск контейнера

1. создать директорию для работы и перейти в нее;
1. создать файл main.py и записать в него одну строчку кода:
  `echo 'print("Hello from python");' >> main.py`
1. Создание Dockerfile   https://github.com/MCNazarov/Docker/blob/main/Dockerfile
1. Соборка образа 
`docker build -t first-docker-app .`
_Параметр -t обозначает имя нашего образа_

