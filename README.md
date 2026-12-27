# Charis SIL

Charis SIL is a serif for long printed texts in all languages that are written in Latin and Cyrillic letters, by SIL International. Its basic letters are like those of Bitstream Charter, by Matthew Carter.

Scripts: Latin, Cyrillic.

| Folder | Styles | Version | In texish |
|---|---|---|---|
| `fonts/CharisSIL-6.200` | Regular, Italic, Bold, Bold Italic | 6.200 | by its file |

## Where it is from

It is from [SIL](https://software.sil.org/charis/), whose `FONTLOG.txt` is here, with the notice of Charter.

These are the unmodified files of their makers and publishers, collected for [texish](https://github.com/texish/texish).

## In texish

texish has no name for it, so a document loads the file, and names it:

    \loadfont{charis}{fonts/CharisSIL-6.200/CharisSIL-Regular.ttf}
    {\typeface{charis} …}

Each other file that is loaded under the same name adds its style to it.

## License

Charis SIL is under the SIL Open Font License 1.1. The text is in `LICENSE`, and beside the fonts in each folder.

> Copyright (c) 1997-2023 SIL International (http://www.sil.org/) with Reserved Font Names "Charis" and "SIL".

“Charis” and “SIL” are Reserved Font Names: a changed version of these fonts may not bear them without the permission of the copyright holder.
