---
title: "About"
hero: "Shiraz_University.jpg"
tags: ["Artin Zarei", "Computer Science", "About Me"]

date: 2026-07-02

showAuthor: false

---

## Hello, I am Artin, and...

I'm currently a CSE (Computer Science & Engineering) Bachelor's student at Shiraz University.

{{<figure src="Shiraz_University.jpg" caption="This is our university, placed on a mountain.">}}

Computer Science is my primary passion, but I am also drawn to natural sciences (specially Biology), History, and Linguistics. If I find some free time, I make sure to study about these topics, and share interesting things I find on here.

## My current focus

Currently, I am focused on 2 areas:

1) Code Generation using LLMs; 
2) Computer Vision applications in Medical Engineering.

## My Hobbies

Other than those interests, I like:

1) **Anime & Light Novels**: Who doesn't like a well-written story?
2) **Learning Languages**: I like studying Japanese and German languages. 日本語が好き. Und ich mag Deutsch.
3) **Playing Games**: Still stuck in "Age of Empires: Rise of Roman Empire". I like being Hannibal the most.
4) **Music**: All kinds of it, Japanese pop, roch, metal, German metal.

----

I hope you explore my website and find what I share interesting.

---

## Digital Signature

If you concern some file is from me or not, you can use [my digital signature](https://artinzareie.github.io/mldsa65_pub.pem) with `openssl` to verify my identity. That's my digital signature. 

I use **ML-DSA-65 (FIPS 204)** algorithm for signing, and for example, I have signed the Markdowns for
this blog on my GitHub.

For verification of a file, download the file along with its `.sig` file, and then you can:

```bash
curl -fsSLO https://artinzareie.github.io/mldsa65_pub.pem

curl -fsSLO https://raw.githubusercontent.com/artinZareie/artinZareie.github.io/main/content/about/index.md
curl -fsSLO https://artinzareie.github.io/about/index.md.sig

openssl pkeyutl -verify -in index.md -pubin -inkey mldsa65_pub.pem -sigfile index.md.sig
```

There's also a [signed certificate](https://artinzareie.github.io/mldsa65_cert.pem) you can find.
