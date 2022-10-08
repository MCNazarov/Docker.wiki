
## Запуск контейнера на выполнение одной команды

`docker run ubuntu echo 'hello from ubuntu'`

## Запуск контейнера в интерактивном режиме

`docker run -it ubuntu`

## Создание собственного образа и запуск контейнера

1. создать директорию для работы и перейти в нее;
1. создать файл main.py и записать в него одну строчку кода:
  `echo 'print("Hello from python");' >> main.py`
1. создание Dockerfile   https://github.com/MCNazarov/Docker/blob/main/Dockerfile
1. соборка образа 
`docker build -t first-docker-app .`
_Параметр -t обозначает имя нашего образа_
1. список установленных образов  `docker images`
1. запуск созданного контейнера
`docker run first-docker-app`

