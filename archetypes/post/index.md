---
title: "{{ replace (replace .File.ContentBaseName "-" " ") (now.Format "2006 01 02 ") "" | title }}"
slug: 
description: 
date: "{{ now.Format "2006-01-02T15:04:05Z" }}"
image: 
categories:
    - Daily Post
tags:
    - 
---
Opening paragraph goes here. Write in the first person, keep it conversational, and link to apps, places and sites inline, like [this](https://example.com).

<!-- Optional: drop images into this post's folder and reference them by filename -->
<!-- ![Caption](photo.jpg) -->

<!-- Optional: embeds (Strava, YouTube, etc.) need the rawhtml shortcode -->
<!--
{{</* rawhtml */>}}
<div>embed code here</div>
{{</* /rawhtml */>}}
-->

## Daily Links

|Link|Description|
|--------|----|
|[title](https://url)|Description|
