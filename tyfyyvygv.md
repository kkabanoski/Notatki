# tyfyyvygv
ijhinhun
# Przykład wszystkich funkcji

To **pogrubienie**, to *kursywa*, a to ~~przekreślenie~~. Kod w linii: `const x = 42`. Link zewnętrzny: [GitHub](https://github.com). Tagi inline: #przyklad #markdown.

> **Wskazówka:** panel po prawej pokazuje spis treści, backlinki, linki wychodzące, tagi i metadane (ścieżka, SHA, rozmiar, aliasy).

## Nagłówki i spis treści

---


### Poziom 3

#### Poziom 4

##### Poziom 5

###### Poziom 6

## Linki i wiki-linki

- Wiki-link do istniejącej notatki: [[Przyklad-Markdown]]
- Wiki-link z aliasem i skokiem do sekcji: [[Przyklad-Markdown#Tabele|przejdź do tabel]]
- Alias z frontmattera: [[Wzór notatki]]
- Link Markdown do pliku .md: [ta sama notatka](Przyklad-Markdown.md)
- Link zewnętrzny: <https://docs.github.com>
- Nieistniejąca notatka (klik utworzy plik): [[Nowa notatka]]

## Listy

- punkt
  - podpunkt
  - kolejny podpunkt

1. pierwszy
2. drugi
3. trzeci

- [x] zadanie zrobione
- [ ] zadanie do zrobienia

## Cytaty

> Cytat pierwszego poziomu.
>
> > Zagnieżdżony cytat.
>
> Powrót do pierwszego poziomu.

## Tabele

| Funkcja | Składnia | Status |
| :-- | :--: | --: |
| Pogrubienie | `**tekst**` | OK |
| Tabela | GFM | OK |
| Matematyka | `$e^{i\pi}$` | OK |

## Kod

```ts
interface Note {
  path: string;
  tags: string[];
}

export function isMarkdown(path: string): boolean {
  return path.toLowerCase().endsWith(".md");
}
```

```bash
npm run dev
curl -s http://localhost:3000/api/auth/session
```

## Matematyka (KaTeX)

Wzór w linii: $E = mc^2$ oraz $\int_0^1 x^2\,dx = \tfrac{1}{3}$.

$$
\sum_{n=1}^{\infty} \frac{1}{n^2} = \frac{\pi^2}{6}
$$

## Obrazy i załączniki

Obraz zdalny:

![Avatar GitHuba](https://avatars.githubusercontent.com/u/9919?s=200&v=4)

Lokalny obraz/załącznik zadziała, gdy dodasz plik do skarbca:

```markdown
![Schemat](Zalaczniki/schemat.png)
[Otwórz PDF](Zalaczniki/przyklad.pdf)
```

## Separator

---

## Obsługiwane i ograniczenia

- **Obsługiwane:** GFM (tabele, listy zadań, przekreślenia, autolinki), KaTeX, podświetlanie kodu, wiki-linki z aliasami i nagłówkami, tagi inline/frontmatter, obrazy i załączniki, backlinki, graf.
- **Nieobsługiwane:** przypisy `[^1]`, Mermaid, surowy HTML, osadzenia `![[plik.png]]` (użyj `![alt](sciezka.png)`).
Dodatkowo poprawiłem rozwiązywanie aliasów/tytułów z frontmattera w podglądzie — klik w [[Wzór notatki]] działa teraz tak samo jak w panelu backlinków. Aby zobaczyć backlinki i krawędzie w grafie, utwórz drugą notatkę i wstaw w niej [[Przykład wszystkich funkcji]].