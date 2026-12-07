# Klasifikace číslic pomocí CNN (Keras / TensorFlow)

Projekt vypracovaný přesně podle zadání `AI04_DeepLearning.md`.

## Soubory v projektu
- `drawapp.py` – GUI aplikace v `tkinter` pro kreslení číslic myší a jejich predikci.
- `mnist.py` – Načtení datasetu MNIST, definice konvoluční neuronové sítě (CNN), trénink, vyhodnocení a spuštění kreslící aplikace.
- `requirements.txt` – Seznam potřebných knihoven (s opraveným názvem balíčku `pillow`).

## Postup spuštění na vašem počítači

1. Vytvořte a aktivujte virtuální prostředí (volitelné, ale doporučené):
   ```bash
   python -m venv .venv
   # Windows:
   .venv\Scripts\activate
   # Linux / macOS:
   source .venv/bin/activate
   ```

2. Nainstalujte potřebné knihovny:
   ```bash
   pip install -r requirements.txt
   ```
   *(Poznámka: V zadání je překlep `pip install pilow`, správný název balíčku je `pillow`.)*

3. Spusťte hlavní skript:
   ```bash
   python mnist.py
   ```
   Po proběhnutí 5 epoch tréninku a vyhodnocení přesnosti se automaticky otevře okno **„Nakresli číslici“**, kde můžete myší nakreslit číslo 0–9 a kliknout na **Předpovědět**.
