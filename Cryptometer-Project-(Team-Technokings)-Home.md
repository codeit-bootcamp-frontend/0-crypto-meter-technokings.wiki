
# Ground Rule

1. **회의는 화(오프라인), 금(온라인)에 1시간씩 진행한다.**
2. **회의 시간을 지킵니다.**
3. **코드 리뷰는 24시간 내에 반드시 합니다.**
4. **컨벤션을 잘 지킵니다.**
5. **프로젝트 관련 논의 내용은 즉석으로 오프라인으로 이루어지더라도 반드시 “문서화” 합니다.**
6. **매일 스크럼 시간(오전 10시)에 칸반보드를 최신화 합니다.**

# Branching strategy & Work Flow

## Work Flow 

1. Guthub 레포지토리 접속 
https://github.com/codeit-bootcamp-frontend/0-crypto-meter-technokings
    
2. 이슈 생성
![Frame 29](https://github.com/codeit-bootcamp-frontend/0-crypto-meter-technokings/assets/110705019/1fd26438-c83a-4687-b6a6-3d13a5bea41b)

3. 이슈 번호 확인 (브랜치명에 필요)
![Frame 30](https://github.com/codeit-bootcamp-frontend/0-crypto-meter-technokings/assets/110705019/5a194968-fabe-4cdc-95db-ff32d75ee69e)
    
4. 브랜치 생성후 작업
    1. 내가 작업할 브랜치 새로 분기 
        작업 내용에 따라 main에서 분기할 수도, (main bug hotfix) dev에서 분기할 수도(새 기능, dev 브랜치 버그픽스, 리팩토링 등) 있습니다.
        `git branch refactor/delete_irrelevants/#3` 
        `git checkout(or switch) refactor/delete_irrelevants/#3`
        OR        
        `git checkout -b refactor/delete_irrelevants/#3`        
        OR        
        `git switch -c refactor/delete_irrelevants/#3`
        
    2. 작업 완료 후 push        
        `git push origin refactor/delete_irrelevants/#3`
        
5. PR날리기    
    작업한 브랜치 → dev 또는 main 브랜치

## 브랜칭 전략과 컨벤션

1. `main` 브랜치: 프로덕션 브랜치(여기에 push하면 netlify의 CI/CD가 실행됨)
2. `dev`브랜치: **버그 픽스가 아닌** 모든 작업(꼭 새로운 기능이 아니라도 리팩토링, dev 브랜치 버그 픽스 등
3. `hotfix`브랜치: **버그 픽스** 브랜치, 현재 main브랜치에 있는 버그들을 바로 고치고 merge하는 hotfix 브랜치 역할

이렇게 3개의 브랜치로 운영하면 좋을 것 같습니다. 

현업처럼 release브랜치까지 나눠서 관리하기엔 규모가 작고 인원도 작아 오히려 유지보수하는데 어려울 것 같아서 과감하게 조금 더 가벼운 브랜치 전략으로 선택해봤습니다. (넵넵)

### Work Branch Naming Rules

1. `<category>/<description>/<issue-ref>` 순으로 이름을 짓기로 합니다.
    1. category: `feature`, `bug`, `refactor`로 구분
    2. description: 간략한 설명(너무 상세할 필요 X), ***kebab-case***로 작성합니다.
    3. issue-ref: 이슈번호
2. 예시1) `refactor/remove-unused-variables/#1`
    
    <aside>
    ✅ 리팩토링 작업 중 불필요한 변수를 제거하는 작업을 진행한 브랜치이고, 대응하는 이슈번호는 1번입니다.
    
    </aside>
    
    예시2)`bug/register-form-not-working/#3`
    
    <aside>
    ✅ 회원가입 폼 관련 버그(dev브랜치에서 발견된 버그)를 고치는 작업을 진행한 브랜치이고, 대응하는 이슈번호는 3번입니다.
    
    </aside>
    
    예시3)`feature/hover-text/#4`
    
    <aside>
    ✅ 호버 텍스트 기능을 구현하기 위한 작업을 진행한 브랜치이고, 대응하는 이슈 번호는 4번입니다.
    
    </aside>
    

### Merging Rules

1. **새로운 기능을 개발하는 경우 (개인 작업 브랜치 → dev로 머지)**
    1. 깃허브에서 관련 내용의 이슈를 생성합니다.
    2. `dev` 브랜치에서 `feature/hover-text/#4` 와 같은 이름의 새 브랜치를 만듭니다.
    3. 새 브랜치에서 작업 후, 리모트에 push합니다.
    4. `dev` 브랜치로 merge하는 PR을 생성합니다.
    5. 코드리뷰와 머지가 완료되면 이슈를 close하고 작업한 브랜치를 삭제합니다.
2. **main브랜치에서 발견한 버그를 고치는 경우 (공용 hotfix 브랜치 → main으로 머지)**
    1. 깃허브에서 관련 내용의 이슈를 생성합니다.
    2. `hotfix` 브랜치로 이동한후, 새 브랜치를 만들 필요 없이 버그 수정 작업을 진행합니다.
    3. 작업이 완료되면 리모트로 push후, `main`으로 merge하는 PR을 생성합니다. 
    4. 코드리뷰와 머지가 완료되면 이슈를 close합니다.
3. **리팩토링 작업이 필요한 경우 (개인 작업 브랜치 → dev로 머지)**
    1. 깃허브에서 관련 내용의 이슈를 생성합니다. 
    2. `dev`브랜치에서 `refactor/remove-unused-variables/#5`와 같은 이름의 새 브랜치를 만듭니다.
    3. 새 브랜치에서 작업 후, 리모트에 push합니다. 
    4. `dev` 브랜치로 merge하는 PR을 생성합니다. 
    5. 코드리뷰와 머지가 완료되면 이슈를 close하고 작업한 브랜치를 삭제합니다. 
4. **dev 브랜치에서 발견한 버그를 고치는 경우 (개인 작업 브랜치 → dev로 머지)**
    1. 깃허브에서 관련 내용의 이슈를 생성합니다. 
    2. `dev`브랜치에서 `bug/register-form-not-working/#7`와 같은 이름의 새 브랜치를 만듭니다.
    3. 새 브랜치에서 작업 후, 리모트에 push합니다. 
    4. `dev` 브랜치로 merge하는 PR을 생성합니다. 
    5. 코드리뷰와 머지가 완료되면 이슈를 close하고 작업한 브랜치를 삭제합니다. 
5. **dev에서 의미 있는 기능 묶음들이 정상적으로 동작할 때(새 버전 릴리즈) (dev → main 으로 머지)**
    1. 깃허브에서 관련 내용의 이슈를 생성합니다. (또는 release 생성)
    2. dev 브랜치에서 main 브랜치로 merge하는 PR을 생성합니다.
    3. 리뷰가 완료되면 merge합니다. (dev → main)
    4. hotfix 브랜치 최신화를 위해 main → hotfix merge도 해줍니다.

<aside>
🚨 **Merging Rules 주의** 
`main`으로 머지하는 경우는 hotfix, 새 버전 출시 말고는 없습니다.

</aside>

### PR Rules

리뷰어가 코드리뷰가 끝나면 Approve 후 마지막에 리뷰한 리뷰어가 Merge하도록 합니다.

리뷰어가 바로 Approve하지 않고 변경사항을 Request하는 경우 해당 PR을 올린 Assignee가 코드를 수정 후 리뷰를 재요청하도록 합니다.


# Convention & Rules

## 네이밍 컨벤션 

### 변수

#### case

- 일반변수: `camelCase`
- 상수: `SCREAM_SNAKE_CASE`

#### convention

- 명사로 작성한다.
- 예외) boolean 변수는 is~ has~ includes~ 등의 현재형 동사로 시작한다.

### 함수

#### case

- `camelCase`

#### convention

- 현재형 동사 + 명사로 작성한다.
- 핸들러함수: `handle~`로 시작한다.

### 컴포넌트

#### case

- `PascalCase`

#### convention

- 두 단어 이상의 조합으로 작성한다.
    
    ```jsx
    LoginPage.tsx
    HomeButton.tsx
    ```
    
- Styled Component: `S~`로 시작한다.
    
    ```jsx
    export const Sdiv = styled.`
    ...
    margin-top: ${({mgt}) => mgt ?? '0'};
    ${({ct}) => css`display: flex; justify-content: center, align-items: center`};
    ....
    `
    ```

### 파일

#### case

- 컴포넌트: `PascalCase.jsx`
- 일반 파일 : 전부 소문자로 작성한다. 단어와 단어 사이는 dot으로 구분한다.
    
    ```jsx
    axios.instance.js
    ```

### 폴더

#### case

- 컴포넌트, 페이지 폴더: `PascalCase`
- 일반 폴더: 소문자, 복수형, `kebab-case` (예: components, pages, hooks, …)