> #### upstage Ubuntu 서버 기준으로 작성하였습니다.

# 📖 uv 설치

## mac/linux

#### ▶️ apt update 실행
```
apt update
```
#### ▶️ uv 설치
```
curl -LsSf https://astral.sh/uv/install.sh | sh
```
- `-bash: curl: command not found` 오류가 발생했다면 아래 curl 설치 명령어 실행 후, uv 설치 명령어를 실행
```
apt update
apt install curl -y
```
- 환경변수 추가 후 ~/.bashrc 재실행
```
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```
- 정상적으로 설치가 되었다면 `uv --version` 명령어 실행 시 버전 출력

> 참고 1 : 
> `uv python list` 명령어를 실행하면 설치 가능한 python 버전 확인 가능
>
> 참고 2 :
> 서버 재접속 시 uv 명령어가 실행되지 않는다면 `source ~/.bashrc` 실행

#### ▶️ 가상 환경 생성
```
uv venv {가상 환경 이름} --python {사용할 python 버전}

# 예시
uv venv my_env --python 3.12
```

#### ▶️ 가상 환경 활성화
- uv venv 명령어를 실행하여 생성된 경로를 사용하여 아래 명령어를 실행하면 가상환경 활성화
```
source {가상 환경 경로}/bin/activate
```
- 가상환경 활성화 상태에서 `deactivate`를 실행하면 비활성화

<br>

## windows
#### ▶️ powershell 실행 및 uv 설치
```
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"

```
- 정상적으로 설치가 되었다면 `uv --version` 명령어 실행 시 버전 출력
> 참고: 
> 파이썬이 설치되어 있다면 다음 명령어도 사용가능."pipx install uv" 다만 권장하지는 않음.
#### ▶️ 가상 환경 생성
```
uv venv {가상 환경 이름} --python {사용할 python 버전}

# 예시
uv venv my_env --python 3.12
```
#### ▶️ 가상 환경 활성화
- uv venv 명령어를 실행하여 생성된 경로를 사용하여 아래 명령어를 실행하면 가상환경 활성화
```
bash계열: source {가상 환경 경로}/Scripts/activate
cmd/powershell: {가상 환경 경로}\Scripts\activate
```
- 가상환경 활성화 상태에서 `deactivate`를 실행하면 비활성화
>참고:
>powershell에서 '보안 오류: (:) [], PSSecurityException'가 발생했다면, 'Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope Process'를 입력 한 후, 다시 시도.

<br>
<br>

# 📖 uv 명령어

#### ▶️ init
- 최초 구성 시 한 번만 호출 (팀 프로젝트 인 경우, pyproject.toml 파일이 있다면 이미 실행된 상태)
```
uv init
```
- `uv init` 을 실행하면 pyproject.toml 파일 자동 생성
- `**pyproject.toml**` : python 버전 및 package 의존성 관리를 위한 파일 (_의존성 변경했다면 이 파일을 같이 commit 해야 합니다._)
```
[project]
name = "langchainproject-new-langchainproject-3"
version = "0.1.0"
description = "Add your description here"
readme = "README.md"
requires-python = ">=3.12"
dependencies = []
```

#### ▶️ run
- `pyproject.toml`, `uv.lock` 기준으로 구성된 환경에서 파일을 실행 시킬 때 사용
- `pyproject.toml`, `uv.lock` 파일이 위치한 곳에서 명령어 실행
```
uv run [OPTION] {실행할 파일명}

# 예시
uv run main.py
uv run --python 3.12 main.py # 버전 지정 가능
```

#### ▶️ sync
- `pyproject.toml`, `uv.lock` 기준으로 현재 환경 설정
- `pyproject.toml`, `uv.lock` 파일이 위치한 곳에서 명령어 실행
```
uv sync
```


### 🔷 패키지 관리 명령어

#### ▶️ add
- 의존성 추가하고 싶은 패키지 설치 시 사용
```
uv add {패키지명}
```
> 예 : 
> `uv add pandas` 명령어를 실행하면 pandas 패키지가 설치되고 `pyproject.toml` 파일에 아래 내용이 자동 추가
> ```
> dependencies = [
>     "pandas>=2.3.3",
> ]
> ```

#### ▶️ remove
- 패키지 의존성 제거 시 사용
```
uv remove {패키지명}
```

#### ▶️ pip install
- `pyproject.toml` 파일에 의존성을 추가하지 않고 패키지를 설치하고 싶을 때 사용
```
uv pip install {패키지명}
```

---

## ⚠️ uv.lock 충돌 발생 시 해결방법
_(※ 실제 PR 또는 브랜치 병합 시 확인 필요)_
- A, B 두 개의 다른 브랜치에서 작업 시, B 브랜치에서 패키지 의존성 변경하여  
  `pyproject.toml`, `uv.lock` 파일이 수정된 상태에서 A 브랜치로 머지할 때 충돌이 발생하는 경우
    - `pyproject.toml`의 경우 유지해야 할 패키지 상태를 확인하여 충돌 해결
    - `uv.lock`의 경우 변경된 패키지 의존성으로 인해 관련된 다른 패키지의 의존성도 변경되어 충돌 해결이 어려운 상황이 발생할 수 있음.
      - 일단 한 쪽 브랜치 기준으로 uv.lock 파일을 병합 시키고,  
        해당 브랜치로 변경하여 새로 업데이트 된 `pyproject.toml` 기준으로 다시 `uv.lock` 파일을 생성할 수 있게 `uv lock` 명령어 실행.
      - 새로 생성된 `uv.lock`파일 커밋 & 푸시

