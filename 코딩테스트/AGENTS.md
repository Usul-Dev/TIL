# AGENTS.md

## 프로젝트 설명

- 해당 디렉터리는 백준 단계별 문제 풀이를 정리하는 Python 프로젝트이다.

## 실행 및 개발 환경 규칙

- 의존성 설치·린트·포맷은 아래를 사용한다.
    ```
    uv sync
    uv run ruff check .
    uv run ruff format .
    ```
- 풀이는 아래처럼 실행한다.
    ```
    uv run python warm_up/<파일명>.py
    ```
    - 예: `uv run python warm_up/12_step_블랙잭.py`

## 코드 규칙

- 풀이 파일은 `warm_up/` 아래 백준 단계별로 정리한다.
- 포맷은 `pyproject.toml` 기준을 따른다. (py313, line-length 79, tab indent)
