# Analizzatore Spettrale Tremori — WitMotion IMU

Applicazione web client-side per l'analisi quantitativa nel dominio della frequenza e del tempo-frequenza di tracciati accelerometrici e giroscopici registrati con sensori inerziali **WitMotion** (file `.txt` / `.csv` / `.tsv`).

## Caratteristiche Principali
- **Elaborazione 100% locale:** i file caricati vengono letti ed elaborati interamente nella memoria del browser senza alcuna trasmissione verso server esterni.
- **Parsing automatico:** compatibile con intestazioni WitMotion standard (`AccX`, `AccY`, `AccZ`, `AsX`, `AsY`, `AsZ`), separatori a tabulazione/virgola/spazio, timestamp `HH:MM:SS.fff` o `HH:MM:SS:fff`, e selezione del singolo dispositivo in caso di registrazioni multi-sensore (`DeviceName`).
- **Analisi spettrale e tempo-frequenza:**
  - Spettro di ampiezza (metodo di Welch) con identificazione automatica fino a 3 picchi dominanti ($f_1, f_2, f_3$) e riconoscimento della 2ª armonica ($2f_1$).
  - Calcolo dell'ampiezza RMS nella banda $f_1 \pm 1\text{ Hz}$ e stima dell'escursione meccanica in millimetri tramite doppia integrazione nel dominio della frequenza.
  - Calcolo del **Tremor Stability Index (TSI)** ciclo-per-ciclo (scarto interquartile della frequenza istantanea).
  - Spettrogramma Tempo-Frequenza (STFT) per valutare latenze ri-emergenti ed *entrainment*.
- **Confronto tra due tracciati:** sovrapposizione spettrale e calcolo dello shift di frequenza ($\Delta f$) per test con carico inerziale al polso o confronto bilaterale.
- **Esportazione:** salvataggio dei singoli grafici in PNG ad alta risoluzione (2400×1120 px), esportazione dei parametri in CSV e stampa/PDF del referto.

## Pipeline di Elaborazione del Segnale
1. **Ricampionamento uniforme:** interpolazione lineare su griglia temporale regolare calcolata dalla mediana degli intervalli $\Delta t$, con rilevamento di eventuali interruzioni Bluetooth ($> 100\text{ ms}$).
2. **Filtraggio passa-banda a fase zero:** filtro Butterworth forward-backward (`filtfilt`) nella banda **1.5 – 25 Hz** per rimuovere la componente gravitazionale statica, la deriva posturale lenta e il rumore ad alta frequenza.
3. **Riduzione dimensionale (PCA):** estrazione della prima componente principale ($\text{PC}_1$) dalla matrice di covarianza triassiale filtrata, evitando la distorsione armonica indotta dalla norma euclidea.
4. **Stima spettrale (Welch):** finestre di Hann da $2.5\text{ s}$ con sovrapposizione al 50% e *zero-padding* per risoluzione frequenziale $\le 0.1\text{ Hz}$.

## Autore e Citazione
- **Autore:** Ludovico Miccoli — ORCID: [0009-0002-0418-7274](https://orcid.org/0009-0002-0418-7274)

Se utilizzi questo strumento per attività di ricerca o pubblicazioni scientifiche, cita il repository indicando l'autore e l'identificativo ORCID sopra riportati.

## Avvertenze Regolatorie
Questo software è destinato esclusivamente alla ricerca scientifica e all'analisi quantitativa del segnale. Non costituisce un dispositivo medico certificato ai sensi del Regolamento (UE) 2017/745 (MDR) e non sostituisce il giudizio clinico specialistico né la polimiografia di superficie.
