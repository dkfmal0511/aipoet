# 인공지능 시인 (AI Poet)

OpenAI GPT-4o-mini를 활용한 한국어 시 생성 웹 애플리케이션입니다.

## 📝 프로젝트 소개

사용자가 입력한 주제를 바탕으로 AI가 아름다운 한국어 시를 자동으로 생성해주는 Streamlit 기반 웹 애플리케이션입니다.

## ✨ 주요 기능

- **주제 기반 시 생성**: 원하는 주제를 입력하면 AI가 해당 주제로 시를 작성합니다
- **간편한 UI**: Streamlit을 활용한 직관적이고 사용하기 쉬운 인터페이스
- **API 키 관리**: 사이드바에서 안전하게 OpenAI API 키를 입력할 수 있습니다
- **실시간 피드백**: 시 생성 과정과 오류 메시지를 실시간으로 확인할 수 있습니다

## 🛠️ 기술 스택

- **Python 3.x**
- **Streamlit**: 웹 애플리케이션 프레임워크
- **LangChain**: LLM 애플리케이션 개발 프레임워크
- **OpenAI GPT-4o-mini**: 시 생성을 위한 언어 모델

## 📦 설치 방법

### 1. 저장소 클론

```bash
git clone <repository-url>
cd <project-directory>
```

### 2. 가상환경 생성 (권장)

```bash
python -m venv venv
source venv/bin/activate  # Linux/Mac
# 또는
venv\Scripts\activate  # Windows
```

### 3. 필요한 패키지 설치

```bash
pip install -r requirements.txt
```

## 🚀 실행 방법

### 1. 애플리케이션 실행

```bash
streamlit run app.py
```

### 2. 웹 브라우저에서 접속

실행 후 자동으로 브라우저가 열리거나, 터미널에 표시된 URL(보통 `http://localhost:8501`)로 접속합니다.

### 3. API 키 설정

- 사이드바에서 OpenAI API 키를 입력합니다
- API 키는 [OpenAI 플랫폼](https://platform.openai.com/api-keys)에서 발급받을 수 있습니다

### 4. 시 생성하기

1. 메인 화면에서 시의 주제를 입력합니다
2. "시 작성 요청하기" 버튼을 클릭합니다
3. AI가 생성한 시를 확인합니다

## 📋 주요 의존성

| 패키지 | 버전 | 용도 |
|--------|------|------|
| streamlit | - | 웹 애플리케이션 UI |
| langchain | 1.0.5 | LLM 체인 구성 |
| langchain-core | 1.0.4 | LangChain 핵심 기능 |
| langchain-openai | 1.0.2 | OpenAI 통합 |
| openai | 2.7.2 | OpenAI API 클라이언트 |
| pydantic | 2.12.4 | 데이터 검증 |

## 🔧 코드 구조

```
project/
│
├── app.py              # 메인 애플리케이션 파일
├── requirements.txt    # 프로젝트 의존성 목록
└── README.md          # 프로젝트 문서 (이 파일)
```

## 💡 사용 예시

**입력 주제**: "가을"

**생성된 시 예시**:
```
단풍잎이 흩날리는
가을 하늘 아래
...
```

## ⚠️ 주의사항

- OpenAI API 키가 필요합니다
- API 사용량에 따라 비용이 발생할 수 있습니다
- 인터넷 연결이 필요합니다
- API 키는 절대 공개 저장소에 업로드하지 마세요

## 🐛 문제 해결

### API 키 오류
- API 키가 올바른지 확인하세요
- API 키가 유효하고 사용 가능한 크레딧이 있는지 확인하세요

### 패키지 설치 오류
```bash
pip install --upgrade pip
pip install -r requirements.txt
```

### Streamlit 실행 오류
```bash
streamlit run app.py --server.port 8501
```

## 📄 라이선스

이 프로젝트는 교육 및 개인 사용 목적으로 제작되었습니다.

## 🤝 기여

버그 리포트, 기능 제안, Pull Request를 환영합니다!

## 📧 문의

프로젝트에 대한 문의사항이 있으시면 이슈를 생성해주세요.

---

**Made with ❤️ using Streamlit and OpenAI**