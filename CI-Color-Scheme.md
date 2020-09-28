*Palette*: **Primary Colors**

| `--p-orange` | `--p-blue` | `--p-grey` | `--p-navy` | `--p-red` |
| :---: | :---: | :---: | :---: | :---: |
| ![#E84610](https://placehold.it/15/E84610/E84610) | ![#009FE3](https://placehold.it/15/009FE3/009FE3) | ![#4A4A4F](https://placehold.it/15/4A4A4F/4A4A4F) | ![#445261](https://placehold.it/15/445261/445261) | ![#D63649](https://placehold.it/15/D63649/D63649) |
| #E84610 | #009FE3 | #4A4A4F | #445261 | #D63649 |

*Palette*: **Secondary Colors**

| `--s-grey` | `--s-yellow` | `--s-pink` | `--s-teal` |
| :---: | :---: | :---: | :---: |
| ![#E6ECF0](https://placehold.it/15/E6ECF0/E6ECF0) | ![#EFB920](https://placehold.it/15/EFB920/EFB920) | ![#FF5A60](https://placehold.it/15/FF5A60/FF5A60) | ![#23BBBB](https://placehold.it/15/23BBBB/23BBBB) |
| #E6ECF0 | #EFB920 | #FF5A60 | #23BBBB |

*Palette*: **Tertiary Colors**

| `--t-grey` |
| :---: |
| ![#E0E7FF](https://placehold.it/15/E0E7FF/E0E7FF) |
| #E0E7FF |

**CSS Color `:root` Variables**

```css
:root {
    /* P = Primary | S = Secondary | T = Tertiary */
    --p-orange: #E84610;
    --p-blue: #009FE3;
    --p-grey: #4A4A4F;
    --p-navy: #445261;
    --p-red: #D63649;
    --s-grey: #E6ECF0;
    --s-yellow: #EFB920;
    --s-pink: #FF5A60;
    --s-teal: #23BBBB;
    --t-grey: #E0E7FF;
    --bg-grey: #F5F5F5;
}

/* How To Use CSS Root Variables */
element {
    color: var(--p-orange);
    background-color: var(--bg-grey);
}
```