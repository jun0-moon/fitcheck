# FitCheck 리포트: 가상테크 / AI 서비스 개발자

**적합도: 보통**

## 요구 기술 매칭

| 기술 | 구분 | 매칭 | 근거 프로젝트 |
|---|---|---|---|
| Python | 필수 | 강함 | campus-chatbot, study-planner |
| REST API | 필수 | 강함 | study-planner |
| Git | 필수 | 강함 | study-planner |
| LLM API | 우대 | 강함 | campus-chatbot |
| 벡터 DB | 우대 | 부분 | campus-chatbot |
| Docker | 우대 | 없음 | - |

## 강점

- Python 기반 개발, REST API 설계 및 개발, Git 협업, LLM API 활용 경험을 보유하고 있습니다.

## 부족한 점

- 벡터 DB 구축 경험이 부분적(partial)이며, Docker 및 클라우드 배포 경험이 없습니다.

## 보완 제안

- numpy를 이용한 임베딩 검색 방식을 Pinecone이나 Chroma와 같은 벡터 DB로 마이그레이션해보세요.
- 개발한 애플리케이션을 Docker로 패키징하고 클라우드 플랫폼에 배포하는 실습을 진행해보세요.

## 근거 (포트폴리오 원문)

- Gemini API를 호출해 공지 내용을 요약하고 질문에 답하는 기능을 Python으로 구현했다.
- Python Flask로 REST API를 설계하고 개발했다.
- 팀원 3명과 GitHub에서 브랜치 전략을 정해 Pull Request 기반으로 협업했다.

## 검증 결과

- 통과: 모든 근거가 포트폴리오 원문에서 확인되었습니다.
