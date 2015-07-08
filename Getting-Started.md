# Getting Started

#### MCP 관리자에게 Access Key 요청 

MCP CLI는 containers 다루기 위해 Access Key가 필요합니다. 
MCP 관리자가 Access Key를 생성해주고 MCP 관리자에게 Access Key를 요청 할 수 있습니다. 

#### MCP CLI 다운로드 

mcp cli 패키지 다운로드 : 

MCP CLI Client는 아래 주소에서 다운 받을 수 있습니다.
>  [http://www.getmcp.com/mcp-cli/](http://)


#### MCP CLI 실행 

mcp를 실행하고 mcp prompt가 `mcp>` 인지 확인합니다.
이 모드는 일반 사용자 모드입니다.

관리자 모드는 mcp admin 으로 들어 갈 수 있습니다. Prompt 는  `mcpadmin>` 으로 나타납니다. 
MCP 관리자 모드 진입을 위해서는 관리용 Access Key가 필요합니다.

mcp prompt에서 "help" 입력하면 사용 가능한 명령어을 확인할 수 있습니다.


#### MCP containers 사용하기

##### 사용 가능한 노드의 확인
컨테이너를 운영하기 위해서는 node id 를 확인 합니다.

`mcp> show node `

##### 사용 가능한 base image 확인
컨테이너 생성을 위햐서는 생성을 위한 base image 를 확인합니다.

`mcp> show images node=[nodeid]`

##### 컨테이너 생성
컨테이너 생성합니다. 컨테이너 생성을 위해서는 사용 가능한 노드, 사용하려는 base image, 그리고 사용할 IP에 대한 정보가 필요합니다.

`mcp> create container node=[nodeid] name=[containername] image=[imagename] ip=[ip]`

컨테이너는 생성된 후 자동으로 기동됩니다. 수동으로 기동하기 위해서는 아래와 같이 container 시작 할 수 있습니다.

`mcp> start container name=[containername]`

##### 컨테이너 접속
ssh 나 putty 와 같은 ssh 클라이언트 프로그램으로 container 에 접속하여 원하는 작업을 수행합니다.

	ssh username@[containerip]

> 컨테이너 사용을 위한 기본 계정과 암호는 아래와 같습니다.
> 컨테이너 접속 후에는 반드시 Default Password 를 변경하여 사용하시기 바랍니다.
> 
| OS image | User Name | Default Password |
|--------|--------|--------|
| ubuntu-ssh:14.04| ubuntu | changeme |
|centos-ssh:7|centos|changeme|

##### 컨테이너 중지
container 의 동작을 중지합니다.

`mcp> stop container name=[containername]`

> 컨테이너의 중지는 반드시 stop container 명령어를 통해서만 동작합니다. 컨테이너에 접속한 상태에서 내부 linux 명령어로는 중지 되지 않습니다.

#### container 삭제
사용하지 않는 컨테이너를 삭제합니다. 필요한 경우 삭제하기 전에 컨테이너의 sanpshot 을 생성합니다.

`mcp> remove container name=[containername]`

#### 컨테이너 Snapshot 생성
구성 및 변경된 컨테이너에 대한 Snapshot 을 생성합니다. 생성된 snapshot 을 이용하여 컨테이너의 복구 및 노드 이전 및 컨테이너의 타입 변경등을 수행할 수 있습니다.

`mcp> create snapshot container=[containername] name=[snapshotname:version]`
> 스냅샷을 생성할때 version 을 입력하지 않으면 자동으로 생성되는 날짜와 시간으로 버전이 생성됩니다.

생성된 스냅샷을 확인합니다.

`mcp> show snapshot`

#### 컨테이너 복구 및 이전
mcp> create container node=[nodeid] name=[containername] snapshot=[snapshotname] ip=[ip] 

>컨테이너의 복구는 snapshot 이미지를 사용하여 컨테이너를 재 생성하는 방식입니다. 따라서 동일한 컨테니어 name 과 ip를 사용하여 복구를 하고자 하는 경우 운영중인 컨테이너를 삭제 후 복구 하여야 합니다.

#### Base Image 생성
설정된 컨테이너를 표준 이미지화 하여 재 사용하고자 하는 경우 해당 컨테이너를 image 로 생성합니다. 이를 통해 프로젝트간 동일한 표준 이미지를 기반으로 한 컨테이너를 생성하여 사용할 수 있습니다.

`mcp> create image container=[containername] name=[imagename:version]`
