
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