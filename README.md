# 🧪 GFM Playground - Esercitazione Pratica

Benvenuto nel repository di test per **GitHub Flavored Markdown**. Qui sotto trovi tutte le estensioni principali in azione.

> [!NOTE]
> Questo è un blocco **Alert** nativo di GitHub. Puoi usare anche `TIP`, `IMPORTANT`, `WARNING` e `CAUTION`.

---

## 1. Gestione Task e Avanzamento
Le checklist in GFM diventano interattive su GitHub (puoi spuntarle direttamente dalla pagina del README):

- [x] Creare il repository `gfm-playground`
- [x] Aggiungere il file `README.md`
- [ ] ~~Usare vecchio formato testo~~ (deprecato)
- [ ] Aprire una Issue di prova per testare i riferimenti automatici

---

## 2. Tabella con Allineamenti
Usa i due punti (`:`) nella riga separatrice per allineare le colonne:

| Sintassi | Allineamento | Esempio Dato |
| :--- | :---: | ---: |
| `:---` | Sinistra | `testo_sx` |
| `:---:` | Centro | `100%` |
| `---:` | Destra | `42,50 €` |

---

## 3. Codice con Evidenziazione e Diff
Puoi specificare il linguaggio dopo i tre backtick, oppure usare `diff` per mostrare aggiunte e rimozioni:

```python
def saluta(nome: str) -> str:
    return f"Ciao, {nome}! Benvenuto su GitHub."
```

```diff
- vecchia_funzione()
+ saluta("Utente")
```
