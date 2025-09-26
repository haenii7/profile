  <!doctype html>
<html lang="ko">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>My Sweet Portfolio</title>

<!-- 폰트: 영어 필기체 (제목) + 산세리프 본문 -->
<link href="https://fonts.googleapis.com/css2?family=Great+Vibes&family=Inter:wght@300;400;600&display=swap" rel="stylesheet">

<style>
:root{
  --bg:#fffafc;
  --pink:#ff6fa3;
  --mint:#8ff0d6;
  --accent:#ffdce6;
  --text:#3a3a3a;
  --muted:#8b8b8b;
  --card:#ffffff;
  --radius:16px;
  --glass: rgba(255,255,255,0.6);
}

/* 기본 리셋 */
*{box-sizing:border-box}
html,body{height:100%}
body{
  margin:0;
  font-family: "Inter", system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
  background:
    radial-gradient(800px 400px at 10% 10%, rgba(255,111,147,0.06), transparent 10%),
    radial-gradient(700px 350px at 90% 90%, rgba(143,240,214,0.04), transparent 10%),
    var(--bg);
  color:var(--text);
  -webkit-font-smoothing:antialiased;
  -moz-osx-font-smoothing:grayscale;
  padding:24px;
}

/* 레이아웃 */
.container{
  max-width:1080px;
  margin:0 auto;
}

/* 헤더 */
.header{
  display:flex;
  gap:16px;
  align-items:center;
  justify-content:space-between;
  margin-bottom:20px;
}
.brand{
  display:flex;
  gap:12px;
  align-items:center;
}
.logo{
  width:64px;
  height:64px;
  border-radius:14px;
  background: linear-gradient(135deg,var(--pink),var(--mint));
  display:grid;
  place-items:center;
  box-shadow: 0 6px 20px rgba(0,0,0,0.08);
}
.logo svg{filter:drop-shadow(0 6px 12px rgba(255,111,147,0.15));}
.title{
  font-family: "Great Vibes", cursive;
  font-size:28px;
  color:#ffffff;
  padding:6px 10px;
  background:linear-gradient(90deg,#fff0f3, rgba(255,255,255,0.02));
  border-radius:8px;
  transform: translateY(2px);
  letter-spacing:0.5px;
  color:var(--text);
}

/* 내비 */
.nav{
  display:flex;
  gap:8px;
}
.nav a{
  text-decoration:none;
  color:var(--text);
  padding:8px 12px;
  border-radius:10px;
  font-weight:600;
  background:transparent;
}
.nav a:hover{ background:var(--accent); transform:translateY(-2px); transition:0.18s; }

/* 히어로 */
.hero{
  display:grid;
  grid-template-columns: 1fr 340px;
  gap:22px;
  align-items:center;
  margin-bottom:28px;
}
.hero-card{
  background: linear-gradient(180deg, rgba(255,255,255,0.8), rgba(255,255,255,0.6));
  padding:22px;
  border-radius:var(--radius);
  box-shadow: 0 10px 30px rgba(0,0,0,0.06);
}
.hero h1{
  font-family:"Great Vibes", cursive;
  font-size:44px;
  margin:0 0 8px 0;
  color:var(--pink);
}
.hero p{ margin:0 0 14px 0; color:var(--muted); }

/* 케이크 일러스트 (오른쪽) */
.profile{
  display:flex;
  align-items:center;
  justify-content:center;
  padding:18px;
  border-radius:14px;
  background:linear-gradient(135deg, rgba(255,255,255,0.7), rgba(255,255,255,0.45));
  box-shadow: 0 8px 30px rgba(0,0,0,0.05);
}

/* 섹션 공통 */
.section{
  margin-bottom:28px;
}
.section h2{
  margin:0 0 12px 0;
  display:flex;
  align-items:center;
  gap:12px;
  font-size:20px;
}
.section .subtitle{ color:var(--muted); font-size:13px; margin-bottom:12px; }

/* 갤러리 */
.gallery-grid{
  display:grid;
  grid-template-columns: repeat(auto-fit, minmax(160px,1fr));
  gap:14px;
}
.card{
  background:var(--card);
  border-radius:12px;
  overflow:hidden;
  padding:10px;
  box-shadow:0 8px 18px rgba(0,0,0,0.04);
  transition: transform .18s;
}
.card:hover{ transform: translateY(-6px); }
.card img{ width:100%; height:160px; object-fit:cover; border-radius:8px; display:block; }

/* 블로그 */
.blog-list{ display:flex; flex-direction:column; gap:10px; }
.blog-item{
  padding:12px;
  border-radius:12px;
  background: linear-gradient(180deg, rgba(255,255,255,0.9), rgba(255,255,255,0.7));
  border:1px solid rgba(0,0,0,0.03);
}
.blog-item h3{ margin:0 0 6px 0; font-size:16px; }
.blog-item p{ margin:0; color:var(--muted); }

/* 유튜브 썸네일 행 */
.youtube-row{
  display:flex;
  gap:12px;
  overflow:auto;
  padding-bottom:6px;
}
.youtube-card{
  min-width:320px;
  border-radius:12px;
  overflow:hidden;
  background:var(--card);
  box-shadow:0 6px 18px rgba(0,0,0,0.05);
}
.youtube-card iframe{ width:100%; height:190px; display:block; border:0; }

/* 연락처 */
.contact{
  display:flex;
  gap:12px;
  flex-wrap:wrap;
  align-items:center;
}
.social a{
  display:inline-flex;
  align-items:center;
  gap:8px;
  padding:8px 12px;
  border-radius:10px;
  text-decoration:none;
  color:var(--text);
  background:linear-gradient(90deg, rgba(255,255,255,0.8), rgba(255,255,255,0.6));
  box-shadow: 0 6px 16px rgba(0,0,0,0.05);
}
.small{ font-size:12px; color:var(--muted) }

/* 라이트박스 모달 */
.modal{
  position:fixed;
  inset:0;
  display:none;
  align-items:center;
  justify-content:center;
  background:rgba(0,0,0,0.6);
  z-index:1000;
}
.modal.active{ display:flex; }
.modal .content{
  max-width:90%;
  max-height:90%;
  border-radius:12px;
  overflow:auto;
  background:linear-gradient(180deg,#fff,#fff);
  padding:14px;
  box-shadow:0 20px 60px rgba(0,0,0,0.6);
}
.modal img{ display:block; max-width:100%; height:auto; border-radius:8px; }

/* 반응형 */
@media (max-width:880px){
  .hero{ grid-template-columns: 1fr; }
  .hero h1{ font-size:36px; }
  .nav{ display:none; }
}
</style>
</head>
<body>
<div class="container">

  <header class="header" role="banner">
    <div class="brand">
      <div class="logo" aria-hidden="true">
        <!-- 간단한 케이크/조각 아이콘 (SVG) -->
        <svg width="36" height="36" viewBox="0 0 64 64" fill="none" xmlns="http://www.w3.org/2000/svg">
          <rect x="6" y="30" width="52" height="18" rx="6" fill="white" />
          <path d="M10 30c6-8 20-8 22-8s16 0 22 8" fill="#ffdce6"/>
          <circle cx="32" cy="20" r="5" fill="#ff6fa3"/>
        </svg>
      </div>
      <div>
        <div class="title">Sweet Works</div>
        <div class="small">케이크처럼 달콤한 작품들을 모아둔 포트폴리오</div>
      </div>
    </div>

    <nav class="nav" role="navigation" aria-label="주요">
      <a href="#about">About</a>
      <a href="#gallery">Gallery</a>
      <a href="#youtube">YouTube</a>
      <a href="#blog">Blog</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <!-- HERO -->
  <section class="hero" aria-labelledby="hero-title">
    <div class="hero-card">
      <h1 id="hero-title">Hello — I'm Juhyeon</h1>
      <p>저는 작품을 사진으로 기록하고, 영상과 글로 이야기하는 크리에이터입니다. 이 페이지에 제 블로그 글, 유튜브 영상, 그리고 사진을 갤러리 형태로 전시합니다.</p>

      <div style="display:flex;gap:10px;flex-wrap:wrap;">
        <a href="#gallery" class="social" style="text-decoration:none">
          <div style="padding:10px;border-radius:10px;background:linear-gradient(90deg,var(--pink),var(--mint));color:white;font-weight:700">작품 보러가기</div>
        </a>
        <a href="#contact" class="social" style="text-decoration:none">
          <div style="padding:10px;border-radius:10px;background:linear-gradient(90deg,var(--accent),#fff);font-weight:600">연락하기</div>
        </a>
      </div>

      <div style="margin-top:14px;font-size:13px;color:var(--muted)">
        파일 사용 팁: 갤러리에 이미지를 추가하려면 아래 '이미지 업로드' 버튼을 사용하세요. (로컬에서 바로 미리보기 됩니다.)
      </div>

      <!-- 이미지 업로드(로컬 미리보기) -->
      <div style="margin-top:12px;">
        <input id="imageUploader" type="file" accept="image/*" multiple style="display:none" />
        <button id="uploadBtn" style="padding:10px 12px;border-radius:10px;border:0;background:var(--pink);color:white;font-weight:600">이미지 업로드</button>
      </div>
    </div>

    <div class="profile" aria-hidden="true">
      <!-- 큰 케이크 SVG (데코) -->
      <svg width="260" height="220" viewBox="0 0 260 220" xmlns="http://www.w3.org/2000/svg">
        <defs>
          <linearGradient id="g1" x1="0" x2="1">
            <stop offset="0" stop-color="#ffdce6"/>
            <stop offset="1" stop-color="#fff"/>
          </linearGradient>
        </defs>
        <rect x="8" y="80" width="244" height="94" rx="20" fill="url(#g1)" stroke="#ffb7d0" stroke-width="2"/>
        <path d="M30 80c18-26 70-26 100-26s82 0 100 26" fill="#fff0f5" stroke="#ff9bb9" stroke-width="2"/>
        <g transform="translate(90,28)">
          <circle cx="10" cy="10" r="10" fill="#ff6fa3"/>
          <circle cx="36" cy="6" r="8" fill="#ffd47f"/>
          <circle cx="58" cy="14" r="7" fill="#8ff0d6"/>
          <path d="M12 28c6-10 18-10 22-10s16 0 22 10" fill="#fff" opacity="0.7"/>
        </g>
      </svg>
    </div>
  </section>

  <!-- ABOUT -->
  <section id="about" class="section" aria-labelledby="about-title">
    <h2 id="about-title">About <span style="font-size:13px;color:var(--muted)">— 소개</span></h2>
    <div class="subtitle">간단한 자기소개와 작업 철학을 적어주세요.</div>
    <div style="display:flex;gap:14px;flex-wrap:wrap">
      <div style="flex:1; min-width:220px;">
        <div class="card" style="padding:18px;">
          <h3 style="margin-top:0">저는 무엇을 하나요?</h3>
          <p class="small">사진 촬영 · 편집 · 짧은 영상 제작 · 글쓰기. 작품을 '조각 케이크'처럼 잘라 보여주고 싶습니다.</p>
        </div>
      </div>
      <div style="width:320px;">
        <div class="card" style="padding:12px;">
          <h3 style="margin:0 0 8px 0">연락 & 다운로드</h3>
          <div class="small">이메일: <a href="mailto:you@example.com">you@example.com</a></div>
          <div style="margin-top:8px">
            <a href="#" download="resume.pdf" style="text-decoration:none">
              <div style="padding:8px;border-radius:8px;background:linear-gradient(90deg,var(--mint),#fff);font-weight:600;text-align:center">이력서 다운로드 (샘플)</div>
            </a>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- GALLERY -->
  <section id="gallery" class="section" aria-labelledby="gallery-title">
    <h2 id="gallery-title">Gallery <span class="small">— 작품 모음</span></h2>
    <div class="subtitle">사진을 클릭하면 크게 보입니다. (로컬 업로드 가능)</div>

    <div class="gallery-grid" id="galleryGrid">
      <!-- 기본 샘플 이미지들: (SVG/inline placeholder) -->
      <figure class="card">
        <img data-src="" alt="sample cake 1" src='data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="600" height="400"><rect width="100%" height="100%" fill="%23ffeef4"/><text x="50%" y="50%" dominant-baseline="middle" text-anchor="middle" font-size="28" fill="%23ff6fa3" font-family="Arial">Sample Cake 1</text></svg>' />
        <figcaption style="font-size:13px;color:var(--muted);margin-top:8px">작품 제목 or 설명</figcaption>
      </figure>

      <figure class="card">
        <img alt="sample cake 2" src='data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="600" height="400"><rect width="100%" height="100%" fill="%23eafff7"/><text x="50%" y="50%" dominant-baseline="middle" text-anchor="middle" font-size="28" fill="%238ff0d6" font-family="Arial">Sample Cake 2</text></svg>' />
        <figcaption style="font-size:13px;color:var(--muted);margin-top:8px">촬영 정보 · 카메라 · 간단 노트</figcaption>
      </figure>

      <figure class="card">
        <img alt="sample cake 3" src='data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="600" height="400"><rect width="100%" height="100%" fill="%23fff7e9"/><text x="50%" y="50%" dominant-baseline="middle" text-anchor="middle" font-size="28" fill="%23ffb77b" font-family="Arial">Sample Cake 3</text></svg>' />
        <figcaption style="font-size:13px;color:var(--muted);margin-top:8px">촬영 날짜 · 위치</figcaption>
      </figure>
    </div>
  </section>


<!-- YOUTUBE -->
<section id="youtube" class="section" aria-labelledby="yt-title">
  <h2 id="yt-title">YouTube <span class="small">— 영상 모음</span></h2>
  <div class="subtitle">원하시면 임베드로 바로 재생됩니다 — 아래 영상 ID를 바꿔서 사용하세요.</div>

  <div class="youtube-row" id="youtubeRow">
    <!-- 유튜브 카드: videoId를 바꿔 임베드 -->
    <div class="youtube-card">
      <iframe src="https://www.youtube.com/embed/FqmYc62HUec" 
              title="YouTube video 1" 
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" 
              allowfullscreen></iframe>
      <div style="padding:10px;">
        <strong>Sample Video 1</strong>
        <div class="small">설명 또는 촬영 노트</div>
      </div>
    </div>

    <div class="youtube-card">
      <iframe src="https://www.youtube.com/embed/UxYMjTLokIY" 
              title="YouTube video 2" 
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" 
              allowfullscreen></iframe>
      <div style="padding:10px;">
        <strong>Sample Video 2</strong>
        <div class="small">짧은 편집 영상</div>
      </div>
    </div>
  </div>

  <div style="margin-top:10px;font-size:13px;color:var(--muted)">
    유튜브 추가 방법: iframe src의 마지막 부분에 있는 video id(예: <code>FqmYc62HUec</code>)을 바꾸거나, 아래 콘솔/스크립트로 동적으로 추가하실 수 있습니다.
  </div>
</section>


  <!-- BLOG -->
  <section id="blog" class="section" aria-labelledby="blog-title">
    <h2 id="blog-title">Blog <span class="small">— 글 모음</span></h2>
    <div class="subtitle">짧은 작업 노트, 촬영 TIP, 과정 스케치 등을 여기에 올려보세요.</div>

    <div class="blog-list" id="blogList">
      <!-- 샘플 블로그 항목 (나중에 JS로 추가 가능) -->
      <article class="blog-item">
        <h3>촬영 노트: 조각 케이크 프로젝트</h3>
        <p>간단한 조명 세팅, 카메라 세팅과 후반 보정 팁(노출·컬러)을 정리했습니다. (예시)</p>
      </article>

      <article class="blog-item">
        <h3>편집 팁: 짧은 릴스 만들기</h3>
        <p>템포에 맞춘 컷 편집, 색보정의 시작점, 음악 선택 아이디어</p>
      </article>
    </div>
  </section>

  <!-- CONTACT -->
  <section id="contact" class="section" aria-labelledby="contact-title">
    <h2 id="contact-title">Contact <span class="small">— 연결하기</span></h2>
    <div class="subtitle">메일 또는 SNS로 연락 주세요.</div>

    <div class="contact">
      <div>
        <div style="font-weight:700">Email</div>
        <a href="mailto:you@example.com" class="small">you@example.com</a>
      </div>
      <div>
        <div style="font-weight:700">Social</div>
        <div style="display:flex;gap:8px;margin-top:6px">
          <a href="#" class="small">Instagram</a>
          <a href="#" class="small">YouTube</a>
          <a href="#" class="small">GitHub</a>
        </div>
      </div>
    </div>
  </section>

  <footer style="text-align:center;color:var(--muted);padding:18px 0;font-size:13px">
    © <span id="year"></span> Sweet Works · Made with ❤️
  </footer>
</div>

<!-- 라이트박스 모달 -->
<div id="modal" class="modal" aria-hidden="true" role="dialog">
  <div class="content" role="document">
    <button id="closeModal" style="float:right;padding:6px 10px;border-radius:8px;border:0;background:#fff;cursor:pointer">닫기 ✕</button>
    <div id="modalBody" style="padding-top:8px"></div>
  </div>
</div>

<script>
/* 초기 연도 표시 */
document.getElementById('year').textContent = new Date().getFullYear();

/* 라이트박스: 이미지 클릭 시 모달로 크게 보기 */
const galleryGrid = document.getElementById('galleryGrid');
const modal = document.getElementById('modal');
const modalBody = document.getElementById('modalBody');
const closeModal = document.getElementById('closeModal');

galleryGrid.addEventListener('click', (e) => {
  const img = e.target.closest('img');
  if(!img) return;
  const src = img.src;
  modalBody.innerHTML = '<img src="'+src+'" alt="Large view" />';
  modal.classList.add('active');
  modal.setAttribute('aria-hidden','false');
});
closeModal.addEventListener('click', () => {
  modal.classList.remove('active');
  modal.setAttribute('aria-hidden','true');
  modalBody.innerHTML = '';
});
modal.addEventListener('click', (e) => {
  if(e.target === modal) { closeModal.click(); }
});

/* 이미지 업로더: 로컬 파일을 갤러리에 추가 (미리보기) */
const uploadBtn = document.getElementById('uploadBtn');
const imageUploader = document.getElementById('imageUploader');

uploadBtn.addEventListener('click', ()=> imageUploader.click());

imageUploader.addEventListener('change', (evt) => {
  const files = Array.from(evt.target.files);
  files.forEach(file => {
    if(!file.type.startsWith('image/')) return;
    const reader = new FileReader();
    reader.onload = function(ev){
      const fig = document.createElement('figure');
      fig.className = 'card';
      fig.innerHTML = '<img src="'+ev.target.result+'" alt="'+(file.name || 'uploaded image')+'" /><figcaption style="font-size:13px;color:var(--muted);margin-top:8px">'+(file.name || 'Uploaded')+'</figcaption>';
      galleryGrid.prepend(fig);
    };
    reader.readAsDataURL(file);
  });
  // 선택 초기화
  evt.target.value = '';
});

/* 블로그 동적 추가 예시 함수 (사용자 필요시 호출) */
function addBlogPost(title, excerpt){
  const el = document.createElement('article');
  el.className = 'blog-item';
  el.innerHTML = '<h3>'+title+'</h3><p>'+excerpt+'</p>';
  document.getElementById('blogList').prepend(el);
}

/* 유튜브 동적 추가 예시 (videoId만 넣으면 됨) */
function addYouTube(videoId, title){
  const wrap = document.createElement('div');
  wrap.className = 'youtube-card';
  wrap.innerHTML = '<iframe src="https://www.youtube.com/embed/'+videoId+'" title="'+(title||'video')+'" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe><div style="padding:10px"><strong>'+ (title||'Untitled') +'</strong><div class="small">설명</div></div>';
  document.getElementById('youtubeRow').appendChild(wrap);
}

/* 사용 팁 (콘솔에 출력) */
console.log("포트폴리오 페이지 로드됨 — 이미지 업로드, 블로그/유튜브 동적 추가 함수를 사용하세요.\n예: addBlogPost('새 글','요약...'); addYouTube('영상ID','제목');");

</script>
