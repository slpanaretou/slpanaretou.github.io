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

.home-photo {
    width: 100%;
    max-width: 350px;
    border-radius: 8px;
    margin-top: 20px;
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

* **Oct 2026 - Present:** President | University of Glasgow Alchemist Society
* **July 2026 - Present:** Organiser | Scottish Conference in Optical Technologies
* **May 2026 - Present:** Intern | Hedley Single Molecule Laboratory
* **Oct 2025 - Present:** AV Technician | Queen Margaret Union
* **Sep 2024 - Present:** Undergraduate Student of Chemical Physics | University of Glasgow
* **Nov 2023 - Present:** Conservationist | Mugdock Country Park

</div>

<div>
<img class="home-photo" src="{{ '/assets/laundryRoom.jpg' | relative_url }}" alt="Portrait of Simon">
</div>

</div>