# 🔐 Streamlit Cloud Secrets 설정 가이드

## ⚠️ GEMINI_API_KEY 오류 해결 방법

Streamlit Cloud에서 `GEMINI_API_KEY가 설정되지 않았습니다` 오류가 발생하는 경우, 다음 단계를 따라주세요.

## 📋 설정 단계

### 1. Streamlit Cloud 대시보드 접속
1. [Streamlit Cloud](https://share.streamlit.io/) 접속
2. GitHub 계정으로 로그인
3. 배포된 앱 선택

### 2. Secrets 설정
1. 앱 페이지에서 **"⋮" (세 점 메뉴)** 클릭
2. **"Settings"** 또는 **"Manage app"** 선택
3. 왼쪽 메뉴에서 **"Secrets"** 탭 클릭

### 3. Secrets 입력
**Secrets** 텍스트 영역에 다음 형식으로 입력:

```toml
GEMINI_API_KEY = "AIzaSyDWv9zvW1-mSOxxa2JMVlw_SPqpae8B1LQ"
```

**⚠️ 중요 사항:**
- **따옴표 필수**: API 키는 반드시 따옴표(`"`)로 감싸야 합니다
- **등호 주변 공백**: `=` 앞뒤로 공백이 있어야 합니다
- **TOML 형식**: Streamlit Cloud는 TOML 형식을 사용합니다

### 4. 저장 및 재시작
1. **"Save"** 버튼 클릭
2. 앱이 자동으로 재시작됩니다
3. 몇 초 후 페이지를 새로고침하여 확인

## ✅ 올바른 형식 예시

### ✅ 올바른 형식
```toml
GEMINI_API_KEY = "AIzaSyDWv9zvW1-mSOxxa2JMVlw_SPqpae8B1LQ"
```

### ❌ 잘못된 형식들
```toml
# 따옴표 없음
GEMINI_API_KEY = AIzaSyDWv9zvW1-mSOxxa2JMVlw_SPqpae8B1LQ

# 등호 주변 공백 없음
GEMINI_API_KEY="AIzaSyDWv9zvW1-mSOxxa2JMVlw_SPqpae8B1LQ"

# 작은따옴표 (TOML에서는 큰따옴표 권장)
GEMINI_API_KEY = 'AIzaSyDWv9zvW1-mSOxxa2JMVlw_SPqpae8B1LQ'

# 주석 처리됨
# GEMINI_API_KEY = "AIzaSyDWv9zvW1-mSOxxa2JMVlw_SPqpae8B1LQ"
```

## 🔍 문제 해결

### 문제 1: 여전히 오류가 발생하는 경우
1. **Secrets 저장 확인**: "Save" 버튼을 클릭했는지 확인
2. **앱 재시작 확인**: 저장 후 앱이 재시작되었는지 확인 (로그 확인)
3. **API 키 유효성 확인**: API 키가 올바른지 확인
   - [Google AI Studio](https://aistudio.google.com/app/apikey)에서 확인

### 문제 2: Secrets가 저장되지 않는 경우
1. **TOML 형식 확인**: 위의 올바른 형식 예시를 참고
2. **브라우저 새로고침**: 페이지를 새로고침하고 다시 시도
3. **권한 확인**: Streamlit Cloud 계정 권한 확인

### 문제 3: 로컬에서는 작동하지만 Cloud에서 안 되는 경우
- **로컬**: `.streamlit/secrets.toml` 파일 사용
- **Cloud**: Streamlit Cloud 대시보드의 Secrets 설정 사용
- 두 설정은 **별도**로 관리됩니다

## 📝 추가 Secrets (선택사항)

GitHub 연동 기능을 사용하는 경우, 다음 Secrets도 추가하세요:

```toml
GEMINI_API_KEY = "your_gemini_api_key"
GITHUB_TOKEN = "your_github_token"
REPO_NAME = "Jayz-gith/streamlit-test"
```

## 🔗 유용한 링크

- [Streamlit Cloud Secrets 문서](https://docs.streamlit.io/streamlit-community-cloud/deploy-your-app/secrets-management)
- [Google AI Studio (API 키 발급)](https://aistudio.google.com/app/apikey)
- [TOML 형식 가이드](https://toml.io/)

## ✅ 체크리스트

설정 완료 후 확인:
- [ ] Secrets에 `GEMINI_API_KEY`가 올바른 형식으로 입력됨
- [ ] "Save" 버튼을 클릭하여 저장함
- [ ] 앱이 자동으로 재시작됨
- [ ] 페이지 새로고침 후 오류가 사라짐
- [ ] 앱이 정상적으로 작동함

