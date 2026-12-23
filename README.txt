BOBAS SCHOOLS WEBSITE: READABLE CODE, SEPARATE PAGES (v19)
===========================================================

WHAT CHANGED IN v19
-------------------
School Lunches is replaced by Sporting Materials ($30 to
pack, balls and sports equipment). Uniforms and Sports is
now simply Uniforms ($40 to pack, blue Bobas school
uniforms). The six needs are Backpack Kits ($75),
Uniforms ($40), Laboratory Equipment ($50), Bedding ($25),
Clean Water and Health ($25), and Sporting Materials ($30),
updated on the homepage cards, Give tiles, search, recent
gift givers examples, and the inside the backpack panel.
One gift now has a $200 maximum (MAX_DONATION in
js/main.js). Packing a need or using a + stepper cannot
take the total above $200; amounts clamp at the cap and a
clear message explains when the maximum is reached or a
need cannot be added. Packing all six at their listed
amounts would be $245, so the final need is prevented
until something is lowered or removed.

WHAT CHANGED IN v18
-------------------
The six needs use broader names: Backpack Kits ($75 to
pack), Uniforms and Sports ($25), Laboratory Equipment
($50), Bedding ($25), Clean Water and Health ($25), and
School Lunches ($20). Packing all six totals $220.
Homepage cards, Give tiles, search, recent gift givers
examples, and the inside the backpack panel all use the
new names with short general descriptions. Homepage need
cards and Give tiles no longer carry a photo for each
item; they use the icon chips only. Other site photos are
unchanged. The Sponsor a Student section on Give is
commented out and its search entry is commented out in
js/main.js, so it is not shown or linked anywhere.
sponsor.html is kept in the folder, unlinked. To restore
it later, remove the comment wrapper around the sponsor
section in give.html and uncomment the sponsor search
entry in js/main.js. The founding year is 1996
everywhere (Est. 1996, 30 years).

WHAT CHANGED IN v17
-------------------
The six needs now match what the school asked for, in
Title Case: Backpack Kit for One Student ($75 to pack),
School Uniforms and Team Kits ($25), Laboratory Equipment
($50), Cotton Bedsheets and Mosquito Nets ($25), Water
Filters and First Aid Kits ($25), and Hot School Lunches
($20). Packing all six totals $220. Homepage cards, Give
tiles, search, recent gift givers examples, and the inside
the backpack panel all use the new list, with matching
icons. The normal progress bar and homepage order from
v16 are unchanged. Raised and goal stay at $0 placeholders.

WHAT CHANGED IN v16
-------------------
The Give page donation progress is back to a normal clean
progress bar: a track with a fill showing the percentage of
the goal raised, with $ raised, percent, and goal labels.
The bridge graphic is removed. Homepage order is Hero,
Our story, Founders, Already part of Bobas (Check Results,
CBT Tests, and eLibrary Coming soon), Admissions are open,
then Where a gift goes, with logo watermark and colour
section backgrounds alternating (Admissions on the logo
background, Where a gift goes pale yellow). Raised and
goal stay at $0 placeholders until real figures are set in
js/main.js (RAISED_AMOUNT and GOAL_AMOUNT).

WHAT CHANGED IN v15 (REVIEW VERSION)
------------------------------------
Check Results (bobasschools.com/resultchecker) and CBT Tests
(cbt.bobasschools.com) are featured on the homepage in
"Already part of Bobas?" and as cards at the top of the
Portals page, opening in new tabs. An eLibrary card is
marked Coming soon with no link yet. "Assistant Director"
is spelled out everywhere.

WHAT CHANGED IN v14
-------------------
The six needs now say exactly what a gift buys, in Title
Case: Backpack Kit for One Student ($75 to pack), Solar
Study Lanterns ($15), Cotton Bedsheets and Mosquito Nets
($25), Bobas Crest Spirit Tees ($15), Hot School Lunches
($20), and Water Filters and First Aid Kits ($25). Packing
all six totals $175. Raised and goal amounts stay at $0
placeholders. Homepage cards, Give tiles, search, and the
recent gift givers examples all use the new names. On the
Give page, tapping or clicking the backpack now opens an
"Inside the backpack" panel listing what is packed, with
$5 steppers, remove buttons, the total, and an empty state.
It closes with the close button, Keep packing, Escape, or
tapping outside it.

WHAT CHANGED IN v13
-------------------
The About page footer now carries a small web developer
credit: Website designed and built by Olutomilola Bobas,
grandson of our founders, with tomibobas@gmail.com as the
contact for questions or issues with the website. The credit
appears on the About page only. Nothing else changed.

WHAT CHANGED IN v12
-------------------
The Portals page now carries a short note above the portal
cards: the portals are for current Bobas students, staff,
parents, and alumni only, and they open on the school's
existing website while the new online home for Bobas is
being built. Nothing else changed.

WHAT CHANGED IN v11
-------------------
The six needs were revised: Bedding and pillows, Uniforms,
Books and curriculum, School supplies, Lighting, and Cleaning
supplies. Plumbing is no longer a need. Portal buttons now
open the school's real portals (school, staff, student,
parent, alumni) in a new tab. The founding year was
set to 1996; confirm the exact day and month. Staff names in About management were corrected to first name
first (Stephen Kunle Olorunfemi, Emmanuel Tunde Olorunfemi,
Caroline Jegede). Founder names are unchanged.

WHAT THIS IS
------------
This is the exact approved concept website, split into separate
pages so the code is easy to read and edit in VS Code. Nothing was
redesigned. The words, colours, layout and behaviour are the same
as the concept, checked page by page against it on phone and
desktop sizes. Each page is its own .html file; the styles live in
css/style.css, the behaviour lives in js/main.js, and every photo
is a real file in the pictures folder.

THE FOLDER
----------
  index.html        Home page (GitHub Pages serves this first):
                    hero, the six needs, school story, founders,
                    explore cards, Admissions Open.
  give.html         Pack the backpack: progress bar, need tiles,
                    gift form, and recent gift givers. The sponsor
                    callout is commented out in v18.
  sponsor.html      Sponsor a specific student one-pager, kept
                    unlinked in v18 (see restore note above).
  about.html        Built on the Rock, stats strip, history /
                    mission / prayer and anthem / management /
                    achievements tabs, link to the gallery.
  academics.html    Learning at Bobas, levels, school life.
  portals.html      School / staff / student / parent / alumni
                    portal cards.
  admissions.html   How to apply, requirements, fees.
  contact.html      School office, WhatsApp, message form, map.
  gallery.html      All 31 school photos. Click one to expand it.
  css/style.css     All the styles. Site colours are at the top.
  js/main.js        Everything interactive: nav, hero photo
                    rotation, About tabs, the backpack, search,
                    dropdown menus, gallery lightbox.
  pictures/         Every photo on the site (bbs0.jpg to bbs30, plus
                    logo.png, the school crest, and woven-stripe.svg,
                    the colourful stripe).
  README.txt        This file.

Every page carries the same white navigation bar at the top and
the same white footer at the bottom. If you change a nav or footer
link, change it in every page file (search all files for the words).

HOW TO PREVIEW
--------------
Extract the zip fully first (never open files from inside the zip),
then open index.html in your browser. Click through the nav to see
each page. The folder must stay together: every page looks for
css/, js/ and pictures/ beside it.

HOW TO EDIT (search the files for EDIT HERE)
--------------------------------------------
Every spot you are likely to change is marked with an EDIT HERE
comment. In VS Code, press Ctrl+Shift+F (Cmd+Shift+F on Mac), search
for EDIT HERE, and you will see them all.

  Homepage headline wording ..... index.html, "EDIT HERE: HOMEPAGE
                                  HERO WORDING" (Bridge the gap.)
  The six needs ................. js/main.js, "EDIT HERE: THE SIX
                                  NEEDS" (names, words, colours,
                                  raised and goal amounts).
                                  This builds the Home cards and the
                                  Give tiles.
  Donation goal / raised ........ js/main.js, RAISED_AMOUNT and
                                  GOAL_AMOUNT (the small bar at the
                                  top of Give). Both are $0 for now.
  Recent gift givers ............ give.html, "EDIT HERE: RECENT
                                  GIFT GIVERS" (example rows now).
  Sponsor capacity .............. sponsor.html, "EDIT HERE: places
                                  open" (places, amount, raised) and
                                  "EDIT HERE: student profiles".
  PledgeStar link ............... give.html, "EDIT HERE:
                                  PLEDGESTAR" above the gift form,
                                  and the sponsor PledgeStar box in
                                  sponsor.html. The submit message is
                                  in js/main.js (search "PledgeStar
                                  checkout").
  WhatsApp ...................... The old number no longer
                                  exists, so every green
                                  WhatsApp button is a placeholder
                                  (href="#"). Search EDIT HERE for
                                  "WhatsApp" to find each spot and
                                  paste the real WhatsApp link
                                  when the school supplies a
                                  current number.
  Facebook ...................... Connected to
                                  facebook.com/BobasSchool on all
                                  9 pages (11 links total). Opens
                                  in a new tab. Search EDIT HERE
                                  for "Facebook" to change it.
  Instagram ..................... Connected to
                                  instagram.com/bobas.schools on
                                  all 9 pages (11 links total).
                                  Opens in a new tab. Search EDIT
                                  HERE for "Instagram" to change
                                  it.
  Gallery photos / captions ..... gallery.html, "EDIT HERE: GALLERY
                                  PHOTOS AND CAPTIONS". Each figure
                                  is one photo plus its caption.
  Portal links .................. portals.html, "EDIT HERE: PORTAL
                                  LINKS". Replace each href="#" with
                                  that portal's real address.
  Site colours .................. css/style.css, "EDIT HERE: SITE
                                  COLOURS" at the very top.
  Sponsor (hidden in v18) ....... The sponsor block in give.html
                                  and its search entry in js/main.js
                                  are commented out; sponsor.html is
                                  kept unlinked. To restore, remove
                                  both comment wrappers. To delete
                                  for good, delete the commented
                                  block, sponsor.html, and the
                                  commented search entry.

HOW TO UPLOAD TO GITHUB
-----------------------
1. Extract the zip fully.
2. In VS Code, open your bobasschools folder (the repo folder).
3. Copy everything from the extracted folder into it: all the
   .html pages, css, js, pictures, README.txt. Choose Replace when
   asked. The homepage file is index.html, so GitHub Pages serves
   it first. If the repo still has an old home.html, you can delete
   it; nothing links to it anymore.
4. Source Control panel: stage everything (+), write a commit
   message like "Bobas website v19", Commit, then
   Sync/Push.
5. Give GitHub Pages a minute, then refresh the site.

Backup route: github.com/tomibobas/bobasschools, Add file, Upload
files, drag the extracted files and folders in (not the zip), commit.
