---
layout: default
title: News
---

<div class="news-intro">
    <h1>News &amp; Updates</h1>
    <p>Recent achievements, research and activities.</p>
</div>

<hr class="intro-divider">

<div class="news-timeline">

    <!-- 2026 -->

    <div class="news-year-heading">2026</div>

    <div class="news-year">

        <div class="news-entry">
            <span class="news-date">11 DECEMBER</span>
            <h3>Alchemist Society Presidency</h3>
            <p>Elected President of the University of Glasgow Alchemist Society.</p>
        </div>

        <div class="news-entry">
            <span class="news-date">28 NOVEMBER</span>
            <h3>Scottish Conference in Optical Technologies</h3>
            <p>Began organising the Scottish Conference in Optical Technologies.</p>
        </div>

        <div class="news-entry">
            <span class="news-date">26 MAY</span>
            <h3>Research Internship</h3>
            <p>Started my internship at the Hedley Single Molecule Laboratory.</p>
        </div>

    </div>

    <hr>

    <!-- 2025 -->

    <div class="news-year-heading">2025</div>

    <div class="news-year">

        <div class="news-entry">
            <span class="news-date">15 DECEMBER</span>
            <h3>Example News Entry</h3>
            <p>A previous achievement or announcement.</p>
        </div>

    </div>

</div>

<style>

/* PAGE INTRODUCTION */

.news-intro {
    text-align: center;
    margin: 15px 0;
}

.news-intro h1 {
    color: #FFFFFF;
}

.news-intro p {
    color: #FFFFFF;
}

/* INTRODUCTION DIVIDER */

.intro-divider {
    border: none;
    border-top: 2px solid #FFFFFF;
    margin: 15px 0 25px;
}

/* TIMELINE */

.news-timeline {
    width: 100%;
    max-width: 470px;
    margin: 25px auto;
    text-align: left;
}

/* YEAR HEADING BOXES */

.news-year-heading {
    display: table;
    position: relative;
    left: 1px;
    transform: translateX(-50%);
    margin: 0;
    padding: 6px 22px;
    border: 2px solid #FF10F0;
    border-radius: 6px;
    background-color: #000000;
    color: #FF10F0;
    font-size: 1.3rem;
    font-weight: bold;
    text-align: center;
}

/* YEAR SECTIONS */

.news-year {
    border-left: 2px solid #FF10F0;
    padding: 10px 0 0 10px;
    margin-bottom: 25px;
}

/* NEWS ENTRIES */

.news-entry {
    margin-bottom: 20px;
}

/* DATES */

.news-date {
    display: block;
    color: #F5FF00;
    font-size: 13px;
    font-weight: bold;
    margin-bottom: 7px;
}

/* ENTRY TITLES */

.news-entry h3 {
    color: #FFFFFF;
    font-size: 1.1rem;
    margin: 0 0 7px;
    line-height: 1.4;
}

/* DESCRIPTIONS */

.news-entry p {
    color: #BBBBBB;
    font-size: 0.95rem;
    line-height: 1.6;
    margin: 0;
}

/* YEAR DIVIDERS */

.news-timeline hr {
    border: none;
    border-top: 1px solid #383838;
    margin: 25px 0;
}

/* MOBILE */

@media (max-width: 600px) {
    .news-timeline {
        max-width: 100%;
    }

    .news-entry h3 {
        font-size: 1rem;
    }
}

</style>
