Python 개발 환경을 각 프로젝트별로 분리시키고 싶다면? virtualenv를 사용하면 됩니다. 

기본적인 사용법
sudo pip install virtualenv

작업할 폴더를 생성합니다.

해당 폴더로 이동하여 virtualenv venv와 같이 실행하면 venv 폴더가 생길겁니다.

Shell에서 . venv/bin/activate 명령을 실행해주세요. Shell prompt에 (venv)라는 표시가 보여 가상환경 안에 있음을 알려줍니다. 

다른 컴퓨터에 동일한 개발환경 구축
virtualenv를 사용하면 개발환경을 다른 컴퓨터로 그대로 옮기는 작업도 아주 쉽습니다. 

1. virtualenv 환경안에 설치된 package 목록 리스트를 얻을 수 있습니다.
pip freeze > requirements.txt

2. txt 파일에는 아래와 같이 가상환경에 설치된 package들의 이름과 버전이 기록되어집니다.
Django==1.10

3. pip을 이용하여 필요한 package를 설치합니다.
pip install -r requirements.txt

4. 다른 버전의 Python 인터프리터 사용
virtualenv --python=python3.3 pythonname