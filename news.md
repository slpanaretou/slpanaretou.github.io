---
layout: default
title: News
---

<style>

/* ========================================
   MAIN TIMELINE
   ======================================== */

.news-timeline {
  --news-pink: #FF00FF;
  position: relative;
  padding-left: 2rem;
}

/* One continuous vertical line */
.news-timeline::before {
  content: "";
  position: absolute;
  left: 4px;
  top: 0;
  bottom: 0;
  width: 2px;
  background: var(--news-pink);
}


/* ========================================
   YEAR HEADINGS
   ======================================== */

.news-year {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;

  width: 320px;
  max-width: 75vw;

  margin: 2.5rem 0 1.5rem -2rem;

  position: relative;
  left: 4px;
  transform: translateX(-50%);

  z-index: 2;
}

/* Box around the year */
.year-label {
  color: var(--news-pink);
  font-size: 1.4rem;
  font-weight: bold;
  white-space: nowrap;

  border: 1px solid var(--news-pink);
  border-radius: 5px;
  padding: 4px 12px;

  background: #000000;
  position: relative;
  z-index: 3;
}

/* Equal horizontal lines on both sides */
.news-year::before,
.news-year::after {
  content: "";
  flex: 1;
  height: 1px;
  background: var(--news-pink);
}


/* ========================================
   NEWS ENTRIES
   ======================================== */

.news-entry {
  position: relative;
  margin-bottom: 2rem;
  padding-left: 0;
  border: none !important;
}

/* Dots on the vertical timeline */
.news-entry::before {
  content: "";
  position: absolute;
  left: -2rem;
  top: 0.35rem;
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: var(--news-pink);
}

/* Pink dates */
.news-date {
  color: var(--news-pink);
  font-weight: 600;
  margin-bottom: 0.35rem;
}


/* ========================================
   IMAGES
   ======================================== */

.news-entry img {
  max-width: 100%;
  height: auto;
  border-radius: 4px;
}

</style>


<!-- ========================================
     NEWS TIMELINE CONTENT
     ======================================== -->

<div class="news-timeline" markdown="1">


<!-- ========================================
     2026
     ======================================== -->

<div class="news-year">
  <span class="year-label">2026</span>
</div>


<!-- Alchemist Society Presidency -->

<div class="news-entry" markdown="1">

<div class="news-date">11 DECEMBER</div>

### Alchemist Society Presidency

Elected President of the University of Glasgow Alchemist Society.

</div>


<!-- Scottish Conference in Optical Technologies -->

<div class="news-entry" markdown="1">

<div class="news-date">28 NOVEMBER</div>

### Scottish Conference in Optical Technologies

Began organising the Scottish Conference in Optical Technologies.

![Conference photograph]({{ '/assets/laundryRoom.jpg' | relative_url }})

*Photograph caption goes here.*

</div>


<!-- Research Internship -->

<div class="news-entry" markdown="1">

<div class="news-date">26 MAY</div>

### Research Internship

Started my internship at the Hedley Single Molecule Laboratory.

</div>


<!-- ========================================
     2025
     EXAMPLE ENTRIES
     ======================================== -->

<div class="news-year">
  <span class="year-label">2025</span>
</div>


<!-- Example entry -->

<div class="news-entry" markdown="1">

<div class="news-date">15 DECEMBER</div>

### Example News Entry

Replace this with a previous achievement, announcement or event.

</div>


<!-- Another example entry -->

<div class="news-entry" markdown="1">

<div class="news-date">10 SEPTEMBER</div>

### Another Example

Add another news entry here.

</div>


</div>