### 1. 🐱 Commit Convention

| _Commit Type_ |                                                      _Description_                                                      |
| :-----------: | :---------------------------------------------------------------------------------------------------------------------: |
|   **feat**    |                                            새로운 기능 추가 (a new feature)                                             |
|    **fix**    |                                                  버그 수정 (a bug fix)                                                  |
|   **docs**    |                                          문서 수정 (changes to documentation)                                           |
|   **style**   |     코드 포맷팅, 세미콜론 누락, 코드 변경이 없는 경우 <br />(formatting, missing semi colons, etc; no code change)      |
| **refactor**  |                                       코드 리펙토링 (refactoring production code)                                       |
|   **test**    |        테스트 코드, 리펙토링 테스트 코드 추가 <br />(adding tests, refactoring test; no production code change)         |
|   **chore**   | 빌드 업무 수정, 패키지 매니저 수정<br />(updating build tasks, package manager configs, etc; no production code change) |

### 2. 🐶 `Example` Commit Convention

- 예시 ► **[#이슈번호] 커밋타입 : 커밋메시지**)  
  `[#28] feat : TargetButton 추가`

<!--
- 저희는 협업 툴로 **Jira** 를 사용합니다.  
   Jira의 규칙에 맞춰 맨 앞에는 _티켓명_ 을 써줍니다.
- 예시 ► **[티켓명] 커밋타입 : 커밋메시지**)  
  `[FE-1] feat : 메인 페이지 레아아웃 완성`
-->