# Arigonzalez-GettoknowMe.001
About me - Ariday Gonzalez
html_content = """<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>About Me — 3 Interesting Things</title>
  <style>
    :root { --maxw: 900px; }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      min-height: 100vh;
      display: grid;
      place-items: center;      /* Centers the whole page content */
      font-family: system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial, sans-serif;
      color: #222;
      background: #f7f7fb;
    }
    .page {
      width: min(100% - 2rem, var(--maxw));
      background: #fff;
      border-radius: 16px;
      padding: 2rem;
      box-shadow: 0 10px 30px rgba(0,0,0,.08);
      text-align: center;       /* Centers text inside the page */
    }
    h1 {
      margin: 0 0 .5rem;
      font-size: clamp(1.5rem, 2.5vw + .5rem, 2.25rem);
    }
    p.lead {
      margin: 0 auto 2rem;
      max-width: 60ch;
      line-height: 1.6;
    }
    .grid {
      display: grid;
      gap: 1.25rem;
      grid-template-columns: repeat(3, 1fr);
    }
    @media (max-width: 800px) {
      .grid { grid-template-columns: 1fr; }
    }
    figure {
      margin: 0;
      border: 1px solid #eee;
      border-radius: 12px;
      overflow: hidden;
      background: #fafafa;
    }
    img {
      display: block;
      width: 100%;
      height: 220px;
      object-fit: cover;
    }
    figcaption {
      padding: .75rem 1rem;
      font-weight: 600;
    }
    .small {
      display: block;
      font-weight: 400;
      color: #555;
      margin-top: .25rem;
    }
  </style>
</head>
<body>
  <main class="page" role="main">
    <h1>Get to Know <strong>Ariday Gonzalez</strong>!!</h1>
    <img src="774c1761d818ea87456c411e53ee7aeb.jpg" alt="my representation"/>
    <p class="lead">
      Hi! I’m <strong>Ariday Gonzalez</strong>. Down below are three quick snapshots that show what I enjoy
      and what makes me, me.
    </p>
    <section class="grid" aria-label="Three interesting things">
      <figure>
        <img src="bobs-burgers-movie-1653317260857.jpg" alt="bobs"/>
        <figcaption>
          Bob's Burgers
          <span class="small">My favorite American animated sitcom is Bob's Burgers. Louise is my favorite character and I relate to her sense of humor, but I do like all the characters and see some of myself in each of them.</span>
        </figcaption>
      </figure>

      <figure>
        <img src="f0bcd6493b7614b67667e78d370224c6.jpg" alt="crochet" />
        <figcaption>
          Trying New Hobbies
          <span class="small">A hobby I tried on a whim was crocheting. I began learning how to crochet during my freshamn year of highschool by watching Youtube and Tiktok videos/tutorials. I gave up once at the begining, but ultimately picked it backed up. I now crochet items that can be used like beanies, bandanas, and shirts by watching youtube tutorials. I also enjoy making pieces for my family:)</span>
        </figcaption>
      </figure>

      <figure>
        <img src="724175b068fa0b256178bcf474443614.jpg" alt="dog artist" />
        <figcaption>
          Art and Math are awsome!
          <span class="small">My favorite subjects are math and art. I enjoy math because there is a definite solution and it feels like I'm solving a puzzle. I have enjoyed painting, drawing, and more since childhood, so its great that I now am taking an art class in school.</span>
        </figcaption>
      </figure>
    </section>
  </main>
</body>
</html>

 
