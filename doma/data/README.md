# Vyměnitelná vstupní data

Tato složka je oddělená od nástrojů a notebooků. Obsahuje pouze vstupní data a výsledky. Notebooky ani webový nástroj se kvůli výměně karet nemusí přepisovat.

## Výměna karty

Každá karta má vlastní složku v `cards/`:

- `story.md` – celý původní text v češtině, UTF-8; nahraďte obsahem bez změny řádkování.
- `illustration.jpg` – obrazový soubor karty. V repozitáři zatím není vložen, protože čeká na skutečnou ilustraci. Nahrajte jej pod tímto přesným názvem.
- `card.json` – metadata karty a názvy souborů.

**Názvy složek a souborů jsou stabilní identifikátory.** Při výměně dat ponechte cestu stejnou a nahraďte pouze obsah souboru. Pokud chcete jiný název souboru, upravte odpovídající položku v `cards/manifest.json`.

## Připravené karty

Myš, Kocour, Ryba, Slon, Lemur, Zajíc, Čáp, Páv a Kozel mají připravené datové složky a textové placeholdery. Placeholder není skutečná pohádka ani ilustrace a nesmí se použít jako výzkumný vstup.

## Výsledky

`results/index.json` je registr výsledků. Zatím je prázdný. Každý dokončený běh může přidat záznam s cestou k JSON souboru obsahujícímu číselný vektor:

```json
{
  "animal": "mys",
  "mode": "image",
  "model": "model-id",
  "embedding": "results/mys/image/embedding.json",
  "metadata": "results/mys/image/metadata.json"
}
```

Soubor `embedding.json` musí obsahovat pole `vector` s číselnými hodnotami. Vizualizace načítá registr a vypočítá kosinovou podobnost pouze mezi kompatibilními vektory stejného modelu.

## Důležité

- Tato datová složka je oddělená od původního repozitáře `chces_MYS_slovnik_mezer`.
- Neobsahuje MAPU VÝZNAMU.
- Nic v této složce nepřepisuje původní autorské zdroje.
- Všechny zdejší texty označené jako PLACEHOLDER jsou pouze prázdná výměnná místa.
