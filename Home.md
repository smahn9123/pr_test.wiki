# 블로그 프로젝트 개발 가이드

## 목차
1. [코드 컨벤션](#1-코드-컨벤션)
2. [커밋 컨벤션](#2-커밋-컨벤션)
3. [PR 가이드라인](#3-pr-가이드라인)

## 1. 코드 컨벤션

### Django 백엔드 코드 컨벤션

#### 네이밍
- 클래스명: `PascalCase` 사용
  ```python
  class UserProfile:
      pass
  ```
- 함수/변수명: `snake_case` 사용
  ```python
  def get_user_posts():
      user_name = "john_doe"
      return user_name
  ```
- 상수: 대문자와 언더스코어 사용
  ```python
  MAX_LOGIN_ATTEMPTS = 3
  ```

#### 들여쓰기
- 4칸 스페이스 사용
- 탭 문자 사용 금지
- 최대 줄 길이: 79자

#### 모델
```python
class Post(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    created_at = models.DateTimeField(auto_now_add=True)
    
    class Meta:
        ordering = ['-created_at']
    
    def __str__(self):
        return self.title
```

### React 프론트엔드 코드 컨벤션

#### 네이밍
- 컴포넌트: `PascalCase` 사용
  ```jsx
  function BlogPost() {
    return <div>...</div>
  }
  ```
- 변수/함수: `camelCase` 사용
  ```jsx
  const getUserPosts = () => {
    const userName = 'johnDoe';
    return userName;
  }
  ```

#### 컴포넌트 구조
```jsx
// BlogPost.jsx
import React from 'react';
import PropTypes from 'prop-types';

const BlogPost = ({ title, content }) => {
  return (
    <article>
      <h1>{title}</h1>
      <p>{content}</p>
    </article>
  );
};

BlogPost.propTypes = {
  title: PropTypes.string.isRequired,
  content: PropTypes.string.isRequired,
};

export default BlogPost;
```

### API 네이밍 컨벤션

- RESTful API 엔드포인트 구조
  ```
  GET    /api/posts           # 게시글 목록 조회
  POST   /api/posts           # 게시글 생성
  GET    /api/posts/{id}      # 특정 게시글 조회
  PUT    /api/posts/{id}      # 게시글 전체 수정
  PATCH  /api/posts/{id}      # 게시글 부분 수정
  DELETE /api/posts/{id}      # 게시글 삭제
  ```

### 파일/폴더 구조

#### 백엔드 (Django)
```
backend/
├── config/
│   ├── settings/
│   │   ├── base.py
│   │   ├── local.py
│   │   └── production.py
│   ├── urls.py
│   └── wsgi.py
├── apps/
│   ├── posts/
│   │   ├── models.py
│   │   ├── serializers.py
│   │   ├── views.py
│   │   └── urls.py
│   └── users/
│       ├── models.py
│       ├── serializers.py
│       ├── views.py
│       └── urls.py
└── requirements/
    ├── base.txt
    ├── local.txt
    └── production.txt
```

#### 프론트엔드 (React)
```
frontend/
├── public/
├── src/
│   ├── components/
│   │   ├── common/
│   │   └── features/
│   ├── pages/
│   ├── hooks/
│   ├── utils/
│   ├── api/
│   ├── styles/
│   └── App.js
└── package.json
```

## 2. 커밋 컨벤션

### 브랜치 전략 (GitHub Flow)

1. `main`: 제품 배포 브랜치
2. 기능 브랜치: `feature/기능명`
3. 버그 수정: `fix/버그명`
4. 핫픽스: `hotfix/버그명`

브랜치 네이밍 예시:
```
feature/user-authentication
feature/post-crud
fix/login-error
hotfix/security-vulnerability
```

### 커밋 메시지 형식

```
<type>(<scope>): <subject>

<body>

<footer>
```

#### 커밋 타입
- `feat`: 새로운 기능 추가
- `fix`: 버그 수정
- `docs`: 문서 수정
- `style`: 코드 포맷팅, 세미콜론 누락 등
- `refactor`: 코드 리팩토링
- `test`: 테스트 코드 추가/수정
- `chore`: 빌드 프로세스 또는 보조 도구 변경

커밋 메시지 예시:
```
feat(auth): 소셜 로그인 기능 추가

- Google OAuth2.0 인증 추가
- 프로필 정보 동기화 구현

Resolves: #123
```

### 이슈 연결
- 커밋 메시지에 `#이슈번호` 포함
- 키워드 사용: `Fixes`, `Resolves`, `Relates to`
- 예시: `Fixes #123`, `Resolves #456`

## 3. PR 가이드라인

### 기능 개발용 PR 템플릿
```markdown
## 📝 PR 타입
- [ ] 기능 추가
- [ ] 기능 수정
- [ ] 버그 수정
- [ ] 리팩토링
- [ ] 문서 수정

## 📌 변경 사항
- 변경된 기능 1
- 변경된 기능 2

## 💡 리뷰 포인트
- 중점적으로 봐야 할 부분
- 논의가 필요한 부분

## 📸 스크린샷
- UI 변경사항이 있는 경우 추가

## ✅ 테스트 체크리스트
- [ ] 테스트 1
- [ ] 테스트 2

## 🔗 관련 이슈
- #이슈번호
```

### 버그 수정용 PR 템플릿
```markdown
## 🐛 버그 내용
- 발생 상황
- 예상 동작
- 실제 동작

## 🔨 수정 사항
- 수정된 내용 설명
- 수정 방법 설명

## 🧪 테스트 시나리오
- [ ] 테스트 케이스 1
- [ ] 테스트 케이스 2

## 📸 스크린샷
- 수정 전/후 비교

## 🔗 관련 이슈
- #이슈번호
```

### PR 리뷰 가이드라인

1. 코드 리뷰 원칙
   - 코드의 일관성 확인
   - 비즈니스 로직의 정확성 검증
   - 성능 이슈 점검
   - 보안 취약점 검토

2. 리뷰어 체크리스트
   - [ ] 코드 컨벤션 준수 여부
   - [ ] 테스트 코드 존재 여부
   - [ ] 문서화 적절성
   - [ ] 에러 처리 적절성

3. PR 승인 기준
   - 최소 1명 이상의 리뷰어 승인 필요
   - 모든 CI 테스트 통과
   - 필수 체크리스트 항목 완료

### PR 크기 제한 가이드
- 파일 변경: 최대 10개 이하 권장
- 코드 라인: 300줄 이하 권장
- 커밋 개수: 3-5개 이하 권장
- 큰 변경사항의 경우 작은 단위로 분할하여 PR 생성