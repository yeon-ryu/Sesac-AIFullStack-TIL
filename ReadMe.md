# TIL (Today I Learned)

## Node.js 설치
1. Node.js 설치 (기본 세팅으로)
2. node -v , npm -v 로 잘 설치됐는지 버전 확인

## VSCode 환경 설정
1. 설정 오픈
2. Editor > Inline Suggest: Enabled 체크 해제 (자동 코딩 방지)
3. Extensions > Emmet > Trigger Expension On Tab 체크 (Tab 키로 태그 자동 완성)
4. 워크스페이스 왼쪽 아래에서 Restricted Mode 를 누르고 trust 눌러주면 모든 확장 프로그램이 Enable 상태가 됨

## VSCode 확장 프로그램
### 마크다운 자동 목차 생성 확장 프로그램
1. Markdown All in One 확장 프로그램 설치
2. Ctrl + Shift + P 로 커맨드 팔레트 열기
3. Markdown All in One: Create Table of Contents 선택

### Code Runner
코드 실행 버튼 하나로 쉽게 하게 해줌  
설정 > Code-runner: Run In Terminal 체크 해주면 터미널에서 결과 확인 가능 (디폴트 아웃풋 창)  

### Live Server
Enable(Workspace) 를 누르고 오른쪽 아래 Go Live 를 누르면 저장한 변경사항이 바로 반영되는 웹 페이지 오픈

### Python
Ctrl + Shift + P : python select interpreter → 사용할 가상 환경 선택

### Jupyter (셀에서 코드 한 줄 당 실행해보기 위한 도구)
 - `.ipynb` 형식 파일
 - 오른쪽 상단 Select Kernel 눌러서 파이썬 환경 선택
 - Shift + Enter 이나 Ctrl + Enter 로 한 셀씩 실행
 - 설정 → notebook output, notebook mouse 등 으로 개별 설정
 - import 구문도 셀에 존재해야 함, 실제 파이썬 코드와 문법이 약간 다름, 코드를 실행해야 실행 메모리에 저장됨

### REST Client
- VSCode 에서 .http 파일을 테스트해볼 수 있게 해주는 확장 프로그램
- Send Request 누르면 실행 가능

## React 개발 환경 설정
### Next.js 프로젝트 생성
```bash
npx create-next-app@latest 프로젝트명
```

### React 실행
```bash
npm install
npm run dev
```

## Java 세팅
### JDK 21 설치
테무린 jdk 21 : https://adoptium.net/temurin/releases/?version=21&os=any&arch=any

1. zip 파일 다운 및 압축 풀기
2. 환경 변수 설정
    1. 윈도우 검색 창 > 시스템 환경 변수 편집 > 환경 변수
    2. 시스템 변수 > 새로 만들기 > JAVA_HOME [jdk bin 폴더가 있는 경로]
    3. 시스템 변수 > Path 편집 > 새로 만들기 > `%JAVA_HOME%\bin` 추가 > JAVA_HOME 이 제일 위에 위치하도록 이동 (순서대로 찾기에 jdk 를 빨리 쉽게 찾게 하기 위해)
3. jdk 세팅 확인
    
    ```bash
    # cmd 창
    java -version
    ```
    

### IntelliJ 설치
https://www.jetbrains.com/ko-kr/idea/download/?section=windows

1. exe 파일 다운 및 설치 진행
    1. Open Folder as Project 체크해두면 편함
    2. .java 파일과 연결
    3. Add “bin” folder to PATH 는 이미 하긴 했지만 체크
2. ~~인코딩 설정~~
    1. IntelliJ 가 설치된 위치의 bin 폴더 > .vmoptions 파일 중 자신의 OS bit 와 맞는 파일(idea64.exe.vmoptions)을 열어 `-Dfile.encoding=UTF-8` 을 추가한 후 저장


## MySQL 설치
8.0.40 버전 : https://dev.mysql.com/downloads/file/?id=536356

Custom → MySQL Server 8.0.4, MySQL Workbench 8.0.4(Application 안) → Root 패스워드(학습용은 root 로) → Windows Service Name : MySQL, MySQL 자동 시작 설정 → User name : root, Password : 루트 비밀번호


## Python 세팅
### conda-forge 설치
https://conda-forge.org/ → Download Installer

### 파이썬 라이브러리 설치

```bash
# openai, env 를 사용하기 위한 라이브러리
pip install openai python-dotenv

# langChain 을 사용하기 위한 라이브러리
pip install langchain-core langchain-openai

# 검증을 편하게 하기 위한 라이브러리
pip install pydantic

# pdf 로딩 라이브러리
pip install pypdf

# 세션 메모리를 사용하기 위해 설치한 라이브러리
pip install langgraph langchain

# 문서와 벡터를 저장해 놓는 chroma 를 사용하기 위한 라이브러리
pip install langchain_chroma

# 하이브리드 검색, 리랭킹, 비교 평가 등 RAG 추가 기능 사용을 위한 라이브러리
pip install rank_bm25 langchain-classic

# langgraph 라이브러리
pip install langgraph

# FastAPI 프레임워크
pip install fastapi

# 파일 사용 라이브러리
pip install python-multipart
```