#### 이승재 · 2022-11-15

## Preface

생활코딩님의 Docker 강의를 보고 공부한 내용을 정리해 보았다.

- <a href="https://www.youtube.com/playlist?list=PLuHgQVnccGMDeMJsGq2O-55Ymtx0IdKWf">Docker 입구 수업</a>
- <a href="https://www.youtube.com/watch?v=RMNOQXs-f68&list=PL59XYlbq_u_3kXjz7-ML4vxwQxH6MdXTG&index=7&ab_channel=%EC%83%9D%ED%99%9C%EC%BD%94%EB%94%A9">docker commit</a>
- <a href="https://www.youtube.com/watch?v=0kQC19w0gTI&list=PL59XYlbq_u_3kXjz7-ML4vxwQxH6MdXTG&index=4&ab_channel=%EC%83%9D%ED%99%9C%EC%BD%94%EB%94%A9">docker build</a>
- <a href="https://www.youtube.com/watch?v=_38dU6GExDo&list=PL59XYlbq_u_3kXjz7-ML4vxwQxH6MdXTG&index=5&ab_channel=%EC%83%9D%ED%99%9C%EC%BD%94%EB%94%A9">docker push</a>
- <a href="https://www.youtube.com/watch?v=EK6iYRCIjYs&list=PL59XYlbq_u_3kXjz7-ML4vxwQxH6MdXTG&index=6&ab_channel=%EC%83%9D%ED%99%9C%EC%BD%94%EB%94%A9">docker compose</a>

## Docker란?

Linux는 한 대의 컴퓨터 안에서 각각의 앱이 격리된 환경(container)에서 실행될 수 있도록 하는 기능을 제공한다. 

예를 들자면 A container에서 python을 설치하더라도 B container에는 python이 설치되지 않는 방식으로 작동한다.

이 때, container에는 OS 전체가 아닌 앱을 실행하는데 필요한 라이브러리와 실행 파일만 설치되어 있다.

Docker는 격리된 실행 환경(container)을 image로 저장, 업로드, 다운로드 할 수 있도록 해주는 툴이다.

Docker를 사용하면 손쉽게 개발 환경과 배포 환경을 일치시킬 수 있게 된다.

## Docker 설치

container는 리눅스 OS 고유의 기술이기 때문에 Windows나 Mac OS 유저는 가상 머신을 깔고 거기에 Linux를 깔아야 container를 사용할 수 있다.

Linux 유저는 바로 Docker를 사용할 수 있지만 Windows 유저는 WSL2를 설치해준 뒤에야 Docker를 사용할 수 있다.

**설치 단계**

1. **(Windows / MacOS)** [WSL2](https://learn.microsoft.com/ko-KR/windows/wsl/install-manual#step-4---download-the-linux-kernel-update-package) 설치 - 5단계까지
2. [Docker Desktop](https://www.docker.com/products/docker-desktop/) 설치

## Docker CLI 기본 명령어

![image](https://user-images.githubusercontent.com/102232291/201703711-053d66f4-f357-453e-87d1-c39345c4f684.png)

docker hub에서 image를 **pull** 할 수 있다. 

image를 **run**하면 container가 만들어진 뒤 실행된다.  즉, **run** = **create** + **start** 이다.

`shell`

```bash
docker pull httpd               # pull Apache Web Server image from docker hub.
docker images                   # list images.
docker run --name apache httpd  # run image 'httpd'. the container's name will be 'apache'.
docker ps                       # list running containers.
docker stop apache              # stop the container 'apache'.
docker ps --all                 # list all containers. stopped containers are also listed.
docker start apache             # start the container 'apache'.
docker logs --follow apache     # fetch the logs of the container 'apache'. the container's logs will be followed.
docker rm --force apache        # remove the container 'apache'.
docker rmi --force httpd        # remove the image httpd
```

## Docker로 Apache Server 실행하기

![image](https://user-images.githubusercontent.com/102232291/201703857-c1bef546-ecb4-49a9-8519-33c3497288f0.png)

Docker가 설치한 가상 OS를 **host**라고 한다.

![image](https://user-images.githubusercontent.com/102232291/201703897-dd2902ca-55ab-4081-baec-0beded1d7aaa.png)

![image](https://user-images.githubusercontent.com/102232291/201703926-42d78e64-e3b1-4312-990f-3756698a80d5.png)

host와 container는 독립적인 file system, port를 가지기 때문에 container 내부의 web server로 접속하기 위해서는 port forwarding이 필요하다.

 

참고로 option의 -p는 —port의 줄임말이 아닌 —publish의 줄임말이다.

`shell`

```bash
docker pull httpd
docker run -p 80:80 --name apache httpd
```

![image](https://user-images.githubusercontent.com/102232291/201703997-9005e269-309d-46e3-8f44-11534e96b82d.png)

## container 내부에서 명령어 실행하기

`shell`

```bash
docker exec apache "ls -al"       # "apache" container 내부에서 "ls -al" 명령 실행
docker exec -ti apache /bin/bash  # 이후 실행되는 명령은 "apache" container 내부에서 실행된다.
exit                              # 이후 실행되는 명령은 host에서 실행된다.
```

`-ti` 옵션은 bash shell `/bin/bash`가 실행 즉시 종료되는 것을 막아주는 역할을 한다.

만약 container에 bash shell이 없다면, bourne shell `/bin/sh`을 사용하면 된다.

## host의 volume으로 container의 volume 덮어 쓰기

`shell`

```bash
docker run -p 80:80 -v /apache/:/usr/local/apache2/htdocs/ httpd 
```

docker의 `/usr/local/apache2/htdocs/`가 host의 `/apache/`의 내용으로 덮어 씌워진다.

## Docker commit & push

![image](https://user-images.githubusercontent.com/102232291/201704059-6124f2d4-6956-4a7e-b709-dfc237a02e0c.png)

container를 **commit**하면 새로운 image가 생성된다.

image를 **push**하면 docker hub에 image가 업로드된다.

물론, public 업로드 뿐만 아니라 private 업로드도 가능하다.

**시나리오**

![image](https://user-images.githubusercontent.com/102232291/201704090-22e634eb-35d5-4f07-9a6c-5663e68ee128.png)

이 순서로 시나리오를 진행하면 `Git + Node.js`, `Git + PHP`, `Git + Python` container를 얻을 수 있다. 

`shell`

```bash
# ubuntu image 다운로드
docker pull ubuntu
docker run -ti --name my-ubuntu ubuntu bash

# git 설치
apt update && apt install git
exit

# commit
docker commit my-ubuntu mathlife:my-git
docker images
```

`shell-1`

```bash
# container 생성
docker run -ti --name my-nodejs mathlife:ubuntu-git bash
apt update && apt install nodejs
```

`shell-2`

```bash
# container 생성
docker run -ti --name my-python mathlife:ubuntu-git bash
apt update && apt install python
```

## Dockerfile and Docker build

![image](https://user-images.githubusercontent.com/102232291/201704142-1da8de26-8ce3-42ab-9b0e-6e37a21ccb32.png)

**commit**으로 이미지를 만든다고 해보자. 

이 때, 우리는 만들어진 이미지가 어떤 이미지로부터 어떤 과정을 거쳐서 만들어졌는지 알 수가 없다.

이번에는 Dockerfile을 **build**해서 이미지를 만든다고 해보자. 

이 때, Dockerfile을 확인하면 만들어진 이미지가 어떤 이미지로부터 어떤 과정을 거쳐 만들어졌는지 쉽게 알 수 있다.

**commit**과 **build** 모두 이미지를 생성해준다는 공통점을 갖는다. 

하지만, **commit**은 현재 사용하고 있는 container를 image로 backup 해두는 느낌에 가까운 반면 **build**는 image를 직접 설계하고 생성하는 느낌에 가깝다.

1. host에 `index.html` 파일을 만든다.
2. Dockerfile을 생성한다.
    
    `Dockerfile`
    
    ```docker
    FROM ubuntu:20.04
    # RUN: build 시점에 실행할 명령어
    RUN apt update && apt install -y python3
    WORKDIR /var/www/html
    # host의 index.html을 container의 /var/www/html/.으로 복사한다.
    COPY ["index.html", "."]
    # CMD: container가 실행되는 시점에 실행할 명령어
    CMD ["python3", "-u", "-m", "http.server"]
    ```
    
3. Dockerfile을 build한다.
    
    `shell`
    
    ```bash
    docker build --tag web-server-image .   # --tag [name | name:tag]
    ```
    
4. 생성한 ‘web-server’ image를 run 해본다.
    
    `shell`
    
    ```bash
    docker run -p 80:8000 --name web-server web-server-image
    ```
    

## Docker push

![image](https://user-images.githubusercontent.com/102232291/201704199-26d975ac-b5ae-4d05-9a79-8b686f3029b9.png)

생성한 image를 docker hub로 push할 수 있다.

1. [dockerhub](https://hub.docker.com/)에 접속해 회원가입 · 로그인을 진행한다.
2. `python3` private repository를 생성한다.
    
    ![image](https://user-images.githubusercontent.com/102232291/201704233-459df343-a189-4875-aeb2-71781a679e13.png)
    
3. ubuntu image를 다운받고 이 이미지로 container를 만든 뒤 python3를 설치한다.
    
    ```bash
    docker run -it --name my-python ubuntu
    apt update && apt install -y python3    # -y 옵션을 지정하면 설치 과정에 [Y/N] 입력이 요구되지 않는다.
    exit
    ```
    
4. `mathlife12345/python3:tagname` 형식의 이름으로 image를 생성한다.
    
    ```bash
    docker commit my-python mathlife12345/python3:1.0
    ```
    
5. docker registry에 로그인한다.
    
    ```bash
    docker login
    ```
    
6. docker registry에 image를 업로드한다.
    
    ```bash
    docker push mathlife12345/python3:1.0
    ```
    
7. image를 삭제하고 다시 다운로드 받아 본다.
    
    ```bash
    docker rmi --force mathlife12345/python3
    docker images
    docker pull mathlife12345/python3:1.0
    ```
    

## Docker compose

to be continued