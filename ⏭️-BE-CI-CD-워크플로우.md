## CI(Continuous Integration)

![image](https://github.com/user-attachments/assets/c1eb31b4-a66c-4932-bb04-72ad3118ac45)

- 특정브랜치로 PR를 보내면 작성해둔 스크립트를 기반으로 CI 과정을 진행한다.
- CI 서버로 코드를 내려받고 특정 브랜치로 Checkout을 진행한다.
- JDK, Gradle을 서버 버전에 맞춰 다운로드받는다.
- Gradle을 실행하기 위한 권한을 부여한다.
- secret에 저장된 yml 파일을 작성한다.
- clean build를 통해 코드를 빌드하고 테스트한다.
- CI 과정을 통해 실수로 테스트를 돌리지 않고 코드를 머지하는 휴먼 에러를 막을 수 있다. 
