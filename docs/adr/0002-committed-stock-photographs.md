# Commit stock photographs, never hotlink them

Product photography is downloaded from Pexels into the repo and referenced
locally. Pexels allows commercial use without attribution, but hotlinks break
when a photo is removed, and a portfolio piece must not ship broken images. Each
downloaded file is recorded in `CREDITS.md` with photographer, source page,
licence, and download date, so the licence claim is auditable. Unsplash and
Pixabay are fallbacks only, and each photo's licence is checked on its own page
before use.

**Consequences:** the repo carries image weight; images are resized and
compressed before commit. Replacing a photo means updating both the asset and
its credit entry.
