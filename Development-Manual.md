## API - IP, Port, Document
카톡방으로 공유한 Notion 페이지를 참고해주세요. 해당 정보는 외부로 유출되면 절대 안됩니다.

## Branch

### Rule

특별한 상황이 아니면 `main` branch에 바로 commit push 하지 않기! branch 생성 후 코드 작업하고 PR을 날려주세요.

### Create Branch

- `main` branch 기반으로 새로운 branch를 생성해주세요.
  - ex) front-end에서 회원가입 및 로그인 페이지를 구현한다면 → `main` branch에 위치한 상태에서 `$ git branch feat/front-account` 로 branch 생성 후, `$ git checkout feat/front-account`로 이동 후에 작업 시작.

### Branch Name

브랜치 이름은 만약 기능을 새롭게 구현한다면 `feat/~~`으로 하고, 수정한다면 `fix/~~`로 할 것.

## Commit

### Commit Message

- **feat**: 새로운 기능 추가

  예시) `feat: sign up, sign in`

- **fix**: 버그 수정

  예시) `fix: loading error`

- **docs**: 문서 수정
  
  예시) `docs: add architecture picture README.md`

- **style**: 스타일 관련 기능 (코드 포맷팅, 세미콜론 누락 등 코드 자체에는 변경이 없을 때)

  예시) `style: add EOF`

- **chore**: 빌드 업무 수정, 패키지 매니저 수정 (`.gitignore` 수정 등)

  예시) `chore: add env file in gitignore`

### Python Linter

- [PEP8](https://peps.python.org/pep-0008/)에 따라 클린코드를 작성하기 위하여 workflow를 추가해두었습니다. 커밋 한 개당 자동으로 검사해주고, 문제 없다면 커밋 메시지 옆에 ✔ 표시가 뜨며, 문제가 있다면 ❌ 표시가 뜸.

## Issue

- Issue를 잘 활용하면 칸반보드처럼 활용 가능 (GitHub Projects 탭과 연계)

## Pull Request

- 최소 한 명이 Approve를 하면, 해당 PR을 Merge 가능하도록 설정했음
  - 코드리뷰를 하기 위함

- Pull Request Template를 설정해두었는데, 미리 생성했던 원하는 이슈의 번호를 적어 연결해주면 PR이 Merge되어 닫힐 때 연결된 Issue도 함께 닫힘

   ```markdown
   <!--...-->

   ### Related Issue
   resolve #1
   ```