<!DOCTYPE html>
<html class="no-js" lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Rory Taylor</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;1,300;1,400&family=Jost:wght@300;400&display=swap" rel="stylesheet">

  <style>
  
    :root {
      --birch:      #EDE5D0;   /* pale inner birch bark / dried hornbeam leaves  → page background  */
      --loam:       #1A1108;   /* rich dark humus, wet ancient oak bark → headings, title           */
      --amber:      #A8521E;   /* copper-amber beech leaf at peak colour → accent colour            */
      --oakwood:    #6B4520;   /* mid warm brown, oak bark and chestnut husks  → labels             */
      --lichen:     #8C7C64;   /* weathered lichen on old wood, warm greige    → secondary text     */
      --duff:       #3D2814;   /* forrest floor duff, decomposed leaf matter   → body paragraphs    */
    }

    *, *::before, *::after {
      
      box-sizing: border-box;

      margin: 0;
      padding: 0;
    }


    /* ══════════════════════════════════════════════════════════
       3. BASE / BODY STYLES

    ══════════════════════════════════════════════════════════ */

    body {
      background-color: var(--birch);

      color: var(--loam);

      font-family: 'Jost', sans-serif;

      font-weight: 300;
      font-size: 1rem;

      line-height: 1.8;

      min-height: 100vh;

    }


    /* ══════════════════════════════════════════════════════════
       4. PAGE CONTAINER
       A centred column that constrains content width for comfort.
       Reading long lines of text across a very wide screen
       is tiring — this keeps it at a comfortable width.
    ══════════════════════════════════════════════════════════ */

    .page {
      /*
        A class (prefixed with . in CSS) is applied to an HTML
        element via class="page". It's a reusable style label.
      */
      max-width: 1080px;
      /*
        The column never exceeds 720px wide.
        On screens wider than 720px, white space appears on both
        sides. On narrower screens, it shrinks naturally.
        720px is wide enough for a large profile image to feel
        generous while keeping text at a comfortable line length.
      */
      margin: 0 auto;
      /*
        Two values: top & bottom | left & right.
        "auto" on left and right distributes remaining space
        equally → centres the column horizontally.
        This only works when a width or max-width is defined.
      */
      padding: 3.5rem 1.5rem 5rem;
      /*
        Three values: top | left & right | bottom.
        Padding adds space INSIDE the element's edges.
        
        · 3.5rem top    — breathing room below the browser toolbar
        · 1.5rem sides  — stops text touching screen edges on mobile
        · 5rem bottom   — generous space below the last element
      */
    }


    /* ══════════════════════════════════════════════════════════
       5. HEADER — site name and navigation
    ══════════════════════════════════════════════════════════ */

    header {
      margin-bottom: 2.5rem;
      /*
        Adds space below the header, before the intro text starts.
        margin-bottom pushes the NEXT element down.
      */
    }

    /* ── Site name (your name as the page title) ── */
    .site-name {
      font-family: 'Cormorant Garamond', serif;
      font-weight: 300;
      font-size: clamp(2.8rem, 9vw, 5rem);
      /*
        clamp(minimum, preferred, maximum) is a responsive sizing
        function — one rule handles all screen sizes:
        
        · 2.8rem  — minimum (never smaller, even on a tiny phone)
        · 9vw     — preferred: 9% of the viewport width.
                    Scales smoothly as the screen resizes.
        · 5rem    — maximum (never larger, even on a wide monitor)
        
        Without clamp, you'd need separate CSS rules for different
        screen sizes. clamp does it in one elegant declaration.
      */
      letter-spacing: 0.02em;
      /*
        Slightly open letter-spacing on large display type.
        "em" is relative to the current font size, so it scales.
        Subtle spacing makes large type feel more refined.
      */
      line-height: 1.05;
      /*
        Tighter line-height for display headings — multiple lines
        of large type look better with less space between them.
      */
      color: var(--loam);
    }

    .site-name em {
      /*
        Descendant selector: styles <em> elements INSIDE .site-name.
        The space between .site-name and em means "any em that is
        a descendant of .site-name."

        <em> = emphasis element. By default it renders italic.
        We use it to give the last name a distinct colour,
        splitting the name into two visual parts.
      */
      font-style: italic;
      color: var(--tannin);
      /*
        Deep tannin-teal italic for the last name.
        A subtle but memorable typographic signature.
        EDIT: Remove the <em> tags in the HTML if you'd prefer
        your full name to appear in the same style.
      */
    }

    /* ── Navigation ── */
    nav {
      margin-top: 1.25rem;
      display: flex;
      flex-wrap: wrap;
      gap: 0.4rem 1.6rem;
    }

    nav a {
      font-size: 0.8rem;
      letter-spacing: 0.13em;
      text-transform: uppercase;
      color: var(--lichen);
      text-decoration: none;
      transition: color 0.2s ease;
    }

    nav a:hover {
      color: var(--amber);
    }

    nav a.active {
      color: var(--amber);
      font-weight: 400;
      /*
        .active is a class we add manually to the current page's
        nav link (see HTML below). It tells visitors where they are.
        
        IMPORTANT: When you create your other pages (about.html,
        etc.), remember to move class="active" to the correct link
        on each page. Only one link should have this class at a time.
      */
    }


    /* ══════════════════════════════════════════════════════════
       6. THIN DIVIDER LINE
    ══════════════════════════════════════════════════════════ */

    .divider {
      width: 3rem;
      height: 1px;
      background-color: var(--amber);
      margin: 2.5rem 0;
    }


    /* ══════════════════════════════════════════════════════════
       7. INTRO TEXT
    ══════════════════════════════════════════════════════════ */

    .intro {
      font-size: clamp(1rem, 2.2vw, 1.1rem);
      line-height: 1.85;
      color: var(--duff);
      max-width: 58ch;
      /*
        ch is a unit equal to the width of the "0" character
        in the current font. 58–75ch is the ideal line length
        for comfortable reading (the "measure" in typography).
        
        Setting this on the paragraph (rather than the whole page)
        lets the image and other elements still be full width.
      */
    }

    /* ══════════════════════════════════════════════════════════
       8. PROFILE IMAGE
       A large, cinematic image that anchors the page visually.
       
       FILE STRUCTURE — how to add your photo:
       
       In your GitHub repository, create a folder called "images"
       in the same location as this index.html file:

         index.html          ← this file
         about.html
         alphabets.html
         projects.html
         contact.html
         images/
           └── profile.jpg   ← your photo goes here

       Then update src="images/profile.jpg" in the HTML below
       to match your actual filename exactly.
       
       NOTE: File paths are case-sensitive on GitHub's servers.
       "Profile.jpg" and "profile.jpg" are treated as different files.
       Use lowercase filenames to avoid confusion.
    ══════════════════════════════════════════════════════════ */

    .profile-image-wrapper {
      margin-top: 3rem;
      /*
        Separates the image from the intro text above.
        We apply margin to the wrapper, not the image itself,
        to keep the image style rules focused on the image.
      */
    }

    .profile-image-wrapper img {
      /*
        Descendant selector: the <img> inside .profile-image-wrapper.
      */
      display: block;
      /*
        Images are "inline" elements by default.
        Inline elements sit on a text baseline, which creates a
        small gap underneath the image (a common source of confusion).
        display: block removes this gap.
      */
      width: 100%;
      /*
        Makes the image fill the full width of its container.
        Without this, the image renders at its original pixel size,
        which may be far wider than your page.
      */
      max-height: 75vh;
      /*
        Caps the image height at 75% of the visible screen height.
        This gives the image a cinematic, deliberate presence
        without pushing all other content below the fold.
        
        vh = viewport height. 75vh = 75% of the screen height.
        EDIT: Adjust this value if you want the image taller or shorter.
        E.g. 60vh for shorter, 90vh for nearly full-screen.
      */
      object-fit: cover;
      /*
        When we set both width and max-height, the image's natural
        proportions may not match that box shape.
        
        object-fit: cover tells the browser:
        "Scale the image to fill the box completely.
         Maintain the aspect ratio. Crop the excess."
        
        The crop is centred by default. You can shift it with
        object-position — e.g. object-position: top; to show
        the top of the image instead of the centre.
        
        The alternative, object-fit: contain, would fit the whole
        image inside the box (no cropping) but show empty space
        on the sides or top/bottom. For a profile image, cover
        usually looks better.
      */
    }

    .profile-image-wrapper figcaption {
      /*
        <figcaption> is the semantic element for an image caption.
        It must be a direct child of <figure>.
        Screen readers automatically associate it with the image.
      */
      margin-top: 0.6rem;
      font-size: 0.75rem;
      color: var(--lichen);
      font-style: italic;
      letter-spacing: 0.03em;
    }
*/

    /* ══════════════════════════════════════════════════════════
       9. CONTACT LINKS
    ══════════════════════════════════════════════════════════ */

    .contact-section {
      margin-top: 3.5rem;
    }

    .contact-label {

      font-size: 0.7rem;
      letter-spacing: 0.18em;
      text-transform: uppercase;
      color: var(--oakwood);
      margin-bottom: 1rem;
    }

    .contact-links {
      display: flex;
      flex-wrap: wrap;

      gap: 0.5rem 2rem;

      align-items: center;
    }

    .contact-links a {
      font-size: 0.85rem;
      letter-spacing: 0.08em;
      color: var(--lichen);
      text-decoration: none;
      transition: color 0.2s ease;
      border-bottom: 1px solid transparent;
    }

    .contact-links a:hover {
      color: var(--amber);
      border-bottom-color: var(--amber);
    }

    /* A subtle separator dot between contact links */
    .contact-links .separator {
      color: var(--lichen);
      opacity: 0.4;
      font-size: 0.7rem;
    }


    /* ══════════════════════════════════════════════════════════
       10. FOOTER
    ══════════════════════════════════════════════════════════ */

    footer {
      margin-top: 4rem;
      padding-top: 1.5rem;
      border-top: 1px solid rgba(17, 26, 23, 0.1);
      /*
        rgba(red, green, blue, alpha) — alpha is opacity (0–1).
        rgba(17, 26, 23, 0.1) is --gorge at 10% opacity:
        a very faint line that separates the footer without
        being visually heavy.
        
        Using a translucent colour (rather than a fixed grey hex)
        means the line would still look correct if you change
        the background colour later.
      */
      font-size: 0.75rem;
      color: var(--lichen);
      letter-spacing: 0.05em;
    }


    /* ══════════════════════════════════════════════════════════
       11. RESPONSIVE DESIGN — mobile adjustments
       
       Media queries let you apply different CSS rules depending
       on the screen size. Think of them as "if" statements for CSS:
       "if the screen is narrower than X, use these styles instead."
       
       @media (max-width: 480px) means:
       "apply these rules ONLY when the viewport is 480px wide or less"
       
       480px is a common breakpoint for small phones.
       Our layout is already mostly responsive (clamp, flex-wrap, 
       100% width images), so only small adjustments are needed here.
    ══════════════════════════════════════════════════════════ */

    @media (max-width: 480px) {

      .page {
        padding: 2.5rem 1.25rem 4rem;
        /*
          Slightly less padding on small screens to maximise
          the usable content area.
        */
      }

      .profile-image-wrapper img {
        max-height: 60vh;
        /*
          On phones, reduce the image height slightly so the intro
          text and contact links are still visible without scrolling.
        */
      }

      .contact-links .separator {
        display: none;
        /*
          Hide the decorative dots between links on small screens.
          When links wrap to multiple lines, the separators become
          confusing (they sit at the end of lines rather than between links).
          Hiding them keeps the mobile layout clean.
        */
      }

    }

  </style>
</head>


<body>
<!--
  ─────────────────────────────────────────────────────────────
  THE <body> SECTION
  Everything visible to your visitors lives here.
  
  HTML ELEMENT TYPES — a useful distinction:
  
  · SEMANTIC elements tell the browser (and screen readers)
    what role the content plays:
    <header>, <nav>, <main>, <footer>, <figure>, <section>
    Prefer these wherever HTML provides one.
  
  · GENERIC containers have no inherent meaning:
    <div> (block-level), <span> (inline)
    Use these only when no semantic element fits,
    purely to apply CSS styling.
  ─────────────────────────────────────────────────────────────
-->

  <div class="page">
  <!--
    A generic <div> wrapper with class="page".
    We use <div> here rather than a semantic element because
    this is purely a layout container — its job is to centre
    and constrain the content, not to convey meaning.
  -->


    <!-- ══════════════════════════════════════════════════════
         HEADER
         <header> is a semantic element for introductory content.
         Here it holds your name and the navigation.
    ══════════════════════════════════════════════════════════ -->
    <header>

      <h1 class="site-name">Rory Taylor</h1>
      <!--
        <h1> is the most important heading on the page.
        Use only ONE <h1> per page — it represents the page's
        primary subject. Search engines give it extra weight.
        
        Heading levels run h1 (most important) → h6 (least).
        On subsequent pages (about.html, etc.) the <h1> might
        be the page title (e.g. "About Me") with your name
        kept only in the nav / site-name area.

      -->

      <nav>
      <!--
        <nav> is a semantic element for navigation links.
        Screen readers can offer a shortcut to jump directly to
        navigation, or to skip past it to the main content —
        the <nav> tag enables both behaviours automatically.
      -->

        <a href="index.html">Home</a>
        <a href="about.html" class="active">About Me</a>
        <a href="alphabets.html">River Alphabets</a>
        <a href="projects.html">Projects</a>
        <a href="contact.html">Contact</a>

        <!--
          <a href="..."> creates a hyperlink. The href attribute
          is the destination path.
          
          These are RELATIVE paths — they point to files in the
          same folder as this index.html.
          
          Your repository should contain these files:
            index.html              ← Home (this file)
            about.html              ← About Me
            alphabets.html    ← River Alphabets
            projects.html           ← Projects
            contact.html            ← Contact
          
          class="active" marks the current page's link.
          The CSS highlights it in amber.
          
          IMPORTANT: When you build each new page, copy this
          <nav> block into it and move class="active" to the
          link that matches that page. For example, in about.html:
            <a href="index.html">Home</a>
            <a href="about.html" class="active">About Me</a>
            ...and so on.
        -->

      </nav>
    </header>


    <!-- ── Thin decorative divider line ── -->
    <div class="divider"></div>
    <!--
      An empty <div> rendered as a short amber line
      by the .divider CSS class. Purely decorative — it creates
      a visual pause between the header and the main content.
    -->


    <!-- ══════════════════════════════════════════════════════
         MAIN CONTENT
         <main> contains the page's primary, unique content.
         Use only ONE <main> per page.
         Screen readers use it to let users skip navigation
         and jump straight to the content.
    ══════════════════════════════════════════════════════════ -->
    <main>

      <!-- ── Intro paragraph ── -->
      <p class="intro">
        Geographer, Environmental planner, Kayaker. </p>
      
        <p>I work at the intersection of human-nature relations, biodiversity conservation and climate change for multifunctional and resilient landscapes. 
        Grounded in the science of sustainability and driven by an ethics of care, I firmly believe that the best solutions to 
        the sustainability challenges we confront are collaborative, inclusive and locally led.</p>
      
      <!-- ══════════════════════════════════════════════════
           PROFILE IMAGE
           <figure> is the semantic element for self-contained
           media — images, diagrams, illustrations — that is
           referenced from the surrounding content.
           
           <figcaption> provides an optional caption.
           It must be a direct child of <figure> and is
           automatically associated with the image by screen readers.
      ══════════════════════════════════════════════════════ -->
      <figure class="profile-image-wrapper">

        <img
          src="images/Profile_a.JPG"
          alt="Young man sitting down on the floor of a forest in autumn"
        >
        <!--
          <img> is a self-closing element (no closing tag needed).
          It has two essential attributes:

          src="..."
            The file path to your image, relative to this HTML file.
            "images/profile.jpg" means: look in the "images" subfolder
            next to this index.html file.

         alt="..."
            Alternative text — a genuine written description of the image.
            This is NOT optional. It matters for:
            · Screen readers (read aloud to visually impaired visitors)
            · Search engines (they cannot "see" images)
            · When the image fails to load (displayed as text instead)
                -->

        <figcaption>
          Working with, by and for nature (in Białowieża forest, Poland).
        </figcaption>

      </figure>


      <div class="contact-section">

        <p class="contact-label">Get in touch</p>

        <div class="contact-links">

          <a href="https://www.linkedin.com/in/rory-taylor-a80a7083"
          target="_blank"
          rel="noopener noreferrer"
          >LinkedIn</a>
          
          <span class="separator">·</span>

          <a
            href="https://orcid.org/0009-0004-7922-6076"
            target="_blank"
            rel="noopener noreferrer"
          >ORCID</a>
          <!--
            target="_blank" opens the link in a new browser tab.
            This is standard for external links — visitors don't
            leave your site; the destination opens alongside it.

            rel="noopener noreferrer" is a SECURITY attribute
            that must always accompany target="_blank".
            Without it, the opened page can access your page
            via JavaScript (a known security vulnerability).
            · noopener  — blocks that access
            · noreferrer — additionally hides your page URL from
                           the destination site's analytics
          -->

          <span class="separator">·</span>

          <a
            href="https://www.instagram.com/river_alphabets/"
            target="_blank"
            rel="noopener noreferrer"
          >Instagram</a>
          
        </div>
      </div>
      <!-- End .contact-section -->

    </main>


    <!-- ══════════════════════════════════════════════════════
         FOOTER
    ══════════════════════════════════════════════════════════ -->
    <footer>
      <p>© 2026 Rory Taylor</p>
    </footer>
  </div>
  <!-- End .page wrapper -->

</body>
</html>
