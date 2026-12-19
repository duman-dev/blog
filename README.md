# duman blog

Jekyll ile yapılmış sade bir blog. GitHub Pages kendisi derler, build adımı yok.

## Yazı eklemek

`_posts/` klasörüne `YYYY-AA-GG-baslik.md` adında bir dosya ekle:

```markdown
---
title: Yazının başlığı
tags: [ai, notlar]
---
Yazı buraya, markdown olarak.
```

Commit'le, push'la, bir dakika içinde yayında.

## Yayınlamak

1. GitHub'da `blog` adlı bir repo aç ve bu klasörü push'la.
2. Repo → Settings → Pages → "Deploy from a branch" → `main` / `(root)`.
3. Adres: https://duman-dev.github.io/blog

Siteyi `duman-dev.github.io` reposunun kendisine koyacaksan `_config.yml` içinde
`baseurl: ""` yap.

## Yerelde çalıştırmak (isteğe bağlı)

Ruby gerekir:

```bash
bundle install
bundle exec jekyll serve
```
