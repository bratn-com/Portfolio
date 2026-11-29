# Podpięcie portfolio pod bratn.com (GitHub Pages)

Strona jest deployowana z workflow **Deploy GitHub Pages** (`bratn-com.github.io/Portfolio/`). Po podpięciu domeny działa w **root** — bez `/Portfolio` w URL.

## 1. Repo (już w PR)

- Plik `CNAME` z `www.bratn.com` trafia w deploy.

## 2. GitHub (raz, ~2 min)

1. **Settings → Pages → Custom domain** — wpisz `www.bratn.com` (Enter).
2. Po propagacji DNS dodaj też `bratn.com`, jeśli chcesz apex (albo tylko www).
3. Gdy DNS jest OK: **Enforce HTTPS**.

Źródło buildu: **GitHub Actions** (nie branch).

## 3. DNS u rejestratora (zastępuje obecny Figma)

**Obecnie** `www` idzie na `sites.figma.net` — te rekordy usuń.

| Host | Typ | Wartość |
|------|-----|---------|
| `www` | CNAME | `bratn-com.github.io` |
| `@` (apex) | A | `185.199.108.153` |
| `@` | A | `185.199.109.153` |
| `@` | A | `185.199.110.153` |
| `@` | A | `185.199.111.153` |

TTL: 300–3600 s. Propagacja zwykle 15 min–kilka h.

## 4. Przed przełączeniem

- Zmerguj do `main` branch z całym portfolio (np. PR #2), żeby produkcja na domenie była aktualna.
- Po pierwszym deployu na `main` sprawdź: https://bratn-com.github.io/Portfolio/

## 5. Po przełączeniu

- https://www.bratn.com/ — główna
- https://bratn.com/ — jeśli skonfigurowałeś apex w GitHub + rekordy A

Stary hosting Figma możesz wyłączyć w panelu Figma po tym, jak nowa strona działa.