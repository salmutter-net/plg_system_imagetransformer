# Changelog

## 0.6.1
- Fix: `generateUrl()` returned the image path unencoded — file names with spaces or commas broke `srcset` (the
  browser dropped it and loaded the large fallback `src`); the path is now percent-encoded per segment
- Fix: file names with `+` 404ed (`urldecode` turned `+` into a space); path decoding is now `rawurldecode` on both
  sides. Signatures of all other file names are unchanged, so cached pages keep working
## 0.6.0
- Change: Glide 3.2 with Intervention Image 3 (was Glide 2.3 / Intervention Image 2, abandoned) — no PHP 8.4/8.5
  deprecation notices any more (implicitly nullable parameters); deprecation output could end up inside rendered images
- Change: Guzzle PSR-7 removed (the unused response factory was its only use)
- Requirements unchanged: PHP 8.1+, ext-gd (or imagick), ext-fileinfo; new: ext-mbstring (standard on Joomla hosts)
- Note: transformed images are cached under new file names once; old files in the cache folder can be deleted

## 0.5.2
- Fix: category descriptions, tag pages and contact pages were not transformed — their content.prepare contexts (`com_content.category.description`, `com_tags.tag`, `com_contact.*`) were missing
- New: `content-contexts` option — configurable context allowlist, one per line with `*` wildcard support

## 0.5.1
- Fix: keep existing width/height attributes on transformed article images; fill missing ones from intrinsic size (new `content-set-dimensions` option)
- New: `content-intro-params` / `content-fulltext-params` transform `image_intro`/`image_fulltext` in the article images field (originals kept as `_image_intro`/`_image_fulltext`)
- New: category description texts are also processed
- New: en-GB and de-DE language files

## 0.5.0
- New: optional `onContentPrepare` rewriting of `<img>` tags in com_content/mod_custom texts with srcset, sizes and lazy loading
- New: class-based size definitions, `no-transform` opt-out, article/category exclusion lists
- Change: plugin now implements `SubscriberInterface` (Joomla 6 compatibility)
- New: update server for com_installer updates

## 0.4.1
- Optional LIVE fallback for missing source images
