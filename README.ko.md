<a id="readme-top"></a>

<div align="center">

# 리드마스터 학부모 간담회 페이지

**부천 옥길동 본원에서 여는 리드마스터 영어도서관 학부모 간담회 안내 페이지입니다. 학년별 글쓰기 샘플 내려받기, 인쇄용 커리큘럼 가이드, 간담회 예약 폼을 담았습니다.**

![Static](https://img.shields.io/badge/stack-HTML%20%2F%20CSS%20%2F%20JS-blue)
![Netlify](https://img.shields.io/badge/deploy-Netlify-00C7B7?logo=netlify&logoColor=white)

[English](./README.md) · **한국어**

</div>

---

## 📄 구성

| 파일 | 역할 |
|---|---|
| `index.html` | 간담회 페이지: 읽기 개입 시스템, 학년군별 목표, Academy OS, 간담회 일정, 예약 폼 |
| `readmaster-curriculum-guide-A4.html` / `.pdf` | A4 인쇄용 커리큘럼 가이드 |
| `downloads/` | 초2~3부터 고3까지 학년별 글쓰기 샘플 (PDF 1개, DOCX 9개) |
| `assets/` | 히어로 배경 이미지와 로고 |
| `DESIGN.md` | 페이지의 색, 서체, 레이아웃 규칙 |
| `netlify.toml` | 저장소 루트를 보안 헤더와 함께 배포 |

## 📝 예약 폼

제출하면 입력 내용을 먼저 `localStorage`(`readmaster-reservations`)에 백업하고, `index.html` 안의 `GAS_ENDPOINT`에 적힌 Google Apps Script 웹앱으로 보냅니다.

> [!IMPORTANT]
> 다른 행사용으로 이 페이지를 배포한다면 `GAS_ENDPOINT`를 내 Apps Script 주소로 바꾸세요. 그대로 두면 예약이 원래 시트로 들어갑니다.

## 🚀 로컬 실행

```bash
git clone https://github.com/Reasonofmoon/readmaster-page.git
cd readmaster-page
python -m http.server 8080   # → http://localhost:8080
```

<div align="center">

<a href="#readme-top">⬆ 맨 위로</a>

</div>
