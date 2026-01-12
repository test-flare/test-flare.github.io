---
layout: default
title: Workshops
permalink: /workshops/
---

<link rel="stylesheet" href="/assets/css/workshop.css">
<header class="slideshow">
   <div class="slide fade">
      <img src="/assets/images/ICSE24_1.jpg" class="slide-img" alt="Workshop slide 1">
   </div>
   <div class="slide fade">
      <img src="/assets/images/ICSE24_14_RE0076.JPG" class="slide-img" alt="Workshop slide 2">
   </div>
   <div class="slide fade">
      <img src="/assets/images/ICSE24_3.jpg" class="slide-img" alt="Workshop slide 3">
   </div>
   <div class="workshop-section-main">
      <h1> Workshops</h1>
      <p>
         The International Flaky Test Workshops (FTW) bring together researchers and
         practitioners to explore the challenges and solutions related to flaky tests—test
         cases that pass or fail inconsistently without code changes. These workshops serve as
         a platform for sharing empirical findings, tools, and insights on improving
         reliability in software testing.
      </p>
   </div>
   <div class="dots">
      <span class="dot active"></span>
      <span class="dot"></span>
      <span class="dot"></span>
   </div>
</header>
<div class="container">
   <section class="workshop-section">
      <button class="scroll-btn left-btn">&#10094;</button>
      <button class="scroll-btn right-btn">&#10095;</button>
      <h3 class="section-title">Past and Upcoming Workshops</h3>
      <div class="workshop-cards">
         <div class="workshop-box upcoming">
            <h3>Flaky Tests Workshop (FTW) 2026</h3>
            <p class="desc">Forming part of the ICSE 2026 conference on software engineering.</p>
            <p class="date">May 2026</p>
            <a class="view-link" href="https://conf.researchr.org/home/icse-2026/ftw-2026">View Workshop →</a>
         </div>
         <div class="workshop-box">
            <h3>Flaky Tests Workshop (FTW) 2025</h3>
            <p class="desc">Part of the 47th International Conference on Software Engineering.</p>
            <p class="date">April 2025</p>
            <a class="view-link" href="https://conf.researchr.org/home/icse-2025/ftw-2025">View Workshop →</a>
         </div>
         <div class="workshop-box">
            <h3>Flaky Tests Workshop (FTW) 2024</h3>
            <p class="desc">Featured in the ICSE 2024 International Conference on Software Engineering.</p>
            <p class="date">April 2024</p>
            <a class="view-link" href="https://conf.researchr.org/home/icse-2024/ftw-2024">View Workshop →</a>
         </div>
      </div>
   </section>
   <section class="gallery">
      <div class="section-banner">Past Workshop Highlights</div>
      <div class="gallery-scroll-container"
         onmouseenter="stopAutoScroll()"
         onmouseleave="startAutoScroll()">
         <div class="gallery-scroll-track">
            <img src="/assets/images/ICSE24_14_RE0076.JPG" alt="Workshop highlight 1" />
            <img src="/assets/images/ICSE24_14_RE0075.JPG" alt="Workshop highlight 2" />
            <img src="/assets/images/ICSE24_1.jpg" alt="Workshop highlight 1" />
            <img src="/assets/images/ICSE24_14_RE0031.JPG" alt="Workshop highlight 2" />
            <img src="/assets/images/ICSE24_17.jpg" alt="Workshop highlight 3" />
            <img src="/assets/images/ICSE24_18.JPG" alt="Workshop highlight 4" />
         </div>
      </div>
   </section>
</div>

<script>
  document.addEventListener('DOMContentLoaded', () => {

    let slideIndex = 0;
    const slides = document.querySelectorAll('.slide');
    const dots = document.querySelectorAll('.dot');

    function updateDots() {
      dots.forEach((dot, index) => {
        dot.classList.toggle('active', index === slideIndex);
      });
    }

    function showNextSlide() {
      slides.forEach(slide => slide.classList.remove('active-slide'));

      slideIndex = (slideIndex + 1) % slides.length;
      slides[slideIndex].classList.add('active-slide');

      if (dots.length === slides.length) {
        updateDots();
      }
    }

    if (slides.length > 0) {
      slides[0].classList.add('active-slide');
      if (dots.length === slides.length) {
        updateDots();
      }
      setInterval(showNextSlide, 3500);
    }


    const container = document.querySelector('.workshop-cards');
    const leftBtn = document.querySelector('.left-btn');
    const rightBtn = document.querySelector('.right-btn');

    if (container && leftBtn && rightBtn) {
      leftBtn.addEventListener('click', () => {
        container.scrollBy({ left: -350, behavior: 'smooth' });
      });

      rightBtn.addEventListener('click', () => {
        container.scrollBy({ left: 350, behavior: 'smooth' });
      });
    }
    const galleryContainer = document.querySelector('.gallery-scroll-container');
    let scrollInterval;

    function startAutoScroll() {
      if (!galleryContainer) return;

      scrollInterval = setInterval(() => {
        galleryContainer.scrollLeft += 0.6;

        if (
          galleryContainer.scrollLeft + galleryContainer.clientWidth >=
          galleryContainer.scrollWidth
        ) {
          galleryContainer.scrollLeft = 0;
        }
      }, 20);
    }

    function stopAutoScroll() {
      if (scrollInterval) {
        clearInterval(scrollInterval);
      }
    }

    startAutoScroll();
    if (galleryContainer) {
      galleryContainer.addEventListener('mouseenter', stopAutoScroll);
      galleryContainer.addEventListener('mouseleave', startAutoScroll);
    }
  });
</script>
