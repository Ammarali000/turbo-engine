<!DOCTYPE html>
<html lang="ar" dir="rtl">

<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />

  <title>Ammar Portfolio</title>

  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>

  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@300;400;600;700;800&display=swap" rel="stylesheet">

  <style>
    *{
      margin:0;
      padding:0;
      box-sizing:border-box;
    }

    html{
      scroll-behavior:smooth;
    }

    body{
      font-family:'Cairo',sans-serif;
      background:#0b0b0b;
      color:white;
      overflow-x:hidden;
    }

    a{
      text-decoration:none;
    }

    /* NAVBAR */

    nav{
      width:100%;
      padding:20px 8%;
      display:flex;
      justify-content:space-between;
      align-items:center;
      position:sticky;
      top:0;
      backdrop-filter:blur(10px);
      background:rgba(0,0,0,0.5);
      z-index:1000;
      border-bottom:1px solid rgba(255,255,255,0.05);
    }

    .logo{
      font-size:28px;
      font-weight:800;
      color:#00d9ff;
    }

    .nav-links{
      display:flex;
      gap:25px;
    }

    .nav-links a{
      color:white;
      transition:.3s;
      font-weight:600;
    }

    .nav-links a:hover{
      color:#00d9ff;
    }

    /* HERO */

    .hero{
      min-height:90vh;
      display:flex;
      align-items:center;
      justify-content:center;
      text-align:center;
      padding:50px 20px;
    }

    .hero-content{
      max-width:800px;
    }

    .hero h1{
      font-size:65px;
      margin-bottom:20px;
      line-height:1.3;
    }

    .hero h1 span{
      color:#00d9ff;
    }

    .hero p{
      color:#bbb;
      line-height:2;
      font-size:18px;
      margin-bottom:30px;
    }

    .hero-buttons{
      display:flex;
      justify-content:center;
      gap:15px;
      flex-wrap:wrap;
    }

    .btn{
      padding:14px 28px;
      border-radius:14px;
      font-weight:700;
      transition:.3s;
      display:inline-block;
    }

    .primary-btn{
      background:#00d9ff;
      color:black;
    }

    .primary-btn:hover{
      transform:translateY(-3px);
    }

    .secondary-btn{
      border:1px solid #00d9ff;
      color:#00d9ff;
    }

    .secondary-btn:hover{
      background:#00d9ff;
      color:black;
    }

    /* SECTIONS */

    section{
      padding:90px 8%;
    }

    .section-title{
      text-align:center;
      font-size:42px;
      margin-bottom:50px;
      color:#00d9ff;
    }

    /* ABOUT */

    .about{
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(300px,1fr));
      gap:40px;
      align-items:center;
    }

    .about-box{
      background:#151515;
      padding:30px;
      border-radius:25px;
      line-height:2;
      color:#ccc;
      box-shadow:0 0 25px rgba(0,0,0,0.2);
    }

    /* SKILLS */

    .skills{
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
      gap:20px;
    }

    .skill{
      background:#151515;
      padding:25px;
      border-radius:20px;
      text-align:center;
      transition:.3s;
      border:1px solid transparent;
    }

    .skill:hover{
      transform:translateY(-5px);
      border-color:#00d9ff;
    }

    .skill h3{
      margin-bottom:10px;
      color:#00d9ff;
    }

    /* PROJECTS */

    .form{
      background:#151515;
      padding:25px;
      border-radius:25px;
      display:flex;
      flex-direction:column;
      gap:15px;
      margin-bottom:40px;
    }

    input,
    textarea{
      width:100%;
      border:none;
      outline:none;
      background:#222;
      color:white;
      padding:15px;
      border-radius:15px;
      font-family:'Cairo',sans-serif;
      font-size:16px;
    }

    textarea{
      min-height:130px;
      resize:none;
    }

    button{
      border:none;
      cursor:pointer;
      font-family:'Cairo',sans-serif;
    }

    .add-btn{
      background:#00d9ff;
      padding:15px;
      border-radius:15px;
      font-weight:700;
      font-size:16px;
      transition:.3s;
    }

    .add-btn:hover{
      transform:scale(1.01);
    }

    .projects{
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(280px,1fr));
      gap:25px;
    }

    .card{
      background:#151515;
      border-radius:25px;
      overflow:hidden;
      transition:.3s;
      box-shadow:0 0 20px rgba(0,0,0,0.2);
    }

    .card:hover{
      transform:translateY(-8px);
    }

    .card-image{
      height:180px;
      background:linear-gradient(45deg,#00d9ff,#0077ff);
    }

    .card-content{
      padding:20px;
    }

    .card h3{
      color:#00d9ff;
      margin-bottom:10px;
    }

    .card p{
      color:#ccc;
      line-height:1.8;
      margin-bottom:15px;
    }

    .delete-btn{
      width:100%;
      background:crimson;
      color:white;
      padding:12px;
      border-radius:12px;
      font-weight:700;
    }

    /* CONTACT */

    .contact-box{
      max-width:700px;
      margin:auto;
      background:#151515;
      padding:40px;
      border-radius:30px;
      text-align:center;
    }

    .contact-box p{
      color:#bbb;
      line-height:2;
      margin-bottom:25px;
    }

    .socials{
      display:flex;
      justify-content:center;
      gap:15px;
      flex-wrap:wrap;
    }

    .socials a{
      background:#222;
      color:white;
      padding:12px 20px;
      border-radius:14px;
      transition:.3s;
    }

    .socials a:hover{
      background:#00d9ff;
      color:black;
    }

    /* FOOTER */

    footer{
      text-align:center;
      padding:30px;
      color:#777;
      border-top:1px solid rgba(255,255,255,0.05);
    }

    /* RESPONSIVE */

    @media(max-width:768px){

      .hero h1{
        font-size:42px;
      }

      nav{
        flex-direction:column;
        gap:15px;
      }

      .nav-links{
        flex-wrap:wrap;
        justify-content:center;
      }

    }

  </style>
</head>

<body>

  <!-- NAVBAR -->

  <nav>

    <div class="logo">Ammar</div>

    <div class="nav-links">
      <a href="#home">الرئيسية</a>
      <a href="#about">من أنا</a>
      <a href="#skills">المهارات</a>
      <a href="#projects-section">الأعمال</a>
      <a href="#contact">تواصل</a>
    </div>

  </nav>

  <!-- HERO -->

  <section class="hero" id="home">

    <div class="hero-content">

      <h1>
        أهلاً، أنا <span>عمار</span><br>
        مطور واجهات ومواقع
      </h1>

      <p>
        أصمم وأطور مواقع حديثة وسريعة ومتجاوبة
        باستخدام HTML و CSS و JavaScript
        مع تجربة استخدام احترافية.
      </p>

      <div class="hero-buttons">

        <a href="#projects-section" class="btn primary-btn">
          مشاهدة الأعمال
        </a>

        <a href="#contact" class="btn secondary-btn">
          تواصل معي
        </a>

      </div>

    </div>

  </section>

  <!-- ABOUT -->

  <section id="about">

    <h2 class="section-title">من أنا</h2>

    <div class="about">

      <div class="about-box">
        مطور واجهات Front-End مهتم بتصميم مواقع
        احترافية وعصرية مع التركيز على الأداء
        والتصميم المتجاوب وتجربة المستخدم.
      </div>

      <div class="about-box">
        أعمل على بناء مواقع شخصية ومعارض أعمال
        وصفحات هبوط ومتاجر بسيطة باستخدام
        JavaScript وتقنيات الويب الحديثة.
      </div>

    </div>

  </section>

  <!-- SKILLS -->

  <section id="skills">

    <h2 class="section-title">المهارات</h2>

    <div class="skills">

      <div class="skill">
        <h3>HTML5</h3>
        <p>بناء هيكل صفحات حديث</p>
      </div>

      <div class="skill">
        <h3>CSS3</h3>
        <p>تصميم احترافي ومتجاوب</p>
      </div>

      <div class="skill">
        <h3>JavaScript</h3>
        <p>تفاعل وحركة ديناميكية</p>
      </div>

      <div class="skill">
        <h3>Responsive</h3>
        <p>متوافق مع كل الأجهزة</p>
      </div>

    </div>

  </section>

  <!-- PROJECTS -->

  <section id="projects-section">

    <h2 class="section-title">الأعمال</h2>

    <div class="form">

      <input
        type="text"
        id="title"
        placeholder="اسم المشروع">

      <textarea
        id="description"
        placeholder="وصف المشروع">
      </textarea>

      <button
        class="add-btn"
        onclick="addProject()">

        إضافة مشروع

      </button>

    </div>

    <div class="projects" id="projects"></div>

  </section>

  <!-- CONTACT -->

  <section id="contact">

    <h2 class="section-title">تواصل معي</h2>

    <div class="contact-box">

      <p>
        يمكن التواصل معي لتنفيذ مواقع
        أو تطوير واجهات احترافية.
      </p>

      <div class="socials">

        <a href="#">Instagram</a>

        <a href="#">GitHub</a>

        <a href="#">Telegram</a>

      </div>

    </div>

  </section>

  <!-- FOOTER -->

  <footer>

    © 2026 Ammar Portfolio — جميع الحقوق محفوظة

  </footer>

  <script>

    let projects =
      JSON.parse(localStorage.getItem("projects")) || [];

    function saveProjects(){

      localStorage.setItem(
        "projects",
        JSON.stringify(projects)
      );

    }

    function renderProjects(){

      const container =
        document.getElementById("projects");

      container.innerHTML = "";

      projects.forEach((project,index)=>{

        container.innerHTML += `

          <div class="card">

            <div class="card-image"></div>

            <div class="card-content">

              <h3>${project.title}</h3>

              <p>${project.description}</p>

              <button
                class="delete-btn"
                onclick="deleteProject(${index})">

                حذف المشروع

              </button>

            </div>

          </div>

        `;

      });

    }

    function addProject(){

      const title =
        document.getElementById("title").value.trim();

      const description =
        document.getElementById("description").value.trim();

      if(!title || !description){

        alert("املأ جميع الحقول");
        return;

      }

      projects.push({
        title,
        description
      });

      saveProjects();
      renderProjects();

      document.getElementById("title").value = "";
      document.getElementById("description").value = "";

    }

    function deleteProject(index){

      const confirmDelete =
        confirm("هل تريد حذف المشروع؟");

      if(confirmDelete){

        projects.splice(index,1);

        saveProjects();
        renderProjects();

      }

    }

    renderProjects();

  </script>

</body>
</html>
