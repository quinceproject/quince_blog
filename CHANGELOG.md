# Changelog

All notable changes to this module are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the versioning follows
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.4.12] - 2026-12-14

### Added

- **Latvian and Estonian translations.** The module now ships in Polish and eleven more
  languages.

### Fixed

- **Admin menu tab names follow the shop languages.** The tab now has a translatable
  name, and the upgrade re-translates tab names in every installed language.
- **Screen titles are translated.** The title passed to the panel was plain English text.
- **Teasers tab and other texts translated** that showed in English in every language.
- **Post editor**: no console error at the category list.
- **Multilingual fields open on the employee's language.**

## [0.4.11] - 2026-12-10

### Added

- **Translations in nine languages**: French, Spanish, Italian, German, Czech, Portuguese
  (Portugal), Ukrainian, Lithuanian and Slovak, in `translations/<locale>/`.

## [0.4.10] - 2026-12-09

### Changed

- **Uploaded JPG and PNG images are saved as WebP.** A photo or a PNG export of a few
  megabytes becomes a file over ten times smaller with the same dimensions and look.
  The quality follows the shop's image settings (WebP quality), and PNG transparency
  is kept. AVIF and WebP uploads stay as they are. A server without WebP support in GD
  keeps the original format. Images uploaded before the update are not converted.

## [0.4.9] - 2026-12-09

### Fixed

- **Switching the language on a post, category or tag page opens the right address.**
  The language switcher kept the slug of the previous language (for example
  `/en/blog/<Polish slug>`), which ended in a 404. A slug from another language now
  redirects (301) to the same post, category or tag under the slug of the current
  language, also with the draft preview link.
- **The "not found" page of the blog has the shop's header, footer and styles.** A
  missing post rendered only the bare message, and a missing category or tag switched
  to a page without style sheets.

## [0.4.8] - 2026-12-09

### Fixed

- **The view counter on a post reads "Views: 12"** instead of a number followed by a
  noun. Translations have no plural forms, so the Polish version showed wrong forms
  such as "1 wyświetleń".
- **Opening a draft or scheduled post through the preview link no longer counts as a
  view.** The author checking a post before publication added views before the first
  customer saw it.

The look of tables, links, quotes and images in post content comes with the Quince
theme 0.1.73.

## [0.4.7] - 2026-11-16

### Changed

- New module logo: the letter Q in the project gradient.
- Files in `src/` stop when opened directly instead of through PrestaShop.

## [0.4.6] - 2026-11-15

### Fixed

- **Draft preview works again.** The preview link used a hash that PrestaShop 9.2
  salts randomly, so it never matched and always ended in a 404.
- **Posts with a future publication date stay hidden until that date**, on the list,
  in categories, tags, the RSS feed and under their own address. Before, a published
  post with a future date was visible at once.

### Security

- A tag name with a quote can no longer run a script in the back office tag list.
- In a multistore, saving a post, category or tag checks that it belongs to the shop
  being edited, so an employee of one shop cannot change another shop's items.
- An excerpt containing `]]>` no longer breaks the RSS feed.

## [0.4.5] - 2026-11-15

### Security

- Every back-office screen of the blog checks the employee's permissions on the
  **Blog** tab (`AdminQuinceBlog`): view, edit and delete separately. Before, any
  logged-in employee, whatever their profile, could open the blog screens and save
  posts, which go out to the shop as HTML. Grant the tab to a profile under
  **Advanced Parameters → Team → Permissions**; SuperAdmin needs nothing.

## [0.4.4] - 2026-11-13

### Fixed

- Blog links in the default language follow the shop setting for the language prefix in
  the address. On PrestaShop 9.2 the prefix can be turned off for the default language,
  and the blog added it anyway, so the same post was reachable under two addresses.

### Changed

- Code comments tidied up. No change in how the shop works.

## [0.4.3] - 2026-11-13

### Fixed

- Blog posts output their structured data again (BlogPosting, breadcrumbs, FAQ). On
  PrestaShop 9.2 the theme printed only the shop's own data and dropped the blog's.
- Blog links in a language other than the default one now carry the language prefix in
  the address, so they no longer lead to a "page not found".
- The alternate language links (hreflang) of posts and categories point to the slug of
  each language, not to the slug of the current one.

## [0.4.2] - 2026-11-10

### Added

- SEO fields on the blog category edit screen: meta title and meta description, per
  language.

### Fixed

- Saving a blog category no longer swaps its languages. The edit screen showed the text
  of one language in the field of another, so every save mixed them up.
- Saving a blog category no longer clears its meta title and meta description.

### Changed

- The blog settings call the post list the blog home page and point to the own SEO
  fields of categories and posts.

## [0.4.1] - 2026-11-10

### Added

- Settings: the title and description of the post list and the title of a tag page,
  per language, under "Blog in search results". The RSS feed uses the same title and
  description.

### Fixed

- Blog pages show their own title and description in the browser tab and in search
  results. Until now the theme printed the shop name on every blog page.

### Changed

- Polish translation completed: the texts added since the previous translation are now translated.
- Texts no longer use long dashes. An empty value in a table shows a hyphen, and
  subcategories are indented with a hyphen.

## [0.4.0] - 2026-11-10

First public release.

### Added

- Posts, categories and tags, per shop and per language, edited in the back office
  with the PrestaShop rich text editor.
- Post fields: excerpt, featured image (JPG, PNG, WEBP or AVIF), meta title, meta
  description, robots, publish date for scheduled posts, featured products and a
  list of frequently asked questions.
- Preview of unpublished posts through a private link.
- Blog pages on clean addresses under `/blog/`: the post list, a post, a category,
  a tag and an RSS feed at `/blog/feed.xml`.
- Meta tags, hreflang links and JSON-LD for posts, breadcrumbs and FAQ.
- Teaser placements in three layouts, each with its own hook to insert anywhere in
  the theme.
- Settings for the post page width, the cover image width and the number of related
  posts.
- Polish translation.
- Declared dependency on Quince Engine.
