Tales From Eorzea is Sigrid Halvorsen's journal of her journey through
Evercold. You write and publish the tales in Ghost, at
`https://cms.aetherandallure.com/ghost`, and the site shows them in its own
look: a card for each tale at [aetherandallure.com/tales][tales page], and
each tale on a page of its own at `aetherandallure.com/tales/<slug>`.

The tales service reads the published tales from Ghost and gives them to the
site (see [Hosting on your server][the tales service]). Ghost's own website
never shows: every other address on cms.aetherandallure.com goes to the Tales
page. How Ghost is set up on the server, and the settings it needs, are in
[Ghost][ghost].

## Writing a tale

In Ghost, open **Posts** and choose **New post**. Give the tale its title,
then write it. These show on the site in its own style:

- paragraphs, headings, lists, links, quotes and code;
- pictures, at the text's width or wider (**Wide** and **Full**), with their
  captions;
- galleries, laid out in rows the way Ghost lays them out;
- callouts, in any of Ghost's colours;
- dividers, drawn as the site's gold line with its diamond;
- toggles, which become spoiler blocks (see [Spoilers][spoilers]).

Left out on the site, because they need Ghost's own scripts or a player:
video, audio and embedded posts or videos (such as YouTube), signup and
call-to-action cards, and Transistor podcasts. Other cards, such as
bookmarks, buttons, files and products, show only as plain text, links and
pictures. The site never runs anything from a tale: scripts, styles, forms and
embedded frames are taken out, even from Ghost's HTML card.

### Pictures

Upload pictures in Ghost as usual. The site shows them from
`aetherandallure.com/tales/images/…`. For JPEG, PNG and WebP pictures,
browsers fetch a copy sized to the screen, from 600 to 2400 pixels wide, made
by Ghost. Give every picture its **alt text** in Ghost (the picture's
settings), which describes it for people who can't see it. A caption shows
under the picture on the site too.

### Links

Links to other sites open as usual. A link to another tale on
cms.aetherandallure.com, such as Ghost's own address for it, is turned into
that tale's page on the site. Files you upload in Ghost are fetched from
cms.aetherandallure.com.

## The card and the page

Each tale's card on the Tales page has its picture, its title, the day it was
published, its reading time and its summary. The tales go newest first, 12 at
a time, with an **Older tales** button for the rest.

- **Picture:** the tale's feature image (the picture at the top of Ghost's
  editor), or else its Facebook card's picture, then its X card's. Without
  any, the card shows a little of the night sky with a diamond.
- **Summary:** the tale's **Excerpt** (Ghost's post settings), or else its
  Facebook card's description. Without either, it says "A tale by Sigrid
  Halvorsen." Ghost's own automatic excerpt is never used, so write one.
- **Date:** the day it was published, in Ghost's site timezone, written out
  like "1 December 2026".
- **Reading time:** Ghost's own count, such as "4 min read".

A tale's page shows its feature image with its caption, then the tale. At its
foot come Sigrid's profile and links to the newer and older tales. The
profile is your staff profile in Ghost (**Settings → Staff**): your name,
profile picture and bio. The homepage's Meet Sigrid shows the same profile
picture, so changing it in Ghost changes it there too, within a quarter of an
hour. If Ghost can't be reached, the homepage shows the site's own picture
of her (see [Site design][the homepage]).

## Spoilers

Give a tale the internal tag `#spoilers` (in Ghost, internal tags start with
`#`) when it gives away the story. Then:

- its card says **Spoilers**, and never shows its feature image;
- its page opens behind a note, "This tale has spoilers.", until the reader
  chooses **Show the tale**;
- its link previews never show its feature image either (see
  [Link previews][link previews]).

For a spoiler inside a tale, use Ghost's toggle card. On the site it's a
spoiler block: its heading shows, and the rest stays hidden until the reader
opens it.

## Previewing

Ghost's **Preview** shows a draft before you publish it. It shows the tale in
Ghost's own theme, not the site's look, so it's for checking the words and
pictures. Drafts never reach the site: the tales service only reads published
tales.

Preview links only open with the site's access code (**Settings → Membership
→ Access**). The editor enters it for you, so previews open straight from it.
Anyone else with a preview link is asked for the code, and search engines
never see one.

## Publishing

Choose **Publish** in Ghost, either now or at a time you set. The tale shows on
the Tales page within a minute, as the tales service keeps what it reads from
Ghost for a minute at a time. Changes to a published tale reach the site the
same way, and so does **Unpublish**, which takes a tale off the site again.

Each tale's address comes from its **Post URL** (Ghost's post settings), which
Ghost makes from the title, such as `the-first-tale` for "The First Tale". It
can only hold lowercase letters, numbers, `-` and `_`. Change it before you
publish if you like. Changing it afterwards moves the tale to a new address,
and links to the old one stop working.

## Link previews

When a tale's address is shared on Discord, X, WhatsApp, Facebook and the
like, the preview shows the tale's own title, summary and picture. Each comes
from the first of these that's set in Ghost's post settings:

| Preview | Comes from |
| --- | --- |
| The page's title | **Meta data** title, then the tale's title, with " – Tales From Eorzea" after it |
| Search engines' description | **Meta data** description, then the summary |
| Facebook, Discord and WhatsApp | **Facebook card** title, description and picture, then the tale's title, the summary and the feature image |
| X | **X card** title, description and picture, then the Facebook ones |

Without a picture, the preview shows the Tales card, made for the purpose (see
[Site design][hero picture and link preview]). For a tale with spoilers, the
preview only uses a picture you've chosen for its Facebook or X card, never
the feature image, so the Tales card shows unless you choose one.

Ghost's **Canonical URL** setting isn't used: each tale's canonical address is
its own page on aetherandallure.com, which search engines list instead of
anything on cms.aetherandallure.com.

Sites keep a copy of a preview once they've shown it, so a change can take a
while to show where the link has been shared before. To see a preview, or to
make Facebook fetch it again, paste the tale's address into Meta's
[Sharing Debugger][sharing debugger].

## What the site doesn't use

Only published posts come through. The site never shows Ghost's pages, tag
pages or author pages, and the post settings not listed here (such as code
injection) don't reach it. Members, newsletters and comments are turned off
in Ghost (see [Ghost's settings][ghosts settings]), so a tale is never emailed
and has no comments.

[the tales service]: https://github.com/jaygtel/ffxivshop/wiki/Hosting-on-your-server#the-tales-service
[ghost]: https://github.com/jaygtel/ffxivshop/wiki/Hosting-on-your-server#ghost
[ghosts settings]: https://github.com/jaygtel/ffxivshop/wiki/Hosting-on-your-server#ghosts-settings
[hero picture and link preview]: https://github.com/jaygtel/ffxivshop/wiki/Site-design#hero-picture-and-link-preview
[the homepage]: https://github.com/jaygtel/ffxivshop/wiki/Site-design#the-homepage
[spoilers]: https://github.com/jaygtel/ffxivshop/wiki/Tales#spoilers
[link previews]: https://github.com/jaygtel/ffxivshop/wiki/Tales#link-previews

[tales page]: https://aetherandallure.com/tales
[sharing debugger]: https://developers.facebook.com/tools/debug/
