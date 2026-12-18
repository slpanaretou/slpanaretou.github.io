---
layout: default
title: Home
---

<style>
.home-intro {
    display: grid;
    grid-template-columns: 1.5fr 0.8fr;
    gap: 45px;
    align-items: start;
}

.home-figure {
    margin: 20px 0;
    text-align: center;
}

.home-photo {
    width: 100%;
    max-width: 350px;
    border-radius: 8px;
    display: block;
    margin: 0 auto 10px;
}

.photo-caption {
    font-size: 0.85rem;
    color: #aaaaaa;
    font-style: italic;
}

@media (max-width: 650px) {
    .home-intro {
        grid-template-columns: 1fr;
    }

    .home-photo {
        max-width: 250px;
    }
}
</style>

# Hi Hello

This is my Personal Academic Website

<div class="home-intro" markdown="1">

<div markdown="1">

## About me

Born in Glasgow and raised in East Dunbartonshire, I began my undergraduate studies at the University of Glasgow in 2024, initially on the Mathematics and Physics programme. After a year of studying Mathematics, Physics, and Chemistry, I realised that all three were equally important to my interests. I therefore transferred to the Chemical Physics programme, allowing me to continue developing my understanding across all three disciplines, and dive deeper into science at the atomic and molecular scale.

## Current Ventures

* **Oct 2026 - Present:** President \| University of Glasgow Alchemist Society
* **July 2026 - Present:** Organiser \| Scottish Conference in Optical Technologies
* **Sep 2026 - Present:** Undergraduate Researcher \| Hedley Single Molecule Laboratory
* **Oct 2025 - Present:** AV Technician \| Queen Margaret Union
* **Sep 2024 - Present:** Undergraduate Student of Chemical Physics \| University of Glasgow
* **Nov 2023 - Present:** Conservationist \| Mugdock Country Park

</div>

<figure class="home-figure">
    <img class="home-photo" src="{{ '/assets/laundryRoom.jpg' | relative_url }}" alt="Portrait of Simon">
    <figcaption class="photo-caption">
        Photograph by @samlrolls
    </figcaption>
</figure>

</div>
