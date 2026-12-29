---
layout: default
title: TORRRTUGA
---

<style>
  @import url('https://fonts.googleapis.com/css2?family=Lora:wght@400;500;600;700&family=Source+Sans+3:wght@400;500;600;700&display=swap');

  /* All headings */
  h1, h2, h3, h4 {
  font-family: 'Lora', serif;
  color: #373644;
  line-height: 1.3;
  }

  /* Main website title */
  header h1 {
  font-family: 'Lora', serif;
  font-size: 42px;
  font-weight: 600;
  letter-spacing: 0.5px;
  color: white;
  }
  header .project-tagline {
  color: #F6F4F7 !important;
  font-family: 'Source Sans 3', sans-serif;
  font-size: 30px;
  font-weight: 400;
  letter-spacing: 0.3px;
  }
  /* Navigation buttons */
  .link-button,
  .dropdown-button {
    font-family: 'Source Sans 3', sans-serif;
    font-weight: 600;
  }

  :root {
  --background: #F6F4F7;
  --lavender: #9ca5b7;
  --sage: #d7c8cd;
  --rose: #EADCE3;
  --text: #373644;
  --accent: #77718F;
  }

  header {
  background-image:
    linear-gradient(
      rgba(35, 34, 48, 0.30),
      rgba(35, 34, 48, 0.45)
    ),
    url('/assets/rec_imgs/obs.jpg') !important;

  background-size: cover;
  background-position: center 55%;
  background-repeat: no-repeat;

  height: 300px;
  color: white;
  display: flex;
  flex-direction: column;
  justify-content: center;

  padding: 2em;
  text-shadow: 1px 2px 5px rgba(0,0,0,0.5);
  }

</style>

<style>
/* Grid layout: 3 columns, 2 rows */
.link-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1em;
  margin-top: 2em;
}

/* Shared button styles */
.link-button,
.dropdown-button {
  font-size: 1.1em;
  color: var(--text);
  padding: 1.2em;
  border-radius: 10px;
  text-align: left;
  text-decoration: none;
  display: flex;
  justify-content: flex-start;
  align-items: center;
  min-height: 75px;
  height: auto;
  white-space: normal;
  cursor: pointer;
  transition: all 0.25s ease;
}

/* Static links */
.link-button {
  display: flex;
}

/* Individual color overrides
.About        { background-color: #117a8b; }
.experiment   { background-color: #1d91c0; }
.news         { background-color: #145a7a; }
.retrieval    { background-color: #2a5d9f; }
.deployment   { background-color: #3167b2; }
.publications { background-color: #635bb1; } */

.About        { background: var(--lavender); }
.experiment   { background: var(--sage); }
.news         { background: var(--lavender); }
.retrieval    { background: var(--lavender); }
.deployment   { background: var(--sage); }
.publications { background: var(--sage); }

/* Dropdown wrapper */
.dropdown {
  position: relative;
  width: 100%;
}

/* Dropdown content styling */
.dropdown-content {
  display: none;
  position: absolute;
  top: 100%;
  left: 0;
  right: 0;
  background-color: white;
  border: 1px solid #ccc;
  border-radius: 8px;
  z-index: 1;
  padding: 0.5em 0;
}

.dropdown-content a {
  display: block;
  padding: 0.5em 1em;
  text-decoration: none;
  color: #155799;
}

.dropdown-content a:hover {
  background-color: #f0f0f0;
}

.dropdown:hover .dropdown-content {
  display: block;
}
</style>


<div class="link-grid">


<div class="dropdown About">
  <div class="dropdown-button">About ▼</div>
  <div class="dropdown-content">
    <a href="/About/Rationale">Scientific Rationale</a>
    <a href="/About/Contact">Contact Us</a>
  </div>
</div>

<div class="dropdown experiment">
  <div class="dropdown-button">Experiment ▼</div>
  <div class="dropdown-content">
    <a href="/experiment/team">Team</a>
    <a href="/experiment/study-region">Study Region</a>
  </div>
</div>

  <div class="dropdown news">
    <div class="dropdown-button">News ▼</div>
    <div class="dropdown-content">
      <a href="/news/RecoveryBeginning">Adiós, Costa Rica!</a>
      <a href="/news/DeparturefromSanDiego">Sucessful Departure from San Diego!</a>

    </div>
  </div>

  <div class="dropdown deployment">
    <div class="dropdown-button">Deployment Blog ▼</div>
    <div class="dropdown-content">
      <a href="/deployment/MeetTheScienceParty">Meet the Science Team!</a>
      <a href="/deployment/HallowedHalls">Hallowed Halls</a>
      <a href="/deployment/EngineRoom">Engine Room</a>
      <a href="/deployment/FoodatSea">Food at Sea</a>
      <a href="/deployment/BalancingLifeatSeaandLifeatHome"> Balancing Life at Sea and Life at Home </a>
      <a href="/deployment/MGLCribs"> MGL Cribs</a>
      <a href="/deployment/LifeAboard"> Life Aboard</a>
      <a href="/deployment/TheseAreAFewofOurFavoriteThings"> These Are a Few of *Our* Favorite Things </a>
      <a href="/deployment/WhatitTakestoDeployanOBS"> What it Takes to Deploy an OBS </a>




    </div>
  </div>

  <div class="dropdown retrieval">
    <div class="dropdown-button">Retrieval Blog ▼</div>
    <div class="dropdown-content">
    <a href="/retrieval/TheScienceParty/"> The Recovery Science Team!</a>
    <a href="/retrieval/Mimeme/"> Cruise life through memes!</a>
    <a href="/retrieval/craft/"> Crafting the night away</a>
    <a href="/retrieval/ramble/"> Desultory Ramblings at Sea</a>
      <!--
      <a href="/retrieval/birds/"> Cruise life through memes!</a>
      <a href="/news/VoyageDetails">Track our Progress!</a>
      <a href="/retrieval/day1">Day 1</a>
      <a href="/retrieval/day2">Day 2</a>
      <a href="/retrieval/day3">Day 3</a>
      -->
    </div>
  </div>

  <a href="/publications" class="link-button publications">
    Publications
  </a>

</div>

<br>
The TORRRTUGA Experiment (Triple-junction OBS Ridge-Ridge-Ridge Tomography of Upwelling Galapagos Asthenosphere) is an ambitious ocean-bottom seismometer deployment to image and understand mid-ocean ridge dynamics. This experiment involves the deployment of a large (44 instrument) array of broadband ocean bottom seismic instruments across two (of the three) mid-ocean ridges that meet at the Galapagos Triple in eastern equatorial the Pacific Ocean.

 The goal of this seismic experiment is to provide the most robust and detailed images of the upper mantle beneath two quite different mid-ocean ridges, to illuminate the processes of mantle upwelling, oceanic plate formation, melting, and the internal structures of oceanic plates. This page contains links to blog posts and more information about the experiment. [Contact us](https://galapagostriplejunctionobs.github.io/About/Contact) if you have any questions!

The instagram for the recovery cruise is [Seam of the World](https://www.instagram.com/seamoftheworld/).

<div style="margin-top: 2em;">
  <p><strong>Share this page:</strong></p>
  <a href="https://twitter.com/intent/tweet?url={{ page.url | absolute_url }}&text={{ page.title | uri_escape }}" target="_blank" style="margin-right: 10px;">
    <img src="https://cdn.jsdelivr.net/npm/simple-icons@v5/icons/twitter.svg" alt="Twitter" width="24" height="24">
  </a>
  <a href="https://www.facebook.com/sharer/sharer.php?u={{ page.url | absolute_url }}" target="_blank" style="margin-right: 10px;">
    <img src="https://cdn.jsdelivr.net/npm/simple-icons@v5/icons/facebook.svg" alt="Facebook" width="24" height="24">
  </a>
  <a href="https://www.linkedin.com/shareArticle?mini=true&url={{ page.url | absolute_url }}&title={{ page.title | uri_escape }}" target="_blank">
    <img src="https://cdn.jsdelivr.net/npm/simple-icons@v5/icons/linkedin.svg" alt="LinkedIn" width="24" height="24">
  </a>
</div>
