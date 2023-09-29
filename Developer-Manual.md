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

### Python Pylint

- [PEP8](https://peps.python.org/pep-0008/)에 따라 클린코드를 작성하기 위하여 workflow 추가. 커밋 한 개당 자동으로 검사해주고, 문제 없다면 커밋 메시지 옆에 ✔ 표시가 뜨며, 문제가 있다면 ❌ 표시가 뜸.

## Issue

- Issue를 잘 활용하면 칸반보드처럼 활용 가능 (GitHub Projects 탭 확인)

## Pull Request

- 최소 한 명이 Approve를 하면, 해당 PR을 Merge 가능하도록 설정했음
  - 코드리뷰를 하기 위함

- Pull Request Template를 설정해두었는데, 미리 생성했던 원하는 이슈의 번호를 적어 연결해주면 PR이 Merge되어 닫힐 때 연결된 Issue도 함께 닫힘 (GitHub Projects 탭과 연계)
   ```markdown
   <!--...-->

   ### Related Issue
   resolve #1
   ```