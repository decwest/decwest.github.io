---
layout: about
title: about
permalink: /
subtitle: PhD Student | 👪x🤖

profile:
  align: right
  image: selfie_hp.jpg
  image_circular: false # crops the image to make it circular
  more_info: >
    <p><a href='http://www.yt.sd.keio.ac.jp/'>Takahashi Lab. Keio University</a></p>
    <p>3-14-1, Hiyoshi</p>
    <p>Kohoku-ku, Yokohama, Japan</p>

selected_papers: false # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: true # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: true
  limit: 3
---

_Last Updated: 2027/01/01_

I am Fumiya Ohnishi, a third-year PhD student at the Graduate School of Science and Technology, Keio University.

I am researching path design and path tracking control for comfortable navigation of autonomous mobile robots in environments shared with people, such as hospitals.

Keywords: social robot navigation, human comfort, path tracking control, mobile robot

<br/>

<style>
  @media (min-width: 576px) {
    .post article > .profile {
      width: 24%;
      margin-bottom: 1.5rem;
    }
  }

  .video-grid {
    clear: both;
    display: grid;
    grid-template-columns: minmax(0, 1fr);
    gap: 1.5rem;
    max-width: 640px;
    margin: 0 auto 1.5rem;
  }

  .video-item {
    min-width: 0;
  }

  .video-container {
    position: relative;
    width: 100%;
    aspect-ratio: 16 / 9;
    overflow: hidden;
    border-radius: 12px;
  }

  .video-container iframe {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    border: none;
  }

  .video-caption {
    font-weight: bold;
    margin: 0.8em 0 0;
  }

  @media (min-width: 768px) {
    .video-grid {
      grid-template-columns: repeat(2, minmax(0, 1fr));
      max-width: none;
    }
  }
</style>

<div class="video-grid">
<div class="video-item">
<!-- YouTube 動画 -->
<div class="video-container">
  <iframe
    src="https://www.youtube.com/embed/-hURH_mYYmw"
    title="My research introduction video (Japanese)"
    loading="lazy"
    referrerpolicy="strict-origin-when-cross-origin"
    allowfullscreen>
  </iframe>
</div>
<p class="video-caption">My research introduction video (Japanese)</p>
</div>

<div class="video-item">
<!-- ROSCon Global 2026: DWPP -->
<div class="video-container">
  <iframe
    src="https://player.vimeo.com/video/1235288719?badge=0&autopause=0&player_id=0&app_id=58479"
    title="Dynamic Window Pure Pursuit in Nav2 Regulated Pure Pursuit - ROSCon Global 2026"
    loading="lazy"
    allow="autoplay; fullscreen; picture-in-picture; clipboard-write; encrypted-media; web-share"
    referrerpolicy="strict-origin-when-cross-origin"
    allowfullscreen>
  </iframe>
</div>
<p class="video-caption">
  Dynamic Window Pure Pursuit in Nav2 Regulated Pure Pursuit at ROSCon Global 2026 (English)
</p>
</div>

<div class="video-item">
<!-- ROSCon Global 2026: ros2log -->
<div class="video-container">
  <iframe
    src="https://player.vimeo.com/video/1233910295?badge=0&autopause=0&player_id=0&app_id=58479"
    title="ros2log new CLI and rcl_logging_implementation for Lyrical Luth - ROSCon Global 2026"
    loading="lazy"
    allow="autoplay; fullscreen; picture-in-picture; clipboard-write; encrypted-media; web-share"
    referrerpolicy="strict-origin-when-cross-origin"
    allowfullscreen>
  </iframe>
</div>
<p class="video-caption">
  ros2log new CLI and rcl_logging_implementation for Lyrical Luth at ROSCon Global 2026 (English)
</p>
</div>
</div>

<script src="https://player.vimeo.com/api/player.js"></script>

<a href="ja/" style="display: inline-block; padding: 5px 10px; color: #fff; text-decoration: none; background: #3ec9f3; border-radius: 8px;">日本語のページ</a>

<br/>
