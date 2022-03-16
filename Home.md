### Branch 분류
> main: 배포를 위한 버전 관리 branch. (unique)  
>   develop: 작업물을 합치기 위한 branch. 작업물을 테스트할 때 사용한다. (unique)  
>   feature-[작업 분류]: 단위 별 작업 branch. 개인 별로 작업할 때 사용한다.  

### 커밋 규칙
1. 가장 유명한 커밋 메시지 규칙 따르기 [참고 자료](https://jason-api.tistory.com/89)
>     - 영어로 사용하도록 할 것. → 회의 때 결정
>     - 명령어로 시작할 것.
>     - 무엇을, 왜 하였는지 위주의 정보로 문장을 만들 것.
>     - 문장 끝에 마침표(.)를 넣지 않을 것.
>     - 문장 메시지는 최대한 간결하게 50자 이내로 설정할 것.
    
2. 영문 커밋 메시지 따르기 [참고 자료](https://treasurebear.tistory.com/70)  
- 접두어  
>     - FEAT : 새로운 기능의 추가
>     - FIX: 버그 수정
>     - DOCS: 문서 수정
>     - STYLE: 스타일 관련 기능(코드 포맷팅, 세미콜론 누락, 코드 자체의 변경이 없는 경우)
>     - REFACTOR: 코드 리펙토링
>     - TEST: 테스트 코트, 리펙토링 테스트 코드 추가
>     - CHORE: 빌드 업무 수정, 패키지 매니저 수정(ex .gitignore 수정 같은 경우)

- 메시지 규칙
>     - FEAT: Add ~
>     - FIX: Fix ~
>     - DOCS: Update ~
>     - STYLE: Improve/Add ~
>     - REFACTOR: Refactor ~
>     - TEST: Add/Update ~
>     - CHORE: Update ~

3. 작업 전 Task 설정 
>     - git의 issues 탭에서 ‘new issue’ 버튼 클릭.
>     - ([작업 분류])[작업 요약] 의 형식으로 issue 생성.
>       ex. (feature-controller-setup) Implement User join API controller
>     - issue 내용은 할당 받은 작업 내용을 설명하도록 한다.
