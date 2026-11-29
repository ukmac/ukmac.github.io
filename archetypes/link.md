---
title: "{{ replace (replace .File.ContentBaseName "-" " ") (now.Format "2006 01 02 ") "" | title }}"
slug: 
link: https://example.com
date: "{{ now.Format "2006-01-02T15:04:05Z" }}"
tags:
    - 
---
A short comment or note about the page being linked to. Quotes from the page can go in a blockquote:

> Quoted text from the linked page.
