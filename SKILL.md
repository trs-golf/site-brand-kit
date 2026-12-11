# TRS Golf Brand Kit: Rules For AI Tools

Read this before designing anything for TRS Golf: web pages, emails, slides, ads or internal tools. See the result you are aiming for at https://brand.trsgolf.com.

## Start Here

1. Link `colors_and_type.css` (https://brand.trsgolf.com/colors_and_type.css). It holds every colour, size and page piece.
2. Build from its classes below. Use the `--trs-` values for anything it doesn't cover, and never type a colour or size by hand.
3. Read `README.md` for voice, photos and logo files.

## The Look

White pages. Light grey panels holding white cards. Black text, with red for the thing to press. Large Title Case headlines, easy reading text, and real golf photos.

## Rules

- **One red**, `--trs-red`, for buttons, tags, stars and the bar under the main headline, turning `--trs-red-dark` when the mouse is over a button.
- Never add a shadow. A white `.card` stands out because it sits on a light grey `.panel`.
- **Title Case** for headings, buttons, labels, tabs and menus. Sentence case for reading text. Nothing in ALL CAPS.
- **Flat colours**, or a photo darkened behind white text with `.photo-hero`. Gradients are never decoration.
- Use one red button per choice. Anything beside it is `.btn-outline`, or `.btn-white` on dark.
- **One main headline per page**, with `.underline` on its key words.
- Use `--trs-radius-cta` corners for buttons, `--trs-radius-control` for cards, photos and tags, `--trs-radius-card` for panels, `--trs-radius-capsule` for tabs and outlined labels.
- **Spacing** in 8px steps, `--trs-sp-1` to `--trs-sp-7`.
- **Anything you can press is at least 44px tall** and shows the red focus outline. Put `.on-dark` round dark areas so the outline turns white.
- **Aeonik** for all text.
- **No emoji** in pages or designs.
- Say what the product does in plain words. Check every claim, price and rating before using it.

## Pieces

| Piece | Classes |
| --- | --- |
| Text | `.hero-title` `.display` `.subhead` `.caption` `.soft` |
| Buttons | `.btn` `.btn-outline` `.btn-white` `.btn-dark`, and `.btn-lg` for checkout |
| Labels | `.tag` (red, on photos) `.label` (outlined, above headings) |
| Choices | `.choice` with `aria-checked`, `.tabs` with `aria-selected`, `.field` |
| Panels | `.panel` `.card` `.photo`. `.card` has no padding, so a photo can fill it; give the text inside `--trs-sp-2` |
| Floating menu | `.menu` holding `.menu__button` `.menu__links` `.menu__logo`. Below 1300px the button shows; add `.is-open` to `.menu` when it is pressed |
| Photo behind text | `.photo-hero` with the photo inside `.photo-hero__bg` |
| Fold-out guide | `<details class="guide">` with `.guide__in` |
| Product row | `.product-row` `.product` `.product__in`, `.price`, then `.progress` |
| Photo and text block | `.photo-text` |
| Help band | `.help-band` |
| Video player | `.player` `.player__screen` `.player__seek` `.player__bar` `.player__chapters` |

Copy the markup for each from the source of https://brand.trsgolf.com.

## Dark Tools

For a dark internal tool, keep the font, headings, Title Case, red and corners. Swap the light grey panel for a dark panel one step lighter than the page, and check every text colour at 4.5 to 1 or better.
