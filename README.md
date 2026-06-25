# 프로젝트 설명
자연어 텍스트 데이터 전처리와 워드 임베딩 테스트 프로젝트

# 실행환경
-Windows11
-Python 3.11
-PyCharm professional
-Java/OpenJDK 설치 : KoNLPy에서 필요함

# 필요 패키지 설치 방법
PyCharm에서 프로젝트 폴더 열기한 다음 터미널에서 실행 : 
python -m pip install --upgrade pip setuptools wheel
python -m pip install -r requirements.txt

# 프로젝트 구조
word_embed_project/
    |-.venv/
    |-.git/
    |-.gitignore
    |-requirements.txt
    |-README.md
    |-main.py
    |-실습파일.py

# 패키지 폴더/파일명.py 파일별 설명


# GitHub 업로드 방법
# 마스터가 올린 프로젝트를 각 브렌치로 복제 받음
# 각자 작업 수행함 -> save
git add .
git commit -m 'Add test.py word embedding test code'
git push origin main

# 마스터가 처음 프로젝트 연결시
git init
git add .
git commit -m "Initial text preprocessing test project"
git branch -M main
git remote add origin https://github.com/마스터아이디/저장소이름.git
git push -u origin main
연결 확인:
git remote -v
표시되면 연결 성공:
origin  https://github.com/Choi-Sangwook/word_embed_project.git (fetch)
origin  https://github.com/Choi-Sangwook/word_embed_project.git (push)

4. 마스터가 프로젝트구조에 대한 설정과 퍄키지 지정 등 파일 작업 진행함
# .gitignore 파일 작성(깃허브에 푸시되면 안되는 파일들 설정)
# requirements.txt 작성
# README.md 작성
# 기본 앱 구조에 필요한 패키지 폴더, py 파일들 작성

5. 프로젝트 최초 커밋(마스터)
브렌치 확인:
git branch 
처음 열결시에는
*master
마스터 브렌치이면 main 브렌치로 변경
git branch -M main
git branch
*main 확인

main 브렌치로 푸시함
git push -u origin main
-> 최초 push할 경우, 로그인 팝업 나타남
# 깃허브 브라우저에서 새로고침해서 업로드 확인

# 팀원들이 작업에 사용할 작업 브렌치를 깃허브에서 만들어줌(마스터)
-> 리포지토리 : code탬에서 'main'클릭 -> 브렌치를 입력 -> 바로 아래의 'create branch...' 클릭\
-> 반복해서 'main'으로 바꾸고 브렌치 만들기함