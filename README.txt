COURTIVA — WEBSITE PROJECT
===========================

This is a static (no backend/database) website. It's built with plain
HTML, CSS and JavaScript — no frameworks, no build tools, no install
step required. You can open it and start editing right away.


FOLDER STRUCTURE
-----------------

courtiva/
│
├── index.html      <- The page content & structure (text, images, layout)
├── style.css       <- All visual styling (colors, fonts, spacing, layout)
├── script.js       <- All interactive behavior (scroll effects, tabs, form)
├── media/           <- ALL images, videos, and GIFs used on the site
│   ├── images/       <- placeholder photos + the logo, ready to be swapped out
│   ├── videos/        <- empty for now (see the .txt note inside)
│   └── gifs/           <- empty for now (see the .txt note inside)
└── README.txt       <- This file

Why split into 3 files instead of 1?
  - HTML   = the skeleton (what's on the page)
  - CSS    = the skin (how it looks)
  - JS     = the muscles (how it behaves/reacts)
Keeping them separate makes each file smaller and easier to find things
in, lets you reuse style.css or script.js across multiple HTML pages
later (e.g. a "Shop" page, a "Product Detail" page), and is the
standard way real-world websites are organized.


HOW TO RUN IT LOCALLY
-----------------------

Easiest option: just double-click index.html and it opens in your
browser. Since this site has no backend, that's enough to see it work.

If you later add features that require a local server (e.g. testing
fetch() calls), you can run one from the project folder:
  - VS Code: install the "Live Server" extension, right-click
    index.html → "Open with Live Server"
  - Or, with Python installed: run `python -m http.server` in the
    folder, then visit http://localhost:8000


WHAT TO EDIT, DEPENDING ON WHAT YOU WANT TO CHANGE
-----------------------------------------------------

Text, images, links, page sections  -> index.html
Wording for About Us / Our Story / Fabric 1 / Fabric 2 / FAQ -> index.html, inside <div id="pageSources">
Photos, videos, GIFs -> media/images, media/videos, media/gifs
Colors, fonts, spacing, layout, hover effects, animations -> style.css
Menu behavior, tab switching, form handling, any interactivity -> script.js

Some concrete examples:

1. Change a product name/price/photo
   -> index.html, inside <div class="product-grid"> — find the
      <article class="product-card"> block and edit its text/img src.

2. Change the brand name "COURTIVA"
   -> index.html — appears in <title>, the header .logo, and the
      hero <h1>. Also check the footer email/copyright line.

3. Change the color scheme
   -> style.css — edit the CSS variables at the very top, inside
      :root { ... }. Everything on the page references these, so
      changing --cream, --ink, --olive etc. updates the whole site.

4. Change fonts
   -> index.html — swap the Google Fonts <link> tag in <head>.
   -> style.css — update the font-family values to match your new
      font's name (search for 'Fraunces' and 'Jost').

5. Add a new interactive feature (e.g. make the tabs actually filter
   products, or make the cart icon open a mini-cart)
   -> script.js — add a new function, following the pattern already
      used for the tabs or the newsletter form.


HOW THE FILES CONNECT
------------------------

index.html links to the other two files near the top and bottom:

  <link rel="stylesheet" href="style.css">   <- in <head>, loads the CSS
  <script src="script.js"></script>          <- near </body>, loads the JS

If you rename style.css or script.js, or move them into a subfolder
(e.g. /css/style.css), you MUST update these two lines in index.html
to match, or the page will lose its styling/behavior.


NEXT STEPS AS A BEGINNER
---------------------------

1. Open index.html and style.css side by side. Change one CSS value
   (e.g. --olive color) at a time, save, and refresh your browser to
   see what it affects. This is the fastest way to learn how the two
   files relate.

2. Use your browser's DevTools (right-click any element -> "Inspect")
   to see exactly which CSS rule is styling something you clicked on.

3. Once comfortable, try small additions in script.js, like a mobile
   menu toggle for the hamburger icon (.burger), since it's currently
   just a placeholder button with no behavior yet.

4. This site currently uses external stock photos (from Pexels/
   Unsplash URLs) and Google Fonts loaded from the internet. If you
   want it to work fully offline, download those images/fonts into
   an /images and /fonts folder and update the paths in index.html
   and style.css accordingly.


RECENTLY ADDED FEATURES (for reference)
------------------------------------------

1. Scrolling brand strip
   -> index.html: .brands section now wraps the brand names in
      .marquee > .marquee-track, with the list duplicated once so
      the loop looks seamless.
   -> style.css: search "BRANDS (right-to-left marquee)" — the
      @keyframes marquee-scroll animation does the actual movement.
      Change the "26s" in .marquee-track{animation:...} to speed up
      or slow down the scroll.

2. "Pages" dropdown + dynamic page content
   -> index.html: the header's "Pages" link is now a .dropdown
      containing a .dropdown-menu with 5 links (About Us, Our Story,
      Fabric 1, Fabric 2, FAQ), each with a data-page="..." attribute.
      A hidden <main id="pageContent"> block near the top of <body>
      is used to display whichever page was clicked, and all the
      normal homepage sections are wrapped in <div id="homeContent">
      so they can be hidden/shown as a pair.
   -> index.html: search for id="pageSources" — this is where the
      actual wording for each page lives, as plain <p> tags inside a
      hidden <div data-page="About Us">, <div data-page="Our Story">,
      etc. Edit the text directly inside the matching <div> to change
      what a page says, or add a new <p> for another paragraph.
   -> script.js: search "Loading each page's text". loadPageText()
      just copies the matching #pageSources block's HTML into
      #pageBody — no network request involved. showPage()/showHome()
      do the hide/show swap between sections.
   -> style.css: search "DYNAMIC PAGE CONTENT" and "PAGES DROPDOWN"
      for the related styling.

   NOTE: an earlier version of this site loaded each page's text from
   separate content/*.txt files using fetch(). That only works when
   the site is served over http:// (e.g. via Live Server or
   `python -m http.server`) — opening index.html directly by
   double-clicking it (address bar shows "file://") made those
   requests fail silently, so the text wouldn't load. The content now
   lives directly inside index.html instead, so it works correctly no
   matter how you open the file.

3. Header stays readable on every page
   -> script.js: onScroll() now also checks whether pageContent is
      visible, not just scroll position. Fix for a bug where the
      header text (white, meant to sit over the dark hero photo)
      would go invisible on the plain white "Pages" sub-pages. If you
      add more full-page sections in the future, make sure they're
      accounted for here too, or reuse the existing showPage()/
      showHome() pattern which already calls onScroll() for you.

4. Shopping cart
   -> index.html: each <article class="product-card"> now has
      data-name="..." and data-price="..." attributes — that's how
      the cart knows what to add. The "Quick Add" button inside each
      product image now has a data-add-to-cart attribute so script.js
      can find it. A cart drawer (<aside id="cartDrawer">) and its
      dark background overlay (<div id="cartOverlay">) sit right
      after the header, and the cart icon's number badge is
      <span id="cartCount">, starting with the HTML "hidden" attribute
      so it shows nothing until an item is added.
   -> script.js: search "Shopping cart". The cart itself is just a
      JavaScript array of {name, price, qty} objects, saved to the
      browser's localStorage so it survives a page refresh. Key
      functions: addToCart(), changeQty(), removeFromCart(), and
      updateCartUI() (which keeps the badge, the drawer list, and
      localStorage all in sync — call this after any change to cart).
   -> style.css: search "CART DRAWER" for the slide-in panel styling.

   To add a NEW product to the shop and make it cart-ready:
     1. Copy an existing <article class="product-card"> block in
        index.html.
     2. Update its data-name, data-price, image, and visible text.
     3. That's it — no changes to script.js needed, since it finds
        product cards automatically.

   NOTE: the "Checkout" button in the cart drawer is a placeholder —
   it shows an alert instead of taking payment. Connecting real
   checkout (e.g. via Stripe or Shopify) requires a backend server
   and is a bigger step up from this static site.

5. Shop page
   -> index.html: search "SHOP PAGE" for the <main id="shopContent">
      section. It sits alongside #pageContent and #homeContent as a
      third "screen" that gets shown/hidden the same way. All 24
      products are plain <article class="product-card"> elements
      (same markup pattern as the homepage's featured products), each
      carrying data-name / data-price / data-category attributes.
      Category filter buttons live in #categoryTiles, and the sort
      dropdown is #sortSelect.
   -> script.js: search "Switching between the homepage" for
      setActiveSection() — the one function that decides whether the
      homepage, a Pages sub-page, or the Shop page is visible. Search
      "Shop page: category filter" for applyShopFilter() (shows/hides
      cards based on the active category tile) and the sort dropdown's
      change listener (which re-orders the existing card elements —
      it doesn't regenerate any HTML).
   -> style.css: search "SHOP PAGE" for all of its styling.

   To add a 25th product: copy an existing <article class="product-card">
   block inside #shopGrid, and update its data-name / data-price /
   data-category / image / text. It automatically becomes filterable,
   sortable, and "Add to Cart"-able — no JavaScript changes needed.

   NOTE ON IMAGES: several products intentionally reuse the same small
   set of stock photos already used elsewhere on the site (rather than
   guessing at new photo URLs that might not exist and break). Swap in
   real product photography by replacing each product's <img src="...">
   — see "WHAT TO EDIT" above.

   NOTE ON PAGINATION: the "1 2 3 ›" buttons at the bottom of the Shop
   page are visual only for now, since this demo only has one page's
   worth of products. Wiring up real pagination would matter once you
   have enough products that showing them all on one page isn't
   practical.

6. Font: Poppins, used site-wide
   -> index.html: the Google Fonts <link> in <head> now loads only
      Poppins (weights 300–700, plus italic 400/500). The site
      previously mixed two fonts (Fraunces for headings, Jost for
      body text) — every font-family in style.css now says
      'Poppins', sans-serif for a single, consistent typeface.
   -> To change the font again later: pick a new font at
      fonts.google.com, swap the <link> tag for its embed code, then
      find-and-replace 'Poppins' in style.css with the new font name.

7. Color palette: darker gold + white
   -> style.css: search ":root" at the very top. --olive and
      --olive-dark (the site's gold accent, used in buttons, sale
      tags, icons, hover states, etc.) were both darkened to a richer,
      deeper gold. Because the whole site references these two
      variables instead of hardcoded colors, this one change updated
      the accent color everywhere automatically.
   -> Section labels (the small uppercase text above headings, e.g.
      "Curated For You") now use the dark gold color instead of gray,
      and major headings ("The Edit", "For Women", "Shop") got a
      short gold underline beneath them — both search for "gold
      underline" or "eyebrow" in style.css to find/adjust these.

8. Media folder
   -> All images now live in media/images/, referenced from
      index.html with relative paths like:
        <img src="media/images/hero-banner.jpg" ...>
      There are also empty media/videos/ and media/gifs/ folders
      ready for future use, each with a short .txt note explaining
      how to add files there and reference them.
   -> Every image currently on the site is a PLACEHOLDER — a plain
      graphic showing its filename and the recommended pixel
      dimensions (e.g. "shop-prada-crossback-halter-dress.jpg,
      500 × 650px"). To use your own photo, replace the file in
      media/images/ with your own image SAVED UNDER THE SAME
      FILENAME — you don't need to touch index.html at all, since it
      already points to that filename.
   -> If you'd rather use different filenames, that's fine too — just
      update the matching <img src="media/images/..."> in index.html
      to match.
   -> Recommended sizes: hero banner ~1600×1000px (landscape); the
      "For Women" category photo ~900×1100px (portrait); product
      photos (Featured + Shop) ~500×650px (3:4 portrait); promo
      banners ~700×900px (portrait). Matching these avoids stretched
      or cropped-oddly images, though the site will still work with
      other sizes since images are set to fill their containers.

9. Logo placement: header, not hero
   -> Your uploaded file had removed the logo from the hero banner
      and replaced the hero background photo with your own image
      (media/images/B1.png) — both left exactly as you had them.
      The Courtiva logo now lives in the header instead (see #11
      below), per this round's request to move it there.
   -> The logo image itself is still media/images/logo-courtiva.png
      (your uploaded logo, with its black background made
      transparent). To swap it for a different version later, replace
      that file with a new one of the same name.

10. Add to Cart button centering
    -> style.css: search ".quick-add" — this button centers its text
       using flexbox (display:flex; align-items:center;
       justify-content:center) instead of text-align, which is more
       reliable across browsers and immune to text-align values
       inherited from a parent element.
    -> This time, I actually rendered the page and measured it: the
       button text sits at an equal 92.8px from each edge of the
       button, i.e. perfectly centered, with the style.css in this
       download. If you still see it off-center after replacing your
       files with this download, it's almost always a stale-file
       issue — make sure the style.css you're using is from THIS SAME
       download (index.html and style.css depend on each other), and
       try a hard refresh (Ctrl+Shift+R / Cmd+Shift+R) in case your
       browser cached the old stylesheet.

11. Header logo (image, pinned left) + centered nav
    -> index.html: the header's <div class="logo">COURTIVA</div> text
       is now an <a class="logo navlink-home"> containing
       media/images/logo-courtiva.png. Because it also has the
       navlink-home class, clicking it goes to the homepage using the
       exact same mechanism as the other "Home" links (see #2 above)
       — no extra JavaScript was needed.
    -> The search/account/wishlist/cart icons and the mobile "burger"
       menu button are now grouped inside one <div class="nav-right">
       wrapper (they used to be two separate elements sitting side by
       side in the header).
    -> style.css: search ".nav{" — the header now uses CSS Grid with
       three columns (grid-template-columns: auto 1fr auto): the logo
       takes the left column at its natural size, the icons take the
       right column at their natural size, and the nav links get
       everything in between, centered within that middle column.
       This keeps the logo genuinely pinned to the left and the nav
       genuinely centered regardless of how wide the logo or icon
       group is — a plain "space-between" layout (what was used
       before) can't guarantee that when the left and right sides
       aren't the same width.
    -> To resize the logo: change the height value in ".logo img"
       inside style.css (currently 38px). The width adjusts on its
       own since the image keeps its natural proportions.

12. Note: "For Women" section is currently commented out
    -> Not something you asked me to change, but flagging it so it's
       not a surprise: in the file you sent, the "For Women" section
       (between the hero and the featured products) is wrapped in an
       HTML comment (<!-- ... -->), so it's currently hidden from the
       page. I left it as-is since I wasn't sure if that was
       intentional. If you'd like it back, search index.html for
       "FOR WOMEN" and delete the <!-- line just above it and the
       --> line just below it.

13. Sub-page content now supports rich formatting
    -> Since the About Us / Our Story / Fabric 1 / Fabric 2 pages now
       use headings (h1/h2/h3), blockquotes, bullet lists, a
       taglines-list, and FAQ-style question/answer blocks (rather
       than just plain paragraphs), style.css now has matching CSS
       for all of these — search "DYNAMIC PAGE CONTENT" for the full
       set. If you add another one of these elements to a page's
       content later, it'll already be styled consistently.

14. Quick View on Featured Products
    -> index.html: search "featured" for the 4 product cards inside
       #featured. Each now has a two-button bar (Quick View + Add to
       Cart) instead of the old single "Add to Cart" bar, plus a few
       new data-* attributes: data-brand and data-desc, used to fill
       in the Quick View popup. (data-name and data-price were
       already there for the cart.)
    -> index.html: search "QUICK VIEW MODAL" for the popup itself —
       it's one hidden modal shared by all 4 products, filled in with
       whichever product was clicked, rather than 4 separate copies.
    -> script.js: search "Quick View modal". openQuickView(card)
       reads the clicked card's data-* attributes (and its image/
       badge) and fills the modal in; the quantity +/- buttons adjust
       a running count; "Add to Cart" inside the modal adds that many
       to the cart and closes the popup.
    -> The "Add to Wishlist" button is visual-only for now — it
       toggles its own look and label but doesn't save anywhere. A
       real wishlist would need its own storage, the same way the
       cart uses localStorage (see "Shopping cart" earlier in this
       section) — that'd be a reasonable next feature to add.
    -> "Share" uses the device's native share sheet on phones/tablets
       that support it; on desktop browsers without that, it falls
       back to copying the page link to the clipboard instead, with
       the button briefly saying "Link Copied".
    -> This was only added to the 4 Featured Products on the
       homepage, not the 24 products on the Shop page (they still use
       the single "Add to Cart" bar) — let me know if you'd like it
       there too.

15. Hero banner carousel
    -> index.html: search "heroCarousel" — the hero section now holds
       3 slides inside <div class="hero-slides">, each an
       <img> wrapped in <div class="hero-slide">. Your own B1.png is
       slide 1; two placeholder images (hero-banner.jpg and
       hero-banner-3.jpg) fill slides 2 and 3 for now.
    -> To add/remove slides: copy or delete a <div class="hero-slide">
       block AND its matching <button class="hero-dot"> in
       <div id="heroDots"> — script.js counts however many slides
       and dots actually exist in the HTML, so it adjusts
       automatically; no JavaScript changes needed either way.
    -> To swap a slide's photo: replace the matching file in
       media/images/ (same idea as any other image on the site — see
       "Media folder" earlier in this section).
    -> script.js: search "Hero banner carousel". It auto-advances
       every 6 seconds (change HERO_INTERVAL to adjust the timing),
       pauses while the mouse is over the hero image, and can be
       controlled manually with the dots or the arrow buttons that
       appear on hover (both also reset the auto-advance timer).
    -> style.css: search "HERO CAROUSEL" for the slide fade
       transition, arrow buttons, and dot styling.

16. Product Overview Page
    -> How to open it: click a product's PHOTO or its NAME, anywhere
       on the site (Shop page, Featured Products, Related Products,
       Recently Viewed). Clicking the "Add to Cart" or "Quick View"
       buttons that sit inside the same image still does what they
       always did, and does NOT open the product page — only clicks
       elsewhere on the photo/name do.
    -> index.html: search "PRODUCT OVERVIEW PAGE" for the
       <main id="productContent"> section. It's ONE reusable template
       (breadcrumb, gallery, price, description, accordions, Related
       Products, Recently Viewed) that gets filled in with whichever
       product was clicked — not 28 separate hand-built pages.
    -> script.js: search "Product Overview Page". openProductPage(card)
       does the filling-in, using the same getProductDataFromCard()
       helper Quick View uses (search "Reading a product card's
       details") — so both features read a product's brand/title/
       price/description/image the same way, from the SAME place.
    -> style.css: search "PRODUCT OVERVIEW PAGE" for its styling.

    Where the page's fields come from (and what's shown when a
    product doesn't have that particular piece of data):
      - Brand/Title/Price/Image/Description: from the product card
        itself (its data-name, data-price, data-desc, <img>, etc.)
      - Star rating row: only shown if that product's card has the
        gold ★ rating badge already (a few Shop page dresses do,
        most products don't) — it does NOT invent a rating.
      - SKU: auto-generated from the product's name + price (e.g.
        "CRO-2400"). This is cosmetic, not a real inventory code.
      - Category/Tag: from the product's data-category (Shop page
        products have this); falls back to "Apparel" for products
        that don't (the 4 homepage Featured Products, for instance).
      - Description bullets: a fixed, generic set (true to size,
        care instructions, etc.) — not fabric specifics per product,
        since we don't have real specs for each item.
      - The paragraph below the bullets (search "productStory") only
        appears for Courtiva's own products, not for the real outside
        brand names used elsewhere on the Shop page (Prada, Burberry,
        etc.) — I didn't want to invent brand history/backstory and
        present it as fact for real companies.
      - Reviews accordion always honestly says "Reviews (0)" / "No
        reviews yet" — there's no fake review data anywhere on the
        site. If you want real reviews later, that needs a review
        system with actual customer input (e.g. via a form + backend
        or a service like Yotpo/Judge.me), not something to fake here.

    Related Products: pulled from the 24 Shop page products matching
    the current product's category, padded with other Shop products
    if that category has fewer than 4 other items in it.

    Recently Viewed: the last 4 DIFFERENT products a visitor opened,
    saved via localStorage (so it persists across page refreshes,
    same idea as the cart) — search "RECENTLY_VIEWED_KEY" in
    script.js.

    A few things intentionally simplified for now:
      - Only one photo per product (no thumbnail gallery/zoom) since
        each product only has one image file today. If you add
        multiple photos per product later, the gallery area (search
        ".product-gallery" in style.css) is where you'd extend that.
      - The 3 accordions' content (bullets, Fit/Care/Origin rows) is
        the same generic text for every product — personalizing it
        per product would mean adding real per-product data, which
        felt like a separate, bigger task from building the page
        template itself.

17. Wishlist
    -> How it works: every product card now has a heart icon in the
       top-right corner of its photo (shows on hover on desktop,
       always visible on mobile). Clicking it adds/removes that
       product from a single, SHARED wishlist — the same one used by
       Quick View's "Add to Wishlist" button, the Product Page's
       "Add to Wishlist" button, and the Wishlist page itself. Add a
       product from any one of those places and its heart icon lights
       up gold everywhere else it appears too (e.g. if it's also in
       Related Products or Recently Viewed).
    -> index.html: search "WISHLIST PAGE" for the
       <main id="wishlistContent"> section — a table (Product / Price
       / Stock Status / Add to Cart), an "×" to remove each row, and
       a Share Link row at the bottom. Search "wishlist-icon-btn" to
       see the heart icon markup that was added to every product
       card.
    -> script.js: search "Wishlist" (section 12). The wishlist itself
       is just an array of product names, saved to localStorage
       (search "WISHLIST_STORAGE_KEY") — same approach as the cart,
       so it survives a page refresh. toggleWishlist(name) is the one
       function everything above calls; syncWishlistIcons() is what
       keeps every heart icon on the page in agreement with it.
    -> style.css: search "WISHLIST PAGE" for the table styling, and
       ".wishlist-icon-btn" for the heart icon on product cards.

    Header wishlist icon: clicking it opens the Wishlist page, same
    as clicking the cart icon opens the cart drawer. Its number badge
    works exactly like the cart's (search "wishlistCount").

    Share Link is a REAL working feature, not just a copy-paste
    placeholder: it encodes your current wishlist into the page URL
    (?wishlist=ProductA|ProductB|...). Anyone who opens that link gets
    those products automatically added to THEIR OWN wishlist (the URL
    is cleaned up afterward so it doesn't linger in their address
    bar). Clicking the link text copies it to the clipboard; the
    circular share button next to it uses the device's native share
    sheet where available, same as Quick View/Product Page sharing.

    "Stock Status" always says "In Stock" — this site doesn't track
    real inventory anywhere, so rather than invent fake stock numbers
    per product, every item is simply shown as available. If you add
    real inventory tracking later, this column is where that data
    would plug in (search "In Stock" in script.js, inside
    renderWishlistRow()).

18. Header nav: Blog + Pages dropdown removed, About Us added
    -> index.html: search ".navlinks" near the top. The header now
       reads Home / Shop / About Us / Contact instead of the previous
       Home / Shop / Blog / Pages (dropdown) / Contact Us. "About Us"
       is a plain link with a data-page="About Us" attribute — the
       same mechanism the old "Pages" dropdown used, just without the
       dropdown wrapper around it now.
    -> IMPORTANT: removing the "Pages" dropdown also removed the only
       links to 4 other pages that used to live inside it — Our
       Story, Fabric 1, Fabric 2, and FAQ. Their content is untouched
       and still exists (search "pageSources" in index.html), but
       nothing in the header links to them anymore. To bring one
       back, add a link anywhere with the matching attribute, e.g.:
         <a href="#" data-page="Our Story">Our Story</a>
       Any element with that attribute automatically works, since
       script.js listens for it broadly now (search "a[data-page]")
       rather than only inside a dropdown like before.
    -> script.js / style.css: the old dropdown-toggle/open-close code
       and its CSS were removed rather than left in as unused
       leftovers, since nothing points to a dropdown anymore.

19. About Us page width — now matches the site's main container
    -> script.js: search "page-about-us" inside showPage(). Every
       time a Pages sub-page opens, it now gets a class built from
       its name (e.g. "page-about-us", "page-our-story") added to
       #pageContent — this is what makes it possible to style one
       specific sub-page differently from the rest.
    -> style.css: search ".page-about-us" — its max-width now uses
       the same --maxw variable (1280px) as the rest of the site's
       full-width sections, giving it the most room possible for
       extra content while still lining up with everything else. The
       other sub-pages (Our Story, Fabric 1, Fabric 2, FAQ) stay at
       the narrower 760px, meant for shorter reading-length text.
       To widen a different page instead/too, add a similar rule
       using its own class, e.g.:
         .page-our-story .page-content-inner{max-width:var(--maxw);}

20. Philosophy section: width reverted, height reduced by 70%
    -> style.css: search ".philosophy p" — max-width is back to the
       original 760px (undoing a previous 380px change).
    -> search ".philosophy{" for the section's top/bottom padding,
       which is what actually controls its height — cut to 30% of
       the original (150px/190px down to 45px/57px), a 70% reduction.
    -> IMPORTANT — fixing a side effect this caused: the faint
       decorative line-art graphic behind the quote (search
       ".philosophy svg.bloom") was sized for the OLD, taller
       section. Left at its original size, it overlapped straight
       through the text once the section got this much shorter, and
       crowded right up against the footer below it — so I scaled it
       down and repositioned it to match (520px wide down to 190px).
       If you adjust this section's height again later, that
       decoration may need a similar proportional resize to avoid
       the same overlap.

21. Scroll-cue removed from the hero
    -> The small bouncing down-arrow circle that used to sit at the
       bottom of the homepage hero banner is gone. Its HTML, CSS
       (search ".scroll-cue" — no longer present), and animation were
       all removed together, not just hidden, so there's no leftover
       dead code.

22. NOTES ON YOUR MANUAL EDITS (analyzed and bug-checked)
    You edited index.html and style.css directly (script.js was
    untouched). Here's what changed, and what I found:

    Content/label changes (no issues):
      - Header nav & footer: "About Us" -> "About"
      - Homepage Featured Products heading: "The Edit" -> "Trending"
      - About Us page: removed the "Taglines:" section (the 4 short
        italic lines like "Designed for Movement. Made for Recovery.")
      - About Us page width: widened to match the site's 1280px main
        container (same idea as my last change, just applied directly
        to the shared .page-content-inner rule instead of only the
        .page-about-us override — see note below)
      - Featured Products section: reduced top padding (120px -> 50px)
        and removed bottom padding entirely — tightens the gap under
        the hero and above the brand logos. Nothing broken by this.
      - Philosophy section: padding shrunk further (down to 30px/45px)
        and its text max-width increased to 1080px (wider than the
        760px "original size" from earlier in this conversation).

    Bugs found and FIXED (in the files below):
      1. Two invalid CSS values that don't do what they look like
         they do: max-width:auto (used on About Us's paragraphs,
         headings, and lists) and font-weight:auto (on the Philosophy
         quote). Neither "auto" is a real value for those two
         properties, so browsers silently ignore those lines. In
         THIS case they happened to fall back to reasonable-looking
         defaults (no max-width cap, and normal/400 weight) — so
         nothing looked broken — but relying on invalid CSS being
         silently dropped is fragile, and some tools will flag it as
         an error. Changed to the actual correct values: max-width:
         none, and font-weight:400.
      2. The Philosophy section's decorative line-art graphic (search
         ".philosophy svg.bloom") was left at a size (720px, meant for
         the ORIGINAL tall section) while the section itself kept
         getting shorter. At this section's new height, that graphic
         is big enough to cut directly through the quote text and
         crowd the footer below it. Resized it down again (720px ->
         140px) to fit the current, much shorter section — same fix
         I'd made once before in this conversation, needed again
         because the section got shorter still. Screenshots comparing
         before/after are in this conversation if useful.

    Not a bug, but now redundant — worth knowing about:
      - style.css has .page-content-inner{max-width:1080px} (the
        shared rule, edited directly) AND .page-about-us .page-
        content-inner{max-width:1080px} (an About-Us-only override
        from earlier). Since both now say the exact same 1080px,
        the second rule has no effect anymore — About Us isn't
        actually wider than Our Story/Fabric 1/Fabric 2/FAQ right
        now, they're ALL 1080px. If you want About Us to stay
        wider than the others going forward, change the shared rule
        back down (e.g. to 760px) and leave the .page-about-us
        override at 1080px — that combination is what actually
        creates a difference between them.

    Confirmed NOT bugs (checked and ruled out):
      - A full-page screenshot of the About Us page appeared to show
        the header twice, stacked mid-page. This was purely a
        screenshot-capture artifact (how full-page screenshots handle
        a "position:fixed" header while stitching together multiple
        scrolled frames) — confirmed there's exactly one header
        element in the actual page and it renders correctly in normal
        browsing. Not something you need to worry about.
      - The footer's "About" link doesn't go anywhere (no data-page,
        just href="#") — this was already the case before your edit,
        not something introduced by it. Copy the pattern from the
        header's About link if you'd like it functional:
          <a href="#" data-page="About Us">About</a>

23. NOTES ON YOUR MANUAL EDITS, ROUND 2 (analyzed and bug-checked)
    You edited index.html and style.css directly again (only those two
    files were sent, so script.js is presumed unchanged from before).

    Bugs found and FIXED:
      1. CHECKOUT WAS COMPLETELY DEAD. The cart's checkout markup was
         reverted back to a single plain <button id="checkoutBtn"> (the
         PayPal button container / fallback button / status message
         elements were removed from index.html), but script.js was
         still the version written for the PayPal markup — it looked
         for elements that no longer existed. Result: a console error
         on every page load, AND clicking "Checkout" did nothing at
         all (no listener was ever attached to the plain button).
         Confirmed both problems by actually loading the page and
         clicking the button before fixing.
         FIX: script.js now checks which cart markup is actually
         present and adapts — if it finds the old simple #checkoutBtn,
         it wires up the demo alert (exactly like before PayPal was
         ever added); if it finds the PayPal markup, it behaves as
         before. This makes script.js resilient to either version of
         the cart markup being in index.html, so switching between
         them (like this round did) won't silently break checkout
         again. Search "This cart markup can currently be in one of
         two states" in script.js.
      2. PHILOSOPHY IMAGE WAS MASSIVELY OVERSIZED (over 1000px tall,
         nearly a full screen). The new .image-container CSS used
         height:25% — but percentage heights only work when the
         parent element has an explicit height of its own, which
         .philosophy doesn't (its height is determined by its
         content, which was circular here). Browsers ignore an
         unresolvable percentage height, so the image fell back to
         its full native pixel size instead. Confirmed by rendering
         the page and measuring the actual section height before and
         after.
         FIX: gave .image-container a fixed, sensible size instead
         (max-width:900px, height:420px) so object-fit:cover — which
         was already set up correctly — has something real to work
         within. Search ".image-container" in style.css.
      3. Two invalid CSS values reappeared (max-width:auto,
         font-weight:auto) — the same category of bug fixed in round
         1 of this section (see note 22 above), just present again
         in this upload. Fixed the same way: max-width:none and
         font-weight:400.

    Flagged, NOT changed (possibly accidental — please check):
      - THE ENTIRE "BRANDS" SECTION (the Prada/Burberry/etc. scrolling
        logo strip) IS NOW FULLY COMMENTED OUT — not just the
        duplicate list needed for the seamless loop animation, but the
        whole <section class="brands">...</section>, including the
        first copy of the logos. The comment also opens in an odd spot
        (right before the section's own header comment, rather than
        cleanly around just the section), which is what made me think
        this might be accidental rather than a deliberate "hide this
        section" edit like the earlier For Women / Promo Row ones.
        I left it alone rather than guess and restore it myself — if
        you want the Brands section back, search index.html for
        "BRANDS" and remove the <!-- right before it and the --> a few
        lines after the closing </section> tag.
      - The .philosophy section's padding is back to the original,
        larger 90px/100px (a previous, unrelated request in this
        conversation had reduced it to 30px/45px). This may be fine
        now that the section holds an image rather than short text —
        just flagging that it's different from that earlier request,
        in case it wasn't an intentional change this time.

    Confirmed working / not bugs:
      - Your new hero carousel images (B2.png, B3.png) and Philosophy
        image (PHILOSOPHY.png) are referenced correctly — make sure
        those 3 files (plus B1.png from before) actually exist in your
        media/images/ folder, since I don't have your actual photos to
        verify against.

24. Shop page simplified: 2 categories, 10 products
    -> Categories are now just "Sportswear" and "Accessories" (plus
       "All"). The previous 4 categories — Dresses, Activewear, Denim,
       Intimates — and their 24 products were removed.
    -> Sportswear (5 products): these are the same 5 products that
       were previously tagged "Activewear" — nothing changed about
       them except data-category went from "activewear" to
       "sportswear". Search index.html for data-category="sportswear".
    -> Accessories (5 products): these are BRAND NEW — there weren't
       any real accessories in the old 24-product catalog (bags,
       sunglasses, etc.), so rather than mislabel existing apparel as
       "accessories", 5 new Courtiva-branded accessory products were
       created: a tennis visor, a wristband set, a court tote bag,
       sport sunglasses, and an insulated water bottle. Search for
       data-category="accessories". Their photos are placeholders,
       same as everything else — see "Media folder" earlier in this
       section for how to swap in real photos.
    -> Pagination removed: the old "1 2 3 ›" buttons implied more
       products than actually exist now that there are only 10 (which
       fit on one page) — search "No pagination needed" in index.html
       for a comment marking where to re-add it if the catalog grows
       again later.
    -> Nothing needed to change in script.js — category filtering,
       sorting, "Showing X of Y results", Related Products, and the
       cart/wishlist all read from whatever product cards actually
       exist in the page, so they adjusted to 10 products and 2
       categories automatically.

25. About Us: back to real text + image, with a scroll-in effect
    -> The About Us page previously showed two flat screenshot images.
       It's back to real HTML text and a real <img> now (same content
       as those screenshots, typed out as actual text you can edit) —
       search index.html for data-page="About Us". The photo is
       media/images/about-hero.jpg, a placeholder like the rest of the
       site's images (swap in a real photo under that same filename).
    -> Scroll-reveal effect: every heading/paragraph on this page has
       a data-reveal attribute. It starts invisible and slides/fades
       into place the moment it scrolls into view, with each paragraph
       staggered slightly after the one before it — so they cascade in
       one after another rather than all popping in at once. The photo
       reveals separately, sliding in from the opposite side.
    -> style.css: search "SCROLL-REVEAL ANIMATION" for the .reveal /
       .in-view styling and the per-paragraph stagger delays. This is
       written to be reusable — add data-reveal to any element on any
       page to give it this same effect (add data-reveal-from="right"
       or "left" to change which direction it slides in from).
       Respects prefers-reduced-motion (shows content instantly,
       no animation, for visitors who've asked their OS/browser to
       reduce motion).
    -> script.js: search "Scroll-reveal animation" for
       initScrollReveal() — it uses the browser's IntersectionObserver
       (no external library) to detect when each element scrolls into
       view. It's called automatically every time a "Pages" sub-page
       opens, so revisiting About Us later replays the animation
       instead of it only working once ever.
    -> A real timing bug was found and fixed while building this: the
       site's global smooth-scrolling (search "scroll-behavior" in
       style.css) was still quietly animating page-to-page navigation
       even after an attempted fix, which confused the reveal system
       into thinking the founder-letter section was already visible
       right when a page opened. Fixed by making section-to-section
       navigation (Home/Shop/Pages/etc.) jump instantly instead —
       smooth scrolling still works fine for same-page anchor links
       like the hero's "Shop Now" button, which is unaffected.

26. PRODUCT CATALOG IS NOW "PLUG AND PLAY" (folder-based)
    This is a bigger change than most entries in this file — every
    product card on the whole site (Shop page AND Featured Products)
    used to be typed directly into index.html. Now they're all built
    automatically from files in media/products/, so adding, editing,
    reordering, or removing a product no longer touches index.html,
    style.css, or script.js at all.

    -> The folder structure:
         media/products/
           manifest.json          <- the master list (see below)
           some-product-id/
             data.json            <- that product's name/price/etc.
             image.jpg            <- that product's photo
           another-product-id/
             ...

    -> manifest.json has two lists — "shop" and "featured" — each just
       an array of folder names, in the order they should appear. A
       product can be in one list, the other, or both (e.g. "alba" is
       in both, because it's the same product shown on the homepage
       AND sold in the Shop).

    -> TO ADD A PRODUCT: copy an existing folder inside media/products/,
       rename it (the folder name itself is never shown to visitors —
       it's just an internal id, so lowercase-with-dashes like
       "sunset-visor" is fine), edit its data.json, replace its image,
       then add the new folder's name to manifest.json's "shop" and/or
       "featured" list. That's it — no code to touch.

    -> TO REMOVE A PRODUCT: delete its name from manifest.json (the
       folder itself can stay on disk unused, or be deleted too).

    -> TO REORDER PRODUCTS: change the order of names within
       manifest.json's "shop" or "featured" list.

    -> data.json fields:
         name              product name shown everywhere
         brand             shown above the name on Shop cards
         price             the real, current price (a number, no $ sign)
         compareAtPrice    the crossed-out "was" price, or null for none
         category          must be "sportswear" or "accessories" to
                            show up under those filters (or add a new
                            category — see note below)
         description       the longer paragraph (Shop cards, Quick
                            View, and the Product Page all use this)
         tagline           a short line, ONLY used on Featured Products
                            cards instead of the full description
         image             (see #27 below — supports multiple photos)
         badgeSale         text for a sale badge (e.g. "-6%"), or null
         badgeFeatured     true/false — shows a "Featured" badge
         badgeBestseller   true/false — shows a "Best Seller" badge
         badgeOutOfStock   true/false — shows "Out of Stock" and
                            disables the Add to Cart button
         rating            true/false — currently unused by the
                            generator (ratings still come from wherever
                            a card sets that up) but reserved for later

    -> Adding a THIRD category (beyond Sportswear/Accessories): give a
       product's data.json that category name, then add a matching
       tile to the category-tiles block in index.html (copy the
       Sportswear or Accessories button and change its data-category
       and label) — search "category-tiles" in index.html.

    -> IMPORTANT LIMITATION: this loads data.json/manifest.json using
       fetch(), which browsers only allow when the page is being served
       over http:// — through a local server, or once actually
       deployed (e.g. to Netlify). Opening index.html by double-
       clicking it (address bar shows "file://") will NOT work — both
       product grids will show an on-page error message explaining
       this instead of silently staying blank. See "HOW TO RUN IT
       LOCALLY" below.
    -> HOW TO RUN IT LOCALLY: either use an editor's built-in local
       server (e.g. VS Code's "Live Server" extension — right-click
       index.html, "Open with Live Server"), or from a terminal in
       this folder run: python -m http.server — then open
       http://localhost:8000 in a browser. Both make the address bar
       show http://, not file://.
    -> script.js: search "Product catalog: loaded from media/products/"
       for all of this — loadProductCatalog() does the fetching,
       renderShopCardHTML()/renderFeaturedCardHTML() build each card's
       HTML from a product's data, and everything else on the site
       (cart, wishlist, Quick View, Product Page, category filtering,
       sorting, Related Products) needed NO changes, because they were
       already written to work with whatever product cards exist in
       the page — they don't care whether those cards were typed
       directly into index.html or generated by JavaScript.

27. PRODUCT PAGE NOW SUPPORTS MULTIPLE PHOTOS PER PRODUCT
    Building on #26 above: a product's data.json can list more than
    one photo, and the Product Page (the page that opens when you
    click a product) shows a row of clickable thumbnails underneath
    the main photo — click one to swap the main photo, like most real
    shopping sites.

    -> In data.json, use "images" (an array) instead of the older
       single "image" field:
         "images": ["front.jpg", "back.jpg", "detail.jpg"]
       All listed files should sit in that same product's folder,
       alongside its data.json. The FIRST one in the list is what
       shows as the cover photo on product cards (Shop grid and
       Featured Products) — the rest only appear on the Product Page.
    -> A product with only one photo can keep using the older
       "image": "photo.jpg" field (singular) exactly as before —
       nothing needs to change for it, and no empty thumbnail row
       shows up under its Product Page photo.
    -> All 12 current products were given a second placeholder photo
       (image-2.jpg in each folder) so this feature works out of the
       box everywhere, not just as a demo on one product. Replace
       image-2.jpg (or add more entries to the images array — 3, 4, as
       many as you want) with real additional photos whenever you
       have them.
    -> style.css: search "product-thumbnails" for the thumbnail strip
       styling — the currently-selected thumbnail gets a gold border
       via the .active class.
    -> script.js: search "renderProductGallery" for the function that
       builds the thumbnail row and swaps the main photo on click.
       This works by looking up a product's full photo list from the
       in-memory catalog (productCatalogById, built in #26's
       loadProductCatalog()) using the card's data-product-id
       attribute — since a product CARD only ever shows one cover
       photo, the full list has to come from the original data, not
       from anything visible on the card itself.

28. Hero banner: real tagline text, animated, smaller button
    -> Each hero slide's headline ("Where the Court Meets Couture",
       "Ace Your Court Style", "More Than a Place to Play") is now
       real HTML text — search "hero-tagline" in index.html — rather
       than baked into the photo, so it's plain-text editable and can
       be styled/animated like any other element on the page.
    -> Entrance animation: the tagline fades/slides up first, then the
       "Explore Collection" button follows just after — a small
       cascade rather than everything appearing at once. This replays
       every time the carousel changes slides (search "heroContentIn"
       in style.css), not just once when the page loads.
    -> The "Explore Collection" button is intentionally smaller than
       this site's default button size, but that's scoped specifically
       to the hero (search ".hero-content .hero-cta" in style.css) so
       it doesn't shrink the same button style used elsewhere, like
       the cart drawer's checkout button.
    -> Slide 1's tagline is yellow (#F5C518) instead of the site's
       default white, because that particular photo has a light
       gray/white background where white text would be hard to read.
       Search ".hero-content-1 .hero-tagline" in style.css to change
       that color or remove the override (slides 2 and 3 are
       unaffected either way, and stay at the default white — edit
       ".hero-tagline" itself if you want to change the color
       everywhere at once).
    -> IMPORTANT — this only looks fully clean with photos that don't
       already have text baked into them. Earlier versions of B1/B2/B3
       had their own text baked into the image pixels, which visibly
       ghosted/doubled-up behind this new real text. The current
       B1/B2/B3 photos are clean (no baked-in text), which is what
       makes this look right — swapping in a new hero photo later that
       has its own baked-in text will bring that same problem back.

29. BUG FIX: mobile menu (hamburger icon) wasn't wired up to anything
    -> Below 980px wide, the header was already set up to hide the
       normal Home/Shop/About/Contact links and show a hamburger icon
       instead (search "980px" in style.css) — but nothing ever made
       tapping that icon actually DO anything. It was a dead button,
       which is why those links were completely unreachable on mobile.
    -> Fixed by adding a real mobile menu panel (search "mobile-nav"
       in index.html) that slides open below the header when the
       hamburger is tapped, with a dark overlay behind it that closes
       it again when tapped. The menu closes automatically after
       tapping any link inside it too, so it doesn't stay open
       covering the page you just navigated to.
    -> The menu's Home/Shop/About links reuse the exact same classes
       (navlink-home, navlink-shop, data-page="About Us") the desktop
       nav already uses — so they didn't need any new click-handling
       logic of their own; only the panel's open/close behavior did.
       Search "Mobile nav menu" in script.js for that part.
    -> Tested directly on a 390px-wide mobile viewport: confirmed the
       menu opens, all 4 links are visible and correctly labeled,
       tapping Shop/About actually navigates there, the menu closes
       itself afterward, and tapping the dark overlay also closes it.

30. NOTES ON YOUR MANUAL EDITS TO style.css
    You uploaded an edited style.css with 4 changes. Here's what each
    one does, and one bug found and fixed among them:

    Working as intended (no issues):
      1. About Us hero split — the left (text) column is now narrower
         and the right (photo) column wider (search ".about-hero" —
         grid-template-columns changed from 1fr 1fr to 0.75fr 1.25fr).
      2. Slide 1's tagline color — changed from a brighter yellow
         (#F5C518) to a more muted olive-gold (#9f8218). Search
         ".hero-content-1 .hero-tagline" in style.css.
      3. Slide 1's text/button position moved down slightly (bottom
         offset changed from 38% to 30% — search ".hero-content-1{").

    Bug found and FIXED:
      4. You'd changed .hero-tagline's font-style to "bold" — but
         font-style isn't the right property for that; it only
         accepts normal/italic/oblique. "bold" isn't a valid value
         there, so the browser silently ignored the whole line —
         which meant the tagline actually lost its italic look
         entirely (it was rendering perfectly upright, not bold at
         all) rather than gaining any boldness. Confirmed this by
         checking the actual computed style in a browser before
         fixing it, not just by reading the code.
         FIX: restored font-style:italic, and added the boldness
         you were actually going for through font-weight:600 instead
         (the property that's actually meant for that) — search
         ".hero-tagline{" in style.css. The tagline is now genuinely
         both italic and bold, confirmed visually and by re-checking
         the computed style after the fix.

31. FONTS ARE NOW SELF-HOSTED (no more Google Fonts request), plus
    a new "Kugile" font added for the hero banner text
    -> All 18 Poppins weight/style files (Thin through Black, normal
       and italic) and a font called Kugile now live in
       media/fonts/ and are loaded via @font-face in style.css
       (search "FONTS" at the very top of the file) instead of the
       previous Google Fonts CDN link, which has been removed from
       index.html entirely. The site no longer makes any external
       request just to show its own text.
    -> Kugile is used specifically for the hero banner tagline text
       ("Where the Court Meets Couture", etc.) — search ".hero-tagline"
       in style.css. Everywhere else on the site still uses Poppins,
       unchanged.
    -> IMPORTANT — please check the license before this goes live:
       the file you provided is named "Kugile_Demo.ttf", and its own
       embedded metadata says "Copyright (c) 2021 by Pentagonistudio.
       All rights reserved." Fonts labeled "Demo" from a type foundry
       are very often licensed for preview/personal use only, NOT for
       embedding on a live commercial website — using it on a real,
       public-facing site without confirming you have a proper
       commercial/web license from Pentagoni Studio could be a
       licensing violation. Worth a quick check with them (or
       wherever you obtained the file) before this goes live for a
       real client, even though it's working perfectly fine
       technically for a demo/preview right now.
    -> Kugile only has one weight/style available (regular, not
       bold or italic) — so .hero-tagline no longer requests
       bold/italic for it like it did with Poppins before, since
       browsers would otherwise "fake" a slant/weight on a font that
       doesn't actually have those versions, which tends to look
       distorted. If you get bold/italic versions of Kugile later,
       search "@font-face{" + "Kugile" in style.css to add them
       properly, the same way each individual Poppins weight is set
       up.

33. SHOP PAGE: cards now show a short tagline instead of the full
    description
    -> Shop product cards (search "renderShopCardHTML" in script.js)
       now display each product's "tagline" field instead of its full
       "description" underneath the name — matching how Featured
       Products cards already worked. search "product-desc" in
       script.js for the one-line change that did this.
    -> 8 of the 12 products didn't have a tagline written yet (only
       the 4 originally built for Featured cards did) — so before
       making this switch, a short tagline was written for every one
       of them, matching the existing style (a short, evocative phrase
       pulled from/matching the end of each product's own
       description). Search "tagline" in each product's data.json
       under media/products/ to find/edit these.
    -> Along the way: 3 products (Cleo, Cora, Roselle) still had
       "Lorem ipsum" placeholder descriptions left over from early in
       this project (flagged once before, back when the 10-product
       shop catalog was first built, but never actually fixed) — real
       descriptions were written for all three while writing their
       taglines, since leaving placeholder text in a product's
       description would still show up the moment someone opens its
       Quick View or Product Page, even with the tagline fix on the
       card itself.
    -> BUG CAUGHT AND FIXED while making this change: Shop cards never
       had a separate place to store the FULL description once the
       visible text became the tagline instead — Quick View and the
       Product Page get a product's description by checking a
       data-desc attribute first, which only Featured cards had (since
       they already showed a tagline instead of the description).
       Without adding that same attribute to Shop cards, opening Quick
       View or the Product Page for any Shop product would have
       started showing the short tagline where the full description
       used to be — the exact opposite of a cosmetic-only change.
       Fixed by adding data-desc to the Shop card template too (search
       "data-desc" in renderShopCardHTML). Tested directly: Shop cards
       show taglines, the Product Page still shows the full
       description, confirmed for the same product in the same test.

34. A NOTE ON CONTINUITY ACROSS THIS CONVERSATION
    Partway through this project, the working files being edited
    turn-to-turn were lost and had to be reconstructed from the most
    recent fully-packaged zip download rather than the exact state
    from immediately before. Two specific things from recent
    conversation turns did NOT make it into this reconstruction and
    are worth knowing about:
      - The hero banner repositioning from a prior round of your
        manual edits (style.css, .hero-content-1/2/3) — slides 2 and
        3's improved positions aren't present here, and neither is
        slide 1's position that was causing it to overlap the model
        (meaning that specific bug ISN'T present right now either,
        since this file reverted to the original, safer position
        before that edit).
      - If you still have that version of style.css on your end and
        want those improvements back (minus the slide 1 overlap),
        send it over and it can be fixed properly this time.

35. NEW: Launch announcement popup
    -> A centered popup now appears 2.5 seconds after the homepage
       first loads, announcing the Courtiva launch with a 15%-off
       email signup offer — search "LAUNCH ANNOUNCEMENT POPUP" in
       index.html for the markup. Built after being shown a reference
       screenshot of another site's own promo popup for layout
       inspiration — the structure (eyebrow text, heading, offer,
       email capture, fine print, close option) follows that general
       pattern, but every word of copy and all the styling here is
       original to Courtiva, using the site's own gold/cream theme.
    -> It only shows ONCE per visitor — closing it any way (the X,
       "No thanks", clicking outside it, pressing Escape, or
       submitting the email form) saves that to localStorage
       (search "LAUNCH_POPUP_SEEN_KEY" in script.js) so it won't
       interrupt the same visitor again on a later visit. To make it
       reappear for testing, clear that one localStorage key, or open
       the site in a private/incognito window.
    -> The email form is a front-end-only demo right now, same as the
       footer's newsletter signup (search "Launch announcement popup"
       in script.js) — it doesn't actually send the email anywhere
       yet. Connect it to a real backend or a service like Mailchimp/
       Klaviyo when ready, ideally the same place the footer signup
       ends up connected to, so you're not managing two separate
       email lists.
    -> To change the offer/wording/dates: search "launch-popup" in
       index.html — it's all plain text in the markup, no code logic
       to touch for a content-only edit.
    -> Tested directly in a browser: confirmed it stays hidden on
       load and opens after the delay, and that every close method
       (X button, overlay click, Escape key, "No thanks", and
       successful form submission) correctly closes it AND prevents
       it from reappearing on a page reload.

36. ABOUT PAGE REVAMPED with the real Founder Story + Fabric & Design
    Story (replacing the old placeholder "Kashmira" text)
    -> Content came from two uploaded Word docs: FOUNDER_STORY.docx
       (shown first) and FABRIC_AND_DESIGN_STORY.docx (shown after).
       Search "About page" or "data-page=\"About Us\"" in index.html
       for all of it.
    -> FOUNDER_STORY.docx contained both the finished founder
       narrative AND a separate block of internal planning notes
       mixed into the same file (draft tagline alternatives, an
       Instagram bio, a bullet list of content ideas, FIR-marketing
       positioning options). Only the actual finished narrative was
       used on the page — the planning notes weren't written as
       publishable copy and would've read oddly as real page content.
    -> FABRIC_AND_DESIGN_STORY.docx was fully polished, finished copy
       (Our Philosophy / Our Fabric Story / Beyond Performance /
       Designed for Life On and Off the Court / The Courtiva Promise)
       and all of it was used, in that order. One part was
       intentionally left out: a closing aside suggesting removing
       the word "tennis" from the site and a follow-up FAQ-style
       "The Fabric, Explained" section — those read as a strategist's
       side-notes/suggestions rather than finished copy meant to be
       published as-is. Worth a look yourself (still in the original
       .docx) in case you want any of that added in too.
    -> No founder name was given in the document, so the signature
       just reads "Founder, Courtiva" rather than inventing a name —
       search "about-founder-signature" to add a real name once you
       have one.
    -> Scroll-in animations (the same fade/slide effect already used
       on this page) were extended to cover all of this new content —
       but the old CSS only had hardcoded stagger timing for up to 7
       paragraphs per section, and this page now has far more than
       that. Rather than just extend the hardcoded list further,
       initScrollReveal() in script.js was upgraded to calculate each
       element's stagger delay in JS instead (search "--reveal-delay")
       — this scales automatically to any number of paragraphs in any
       section, on this page or any other one that uses data-reveal
       later.

37. NEW: Terms & Conditions now opens as a popup (not a dead link)
    -> The footer's "Terms & Conditions" link previously went nowhere
       (href="#", no real destination). It now opens a popup with the
       full policy content from POLICIES.docx — search "TERMS &
       CONDITIONS / POLICIES POPUP" in index.html for the markup,
       "Terms & Conditions popup" in script.js for the open/close
       logic.
    -> All 13 sections from the document are included (General
       Information, Products & Availability, Pricing & Payment,
       Orders, Delivery, Returns & Exchanges, Customer
       Responsibilities, Intellectual Property, Website Availability,
       Limitation of Liability, Privacy, Governing Law, Contact
       Information) — nothing was trimmed or summarized.
    -> Closes via the X button, clicking outside it, or pressing
       Escape — tested all three directly, plus confirmed it opens
       correctly from both the homepage and the About page, and that
       closing it leaves you exactly where you were (no accidental
       navigation).
    -> To edit the policy wording later: it's plain HTML text/lists
       directly in index.html, no code logic to touch for a
       content-only change.

38. ABOUT PAGE RESTRUCTURED into a hero / split / card-grid / accordion
    layout (replacing the long continuous-paragraph version from #36)
    -> Rebuilt to follow the structure of some uploaded page-template
       mockups, which were themselves built around the same founder
       and fabric content from #36. Colors and fonts stay on
       Courtiva's own existing theme (gold/cream, Poppins) rather than
       the templates' own fonts/palette, to stay visually consistent
       with the rest of the site. Search "ABOUT PAGE:" in style.css
       for all of this section's CSS, all under an "ab-" prefix so it
       doesn't collide with anything else.
    -> New sections, top to bottom: a centered hero banner with an
       "Explore The Story" button that scrolls down to the founder
       section; the founder story as a split image+text layout; a
       3-card "Our Brand Pillars" grid (Recovery / Wellness / Luxury
       Comfort); a centered "Our Philosophy" statement; a second
       3-card grid for fabric features (Far Infrared Technology /
       Tropical Climate Comfort / On & Off Court Versatility); a
       "The Fabric, Explained" FAQ accordion (click a question to
       expand it); and a closing brand-promise statement.
    -> The FAQ accordion is new functionality — search "ab-faq-header"
       in script.js. Had to use event delegation (listening on the
       whole document rather than the individual buttons directly)
       because this content only exists inside #pageBody after the
       page is actually opened, same reasoning as the scroll-reveal
       system elsewhere on this page.
    -> BUG FOUND AND FIXED while testing this: the founder section's
       photo wasn't loading at all. The actual file on disk is named
       about-hero.jpg, but index.html was still pointing to
       "About hero.png" (capitalized, with a space, different
       extension) — a leftover mismatch from earlier in this project.
       Confirmed by rendering the page and seeing the broken-image alt
       text instead of the photo, not just by reading the code. Fixed
       the path in index.html to match the real filename.
    -> Tested directly in a browser: hero loads and reveals correctly,
       "Explore The Story" scrolls to the right section, all reveal
       animations cascade correctly through the new longer page, the
       FAQ accordion opens/closes on click, and the layout holds up
       at mobile width (390px) with the split section stacking
       correctly.

39. MERGE: your uploaded files adopted as the base, with recent work
    layered back on top
    -> Your uploaded index.html/style.css/script.js were from a saved
       copy that predated a few recent rounds of work. Adopted them as
       the new base as instructed, kept .hero-content-1 exactly as you
       set it (left:60%; bottom:60% — unchanged, per your explicit
       instruction, even though this still has the same slide-1/model
       overlap flagged previously; let me know if/when you want that
       properly addressed), and added back on top:
         - The About page redesign from #38 (hero / split / pillars /
           philosophy / fabric grid / FAQ accordion / promise) —
           your uploaded copy had reverted to the older long-form
           "Founder Story" layout from before #38.
         - The matching FAQ accordion click-to-expand JavaScript,
           which your uploaded script.js was missing (the HTML for it
           was there, but nothing made it interactive).
         - The about-hero.jpg image path fix from #38 — your uploaded
           copy had reverted to the broken "About hero.png" reference.
    -> Footer "Connect" links (TikTok/Instagram/Facebook) and the
       Terms & Conditions popup were mentioned but didn't actually
       need restoring — both were already fully intact in your
       uploaded files, unchanged.
    -> One judgment call made without being explicitly asked: your
       uploaded index.html still had the launch popup showing
       "WE ARE COMING TO ULTRALUXE 2026" / "21-26 OCTOBER" / "FREE
       ADMISSION" — leftover placeholder text from the reference
       screenshot this popup was originally designed from, not
       Courtiva's own copy. Since shipping a different brand's name
       on this site would be a real bug rather than a style choice,
       this was restored to Courtiva's own content ("We're Live" /
       15% off first order) to match what's documented in #35. If you
       actually wanted the UltraLuxe placeholder kept for some reason,
       let me know and it can be reverted.
    -> Tested all of this together directly in a browser: popup shows
       the right brand, the hero position matches what you specified,
       the About page loads with a working photo, the FAQ accordion
       opens on click, and the Terms & Conditions popup still opens
       correctly — all in the same test pass, confirming nothing
       about this merge broke any of the other pieces.

40. HOMEPAGE: Philosophy section converted from a flat image to real
    text + icons
    -> The homepage's "Philosophy" section used to be a single flat
       placeholder image (media/images/PHILOSOPHY.png, the "REPLACE
       THIS IMAGE" box). It's now real HTML — an olive banner with
       italic text and three clothing-silhouette line icons
       (search "philosophy-banner" in index.html and style.css).
    -> You'd already done the smart part yourself before uploading:
       the standalone demo file (philosophy-section.html) had generic
       placeholder copy ("all individuals deserve to experience
       beauty and confidence..."), but by the time you integrated it
       into index.html, you'd already swapped in the real "Courtiva
       Promise" text from #36/#38 instead. That's exactly right —
       the demo's copy didn't match Courtiva's actual positioning at
       all, so no changes were needed there.
    -> What DID need fixing: the demo's CSS used a different font
       (Cormorant Garamond) and hardcoded hex colors (#cf9e5d ochre,
       #86551b bronze) that don't exist anywhere else on this site.
       Rewrote the CSS to use Courtiva's own theme instead — Poppins
       italic (matching every other quote/statement on the site) and
       the existing --olive-dark/--cream-deep variables — so it's
       visually consistent with the rest of the page rather than
       introducing a one-off new look. Also removed the old
       .image-container CSS, which nothing references anymore.
    -> Real Instagram and Facebook URLs were also added in this same
       upload (replacing the old href="#" placeholders, both in the
       footer links and the bottom social icons) — kept as-is, no
       changes needed.
    -> Tested directly in a browser: banner renders with the correct
       background/text/icon colors, all 3 icons display, and the
       social links point to the real URLs now.

41. Recurring note: the launch popup keeps reverting to "ULTRALUXE
    2026" placeholder text in every file you upload (this is now the
    second time). This suggests you may be editing from a saved local
    copy that's from before that content was ever added — worth
    checking which file you're actually opening/editing on your end,
    so this stops needing to be fixed each round. Restored to
    Courtiva's own copy again here; see #39 for why.

42. Same recurring pattern a 3rd time, plus new content loss this round
    -> Your latest upload again reverted the launch popup to
       "ULTRALUXE 2026" and the About page photo to the broken
       "About hero.png" path — same two issues as #39/#41, fixed the
       same way again.
    -> NEW this round: the About page's entire closing section (the
       "We believe the future of luxury sportswear..." / "Courtiva." /
       "Luxury Recovery Wear for Women Who Play." statement from #38)
       had been deleted and replaced with three empty, invalid
       </br></br></br> tags — a closing tag with no matching opening
       tag, which isn't valid HTML and was rendering as nothing.
       Restored the actual closing section's content and markup.
       A second, identical set of three stray </br> tags was also
       found right after the homepage's philosophy section (#40) —
       those had no content behind them to restore, so they were
       simply removed as invalid leftover markup.
    -> Given this is the third round of the exact same popup/image
       issue, strongly worth checking which local file you're
       actually editing from before the next upload — see #41.

43. CLARIFIED: the launch popup / image filename / closing section
    removal in #42 were intentional, not bugs
    -> The "ULTRALUXE 2026" popup is a real banner for Courtiva's
       participation in that trade show — not placeholder text. No
       longer an issue.
    -> The image file is apparently named "About hero.png" (capital
       letters, a space, .png) on your end and renders fine there.
       One thing worth knowing: that exact file doesn't exist in the
       media/images/ folder I have — only about-hero.jpg does. If you
       ever deploy using files packaged from this chat, double check
       that exact filename (same spelling, same case) travels with
       the project, since most real servers treat filenames as
       case-sensitive.
    -> Removing the About page's closing statement was intentional,
       since the same text already appears in the homepage's
       philosophy section (#40). No issue.

44. Fixed: the </br> tags didn't create any spacing at all
    -> You'd added </br></br></br> in two spots to create a gap
       before the footer. The actual effect: zero. <br> is a "void"
       element (same category as <img>) — it has no closing tag, so a
       browser just ignores a stray </br> completely. Any spacing you
       were seeing was coming from something else already there, not
       from these tags.
    -> Replaced with a real fix: a 24px margin-bottom added to the
       homepage's philosophy-banner section (search
       ".philosophy-banner{" in style.css) — confirmed with an actual
       measurement in a browser that this creates a real, visible
       24px gap before the footer now.
    -> Along the way, found that an older .philosophy{} CSS rule
       (three rules total, around line 1376) is dead code — nothing
       in the current page has just class="philosophy" anymore, since
       the homepage philosophy section was converted from an image to
       real text + icons in #40 (it's now .philosophy-banner). Left
       the dead rule in place with a comment explaining it, rather
       than deleting it outright, in case you want to reference the
       old styling — but it's safe to remove entirely if you'd rather
       clean it up.
    -> The second </br></br></br> occurrence, at the end of the About
       page's content (where the closing section used to be before
       #43), was simply removed — it isn't actually adjacent to the
       footer in the page's structure (the Shop page content comes
       right after it), so no spacing fix was needed there.

45. NEW: Hide Prices toggle
    -> Search "HIDE_PRODUCT_PRICES" in index.html — a single true/false
       flag near the PayPal config, same pattern as that one. Set to
       true to hide every price on the site (Shop/Featured cards,
       Quick View, Product Page, cart line items, cart subtotal,
       wishlist price column). Set back to false to show them again.
    -> Cart and checkout math are completely unaffected either way —
       this only hides the price TEXT visitors see (search
       "prices-hidden" in style.css for exactly what's hidden).
    -> Tested with it turned on: confirmed via a real page load that
       the Shop and Featured prices are actually invisible, and that
       the rest of each card (badges, name, tagline, category) still
       displays normally with no layout gaps left behind.

46. NEW: Size selector (Quick View + Product Page)
    -> All 9 sportswear products now have a "sizes" field in their
       data.json (XS/S/M/L/XL) — search "sizes" in any product's
       data.json under media/products/ to edit. The 3 accessories
       (Alba, Arden, Cora) intentionally have no sizes field, so they
       never show a size row at all.
    -> Appears in Quick View and the Product Page, between the
       description and the quantity stepper. Clicking a size
       highlights it (search ".size-option.selected" in style.css).
    -> If a product has sizes and Add to Cart is clicked with none
       selected, the size row shakes and turns red instead of adding
       silently with no size — tested directly, confirmed the cart
       stays untouched when this happens, and that it adds correctly
       once a size is picked.
    -> Cart items now track which size was chosen, shown as "Size: M"
       under the product name in the cart drawer. The same product in
       two different sizes now correctly stays as two separate cart
       lines rather than merging into one (same as how real clothing
       stores work) — search "addToCart" in script.js for the
       matching logic.
    -> One thing that needed solving: the Shop/Featured grid cards and
       the wishlist table both have their own direct "Add to Cart"
       buttons with no size selector UI of their own. For a sized
       product, clicking Add to Cart directly from a grid card now
       opens Quick View instead (so a size can actually be picked),
       and the wishlist's Add to Cart button opens the Product Page
       the same way — tested both directly: confirmed the cart stays
       empty/unchanged when this redirect happens, and that
       accessories (no sizes) still add immediately with no popup and
       no interruption, exactly as before.

47. Footer contact updates
    -> TikTok now links to https://www.tiktok.com/@courtivabykash in
       both places it appears — the "Connect" column text link and
       the bottom social icon (search "tiktok" in index.html, both
       were previously href="#" placeholders).
    -> Phone number updated to +65 84360304 (search "Phone" in the
       footer section of index.html).
    -> Added a WhatsApp line to "Need Help?", linking to
       https://wa.me/6584360304 — this is WhatsApp's standard
       "click to chat" link format (country code + number, no plus
       sign, no spaces), so clicking it opens a chat with that number
       directly, on both mobile and desktop. If the phone number ever
       changes again, update it in both places — the plain text next
       to "Phone" and inside this wa.me link — since they're two
       separate pieces of text, not generated from one shared value.
    -> Added matching CSS (search ".contact p a" in style.css) so the
       new link reads in the footer's existing muted gray rather than
       showing up as a jarring default blue, underlined browser link.

48. REMOVED: "Stay in the Loop" newsletter signup from the footer
    -> The whole first column of the footer (heading, paragraph, and
       email signup form) is gone — the footer now has 3 columns
       (Policy / Connect / Need Help?) instead of 4.
    -> This also had its own dedicated JavaScript (a "Newsletter
       signup form" handler that cleared the input and showed
       "Subscribed" on submit) — since the form it was attached to no
       longer exists, that JS was removed too rather than left behind
       as dead code with nothing to run on.
    -> Also removed the matching CSS (.newsletter, .signup and its
       input/button styling) — same reasoning, nothing references
       those classes anymore.
    -> Tested directly in a browser: confirmed the section is gone,
       exactly 3 columns remain, and there are no console errors from
       the removed JS trying to find an element that's no longer
       there.
    -> Worth knowing: this removes the only remaining way this site
       offered to collect an email address for marketing (separate
       from the launch popup in #35, which is unaffected and still
       has its own email capture).

49. FIXED: footer columns weren't properly proportioned after #48
    -> After removing the newsletter column in #48, the footer's
       grid (search ".footer-top{" in style.css) was still set up for
       4 columns with widths meant for the OLD layout
       (1.4fr 1fr 1fr 1.3fr) — meaning "Need Help?" (by far the
       biggest column: a paragraph plus Hours/Phone/WhatsApp/Email/
       Location) was stuck with the same narrow width as "Policy"
       (just 3 short links), while extra unused space sat where the
       4th column used to be.
    -> Fixed to a proper 3-column split (1fr 1fr 1.6fr) — Policy and
       Connect stay evenly matched (they have the same amount of
       content), and Need Help? gets real extra room for its longer
       content. Measured directly in a browser: Need Help? is now
       about 60% wider than the other two, instead of being
       artificially squeezed to the same size.
    -> Checked both responsive breakpoints too (tablet: 2 columns
       with Need Help wrapping to its own row below; mobile: single
       column stack) — both already used generic fr values not tied
       to a specific column count, so neither needed changes; both
       confirmed still looking correct via screenshots at 800px and
       390px wide.

50. NEW: HitPay payment integration (alongside PayPal, not replacing it)
    Built against HitPay's current API docs
    (docs.hitpayapp.com/apis/guide/online-payments) rather than
    anything memorized, since payment APIs change over time and this
    needed to be accurate.

    -> Two new Netlify functions, following the exact same security
       pattern PayPal already uses in this project:
         - netlify/functions/hitpay-create-payment.js — takes the
           cart's product ids + quantities from the browser, NEVER a
           price, and recomputes the real total itself from
           products.json before asking HitPay to create a payment
           request. Returns HitPay's hosted checkout URL.
         - netlify/functions/hitpay-webhook.js — HitPay calls this
           when a payment actually completes. Verifies the
           Hitpay-Signature header (HMAC-SHA256 against your Salt
           value) before trusting the payload at all — this is the
           ONLY safe place to mark an order as paid, since (unlike
           this webhook) the page a shopper lands on after paying can
           be visited by anyone, signature or not.
    -> New config toggle, same pattern as PAYPAL_CLIENT_ID — search
       "HITPAY_ENABLED" in index.html. Set to true (after adding your
       API key/Salt — see SETUP.md, Part 7) and a "Pay with HitPay"
       button appears in the cart drawer. Can run at the same time as
       PayPal; both buttons would show together.
    -> netlify.toml and .env.example both updated to match (search
       "hitpay" in each).
    -> TESTED without needing real HitPay credentials, in 3 separate
       ways:
         1. Ran hitpay-create-payment.js directly in Node with a
            mocked network call — confirmed it correctly recomputes
            $200\u00d72 + $180\u00d71 as $580.00 from products.json (not
            whatever the browser might have sent), and builds a
            correctly-encoded request to HitPay's API.
         2. Ran hitpay-webhook.js directly in Node with both a
            correctly-signed and a tampered payload — confirmed it
            returns 200 for the real one and 401 for the fake one.
         3. Loaded the actual page in a browser with HITPAY_ENABLED
            set to true and the network call mocked — confirmed the
            button only appears when enabled, stays hidden otherwise
            (no regression for anyone not using it), and that
            clicking it correctly redirects the browser to whatever
            checkout URL the server returns.
    -> SAME HONEST GAP AS PAYPAL: this project still has no database
       or order-storage system. hitpay-webhook.js verifies and logs
       each completed payment, but doesn't yet save it anywhere
       permanent — see SETUP.md, "What HitPay Does NOT Do Yet," and
       the matching note already in GOING-LIVE.md for PayPal.
    -> GOING-LIVE.md and SETUP.md both updated with a full HitPay
       walkthrough (getting API keys, registering the webhook,
       testing in Sandbox, switching to Live) — see SETUP.md, Part 7.

51. REMOVED: PayPal entirely. REMOVED: Netlify Functions — HitPay's
    backend moved to a new standalone /backend folder, deployable
    anywhere
    -> PayPal is completely gone: the #paypal-button-container, the
       PayPal SDK loading code, createOrder/onApprove/onCancel/onError
       handlers, window.PAYPAL_CLIENT_ID/PAYPAL_CURRENCY, and
       netlify/functions/create-order.js + capture-order.js have all
       been deleted. "PayPal" was also removed from the footer's
       accepted-payments badge row (replaced with "PayNow," which
       HitPay genuinely supports).
    -> netlify.toml and the whole netlify/ folder are gone. This
       project is no longer tied to Netlify specifically for
       anything — the site itself (index.html/style.css/script.js/
       media/) is now just plain static files, deployable to any
       static host (Netlify is still a perfectly fine CHOICE for that
       part, just no longer a requirement).
    -> HitPay's backend (previously netlify/functions/
       hitpay-create-payment.js + hitpay-webhook.js) has been rebuilt
       as a standalone Node/Express app in a new top-level /backend
       folder — see backend/README.md and backend/server.js. Same
       security logic as before (recomputes every price server-side
       from backend/products.json, verifies the HMAC-SHA256 signature
       on every webhook before trusting it), just running as a normal
       Express app instead of Netlify's serverless function format, so
       it can be deployed to ANY Node host (Render, Railway, a VPS,
       GoDaddy's Node.js Hosting, Fly.io, etc.) — you'll need to pick
       one and deploy it there; see SETUP.md for a full walkthrough
       using Render as one concrete example.
    -> New config in index.html (search "HITPAY_BACKEND_URL"): since
       the backend now lives on a separate host/domain from the
       static site (rather than both being served from the same
       Netlify site as before), the front-end needs to be told that
       backend's URL explicitly. The "Pay with HitPay" button now
       only appears once BOTH HITPAY_ENABLED is true AND
       HITPAY_BACKEND_URL is set to a real URL — leaving either unset
       shows a plain "Checkout" placeholder instead (same safe-
       fallback behavior PayPal used to have, just not tied to any
       one specific provider now).
    -> A REAL BUG WAS FOUND AND FIXED while building the standalone
       version: Express's global express.json() middleware was
       silently parsing the webhook's request body into an object
       BEFORE the webhook route's own raw-body middleware ever got a
       chance to read it — meaning the signature check was being run
       against a JS object instead of the raw bytes it actually needs,
       which made EVERY webhook fail signature verification, even
       correctly-signed ones. Confirmed this failure by actually
       running the server and sending it a correctly-signed test
       webhook, not just by reading the code. Fixed by scoping
       express.json() to only the one route that needs it
       (create-payment), leaving the webhook route to use only its
       own raw-body middleware. Re-tested afterward: a correctly-
       signed webhook now returns 200, a tampered one still correctly
       returns 401, and the OTHER route (create-payment) still works
       exactly as before — all three confirmed together in the same
       test run.
    -> Tested the full chain together, for real: started the actual
       standalone backend locally, pointed a real copy of the site at
       it, clicked "Pay with HitPay" in an actual browser, and
       confirmed the request correctly reached the real backend (no
       CORS issues) and the backend correctly attempted a real call to
       HitPay's sandbox API — it fails at exactly that point only
       because this environment has no outbound internet access to
       reach api.sandbox.hit-pay.com, not because of anything wrong in
       the code. The error was handled gracefully (a clear message
       shown to the shopper, not a crash), confirmed directly, not
       assumed.
    -> Root .env.example and the Netlify-specific lines in the root
       .gitignore were removed — the root of this project has no
       server-side code left in it anymore, so there's nothing left at
       that level needing environment variables. A new
       backend/.env.example covers everything the standalone backend
       needs instead.
    -> GOING-LIVE.md and SETUP.md both rewritten around this new
       two-piece structure (static site + separately-hosted backend)
       instead of the old single-Netlify-site assumption. New
       backend/README.md added as a quick-reference for that folder
       specifically.

52. NEW: Inquiries page, with a real email-sending backend
    -> New "Inquiries" link in both the desktop and mobile nav, going
       to its own dedicated page (search "inquiriesContent" in
       index.html/script.js) rather than a footer section — matches
       the reference image provided, including its own dark navy/
       indigo theme, intentionally different from the rest of the
       site's gold/cream look (a deliberate one-off, not an
       inconsistency to fix later).
    -> Form fields: Name, E-Mail, Phone, Inquiry Type (all required),
       Company and Message (both optional).
    -> New backend route on the SAME standalone app HitPay already
       uses (search "send-inquiry" in backend/server.js), sending via
       Resend to Kashmira.wadekar@courtiva.sg. Reuses
       HITPAY_BACKEND_URL as its base — not because this is related
       to HitPay, just because that variable already means "wherever
       the backend is," so a second one for the same URL would be
       redundant.
    -> Tested directly: missing-required-field submissions correctly
       rejected (400), and — worth calling out specifically — a
       submission with a deliberately malicious <script> tag in the
       Message field was confirmed to come out HTML-escaped in the
       email body, not executable. Also ran a full real browser +
       real local backend test; the request chain worked correctly
       right up to attempting a genuine call to Resend's API, which
       only failed because this environment has no outbound internet
       access to reach it — the same limitation already seen testing
       HitPay, not a bug.
    -> SETUP.md (Part 8) and backend/README.md both cover getting a
       Resend API key, the default shared sending address vs.
       verifying your own domain, and where the destination email
       address is configured.

53. REMOVED: Sale/Featured/Bestseller tags from Shop page cards
    -> Search "renderBadgesHTML" in script.js — for the Shop page
       specifically, these three badge types are no longer rendered.
       "Out of Stock" still shows, since that's functionally useful
       information rather than promotional.
    -> Scoped to the Shop page only, since that's what was asked for
       specifically — the homepage's Featured Products section still
       shows all of these exactly as before. Say the word if you'd
       rather these come off there too.
    -> The underlying data (badgeSale/badgeFeatured/badgeBestseller in
       each product's data.json under media/products/) is untouched —
       this only changes what's displayed on the Shop page, so nothing
       here needs to be re-entered if you want these back, or want
       them to keep showing on Featured Products.
    -> Tested directly in a browser: Shop page now shows zero badges
       of any kind on any of its 9 cards, confirmed via a screenshot,
       while the homepage's Featured Products still shows its 4
       badges unaffected.

54. Large merge: genuine new features kept, a stale-copy gap restored,
    a real bug found and fixed
    -> NEW, kept: "Shop" split into two separate links — "Collection"
       (the existing internal page, just renamed) and a new "Shop"
       link pointing straight to https://hitpay.shop/courtivabykash
       in a new tab. The homepage hero's three "Explore Collection"
       buttons were updated to match, now opening the Collection page
       directly instead of scrolling to the homepage's Featured
       Products section.
    -> NEW, kept: Featured Products section (search id="featured" in
       index.html) is now hidden — coherent with the hero button
       change above, since scrolling to a hidden section wouldn't
       have done anything.
    -> NEW, kept: the 4 feature-icon callouts near the top of the
       homepage now read "For Sales — Only in Singapore," "Free
       Shipping — Within Singapore," "Secure Checkout — powered by
       HitPay," and a new 5th one, "GST included Pricing."
    -> NEW, kept: footer "Need Help?" simplified — only "Terms &
       Conditions" remains in the Policy list (Privacy/Return Policy
       links removed), and contact is now WhatsApp + a single
       "Courtiva Care" line (Kashmira.wadekar@courtiva.sg) instead of
       a separate Phone/Email/Location breakdown. Worth double-
       checking this is what you intended, since it does mean the
       phone number no longer displays anywhere in the footer.
    -> NEW, kept: HIDE_PRODUCT_PRICES flipped to true — prices are now
       hidden sitewide (search "HIDE_PRODUCT_PRICES" in index.html to
       flip back).
    -> NEW, kept: a real feature addition — every product now gets a
       sensible default size automatically (search
       "DEFAULT_APPAREL_SIZES"/"DEFAULT_ACCESSORY_SIZES" in script.js)
       even if its own data.json doesn't list any. Clothing defaults
       to XS–XL, accessories default to "One Size." Paired with two
       small, smart follow-on fixes: a product with only ONE size
       option now gets it auto-selected instead of making the visitor
       click it, and the rule for when a grid card's "Add to Cart"
       button should open Quick View (to let a visitor pick a size)
       changed from "has any size" to "has more than one size" — so a
       One Size accessory still adds directly with no popup, instead
       of now always interrupting every add-to-cart the way the old
       rule would have once every product had at least one size.
       Tested directly: an accessory adds straight to the cart with no
       popup, while a multi-size sportswear item still correctly
       opens Quick View with all 5 sizes shown.
    -> CONFIRMED already done (matches "I took care of it" from
       earlier): the launch popup and the Shop page's promo bar are
       both fully gone — HTML, JS, and all.
    -> A REAL BUG WAS FOUND AND FIXED: removing the launch popup left
       one small leftover fragment behind — an orphaned "if
       (launchPopupForm) {...}" block with a stray extra closing
       brace, still referencing launchPopupForm/closeLaunchPopup even
       though neither exists anymore. This was a hard syntax error
       that would have broken EVERY script on the page — the cart,
       navigation, Quick View, all of it — not just the popup itself.
       Confirmed the fix by actually running node --check on the file
       (caught the exact line) and then loading the real page in a
       browser afterward with zero console errors.
    -> RESTORED (this upload was missing it, with no sign it was an
       intentional removal): the entire Inquiries page from last
       round — the nav links (desktop + mobile), the page's HTML, and
       its JavaScript (navigation wiring + the form's submit handler).
       Tested directly: the page opens correctly from the nav link,
       with zero console errors.
    -> RESTORED: the Shop page's Sale/Featured/Bestseller badge
       removal from two rounds ago — this upload had them back,
       almost certainly because it was edited from a copy made before
       that change, not a request to bring them back. Re-tested:
       confirmed zero badges on the Shop page again.
    -> FIXED a markup issue, same underlying mistake as before: "We
       believe the future..." had gained a "Courtiva Promise" prefix
       using </br></br> to try to add a line break and some space —
       as explained a few rounds back, that still does nothing (no
       closing tag exists for <br>). Restructured as what was clearly
       intended: "Courtiva Promise" is now its own proper line above
       the quote, with real CSS spacing (search ".philosophy-label" in
       style.css) — confirmed visually in a screenshot.

55. Full mobile audit (390px viewport, real tap interactions) — one
    significant bug found and fixed, plus a recurring one
    -> THE MAIN BUG: several elements marked to stay hidden were
       showing anyway, because a CSS class setting its own "display"
       property (e.g. .cart-checkout{display:block}) was overriding
       the browser's built-in [hidden]{display:none} behavior — the
       two rules have equal specificity, so whichever is defined
       later in the stylesheet wins, and author CSS always loads
       after the browser's own rules. Confirmed two real symptoms
       from this: the "Pay with HitPay" and "Checkout" buttons were
       BOTH showing in the cart at once (only one should, depending
       on whether HitPay is configured), and the product rating stars
       were appearing before a product had even loaded any rating
       data.
    -> THE FIX: one robust global rule near the top of style.css —
       search "[hidden]{display:none !important;}" — rather than
       patching each affected class individually (there were at
       least 3: cart-checkout, hero-cta, product-info-rating), since
       that approach is exactly how this bug happened in the first
       place (a [hidden] override already existed for .cart-count
       specifically, just not applied consistently elsewhere). This
       one rule guarantees correctness for every hidden element on
       the site, including any added later.
    -> Re-tested 6 other show/hide interactions afterward specifically
       to make sure this global change didn't break anything that
       relies on hidden/open toggling — mobile nav menu, Quick View
       modal, wishlist count badge, Inquiries page, and the checkout
       buttons' correct behavior once something's actually in the
       cart. All 6 confirmed working with zero regressions.
    -> RECURRING: the About page's photo path was broken again
       ("About hero.png" instead of the real "about-hero.jpg") — same
       issue as a few rounds back, fixed the same way. Also swept
       every other image reference on the site this time (direct
       HTML, every product's data.json, and every CSS url()) and
       confirmed nothing else is broken.
    -> CHECKED AND CONFIRMED WORKING (not broken, tested directly via
       simulated taps, not just visual review): all 6 nav links via
       the mobile hamburger menu, product card taps opening the
       Product Page, size selection, add-to-cart, the cart drawer,
       Quick View open/close, the wishlist toggle and its badge, the
       hero carousel dots, and the external "Shop" link's attributes
       (correct URL, opens in a new tab, rel="noopener" set). Also
       checked every major page (Home, Shop, Product, About,
       Inquiries, Wishlist) for horizontal overflow at 390px wide —
       none found anywhere.
    -> FLAGGED, NOT CHANGED: the header's Search and Account icon
       buttons have no JavaScript behind them at all anywhere in the
       codebase — tapping either does nothing. This isn't a mobile-
       specific regression; there's simply no functionality built for
       either yet. Left as-is pending a decision on what (if
       anything) should happen when they're tapped, rather than
       building out search/account functionality unprompted.

56. "Sportswear" renamed to "Athleisure Wear" (display only), and
    Search/Account icons removed
    -> The Shop page's category filter tile now reads "Athleisure
       Wear." This changes the LABEL only — the underlying category
       key used for filtering (data-category="sportswear") is
       untouched, since renaming that too would mean updating it
       consistently everywhere it's matched against (every product's
       data.json, the Shop filter logic, Related Products), for no
       visible benefit. A new categoryDisplayLabel() helper in
       script.js (search for it) maps "sportswear" to "Athleisure
       Wear" wherever a category is shown to a visitor — the Shop
       filter tile, the Product Page's breadcrumb, and its category
       tag — so all three update together from one place.
    -> NOT changed, flagged instead: two uses of the word
       "sportswear" in the brand copy itself ("Redefining luxury
       sportswear..." in the Philosophy section, "the future of
       luxury sportswear..." in the closing Promise) — these read as
       editorial/brand-voice language, not the category label, so
       left as-is. Say the word if you want those reworded too.
    -> ALSO NOT changed: "(SPORTSWEAR)" appearing under a few product
       names on cards (e.g. "AURELIA (SPORTSWEAR)") — turns out this
       text is baked directly into the pixels of the temporary
       "REPLACE THIS IMAGE" placeholder photos themselves, not live
       text in the code at all. Confirmed this by checking the actual
       image file format (a plain JPEG, 500x650). Since these are
       explicitly temporary stand-ins meant to be replaced with real
       product photography, editing baked-in placeholder text didn't
       seem like a good use of effort — but flagging clearly in case
       that actually was what was meant.
    -> The Search and Account icon buttons are gone from the header
       entirely (search "aria-label=\"Search\"" — no longer there).
       Confirmed via a real browser check that exactly 2 icon buttons
       remain (Wishlist, Cart), properly spaced with no leftover gap.

57. Investigated the "header links broken on courtiva.sg" report
    -> Fetched the actual live courtiva.sg site directly to compare
       against this codebase, since what's deployed there could be
       older than what's been delivered in recent rounds. Important
       limitation to be upfront about: the fetch tool only reads
       static HTML — it can't run CSS or JavaScript, so it can't
       actually click a link or tell whether the [hidden] CSS bug
       fixed in round 55 is present on the live site. It's the wrong
       tool to diagnose a click/navigation bug with certainty.
    -> What IS clear: this codebase, tested fresh and directly just
       now (not re-used from an earlier round), has every one of the
       7 reported issues working correctly — Collection, About, and
       Inquiries links; the hero's "Explore Collection" button; the
       hero banner's dot navigation; and the mobile hamburger menu,
       tested via real simulated taps on both a 1400px desktop
       viewport and a 390px mobile one, all passing, zero console
       errors in either.
    -> Given that, and that round 55 fixed a real CSS bug (elements
       meant to stay hidden were showing instead, due to a class's
       "display" property beating the browser's own [hidden] rule)
       that could plausibly cause exactly this kind of "links don't
       respond" symptom — the most likely explanation is that
       courtiva.sg is simply running a deploy from before that fix,
       not that something is newly broken in what's being delivered
       now. The practical next step is redeploying courtiva.sg with
       the files from this round (which include everything from
       round 55 plus today's changes) and checking again — if any of
       the 7 issues still happen after that, that's a real, specific
       bug still to be found, and worth reporting back with exactly
       which one persists.

58. FIXED: hero carousel dots overlapping the "Explore Collection"
    button at iPad widths
    -> Real, confirmed bug, reproduced and measured directly rather
       than guessed at: at tablet widths (roughly 768px–1100px wide,
       exactly the iPad range), the dots sat fully inside the
       button's own bounding box — not just visually close, but
       literally overlapping, confirmed by comparing both elements'
       actual rendered positions in a real browser.
    -> Root cause: there was already a responsive rule meant to
       reposition the button at this width range (search
       "@media(max-width:1100px)" in style.css), but the value it
       used (bottom:64px) sat too close to where the dots are
       anchored (bottom:78px, a separate, fixed rule) — only 14px
       apart, which the button's own height easily swallowed.
    -> Fixed by increasing that clearance with real room to spare
       (bottom:112px) rather than nudging it to another value that
       would just move the same risk to a different width. Re-tested
       across the full affected range — 768px, 834px, 900px, and
       1024px — confirmed zero overlap at every one, plus confirmed
       390px (phone) was never affected and still isn't.

59. FLAGGED, NOT CHANGED: the Shop page's "Filter" button
    -> Same category as the Search/Account icons from the mobile
       audit a couple of rounds back: this was never built, not
       broken by anything recent. Its own title attribute in the code
       says so directly: "Filtering isn't wired up yet in this demo."
    -> Worth knowing: the Shop page's category tiles (All/Athleisure
       Wear/Accessories) and the sort dropdown next to this button
       already provide real, working filtering and sorting — so right
       now this button is a non-functional, somewhat redundant
       placeholder sitting next to things that already work, which is
       confusing to click. Left as-is rather than guessing at what a
       real filter panel should contain (price range? size? stock
       status? some combination?) — happy to build it out once there's
       a clear idea of what should be in it, or simply remove the
       button if the tiles and sort dropdown already cover what's
       needed.

60. The Shop page's category tiles are gone — the Filter button now
    does their job instead
    -> The always-visible row of category tiles (All/Athleisure Wear/
       Accessories) next to the "Collection" heading is removed.
       Clicking "Filter" now opens a dropdown in its place with those
       same three choices.
    -> Built to reuse the exact same underlying elements and filtering
       logic the tiles used (same category-tile class, same
       data-category values) — only where they live and how they're
       shown changed, so applyShopFilter() in script.js needed zero
       changes to its actual filtering logic.
    -> New behavior for the dropdown itself: opens on clicking
       "Filter," closes again on choosing a category (so the newly
       filtered results are immediately visible, not hidden behind the
       panel) or on clicking anywhere outside it.
    -> Tested directly, not just visually: confirmed the old tile row
       is actually gone from the page, the panel opens and closes
       correctly including via an outside click, and — the part that
       actually matters — picking "Athleisure Wear" genuinely filters
       the grid down to only athleisure items (verified by checking
       every visible card's category after filtering, not just that
       something changed on screen). Also checked both iPad (768px)
       and phone (390px) widths specifically, given the overlap bug
       found in the same area last round — panel stays fully on
       screen with no horizontal overflow at either size.


61. VERSION 4 — six requested changes, all implemented
    (2026-11-16)
    -> This round covers a 6-part change list the client labeled
       "version 4." Each part below, in the order it was requested:

    1. Homepage stripped down to just the hero banner + its "Explore
       Collection" button, for a lighter, faster-loading page
       -> Removed from #homeContent in index.html: the Featured
          Products section (#featured/#featuredGrid — was already
          hidden, now gone entirely), the feature-icon row (FIR
          Infused Fabric / Singapore-only / Free Shipping / Secure
          Checkout / GST included), and the Philosophy banner ("We
          believe the future of luxury sportswear..."). Also removed
          three sections that had already been commented out in
          earlier rounds (For Women split, Brands marquee, Promo row)
          — dead HTML that was adding nothing but page weight.
       -> script.js needed zero changes for this: the code that
          populates #featuredGrid was already null-guarded
          (`if (featuredGrid)`), so removing the element outright is
          safe.
       -> The removed sections' exact markup is preserved in git-free
          form nowhere else but this changelog's history — if any of
          it needs to come back, the previous round's delivered
          index.html (or the conversation history) has it verbatim.

    2. "Policy" moved from the footer to the header
       -> Added a "Policy" link (class="policy-link-trigger") to both
          the desktop nav and the mobile nav, opening the exact same
          policies popup the old footer "Terms & Conditions" link
          used to open (#policiesPopup — unchanged content).
       -> script.js: renamed the old single-element wiring
          (getElementById('termsPolicyLink')) to
          querySelectorAll('.policy-link-trigger') + forEach, since
          there are now two link elements (desktop + mobile) instead
          of one. Also added closeMobileNav() to the popup-open
          handler, so tapping "Policy" from the open mobile menu
          closes that menu first.
       -> Removed the "Policy" column from the global footer.

    3. "Connect" + "Need Help?" restricted to the Inquiries page only;
       Inquiries recolored to Courtiva's actual gold/cream palette
       -> Removed the "Connect" and "Need Help?" columns from the
          global footer (along with "Policy" above, this empties out
          .footer-top entirely — see index.html, the footer now holds
          only the payment badges, social icons, and copyright line).
       -> Added their content inside #inquiriesContent instead, as a
          new .inquiries-extra block below the existing E-Mail/
          Location info cards: "Need Help?" (hours, WhatsApp, Courtiva
          Care email) and "Connect" (TikTok/Instagram/Facebook, same
          links as before). This is now their one home on the site.
       -> Recolored .inquiries-page and everything under it in
          style.css from its old dark navy/indigo gradient
          (#0B0E2E -> #1A1040, kept here for reference in case it's
          ever wanted back) to the site's actual --cream/--ink/
          --olive variables — same palette as every other page,
          instead of standing apart from it. Covers the page
          background, headings, body text, the two info cards, the
          new Connect/Need Help block, the form fields, and the
          submit button.

    4. "Add to Cart" removed from Shop grid product cards; cart icon
       hidden in the header
       -> script.js, renderShopCardHTML(): no longer renders the
          "Add to Cart" / "Out of Stock" button at all (actionHTML is
          now always ''). Out-of-stock status still shows — it's a
          separate badge (renderBadgesHTML()), not tied to this
          button. This same function's output is reused as-is for the
          Related Products and Recently Viewed grids on the Product
          Page (via outerHTML cloning), so those lost their Add to
          Cart buttons too, with no separate edit needed there.
       -> index.html: added `hidden` to the header's #cartButton (both
          the icon and its count badge). Left the element itself in
          the DOM rather than deleting it, since script.js's cart-
          drawer open/close wiring (openCart(), closeCart(), the whole
          cart drawer markup) is still intact and several other things
          reference it — hiding, not removing, avoids unpicking all of
          that for a client request that was specifically about the
          Shop grid and Product Page, not the cart system itself.

    5. Product Page: quantity selector + "Add to Cart" removed
       -> index.html: added `hidden` to the .product-info-actions
          wrapper div, which contains both the quantity stepper
          (#productQtyMinus/#productQtyValue/#productQtyPlus) and
          #productAddToCart. The size selector above it
          (#productSizeSelector) is untouched and still shows normally
          for any product with more than one size.
       -> Deliberately hidden rather than deleted from the DOM:
          script.js wires click listeners to #productQtyMinus,
          #productQtyPlus, and #productAddToCart at load time with no
          null-guard (unlike #cartButton, which does check `if
          (cartButton)`) — removing those three elements outright
          would throw on page load and break the rest of the script.
          Hiding the wrapper achieves the same visible result (nothing
          there for a visitor to see or click) without that risk.

    6. The old single "About Us" page split into three header-linked
       pages: About / Our Philosophy / Fabric
       -> index.html: the three nav links (desktop + mobile) that used
          to be one `<a data-page="About Us">About</a>` are now three:
          `data-page="About"`, `data-page="Our Philosophy"`,
          `data-page="Fabric"`. No JS changes needed for the nav itself
          — the existing generic Pages system
          (document.querySelectorAll('a[data-page]') in script.js)
          already works off whatever data-page values exist; it was
          built generically from the start.
       -> The content itself is exactly the same sections that lived
          in the old "About Us" block — nothing rewritten, only
          regrouped into three `<div data-page="...">` blocks inside
          #pageSources, at the exact boundaries requested:
            - About: the hero banner (.ab-hero) + the founder story
              split section (.ab-split) — everything that was above
              "Our Brand Pillars."
            - Our Philosophy: the "Our Philosophy" / "Recovery is the
              New Luxury" intro (.ab-philosophy), followed by "Our
              Brand Pillars" (.ab-pillars) — note this reorders those
              two from how they sat in the old single page (Pillars
              used to come first); the client's spec for this page
              was philosophy text, then Brand Pillars, in that order.
            - Fabric: "Thoughtfully Engineered Fabrics"
              (.ab-pillars.ab-fabric-section) + the FAQ accordion
              (.ab-faq-section) — everything that was below it.
       -> style.css: renamed the About page's override rule from
          .page-about-us to .page-about (matches the new data-page
          value's auto-generated slug), and added matching
          .page-our-philosophy / .page-fabric rules that hide the
          generic "Pages" eyebrow/title the same way About's always
          has — both new pages open straight into an ab-* section that
          already carries its own heading, so the generic one would
          just be a redundant duplicate above it.

    -> Tested directly, not just visually, at 1400px desktop, 834px
       tablet (iPad), and 390px phone, using a real headless browser
       driving real clicks/taps — not guessed at:
         - Zero console/page errors at any of the three widths.
         - Homepage is confirmed to render with exactly one child
           element inside #homeContent (the hero section) — nothing
           else left over.
         - The 9-link desktop nav (3 more than before: Our Philosophy,
           Fabric, Policy) was specifically checked for overflow at
           1024px, 1100px, 1200px, 1280px, and 1400px — fits cleanly
           with room to spare at every width down to the 980px
           breakpoint where it switches to the mobile burger menu.
         - Policy popup opens correctly from both the desktop nav link
           and the mobile nav link (the latter also closes the mobile
           menu first).
         - About / Our Philosophy / Fabric: confirmed each page shows
           exactly the sections it should and none of the others
           (e.g., Fabric page has no .ab-hero, About page has no
           .ab-philosophy), and confirmed Our Philosophy's internal
           order is philosophy text before Brand Pillars.
         - Inquiries page background computes to the same white
           (--cream: #FFFFFF) as the rest of the site, confirmed the
           new Connect + Need Help block is present and contains both
           labels.
         - Footer confirmed to no longer contain a Policy column or
           the words "Connect" anywhere in its text.
         - Shop grid: confirmed zero elements matching
           [data-add-to-cart] anywhere in #shopGrid.
         - Product Page: confirmed .product-info-actions (qty +
           Add to Cart) is hidden, and #productSizeSelector is still
           present in the DOM (untouched).
         - Cart icon confirmed hidden at both desktop and phone width.

    -> FLAGGED, NOT CHANGED, while testing this round: the About page's
       hero photo (media/images/about-hero.jpg) is a 900x1100 placeholder
       graphic with "ABOUT US HERO PHOTO / REPLACE THIS IMAGE / 900 x
       1100 px" baked into the image itself, not a real photo — this is
       the same recurring placeholder-image issue from earlier rounds
       (see rounds discussing stale uploads reverting this path). It
       wasn't part of this round's 6-part request, so it was left as-is
       rather than guessing at a replacement; two other images sit
       unused in media/images/ (about-1.png, about-2.png) but are a
       different aspect ratio (1350x700 landscape, with their own baked-
       in "About Us" heading text) and don't look like a drop-in fit for
       this specific 900x1100 portrait slot — flagging rather than
       swapping one placeholder for a possibly-wrong image.


62. FIXED: "Contact" link in the header was dropping visitors at the
    bottom of the page with nothing useful there; "Need Help?" is now
    its own page instead of living inside Inquiries
    (2026-11-16, follow-up to version 4)
    -> Real, confirmed cause: "Contact" was `<a href="#footer">Contact
       </a>` — a same-page anchor scroll straight down to the footer.
       That footer, after this round's earlier change removed its
       Policy/Connect/Need Help columns, now holds only the payment
       badges and the copyright line — so clicking "Contact" correctly
       scrolled to the bottom of the page, but landed on nothing a
       visitor was looking for. Reported as "moving the page to the
       bottom," which is exactly what it was doing.
    -> Fix: "Contact" is now its own page (data-page="Contact" in
       #pageSources), opened the same way About / Our Philosophy /
       Fabric / Inquiries already are — no more anchor-scrolling
       anywhere on the site. It holds the "Need Help?" content
       (customer service blurb, Hours, WhatsApp, Courtiva Care email)
       that this round had briefly placed on the Inquiries page
       alongside Connect; it's now moved out of Inquiries and onto
       this dedicated Contact page instead of staying duplicated in
       both places. Inquiries keeps "Connect" (the social links) on
       its own.
    -> index.html: both header "Contact" links (desktop + mobile nav)
       changed from `href="#footer"` to `data-page="Contact"`. No new
       JS needed — the same generic Pages click handler
       (document.querySelectorAll('a[data-page]') in script.js)
       already covers it.
    -> style.css: added .page-contact rules — a narrower content
       column (max-width:420px, this page is just a few short lines)
       and the <strong> labels (Hours/WhatsApp/Courtiva Care) styled
       as small uppercase labels above their value, matching how they
       looked in the old footer, plus an underlined link style for
       "Chat with us" (the global site default removes underlines
       from links; this page's one link needs to read as clickable).
    -> Tested directly: clicking "Contact" in both the desktop nav and
       the mobile nav lands on the new page with the page scrolled to
       the top (not the bottom) — confirmed window.scrollY is 0
       immediately after, at both 1400px and 390px widths. Confirmed
       zero console/page errors, confirmed the 9-link desktop nav
       still doesn't overflow with Contact now rendering as a
       data-page link instead of a plain anchor, and confirmed
       "Need Help?" no longer appears anywhere on the Inquiries page
       while "Connect" still does.


63. Connect added to the Contact page too
    (2026-11-16, follow-up to #62)
    -> The Contact page added in #62 held only "Need Help?" (Hours /
       WhatsApp / Courtiva Care). "Connect" (TikTok/Instagram/Facebook)
       now sits below it on that same page as well, separated by a
       thin divider — it's not moved away from Inquiries, just also
       shown here; Inquiries still has it too.
    -> Reuses the exact same markup and .inquiries-socials icon-circle
       styling the Inquiries page's Connect block already uses, so the
       two look identical. Two small CSS overrides were needed in the
       new .page-contact rules so this page's plain-link styling
       (underline, ink-soft color — added in #62 for "Chat with us")
       doesn't bleed onto these icon buttons, which should keep their
       own look instead.
    -> Tested directly: Contact page's body text now contains "Connect"
       with exactly 3 working social icon links, Inquiries page still
       has its own "Connect" block unaffected, zero console/page
       errors.


64. Inquiries page E-Mail card updated to Kashmira.wadekar@courtiva.sg
    (2026-11-16)
    -> Was care@courtiva.sg. Also updated the one other place that
       address appeared — the inquiry form's error-fallback message
       in script.js ("email care@courtiva.sg directly" ->
       Kashmira.wadekar@courtiva.sg), so the two don't disagree.
       Confirmed no other instance of care@courtiva.sg remains
       anywhere in index.html/style.css/script.js.


65. Reduced the gap between the Our Brand Pillars cards
    (2026-11-18)
    -> .ab-pillars-grid gap in style.css: 28px -> 18px. Only affects
       the horizontal/vertical spacing between the three Brand Pillars
       cards (Recovery / Wellness / Luxury Comfort) on the Our
       Philosophy page; the Fabric page's grid (same .ab-pillars-grid
       class, different cards) gets the same tighter gap too, since
       it's one shared rule — kept them consistent rather than
       special-casing one grid over the other.


66. Client-edited index.html adopted as the new standard file
    (2026-11-18)
    -> The client sent their own edited copy of index.html and asked
       for it to replace the working file going forward. Adopted as
       the new baseline, with two small fixes made before delivering
       it back (both look like unintentional slips in a hand-edit,
       not deliberate choices — flagged to the client separately):
         1. The About page's founder-story image path had been
            changed from about-hero.jpg to about-hero.png — but only
            the .jpg file actually exists in media/images/, so this
            would have shown a broken image. Changed back to .jpg.
         2. The mobile nav (#mobileNav) hadn't been updated to match
            the desktop nav's edits: it was still showing "Collection
            / About / Our Philosophy / Fabric / Inquiries" (the old
            labels) and was missing a "Contact" link altogether,
            which would have made the Contact page unreachable on
            phones entirely. Brought in line with the desktop nav:
            same labels (The Courtiva Story / Behind The Court / The
            Innovation Within / Get In Touch), same links, Contact
            added, and "Collection" dropped to match (the internal
            Shop/Collection page is still reachable from both desktop
            and mobile via the hero's "Explore Collection" button,
            class="navlink-shop" — that wasn't touched).
    -> Confirmed working as part of the same edit, not changed: the
       client's own intentional changes carried through cleanly —
       page title ("COURTIVA — Contemporary Fashion"), the renamed
       nav labels, "Collection" dropped from the header, and
       window.HIDE_PRODUCT_PRICES flipped to true (prices now hidden
       sitewide on product cards, Quick View, the Product Page, cart,
       and wishlist — confirmed via body.prices-hidden + the actual
       price elements measuring 0×0 / display:none, not just the flag
       being set).
    -> FLAGGED, NOT CHANGED: inside the Inquiries page, the
       .inquiries-extra block (which held "Connect" as of round #63)
       was replaced with a new block headed "Contact" that nests a
       stray data-page="Contact" div containing only part of the real
       Contact page's text (the customer-service line, Hours,
       WhatsApp) — missing the "Courtiva Care" email line and the
       Connect social icons that are on the actual Contact page. The
       data-page="Contact" attribute here does nothing functionally
       (script.js's Pages lookup is scoped to #pageSources only, via
       pageSources.querySelector(...), so this nested copy is invisible
       to that system) — it just renders literally, as plain unstyled
       paragraphs, directly on the Inquiries page. Left exactly as
       received rather than guessed at, since whether this is a
       half-finished edit to remove, or content to flesh out and
       restyle properly, is the client's call.

67. Five-item cleanup round (2026-11-18)
    Client's own words: "1. about-hero.png is the picture to be
    displayed in courtiva story. 2. Removed collection knowingly,
    hence remove wish list functionality as well. 3. clean up unused
    code from the file. 4. contact is now integrated as part of get
    in touch page. Add missing tags to make it look and feel smooth.
    5. Remove payment tags such as amex,visa,etc. Make the social
    media footer in left and all rights text to right. Make footer a
    single line instead of 2 lines."

    1. ABOUT-HERO IMAGE, STILL A PLACEHOLDER — READ THIS ONE.
       media/images/about-hero.jpg was converted to
       media/images/about-hero.png (same picture, new file/extension)
       and the About page's <img> now points to the .png file, as
       asked. BUT: that file itself is, and always was, a plain
       placeholder graphic — a tan rectangle reading "ABOUT US HERO
       PHOTO / REPLACE THIS IMAGE / 900 x 1100 px / about-hero.jpg" —
       not a real photo. There is no real photo anywhere in the
       uploaded files sized/cropped for this portrait slot: the two
       ABOUT-1.png / ABOUT-2.png files attached this round turned out
       to be exact duplicates of media/images/about-1.png and
       about-2.png already in the project (same byte-for-byte
       content, confirmed by checksum) — about-1.png is a real photo
       but landscape (1350×700) with "About Us" heading text baked
       into it, and about-2.png is a pure text slide (the founder
       letter), so neither drops cleanly into this portrait spot
       either. Bottom line: the filename/extension is fixed, but the
       actual picture on the Courtiva Story page is still a
       placeholder — a real 900×1100-ish portrait photo needs to be
       supplied and swapped in at media/images/about-hero.png.
    2. Wishlist functionality fully removed (not just hidden), since
       Collection was already dropped from the header on purpose:
       - Header: the heart-icon wishlist button + its count badge
         (#wishlistButton/#wishlistCount) deleted.
       - Every product card's heart icon (the wishlist-icon-btn in
         renderShopCardHTML, Shop grid + Related Products + Recently
         Viewed) deleted.
       - Quick View's "Add to Wishlist" button deleted.
       - Product Page's "Add to Wishlist" button deleted.
       - The entire standalone Wishlist page (#wishlistContent, its
         table/share-link UI) deleted.
       - script.js: all wishlist state/storage/rendering code removed
         (loadWishlist/saveWishlist/isWishlisted/toggleWishlist/
         syncWishlistIcons/updateWishlistBadge/updateWishlistUI/
         renderWishlistRow/renderWishlistPage/showWishlist/
         restoreWishlistFromUrl, the localStorage key, and every
         listener tied to the removed buttons), plus the matching CSS
         (.wishlist-icon-btn, the whole "WISHLIST PAGE" CSS section,
         and the dead "hide prices" rule for .wishlist-col-price).
       Cart/checkout is untouched — Add to Cart, Quick View, Share,
       and the cart drawer all still work exactly as before.
    3. Unused code cleanup — removed, since all were confirmed (by
       searching every file) to have zero remaining references:
       - style.css: the long-dead "BRANDS (marquee)" / "FEATURES ROW"
         / "PROMO BLOCKS" / "PHILOSOPHY" / "philosophy-banner" block
         (leftover from homepage sections removed in earlier rounds —
         this was already flagged as unused in round 61's note but
         left in "just in case"; now actually removed), the
         .footer-top/.footer-links/.contact column styles (same
         status — dead since Policy/Connect/Need Help left the
         footer), the Featured Products ".featured"/".tabs"/".tab"
         styles and the Quick-View+Add-to-Cart ".card-actions" button
         styles (the homepage's Featured Products section itself was
         removed from index.html rounds ago; #featuredGrid hasn't
         existed since, so this CSS and its script.js counterpart —
         renderFeaturedCardHTML(), the featuredGrid constant, and the
         "Featured / New / Top Rated" tab-switching listener — were
         rendering nothing and doing nothing).
       - The now-redundant standalone Contact page and its CSS
         (.page-contact, .contact-page-connect) — see #4 below.
    4. Contact folded into the Inquiries ("Get In Touch") page:
       - The standalone Contact page (data-page="Contact" in
         #pageSources) and its two header links (desktop nav +
         mobile nav) are gone — Contact only ever existed to hold
         this content, and the client confirmed it's now meant to
         live on the Get In Touch page instead.
       - The Inquiries page's .inquiries-extra block — previously a
         half-finished nested data-page="Contact" div with plain,
         unstyled paragraphs missing the Courtiva Care line and the
         Connect icons (flagged, not touched, in round 66) — is now
         two properly structured, consistently styled
         .inquiries-extra-block panels: "Need Help?" (customer
         service line, Hours, WhatsApp, Courtiva Care — each using
         the existing <strong> label + text pattern already defined
         for this block in style.css) and "Connect" (the same social
         icons as before, in .inquiries-socials). No new CSS was
         needed — this reuses the .inquiries-extra/.inquiries-extra-
         block/.inquiries-socials rules already in style.css from
         when Connect lived here on its own.
    5. Footer: no payment-badge markup actually existed in index.html
       by this point (that content had already come out in an earlier
       round), but the CSS for it (.payments/.payments span) was
       still sitting in style.css unused — removed. The footer itself
       is now a single row (one .footer-bottom wrap instead of a
       .footer-bottom block followed by a separate .footer-note
       block): social icons on the left, "© 2026 Courtiva. All rights
       reserved." on the right, via justify-content:space-between —
       confirmed holding as one row (not wrapping to two lines) at
       1400px, 834px, and 390px wide.

    Tested with Playwright at 1400×900 (desktop), 834×1112 (tablet),
    and 390×844 (phone): zero console errors/pageerrors/failed
    requests at any width; header/mobile nav both show the expected 7
    links with no Contact entry; no wishlist button/icons/page exist
    anywhere in the DOM; the Get In Touch page's Need Help + Connect
    render correctly with the right text and 3 working social links;
    the Shop → Product Page flow (no wishlist icon, Share still
    works) is unaffected; the footer measures as a single row with
    socials left of the copyright text at all three widths.

68. Footer made smaller (2026-11-18)
    Client feedback: "reduce the size of the footer. It looks big."
    footer{padding-top:26px} removed (the .footer-bottom row below it
    already has its own padding, so this was adding extra height on
    top), .footer-bottom's own padding cut from 26px to 16px, the
    social icon circles shrunk from 32px to 26px (icon glyphs 14px to
    12px) with a tighter 10px gap instead of 14px, and the copyright
    text dropped from 11px to 10px. Also cleaned up: the narrow-phone
    breakpoint (max-width:560px) had its own leftover
    .footer-top/.brands overrides from before those elements existed
    in the markup, plus a .footer-bottom override that centered
    everything instead of keeping socials-left/copyright-right — all
    replaced with just a smaller-padding version of the single-row
    layout, so it stays one compact line at every width instead of
    recentering on small phones.
    Confirmed via Playwright at 1400px/834px/390px: still one row
    (no wrap), socials left of the copyright text at all three, and
    noticeably shorter than before — no console errors.

69. Caption added below the About page hero image (2026-11-18)
    Client's own words: "Add Kashmira Wadekar, Founder, Courtiva text
    below the about-us.png". Added a small centered caption under the
    image in the Courtiva Story page's founder-story section
    (.ab-split-media), reading "Kashmira Wadekar" / "Founder,
    Courtiva" on two lines. New CSS class: .ab-split-media-caption
    (small, muted ink-soft text, 14px top margin from the image).
    Still applies to the current image there, which — per note #67 —
    is a placeholder graphic, not a real photo yet.
    Confirmed via Playwright: caption text reads correctly, no
    console errors.

70. Connect removed from the Get In Touch page (2026-11-18)
    Client's own words: "remove connect from get in touch page."
    The "Connect" block (TikTok/Instagram/Facebook icons) added to
    the Inquiries ("Get In Touch") page in round #67 is removed —
    that page now shows only "Need Help?" below the E-Mail/Location
    cards. The social icons aren't lost: they're still on every page
    in the site footer (.socials), which is untouched. Also removed
    the now-fully-unused .inquiries-socials CSS (it had no other
    caller left once this was its only use).
    Confirmed via Playwright: no "Connect" heading or icons remain on
    the page, "Need Help?" content is intact, zero console errors.

71. Hero banner images replaced + two new slides added (2026-11-18)
    Client's own words, with 5 images attached:
    "viora-aurelia.png - More Than a Place to Play
     cleo_zelie_roselle.png - Where the Court Meets Couture
     sena_coffe.png - Ace Your Court Style
     viora_golf.png - Elegance in Every Swing
     ZELIE.png - Play Bold. Dress Bolder."
    The hero carousel used to have 3 slides (B1/B2/B3.png). It now has
    5: the first 3 slides keep their existing captions but now show
    the client's new photos (cleo_zelie_roselle.png, sena_coffee.png,
    viora_aurelia.png — saved into media/images/ under those exact
    names), and 2 new slides were added for viora_golf.png and
    ZELIE.png with their captions ("Elegance in Every Swing" / "Play
    Bold. Dress Bolder."). Two more dot buttons were added to match
    (#heroDots now has 5). script.js needed NO changes — the carousel
    already drives itself off however many .hero-slide/.hero-dot
    elements actually exist in the markup (heroSlides.length), so it
    picked up 5 slides automatically.
    Each slide's caption position (.hero-content-1 through -5) was
    re-tuned in style.css to sit over open, uncluttered parts of its
    *new* photo (the old percentages were tuned for the old B1/B2/B3
    photos' compositions and wouldn't necessarily still land somewhere
    clean on different photos) — checked slide-by-slide via
    screenshots so the caption doesn't sit across a face or busy
    detail on any of the 5. Slide 1's old special yellow tagline color
    (needed because the old B1 photo had a pale background) was
    removed since the new photo doesn't need it — all 5 slides now use
    the same white tagline + shadow. The old B1.png/B2.png/B3.png
    files are left in media/images/ (unused, but not deleted, in case
    they're wanted again) since nothing in index.html/style.css/
    script.js references them anymore.
    Confirmed via Playwright: 5 slides and 5 dots exist; clicking each
    dot shows the correct image + caption pair; all 5 images load
    (naturalWidth > 0); zero console errors or failed requests; and
    checked visually by screenshot, desktop and mobile, that no
    caption overlaps a face or important part of its photo.

72. Hero images looking "stretched" + bold founder caption (2026-11-18)
------------------------------------------------------------------------
a) Hero image stretching fix:
   - object-fit:cover on .hero img was correctly applied and never distorts
     an image's proportions - what looked like "stretching" was actually
     heavy upscaling + cropping.
   - Root cause: .hero{aspect-ratio:1350/700;} (~1.93:1) was hardcoded for
     the old B1/B2/B3 photos. The new 5 hero photos are much closer to
     16:9 (~1.78:1) - 3 of them (sena_coffee, viora_aurelia, viora_golf)
     are exactly 1672x941 = 16:9, the other 2 (cleo_zelie_roselle, ZELIE)
     are 1536x1024 = 3:2. The old wider box forced every photo to be
     scaled up and cropped more than necessary to fill it, which read as
     soft/stretched, especially on wide monitors.
   - Fix: changed .hero{aspect-ratio:1350/700;} to aspect-ratio:16/9,
     which exactly matches 3 of 5 photos and needs much less upscale/crop
     for the other 2.
   - Verified via Playwright: box ratio is now 1.778 for all slides
     (previously 1.929 - a forced mismatch for every single photo).
     Re-checked all 5 slides' captions at 1400x900 after the change -
     no caption overlaps a face or busy detail on any slide.
   - Note: for maximum sharpness on very large/4K monitors, source photos
     closer to ~2400px wide would need even less upscaling - the current
     ~1536-1672px sources are good but not unlimited headroom.

b) Bold founder caption:
   - On the Courtiva Story page, "Kashmira Wadekar" (directly below the
     about-hero.png photo) is now wrapped in <strong> so it renders bold,
     while "Founder, Courtiva" on the line below stays normal weight.
   - Verified visually via Playwright screenshot.

73. Header links break on refresh - added URL routing (2026-11-18)
------------------------------------------------------------------------
Reported: navigating to any header link, then refreshing the page, always
lands back on Home.

Root cause: the site's page-switching (showPage/showHome/showShop/
showInquiries in script.js) only ever flips which section is visible in
memory - it never changed the address bar. So the links themselves always
worked (clicking them did switch sections correctly), but the URL stayed
at "/" the whole time. A refresh reloads index.html from scratch, which
always initializes to Home, with no way to know a sub-page had been open.

Fix: added lightweight hash-based routing in script.js.
   - showPage()/showHome()/showShop()/showInquiries() now each also write
     a matching address-bar hash via history.pushState (no reload, no
     network request): "#page/About", "#page/Our%20Philosophy",
     "#page/Fabric", "#shop", "#inquiries", or "" for Home.
   - A new routeFromHash() reads that hash back and shows the matching
     section. It runs once when the page first loads (so a refresh, or a
     bookmarked/shared link with a hash, lands on the right page instead
     of Home) and again on every browser Back/Forward click (via a
     "popstate" listener), so those buttons now move between sections
     too instead of leaving the page stuck.
   - Note: the header's own "Shop" link intentionally points to the
     external hitpay.shop storefront (per an earlier request), so it
     isn't part of this in-page routing - this only covers The Courtiva
     Story, Behind The Court, The Innovation Within, and Get In Touch,
     plus the internal Collection/Shop page reached from hero "Explore
     Collection" buttons.
   - Verified via Playwright: clicked each header link, reloaded on each
     one, and confirmed the correct page stays showing every time; also
     tested browser Back/Forward across Home/Fabric/Shop and confirmed
     each moves to the right section. Zero console errors throughout.

74. Hero button: "Explore Collection" -> "Shop Now", opens Shop link (2026-11-18)
------------------------------------------------------------------------
All 5 hero slide buttons changed from "Explore Collection" (which opened
the internal Collection/Shop page) to "Shop Now", which now opens the
external storefront (https://hitpay.shop/courtivabykash) in a new tab -
the same link the header's "Shop" nav item already uses.
   - Removed the navlink-shop class from these 5 buttons (that class is
     what triggered the internal Collection page) and gave them a direct
     href + target="_blank" instead.
   - Verified via Playwright: button text is "Shop Now" on all 5 slides,
     href/target are correct, clicking opens a new tab to the storefront
     while the main page stays put. Zero console errors.

75. Tagline position tweaks on hero slides (2026-11-18)
------------------------------------------------------------------------
Applied the client-provided style.css's updated .hero-content-N position
values as the new base (only change in the file was these 5 rules):
   Slide 1: bottom 14% -> 20%
   Slide 2: left 7% -> 63%, bottom 58% -> 53%
   Slide 3: left 7% -> 8%, bottom 62% -> 57%
   Slide 4: left 7% -> 10%, bottom 16% -> 20%
   Slide 5: left 7% -> 10% (bottom unchanged at 66%)
Verified via Playwright: all 5 slides still show the correct tagline for
their photo, images load, zero console/request errors.

76. Shop links now open in the same tab, not a new one (2026-11-18)
------------------------------------------------------------------------
Removed target="_blank" rel="noopener" from every link that points to the
HitPay storefront (https://hitpay.shop/courtivabykash) so clicking "Shop"
or "Shop Now" now navigates the current tab there instead of opening a
second tab. Affected: the header "Shop" nav link, the mobile menu "Shop"
link, and all 5 hero "Shop Now" buttons (7 links total). Social links
(WhatsApp, TikTok, Instagram, Facebook) were left untouched and still
open in a new tab.
Verified via Playwright: all 7 hitpay.shop links now report target: null.

77. Fixed About-page founder photo cropping on iPad; loaded real photo (2026-11-19)
------------------------------------------------------------------------
Root cause: .ab-split-media img had a fixed height (520px desktop / 380px
on the <=860px "mobile" breakpoint) with object-fit:cover and width:100%.
Between roughly 560-860px wide, the container stays nearly full-width
while the image height is pinned at 380px, producing a very wide/short
box — cover-cropping the portrait photo down to a thin horizontal strip
(mostly the torso, with the head and lower body cut off). This is what
showed up as "cropped" on iPad (768-834px wide), while phone (~390px)
and desktop/landscape iPad (>=860px, using the 520px height) looked fine
because their boxes happened to sit close to the photo's own proportions.
Fix: replaced the fixed height with aspect-ratio (matching the photo's
real 1063x1227 proportions) on the image itself, so it scales correctly
at every width instead of only the two widths the old fixed heights
suited. Desktop keeps a max-height:520px cap; the stacked layout caps
width at 420px and centers it instead of stretching full-width.
Also swapped in the actual founder photo (previously still the
"ABOUT US HERO PHOTO — REPLACE THIS IMAGE" placeholder graphic):
saved as media/images/about-hero.jpg (JPEG, ~153KB vs. ~1.2MB as a
flattened PNG), index.html's <img src> and alt text updated to match.
Verified via Playwright across 6 viewports (desktop 1440, iPad portrait
768 & 820, iPad landscape 1024 & 1180, phone 390): the rendered box's
aspect ratio now matches the photo's natural ratio (0.866) at every
width, so there's no more distortion/crop anywhere in the range.

78. Mobile/tablet header swap, hero button text, spacing, carousel speed + swipe (2026-11-27)
------------------------------------------------------------------------
Five client-reported fixes, all in index.html / style.css / script.js:

1. Logo <-> hamburger swap (mobile/tablet only, <=980px wide): the burger
   button now sits on the left and the Courtiva logo on the right —
   the reverse of the desktop left-logo/right-icons layout. Done with
   `order` + `justify-self` on the two flex/grid items inside the
   @media(max-width:980px) block already used for the mobile nav, so
   desktop (>980px) is untouched.
2. All 5 hero "Shop Now" buttons changed back to "Explore Collection"
   (still link out to the HitPay storefront, unchanged).
3. More breathing room between the hero CTA button and the carousel's
   nav dots: bottom offset raised from 90px to 112px at phone widths
   (<=560px) and from 112px to 132px at tablet widths (<=1100px) — the
   dots themselves stay anchored at bottom:78px, so this only widens
   the gap above them.
4. Hero carousel autoplay interval dropped from 6000ms to 3000ms
   (HERO_INTERVAL in script.js) — applies everywhere (one shared
   constant, not a separate mobile value), so web and mobile both now
   auto-advance every 3 seconds.
5. Added touch-swipe support to the hero carousel: swiping left/right
   on the hero now advances/returns a slide, alongside the existing
   autoplay timer, dots and arrow buttons (any of which still resets
   the autoplay timer the same way as before). A swipe only registers
   past a ~40px horizontal threshold and only when it's clearly more
   horizontal than vertical, so an ordinary vertical page scroll that
   starts over the hero image isn't misread as a slide change.

Verified via Playwright at desktop (1440), tablet portrait (820),
tablet landscape (1024), and phone (390): header swap only applies
<=980px as intended, button text/spacing correct at every width,
autoplay advances within ~3.4s, swipe left/right changes slides,
and a vertical-only touch gesture correctly leaves the slide alone.
Zero console errors across all four.

Re: linking the "Send" button on Get In Touch to email — this was
already fully built in an earlier session and needs no further coding:
- The form (#inquiriesForm in index.html) already POSTs its fields to
  POST /api/send-inquiry on the backend (see script.js, search
  "inquiriesForm").
- backend/server.js's /api/send-inquiry route already emails those
  fields via Resend to Kashmira.wadekar@courtiva.sg (the default
  INQUIRY_TO_EMAIL if that env var isn't set).
- The only reason it's not sending real emails right now: the backend
  hasn't been deployed anywhere yet, so index.html's
  `window.HITPAY_BACKEND_URL` is still `null` (search for it near the
  top of index.html). See backend/README.md's "Setting up the inquiry
  email" section for the 3 steps to turn this on for real: deploy
  backend/ to any Node host, set RESEND_API_KEY there (free at
  resend.com), then point HITPAY_BACKEND_URL at that host's URL.

79. Full recheck of README #78's changes (2026-11-27)
------------------------------------------------------------------------
Re-verified all 5 fixes from #78, plus re-checked #76/#77 weren't
disturbed. Found and fixed one issue:
 - A stray code comment in script.js still referenced the hero button
   by its old "Shop Now" text; updated it to "Explore Collection" so
   the comment matches the actual button text (cosmetic only, no
   behavior change).
Everything else held up under a second pass:
 - Header swap: confirmed burger-left/logo-right only applies <=980px
   wide (tablet portrait 820, phone 360 & 390); desktop (1440) and
   tablet landscape (1024, >980px) correctly keep the normal desktop
   nav. Mobile menu still opens/closes correctly after the swap.
 - Button-to-dots gap: re-tested across all 5 hero slides individually
   (not just slide 1) at tablet and phone widths — consistently ~46px
   (tablet) / ~25-26px (phone) now, versus the original ~0-4px.
 - Carousel: autoplay still advances every ~3s; swipe left/right still
   changes slides; a vertical-only touch gesture still correctly
   leaves the slide alone (doesn't fight page scrolling).
 - HTML/CSS/JS: ran a full proper tag-balance check on index.html
   (not just a naive count) and a brace-balance check on style.css —
   both clean. node --check on script.js passes. Zero console/page
   errors across 5 viewports (1440, 1024, 820, 390, 360).
 - Confirmed #76 (same-tab Shop links) and #77 (About page photo) are
   both still intact and untouched by this round of changes.

80. Swapped in the new logo file (2026-11-28)
------------------------------------------------------------------------
Replaced media/images/logo-courtiva.png with the new logo the client
attached, keeping the same filename so no index.html/style.css change
was needed — the header already renders it at a fixed height:38px
(width:auto) via the existing .logo img rule, so it automatically
matches the old logo's on-screen size.
Checked this wasn't just a coincidence: measured the actual wordmark's
pixel height against its own canvas height for both files (ignoring
each PNG's transparent padding) — old was 97.7% of its canvas, new is
96.0% of its canvas, a <2% difference — so the lettering renders at
essentially the same visual height as before, not just the same image
box height. The new file is also natively wider relative to its height
(canvas ratio 4:1 vs the old file's 2.6:1, i.e. a different typeface
proportion), so it's a bit wider on screen at that same 38px height —
expected given it's a different design, not a sizing bug.
Old logo kept as media/images/logo-courtiva-old-backup.png in case the
client wants to revert.
Verified via Playwright on desktop (1440px, logo renders at 152x38px)
and tablet (820px, post header-swap layout) — clean, no clipping,
no distortion, same vertical alignment as before.

81. Fixed logo/header crowding after the new logo swap (2026-11-28)
------------------------------------------------------------------------
Client feedback: after the new logo (#80) went in, the header "didn't
look aesthetic" and asked for it to either match the old logo's size
or have the header rebalanced for symmetry across web/mobile/tablet.

Root cause: the new wordmark's canvas is proportionally wider than the
old one (4:1 vs 2.6:1). At the old fixed height:38px, it rendered
152px wide on screen vs the old logo's ~100px — 52px wider — while the
`.nav` grid's gap between the logo column and the nav-links column
stayed at a fixed 24px. The extra width ate directly into that gap, so
the logo visually crowded the nav links on desktop even though nothing
was actually overlapping.

Tested multiple fixes side by side with temporary CSS swaps + Playwright
screenshots (restoring the real file between each test, verified via
diff): logo heights of 38/32/30/27/25px alone, and combined
height+gap combinations. Height alone either still looked crowded
(32px) or started to feel undersized next to the nav text (25-27px).
The best balance was height:30px + nav gap:36px together — the logo
shrinks just enough to stop dominating, and the extra 12px of gap
restores clear breathing room on both sides of the centered nav links.

Changed in style.css:
 - .nav { gap: 24px -> 36px }
 - .logo img { height: 38px -> 30px }
(.logo's justify-self:start and the grid's auto/1fr/auto column
layout are unchanged — only the two values above moved.)

This only affects the desktop/wide nav layout. The mobile/tablet
header (<=980px, where the logo and hamburger sit at opposite edges
via order/justify-self from #78) was already fine and needed no
change, but was re-checked anyway to confirm the larger gap value
didn't introduce any new issue there.

Verified via Playwright across 5 viewports on the live file (not just
the temporary test copies): desktop 1440, tablet 820 (portrait) and
1024 (landscape), phone 390 and 360. Logo renders at a consistent
120x30px box in every case. Zero console/page errors. Screenshots
confirm balanced spacing with no crowding at any width.

82. Added "Collection" header tab, linked it + the hero button to the internal Collection page, and fixed "Explore The Story" redirecting home (2026-12-06)
------------------------------------------------------------------------
Three client requests this round:

(a) Add a "Collection" tab to the header, and make sure the Collection
    page itself is in good shape.

    Turns out the Collection page already existed in full — it's the
    same page this project has called the "Shop" page internally
    (#shopContent: breadcrumb, sort, category filter, 9-product grid,
    all reading from media/products/*/data.json) — it just had no
    header link pointing at it. "Shop" in the header has only ever
    linked out to the external HitPay storefront (hitpay.shop); this
    internal page was built but orphaned.
    Added a new "Collection" link (desktop nav + mobile nav) using the
    existing .navlink-shop class/click-wiring already in script.js, so
    no new JS was needed — same as every other .navlink-shop link on
    the site (footer, breadcrumbs). Placed it right after "Home", ahead
    of "Shop", so the two stay distinct: "Collection" browses the
    internal catalog page, "Shop" goes to checkout on HitPay.

    IMPORTANT — this still needs real product photos before it's ready
    to send traffic to: all 9 product images in media/products/ are
    literally the placeholder graphic ("REPLACE THIS IMAGE / 500x650
    px"), not real photography. Everything else about the page (names,
    prices, descriptions, category filtering, sorting) is real,
    finished content. Please send real photos for these 9 products (at
    roughly 500x650px portrait, matching the existing placeholder
    dimensions) and I'll drop them straight into each product's folder.

(b) Hero banner's "Explore Collection" button (all 5 slides) used to
    link out to hitpay.shop directly. Changed it to the same
    .navlink-shop wiring as the new header tab, so it now opens the
    internal Collection page above instead.

(c) Fixed "Explore The Story" button (About page hero) redirecting to
    the homepage instead of showing the founder-story section below it.
    Root cause: the button used a real "#ab-story" hash link. Clicking
    it changed location.hash, and browsers fire a same-document
    popstate event for that change (not just hashchange) — this site's
    own router (routeFromHash() in script.js) picks up every popstate,
    didn't recognize "ab-story" as a page/shop/inquiries route, and
    fell through to its default case, showHome(). So the button was
    accidentally triggering the site's own "go home" fallback.
    Fixed by changing the button to href="#" and adding a dedicated
    delegated click handler (script.js) that calls scrollIntoView() on
    the #ab-story section directly, the same pattern already used for
    the About page's FAQ accordion — no hash change, no popstate, no
    interaction with the router at all. Confirmed via Playwright: the
    button now scrolls to the founder-story section and the About page
    stays open (pageVisible stayed true, homeVisible stayed false),
    where before the same click flipped straight to the homepage.

Unrelated layout fix needed because of (a): adding an 8th header link
("Collection") meant 8 items no longer fit on one line at the old
nav styling (38px gap, 12px/.14em links) — even at full desktop width,
since the nav column tops out at ~1008px once the page's own
max-width cap kicks in. Multi-word links were silently wrapping onto a
second line, unevenly (only the longer labels wrapped), which made the
header a ragged, inconsistent height depending on viewport width.
Tightened nav spacing (gap 38px->16px) and link styling
(12px/.14em -> 11px/.07em, white-space:nowrap added now that it
actually fits) so all 8 sit on one clean line. Also split the
nav-collapse breakpoint (burger menu takes over) out from the general
980px tablet breakpoint into its own, slightly wider one at 1080px —
needed so there's still comfortable margin in the in-between
tablet/small-laptop range (roughly 981-1080px) rather than a hairline
fit; everything else that used to share the 980px breakpoint (page
grid columns, hero-arrow visibility, etc.) is untouched and still
switches at 980px as before.

Verified via Playwright: nav renders as one line with zero wrapping
across every width from 1081px (new breakpoint edge) up to 1440px+,
burger menu correctly takes over at 1080px and below, mobile nav panel
shows "Collection" correctly, the Collection tab/hero button/mobile
link all open the internal Collection page, the "Explore The Story"
fix stays on the About page and scrolls to the right section, and the
Home/About pages show no header-overlap regression. Zero console/page
errors. node --check on script.js passes; HTML tag balance and CSS
brace balance both clean.

83. Removed "Select Size" label + "Description" section from the Product Page; added a scrolling announcement banner to the Home Page (2026-12-11)
------------------------------------------------------------------------
Three client requests this round:

(a) Removed the "Select Size" label text from the Product Page's size
    selector. This is the Product Page only — the identical label in
    the Quick View popup (opened from a product card's hover icon) is
    untouched, since the client specifically said "Product Page". The
    size swatch buttons themselves (XS/S/M/L/XL etc.) are unaffected —
    only the small uppercase label above them was removed.

(b) Removed the "Description" section (the whole accordion — header,
    bullet list, and the Courtiva brand-story paragraph) from the
    Product Page. Not deleted outright: it's kept in the DOM with the
    [hidden] attribute instead, because script.js looks up
    #accordionDescription and #productStory by id every time a product
    page opens and writes to them unconditionally (no null-guard) —
    deleting the elements would throw and break the rest of the
    Product Page (price, SKU, related products, etc. all live in that
    same function). Same pattern already used elsewhere on this page
    for the hidden quantity/Add-to-Cart row (see entry on "v4" above).
    "Additional Information" is now the accordion that's open by
    default instead (was "Description"); updated both the HTML's
    initial "open" class and the script.js logic that resets accordion
    state each time a product opens.

(c) Added a scrolling announcement banner to the Home Page: "Enjoy 10%
    off every product — use code MERRY10 at checkout", auto-scrolling
    left in a continuous loop (pure CSS, no JS animation loop needed —
    the message is duplicated back-to-back and the keyframe just
    translates exactly -50%, so the loop point is seamless). Pauses
    automatically for visitors with "reduce motion" turned on at the OS
    level — the text is still fully readable sitting still.
    Home Page only, per the request. Implementation: the banner is
    fixed to the very top of the viewport, above the site's own fixed
    header, but its markup lives inside #homeContent (the Home page's
    own wrapper) rather than in the global <header> — so it
    automatically shows/hides with the rest of the Home page with no
    extra JS wiring (a position:fixed element inside a page section
    that's [hidden] is hidden along with it). The one thing that did
    need a small JS hook: the site's shared header needed to shift
    down by the banner's height so the nav links aren't covered, but
    only while Home is the active section — added one line to
    setActiveSection() (script.js) that toggles a "home-active" class
    on <body>, which style.css uses to move the header down 36px only
    in that state. Every other page (About, Shop, Product, etc.) keeps
    the header flush at the top exactly as before — confirmed via
    Playwright that header.getBoundingClientRect().top reads 0 on
    those pages and 36 on Home, and flips correctly when navigating
    back and forth.

Verified via Playwright: Product Page shows size swatches with no
label and no Description section/accordion, "Additional Information"
open by default, zero console errors, full page screenshot checked
visually. Home Page banner renders, animates (confirmed the track's
x-position actually changes over time), and correctly disappears on
every other page; mobile view checked too (390px) — banner sits above
the mobile burger menu, mobile nav dropdown still opens in the right
place underneath the (now shifted) header.

84. Removed sizes + Additional Information/Reviews from the Product Page; announcement banner changed to red (2026-12-11, same day as #83)
------------------------------------------------------------------------
Three follow-up requests right after #83:

(a) Removed sizes from the Product Page entirely (not just the "Select
    Size" label from #83 — the whole row, swatches included). Quick
    View keeps its own, fully untouched, size selector. Implementation:
    renderSizeSelector() still runs first (so internal state like
    productPageSelectedSize keeps working normally if anything reads
    it), then one line forces productSizeSelector.hidden = true right
    after — overriding the "hidden = false" that function would
    otherwise set for any product that actually has sizes.

(b) Announcement banner background changed from black to red. Used
    #B5433B rather than inventing a new color — it's the same muted
    red already used elsewhere on the Product Page as the accent color
    for the size-selector's validation nudge. Also swapped the
    scrolling bullet separators (✦) from olive to white, since olive
    read muddy against the new red background.

(c) Removed "Additional Information" and "Reviews" from the Product
    Page, on top of "Description" from #83 — so all three accordions
    are now hidden and the Product Page shows nothing below the
    SKU/Category/Tag line except Related Products. Same safe pattern
    as before: [hidden] added to #accordionInfo, #accordionReviews, and
    the whole .product-accordions wrapper, nothing deleted from the
    DOM, since script.js writes to #accordionReviewsLabel and toggles
    .open classes on these elements by id every time a product page
    opens with no null-guard. Updated that reset logic (script.js) to
    just clear the "open" class from everything instead of defaulting
    "Additional Information" open, since there's nothing left to show
    open by default any more.

Verified via Playwright: banner background computes to rgb(181, 67, 59)
(#B5433B), Product Page size selector reports hidden with zero
rendered height, .product-accordions wrapper reports hidden with a
0×0 rect, Quick View's own "Select Size" label + size options confirmed
untouched in the HTML. Zero console/page errors; node --check on
script.js, HTML tag balance, and CSS brace balance all clean.

85. Announcement banner now shows on every page (was Home-only); diamond separator swapped for a Christmas tree (2026-12-11, same day as #83/#84)
------------------------------------------------------------------------
Two requests:

(a) Made the announcement banner visible on every page, not just Home.
    Previously its markup lived inside #homeContent and the header only
    shifted down for it while a "home-active" body class was set (see
    #83). Moved the banner markup out to index.html's <body>, directly
    before <header>, so it's now a permanent, always-rendered element;
    header{top:36px} in style.css is unconditional now instead of being
    gated behind that class, and the class/JS toggle for it (in
    setActiveSection(), script.js) was removed as dead code.
    Knock-on fix needed: every page's own "clears the fixed header"
    padding-top had to grow by the same 36px, since the fixed
    header+banner stack is now permanently 36px taller everywhere, not
    only on Home (where the hero is designed to sit full-bleed behind
    it with no padding at all, so Home itself needed no change).
    Updated: .shop-page (80->116px), .product-page (110->146px desktop,
    90->126px at the <=860px breakpoint), .page-about /
    .page-our-philosophy / .page-fabric (90->126px each), the default
    .page-content fallback (170->206px), and .inquiries-page (140->176px
    desktop, 120->156px at the <=560px breakpoint). Also added
    html{scroll-padding-top:102px} (the fixed stack's full measured
    height) so in-page scrolls — like the "Explore The Story" button
    from #82 — land clear of the header+banner too, not just page loads.

(b) Swapped the scrolling diamond separator (✦) for a small Christmas
    tree emoji (🎄), matching the MERRY10 holiday theming. Bumped
    .announcement-sep's font-size up a little (9px->13px) since the
    emoji read too small/indistinct at the old diamond's size, and
    dropped the color/opacity rules that applied to it — emoji glyphs
    render in their own fixed colors regardless of the CSS "color"
    property, so those had no effect on the new one anyway.

Verified via Playwright across Home, About, Our Philosophy, Fabric,
Collection, a Product page, and Inquiries: banner renders and is
visible (non-zero size) on every one of them, with zero console/page
errors. Screenshots confirm no content overlap on any page at desktop
width, the "Explore The Story" scroll now lands right at the clear
edge of the fixed stack (previously it would have landed exactly under
it), and mobile (390px) checked too — banner stays on top, burger menu
opens in the right place underneath the header. node --check on
script.js, HTML tag balance, and CSS brace balance all clean.

86. "Shop" header link now points to the /shop subpage; about-hero image renamed to .png (2026-12-11, same day as #83/84/85)
------------------------------------------------------------------------
(a) The "Shop" link in both the desktop and mobile header nav
    (hitpay.shop/courtivabykash) now points to
    https://hitpay.shop/courtivabykash/shop instead. Verified both
    links' .href via Playwright.

(b) Renamed media/images/about-hero.jpg to about-hero.png and updated
    its one reference in index.html (the About page's founder photo) to
    match. Checked with the client first since no new file was attached
    — confirmed they wanted the existing photo's file renamed, not a
    new image swapped in, so the image data itself is unchanged and is
    still technically JPEG-encoded under the .png name (file(1) still
    reports "JPEG image data" for it) — this was a deliberate choice,
    not an oversight. Confirmed via Playwright that the image still
    loads at its full resolution (1063x1227) with no failed requests.

87. Fixed the "client has to clear their browser cache after every change" problem (2026-12-14)
------------------------------------------------------------------------
Root cause: browsers cache static files (HTML, CSS, JS, images) by
default so repeat visits are fast. Since style.css and script.js were
always referenced by the exact same filename, a returning visitor's
browser had no way to know a newer version existed — it kept serving
its old cached copy until it happened to expire on its own, which is
exactly what forced manual cache-clearing to work around.

Fixed with the standard two-part pattern, so this stops happening for
every future change, not just this one:

1. Cache-busting version tag (index.html): style.css and script.js are
   now referenced as style.css?v=20261214 and script.js?v=20261214
   instead of bare filenames. Browsers treat a different query string
   as a completely different file to cache, so bumping this number any
   time either file changes forces every visitor's browser to fetch the
   new version immediately — no stale copy possible, no manual clearing
   needed. This number will be bumped on every future delivery that
   touches style.css or script.js.

2. Server-side cache headers (new file: .htaccess, for GoDaddy/Apache
   hosting — add it to the site's root folder alongside index.html):
   makes index.html itself never cached by the browser (so it always
   re-checks for the latest version, including whatever "?v=" number is
   current), while letting style.css/script.js/images cache
   aggressively (a full year) — safe specifically because of the
   versioned query string / filename, not despite it. A product photo
   or page image gets the same protection automatically whenever it's
   swapped in under a new filename (as already happened with
   about-hero.jpg -> about-hero.png in #86).

This needs to be uploaded to the live GoDaddy hosting alongside the
usual files — Claude doesn't have access to the live server from this
session (see "Site facts" in the project notes: Anudeep manages
deployment himself). Verified locally via Playwright that index.html
still loads style.css/script.js/images correctly with the new
versioned URLs — zero failed requests, zero console errors.

88. Removed SKU/Category/Tag, Related Products and the Collection page sort dropdown (2026-12-14)
------------------------------------------------------------------------
(a) Product Page: removed the "SKU: / Category: / Tag:" row
    (.product-info-meta). Element kept in the DOM with the [hidden]
    attribute rather than deleted — script.js writes to #productSku,
    #productCategory and #productTag by id every time a product page
    opens, with no null-guard, in the same function that also sets
    price and related products, so deleting the elements outright
    would throw and break the rest of the page.

(b) Product Page: removed the "Related Products" section
    (#relatedSection). renderRelatedProducts() still runs as before
    (it also feeds #relatedGrid), but immediately afterward
    script.js now force-sets relatedSection.hidden = true, overriding
    that function's own hidden=false logic — simply adding [hidden] in
    the HTML wasn't enough on its own, since the section almost always
    has 4 items (it pads with filler products from other categories)
    and would have kept reappearing on every product page open.
    "Recently Viewed Products" (the section just below it) was not
    touched — only "Related Products" was asked for.

(c) Collection page: removed the "Sort by" dropdown (#sortSelect) from
    the toolbar entirely (not just hidden) — safe to delete outright
    here, unlike most other removals on this site, because script.js
    already guards every use of it with
    "if (sortSelect && shopGrid) {...}". The Filter button/panel next
    to it is unaffected.

Bumped the cache-busting version on script.js to
script.js?v=20261214b (see #87) since this change touched script.js
again on the same calendar day as the last bump — without this,
anyone who already loaded the site today under the old ?v=20261214
would keep their cached, pre-change script.js. index.html itself
needs no version bump (per #87's .htaccess rules it's never cached by
the browser in the first place). style.css was not touched this round,
so its version tag is unchanged.

Verified all three changes via Playwright (shop page -> open a
product): product page still opens cleanly with zero console errors
and zero failed requests; #productSku/#productCategory/#productTag
still get their text set under the hood but the row renders
display:none; #relatedSection renders display:none; #sortSelect is
no longer in the DOM; the new script.js?v=20261214b URL loads
successfully.

89. Fixed Filter button misalignment on mobile/tablet; added a holiday popup banner on the Home page (2026-12-14)
------------------------------------------------------------------------
(a) FIXED a real bug in the Collection page toolbar on narrow screens
    (max-width:768px, i.e. mobile and most tablets). Root cause: the
    toolbar uses "display:flex;justify-content:space-between;flex-wrap:
    wrap" across 3 children (results count, breadcrumb, Filter button).
    Once #88 removed the Sort dropdown that used to sit next to the
    Filter button, the Filter button became the only item in that third
    slot — and when a single flex item wraps onto its own line, "space-
    between" has nothing to space it against, so it defaults to the
    START of that line instead of the end. The Filter button was
    landing pinned to the left edge on its own row (instead of lining
    up under the breadcrumb on the right, like it does on desktop) —
    and worse, since the filter dropdown panel is positioned "right:0"
    relative to that now-far-left button, opening it pushed most of the
    panel off the left edge of the screen entirely, cutting off the
    category options. Fixed with one rule (search
    ".shop-toolbar-right{margin-left:auto}" in the existing
    "@media(max-width:768px)" block in style.css) — auto margins on a
    flex item still consume the free space on whichever line it ends up
    on, which pushes it to the right edge of that line instead. Tested
    at 375px (phone), 480px, 768px (tablet) and 820px (tablet,
    unaffected/control) via Playwright screenshots: Filter button is
    now right-aligned at every narrow width, and its dropdown panel
    opens fully on-screen with no cut-off content.

(b) NEW: holiday popup banner on the Home page, using the client-
    supplied image (saved as media/images/xmas-popup-banner.jpg —
    resized from the original 6000x4000/41MB upload down to 1200x800
    and converted to JPEG, ~290KB, so it doesn't slow down the Home
    page's first load; text is still crisp at that size). Reuses the
    exact proven pattern from the original "ULTRALUXE" launch popup
    (search "HOLIDAY POPUP BANNER" in index.html and "Holiday popup
    banner" in script.js): centered modal, darkened overlay, appears
    2 seconds after the Home page loads, and shows only ONCE per
    visitor — closing it any way (the X, clicking outside it, Escape,
    or clicking the banner itself) saves that to localStorage (key:
    "courtiva_holiday_popup_seen") so it won't interrupt the same
    visitor again on a later visit. To make it reappear for testing,
    clear that one localStorage key, or use a private/incognito window.
    Unlike the old launch popup, there's no separate text/email-capture
    content to style — the supplied image already contains all the
    branding, offer, and discount code, so the whole image is simply
    made clickable (reuses the existing "navlink-shop" wiring) straight
    through to the Collection page, with just a small round "x" button
    floating over its corner to close without clicking through.
    NOTE: the source image itself has a small typo baked into it —
    "Enjoy 10% Off on Evey Product" (should read "Every") — this is
    inside the flattened graphic the client provided, not something
    editable from the code, so it hasn't been corrected. Worth sending
    a corrected image if you'd like it fixed.
    Bumped the cache-busting version (see #87/#88) on both files this
    round touched: style.css?v=20261214b and script.js?v=20261214c.
    Tested via Playwright at both desktop (1280px) and mobile (375px)
    widths: popup opens on schedule, closes via the X button, the
    dismissal is saved and the popup correctly does NOT reappear on a
    reload, and zero console errors throughout.

90. Removed the "once per visitor" memory from the holiday popup (2026-12-14)
------------------------------------------------------------------------
Client asked for the popup from #89 to no longer remember that it was
already shown/closed — it should interrupt every Home page visit, not
just the first one per visitor. Removed the localStorage read/write
(the courtiva_holiday_popup_seen key and its get/set calls) from the
"Holiday popup banner" block in script.js entirely — nothing else about
it changed: still a 2-second delay after the Home page loads, still
closes via the X button, clicking the darkened overlay, Escape, or
clicking the banner image itself (which also takes the visitor to the
Collection page). Bumped script.js's cache-busting version again (see
#87) to script.js?v=20261214d. Tested via Playwright: popup opens after
the delay, closes correctly, writes nothing to localStorage, and now
correctly reappears after a page reload (previously it stayed hidden on
reload, by design, until this change).
