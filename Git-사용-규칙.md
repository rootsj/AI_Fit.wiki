# 커밋(commit) 단위  
커밋은 최종 목표를 달성하기 위한 이정표  
초보자가 가장 많이 하는 잘못된 습관 중 하나는 한꺼번에 모든 파일과 코드를 커밋하는 것  
작은 단계로 커밋하여 코드 개발 과정을 가시적으로 보여줘야 함  

ex) method, class 추가할 때마다 커밋. 실험이나 성능 튜닝을 할 때도 각 단계별로 커밋. 소스 코드 변경 내역이 없을 때는 커밋하지 않는다.

### commit -m "내용" 약식 사용 X
------
#### 제목
feat: 새로운 기능 / a new feature  
fix: 버그 수정 / a bug fix  
docs: 문서 수정 / changes to documentation  
style: 코드 포맷 변경, 세미 콜론 누락, 코드 수정이 없는 경우  
&nbsp;&nbsp; formatting, missing semi colons, etc; no code change  

refactor: 프로덕션 코드 리팩터링  
&nbsp;&nbsp; refactoring production code  

test: 테스트 추가, 테스트 리팩터링 (프로덕션 코드 변경 없음)   
&nbsp;&nbsp; adding tests, refactoring test; no production code change  

chore: 빌드 테스크 업데이트, 패키지 매니저 설정할 경우 (프로덕션 코드 변경 없음)  
&nbsp;&nbsp; updating build tasks, package manager configs, etc; no production code change  


#### 본문 (선택)  
본문은 커밋의 상세 내용을 작성한다.   
제목과 본문 사이에 한 줄 비운다.  본문은 한 줄에 72자 이내로 작성한다.  
한 줄을 띄워 문단으로 나누거나 불렛을 사용해 내용을 구분한다.  

#### 꼬리말 (선택)    
꼬리말에는 이슈 트래커 ID를 추가한다.  
(Resolves: #123, Issue: #123)  
resolves 사용 시 master에 병합되면 issue close 됨  
issue는 유지 됨   

ex)  
-----
> feat: login face emotion recognition
>
>\- 얼굴 감정 인식 기능 추가  
>\- 로그인 기능  
>
>Resolves: #123  
>See also: #456, #789
-----

# Issue 작성 법
Reviewers : 봐야할 사람  

Assignees : 해당 작업의 담당자  

Labels: 해당 작업의 성격    
- bug, question 등
Milestone: 해당 작업이 속한 파트  
- main page, login method, face recognition 등 
Epics: 같은 issue들의 묶음
