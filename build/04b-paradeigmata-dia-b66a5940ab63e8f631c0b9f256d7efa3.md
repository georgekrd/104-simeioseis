---
title: Παραδείγματα
# Όπως στο 01b-paradeigmata.md: ο τίτλος και οι επικεφαλίδες εμφανίζονται στο HTML χωρίς
# αριθμούς, ενώ τα σχήματα, οι εξισώσεις και οι πίνακες αριθμούνται σε συνέχεια του κεφαλαίου.
numbering:
  title: false
  figure:
    continue: true
  equation:
    continue: true
  table:
    continue: true
kernelspec:
  name: python3
  display_name: Python 3
---

Τα παραδείγματα εφαρμόζουν τις έννοιες του κεφαλαίου σε μικρά δίκτυα διανομής. Το πρώτο
εκτελεί εκτίμηση κατάστασης σε γραμμή ΜΤ με τις λίγες μετρήσεις πραγματικού χρόνου του
διαχειριστή και ψευδομετρήσεις των φορτίων, και δείχνει πόσο βελτιώνεται η εκτίμηση όταν
προστίθενται τα αθροίσματα των έξυπνων μετρητών. Το δεύτερο υπολογίζει τους δείκτες
αξιοπιστίας μιας γραμμής χωρίς αυτοματισμό, με χειροκίνητους χειρισμούς και με αυτόματη
αποκατάσταση της τροφοδότησης, και ελέγχει με ροή ισχύος αν η γειτονική γραμμή αντέχει την
επανατροφοδότηση. Το τρίτο αναγνωρίζει τη φάση σύνδεσης μονοφασικών καταναλωτών ΧΤ από τις
χρονοσειρές τάσης των έξυπνων μετρητών τους. Το τέταρτο εκτελεί τριφασική εκτίμηση κατάστασης
σε ασύμμετρη γραμμή ΧΤ με μονοφασικά φωτοβολταϊκά και δείχνει γιατί το μονοφασικό ισοδύναμο
δεν αρκεί.

:::{tip} Διαδραστική εκτέλεση
Όπως και στα παραδείγματα των προηγούμενων κεφαλαίων, στην ηλεκτρονική έκδοση των σημειώσεων
τα κελιά εκτελούνται στον φυλλομετρητή, ενώ στο PDF εμφανίζονται τα αποτελέσματα με τις
προεπιλεγμένες τιμές. Ο πυρήνας Python ενεργοποιείται με το κουμπί **έναρξης περιβάλλοντος
υπολογισμού** και τα κελιά κάθε παραδείγματος εκτελούνται με τη σειρά, επειδή χρησιμοποιούν
συναρτήσεις και μεταβλητές που ορίζονται στα προηγούμενα κελιά. Τα τέσσερα παραδείγματα
είναι ανεξάρτητα μεταξύ τους.

Οι παράμετροι μεταβάλλονται με τους **ολισθητές** των υποενοτήτων «Παραμετρική διερεύνηση με
ολισθητές» ή με το κουμπί **ανοίγματος σε Jupyter**, το οποίο φορτώνει τη σελίδα ως
σημειωματάριο με δυνατότητα πλήρους επεξεργασίας του κώδικα.
:::

## Εκτίμηση κατάστασης γραμμής ΜΤ με ψευδομετρήσεις

Το παράδειγμα εφαρμόζει την εκτίμηση κατάστασης της ενότητας [«Εκτίμηση κατάστασης στα
δίκτυα διανομής»](#sec:dsse) σε μια γραμμή ΜΤ 20 kV με 11 κόμβους εκτός του ζυγού ΜΤ
([](#fig-grammi-dsse)), με τα σύμβολα όπως στο [](#fig:dsse). Ο κορμός της γραμμής έχει αγωγό
95 ACSR, μήκος 15 km και τους κόμβους 1 έως 6, με δύο διακλαδώσεις 35 ACSR μήκους 5 και 7 km
προς τους κόμβους 7–8 και 9–11. Σε εννέα κόμβους συνδέονται υποσταθμοί ΜΤ/ΧΤ, με
συνολικό φορτίο 7 MW κατά τα προφίλ φορτίου, και στον κόμβο 6 φωτοβολταϊκός σταθμός 3 MW με
RTU. Οι μετρήσεις πραγματικού χρόνου είναι η τάση του ζυγού ΜΤ (τυπική απόκλιση 0,2%), η
ενεργή και η άεργη ισχύς στην αναχώρηση της γραμμής (1%), η ροή ισχύος στον
τηλεχειριζόμενο διακόπτη του κλάδου 3–4 (2%) και η ισχύς του σταθμού ΑΠΕ (2%). Οι κόμβοι 2
και 4 είναι κόμβοι διακλάδωσης χωρίς φορτίο, με εικονικές μετρήσεις μηδενικής έγχυσης. Για
τα φορτία των υποσταθμών ΜΤ/ΧΤ ο διαχειριστής διαθέτει μόνο τα προφίλ τους, από τα οποία η
πραγματική ζήτηση κάθε υποσταθμού αποκλίνει τυχαία κατά 40% (τυπική απόκλιση)· τα προφίλ
εισάγονται ως ψευδομετρήσεις με την ίδια τυπική απόκλιση. Στο σχήμα οι τιμές σε παρένθεση είναι
οι τυπικές αποκλίσεις των σφαλμάτων.

:::{figure} figures/dsse-example.svg
:label: fig-grammi-dsse
:width: 100%

Η γραμμή ΜΤ του παραδείγματος με τις μετρήσεις της εκτίμησης κατάστασης.
:::

Η ροή ισχύος της γραμμής επιλύεται με σάρωση προς τα πίσω και προς τα εμπρός, η οποία
εκμεταλλεύεται την ακτινική δομή και αναλύεται στο Κεφάλαιο 5. Το πρώτο κελί ορίζει το
δίκτυο και τη ροή ισχύος.

```{code-cell} python
import numpy as np
import matplotlib.pyplot as plt

np.set_printoptions(precision=4, suppress=True)

# --- γραμμή ΜΤ 20 kV: κλάδοι (γονικός κόμβος, κόμβος, μήκος km, αγωγός) ---
AGOGOI = {"95 ACSR": (0.215, 0.334, 448),      # r, x (Ω/km), I_max (A)
          "35 ACSR": (0.576, 0.397, 224)}
KLADOI = [
    (0, 1, 2.0, "95 ACSR"), (1, 2, 2.0, "95 ACSR"), (2, 3, 2.5, "95 ACSR"),
    (3, 4, 2.5, "95 ACSR"), (4, 5, 3.0, "95 ACSR"), (5, 6, 3.0, "95 ACSR"),
    (2, 7, 2.0, "35 ACSR"), (7, 8, 3.0, "35 ACSR"),
    (4, 9, 2.5, "35 ACSR"), (9, 10, 2.5, "35 ACSR"), (10, 11, 2.0, "35 ACSR"),
]
NB = 12                         # κόμβοι 0 (ζυγός ΜΤ) έως 11
U_B, S_B = 20e3, 1e6            # βάσεις: 20 kV, 1 MVA
Z_B = U_B ** 2 / S_B            # 400 Ω
I_B = S_B / (np.sqrt(3) * U_B)  # 28,9 A
# προφίλ φορτίου των υποσταθμών ΜΤ/ΧΤ (kW, kvar): οι ψευδομετρήσεις
PROFIL = {1: (800, 300), 3: (1000, 400), 5: (700, 260), 6: (900, 350),
          7: (600, 220), 8: (900, 340), 9: (500, 180), 10: (600, 220),
          11: (1000, 380)}
PV = {6: 3000}                  # σταθμός ΑΠΕ στον κόμβο 6 (kW), με RTU
V0 = 1.02                       # τάση ζυγού ΜΤ (p.u.)

GONEAS = {t: f for f, t, _, _ in KLADOI}
Z = {t: complex(*AGOGOI[a][:2]) * L / Z_B for f, t, L, a in KLADOI}


def vathos(n):
    d = 0
    while n != 0:
        n, d = GONEAS[n], d + 1
    return d


PROS_TA_PISO = sorted(range(1, NB), key=lambda n: -vathos(n))   # φύλλα → ρίζα
PROS_TA_EMPROS = PROS_TA_PISO[::-1]


def sarosi(s_inj, v0=V0, tol=1e-9):
    """Ροή ισχύος ακτινικού δικτύου με σάρωση προς τα πίσω και προς τα εμπρός.

    s_inj: μιγαδικές καθαρές εγχύσεις (p.u., παραγωγή − φορτίο) ανά κόμβο.
    Επιστρέφει τις μιγαδικές τάσεις και τη ροή S στο άκρο λήψης κάθε κλάδου.
    """
    V = np.full(NB, v0, dtype=complex)
    for _ in range(50):
        S = np.zeros(NB, dtype=complex)
        for n in PROS_TA_PISO:    # ροές: φορτία και απώλειες κατάντη
            S[n] -= s_inj[n]
            S[GONEAS[n]] += S[n] + Z[n] * abs(S[n] / V[n]) ** 2
        V_neo = V.copy()
        for n in PROS_TA_EMPROS:  # τάσεις: από τη ρίζα προς τα φύλλα
            V_neo[n] = V_neo[GONEAS[n]] - Z[n] * np.conj(S[n] / V[n])
        if np.max(np.abs(V_neo - V)) < tol:
            return V_neo, S
        V = V_neo
    raise RuntimeError("η σάρωση δεν συγκλίνει")


def egxyseis(rng, sigma=0.4):
    """Πραγματικές εγχύσεις: προφίλ με τυχαία απόκλιση και σταθμός ΑΠΕ."""
    s = np.zeros(NB, dtype=complex)
    for n, (P, Q) in PROFIL.items():
        apoklisi = max(0.1, 1 + sigma * rng.standard_normal())
        s[n] -= complex(P, Q) / 1e3 * apoklisi
    for n, P in PV.items():
        s[n] += P / 1e3
    return s


rng = np.random.default_rng(1)
V_true, S_true = sarosi(egxyseis(rng))
print("κόμβος   V (p.u.)  θ (°)")
for n in range(NB):
    th = np.degrees(np.angle(V_true[n]))
    print(f"{n:4d}     {abs(V_true[n]):.4f}  {th:6.2f}")
print(f"ισχύς στην αναχώρηση: {S_true[1].real:.2f} MW, "
      f"{S_true[1].imag:.2f} Mvar")
```

Οι τάσεις μειώνονται κατά μήκος της γραμμής, με τη χαμηλότερη τιμή στο άκρο της δεύτερης
διακλάδωσης (κόμβος 11), ενώ ο σταθμός ΑΠΕ ανυψώνει ελαφρά την τάση των κόμβων 5 και 6. Οι
γωνίες δεν υπερβαίνουν τη μία μοίρα, όπως είναι τυπικό στα δίκτυα διανομής, γεγονός που
καθιστά τις μετρήσεις γωνίας αδιάφορες για την εκτίμηση κατάστασης σε μόνιμη κατάσταση.

Η εκτίμηση σταθμισμένων ελαχίστων τετραγώνων της [](#eq:dsse-wls) υλοποιείται με τις
συναρτήσεις μετρήσεων για το μέτρο της τάσης, την έγχυση ισχύος ενός κόμβου και τη ροή
ισχύος στο άκρο αποστολής ενός κλάδου, και με αριθμητικό υπολογισμό του ιακωβιανού πίνακα,
ο οποίος είναι απλούστερος από τις αναλυτικές παραγώγους του Κεφαλαίου 1 και αρκεί για
δίκτυο λίγων κόμβων. Το διάνυσμα κατάστασης περιλαμβάνει τις γωνίες των κόμβων 1 έως 11 και
τα μέτρα των τάσεων όλων των κόμβων, μαζί με τον ζυγό ΜΤ, του οποίου η τάση μετράται.

```{code-cell} python
def h_metriseis(x, eidi):
    """Συναρτήσεις μετρήσεων h(x), με x = [θ_1 … θ_11, V_0 … V_11]."""
    th = np.r_[0.0, x[:NB - 1]]
    V = x[NB - 1:]
    Vc = V * np.exp(1j * th)
    # ρεύματα των κλάδων, με δείκτη τον κόμβο λήψης
    I = {n: (Vc[GONEAS[n]] - Vc[n]) / Z[n] for n in range(1, NB)}
    out = []
    for eidos, n in eidi:
        if eidos == "V":
            out.append(V[n])
        elif eidos in ("P", "Q"):    # έγχυση στον κόμβο n
            katanti = [k for k in range(1, NB) if GONEAS[k] == n]
            s = sum(Vc[n] * np.conj(I[k]) for k in katanti)
            if n != 0:
                s -= Vc[n] * np.conj(I[n])
            out.append(s.real if eidos == "P" else s.imag)
        elif eidos in ("Pf", "Qf"):  # ροή στο άκρο αποστολής του κλάδου n
            s = Vc[GONEAS[n]] * np.conj(I[n])
            out.append(s.real if eidos == "Pf" else s.imag)
    return np.array(out)


def wls(z, eidi, sigma, tol=1e-6):
    """Εκτίμηση σταθμισμένων ελαχίστων τετραγώνων με αριθμητική ιακωβιανή."""
    x = np.r_[np.zeros(NB - 1), np.full(NB, V0)]          # επίπεδη εκκίνηση
    W = 1 / sigma ** 2
    for it in range(1, 40):
        h = h_metriseis(x, eidi)
        H = np.empty((len(z), len(x)))
        for j in range(len(x)):
            e = np.zeros(len(x))
            e[j] = 1e-6
            dh = h_metriseis(x + e, eidi) - h_metriseis(x - e, eidi)
            H[:, j] = dh / 2e-6
        G = H.T @ (W[:, None] * H)
        dx = np.linalg.solve(G, H.T @ (W * (z - h)))
        x += dx
        if np.max(np.abs(dx)) < tol:
            return x, it
    raise RuntimeError("η εκτίμηση δεν συγκλίνει")


def ektimisi(rng, metrites=False, tasi=False, sigma_pseudo=0.4,
             sigma_sm=0.04, sigma_v0=0.002):
    """Μία εκτίμηση: πραγματική κατάσταση, μετρήσεις με θόρυβο, εκτίμηση WLS.

    metrites: τα φορτία μετρώνται από τα αθροίσματα των έξυπνων μετρητών
    (σφάλμα sigma_sm) αντί για ψευδομετρήσεις από τα προφίλ (sigma_pseudo).
    tasi: μετρώνται και οι τάσεις των έξυπνων μετρητών. sigma_v0: σφάλμα
    της μέτρησης τάσης του ζυγού ΜΤ.
    """
    s_true = egxyseis(rng, sigma_pseudo)
    V, S = sarosi(s_true)
    I_true = np.abs([(V[GONEAS[n]] - V[n]) / Z[n] for n in range(1, NB)])
    eidi, z, sg = [], [], []

    def metrisi(eidos, n, timi, sigma):
        eidi.append((eidos, n))
        z.append(timi + sigma * rng.standard_normal())
        sg.append(sigma)

    # αναχώρηση της γραμμής: τάση του ζυγού ΜΤ και ροή ισχύος
    Sf1 = V[0] * np.conj((V[0] - V[1]) / Z[1])
    metrisi("V", 0, abs(V[0]), sigma_v0)
    metrisi("Pf", 1, Sf1.real, 0.01 * abs(Sf1))
    metrisi("Qf", 1, Sf1.imag, 0.01 * abs(Sf1))
    # τηλεχειριζόμενος διακόπτης 3–4
    Sf4 = V[3] * np.conj((V[3] - V[4]) / Z[4])
    metrisi("Pf", 4, Sf4.real, 0.02 * abs(Sf4))
    metrisi("Qf", 4, Sf4.imag, 0.02 * abs(Sf4))
    # εικονικές μετρήσεις μηδενικής έγχυσης στους κόμβους διακλάδωσης
    for n in (2, 4):
        metrisi("P", n, 0.0, 1e-3)
        metrisi("Q", n, 0.0, 1e-3)
    # φορτία: αθροίσματα έξυπνων μετρητών ή ψευδομετρήσεις από τα προφίλ
    for n, (P, Q) in PROFIL.items():
        p_true = s_true[n].real - PV.get(n, 0) / 1e3
        q_true = s_true[n].imag
        if metrites:
            metrisi("P", n, p_true, sigma_sm * P / 1e3)
            metrisi("Q", n, q_true, sigma_sm * Q / 1e3)
        else:
            eidi += [("P", n), ("Q", n)]
            z += [-P / 1e3, -Q / 1e3]
            sg += [sigma_pseudo * P / 1e3, sigma_pseudo * Q / 1e3]
        if tasi:  # τάσεις των έξυπνων μετρητών, ανηγμένες στη ΜΤ
            metrisi("V", n, abs(V[n]), 0.01)
    # ο σταθμός ΑΠΕ μετράται από την RTU του· η έγχυση του κόμβου 6 είναι
    # το άθροισμα της μέτρησης της RTU και του φορτίου, με άθροισμα των
    # διακυμάνσεων
    for n, P in PV.items():
        for eidos, timi in (("P", P / 1e3), ("Q", 0.0)):
            k = eidi.index((eidos, n))
            z[k] += timi + 0.02 * P / 1e3 * rng.standard_normal()
            sg[k] = np.hypot(sg[k], 0.02 * P / 1e3)
    x, it = wls(np.array(z), eidi, np.array(sg))
    th_est = np.r_[0.0, x[:NB - 1]]
    V_est = x[NB - 1:]
    Vc = V_est * np.exp(1j * th_est)
    I_est = np.abs([(Vc[GONEAS[n]] - Vc[n]) / Z[n] for n in range(1, NB)])
    return dict(V=abs(V), V_est=V_est, I=I_true, I_est=I_est, it=it)


rng = np.random.default_rng(1)
apot = ektimisi(rng)
print(f"η εκτίμηση συνέκλινε σε {apot['it']} επαναλήψεις\n")
print("κόμβος   V      V_est   σφάλμα (%)")
for n in range(NB):
    print(f"{n:4d}   {apot['V'][n]:.4f}  {apot['V_est'][n]:.4f}   "
          f"{100 * (apot['V_est'][n] - apot['V'][n]):+.2f}")
print("\nρεύματα κλάδων (A)")
print("πραγματικά:", np.round(apot["I"] * I_B, 0))
print("εκτιμώμενα:", np.round(apot["I_est"] * I_B, 0))
```

Η εκτίμηση συγκλίνει σε τέσσερις επαναλήψεις. Οι τάσεις του κορμού εκτιμώνται με σφάλμα
κάτω από 0,1%, επειδή καθορίζονται κυρίως από τις μετρήσεις της αναχώρησης και του
τηλεχειριζόμενου διακόπτη, ενώ στο άκρο της δεύτερης διακλάδωσης το σφάλμα φθάνει το 0,5%,
επειδή η πτώση τάσης της διακλάδωσης εξαρτάται από φορτία που είναι γνωστά μόνο από τα
προφίλ. Τα ρεύματα των κλάδων κατάντη του τηλεχειριζόμενου διακόπτη εκτιμώνται με σφάλματα
14–22%: η εκτίμηση κατάστασης δεν μπορεί να μάθει την κατανομή του φορτίου μεταξύ των υποσταθμών μιας
διακλάδωσης από μετρήσεις που βρίσκονται ανάντη της.

Μία μόνο εκτίμηση δεν αρκεί για την αξιολόγηση, επειδή τα σφάλματα είναι τυχαία. Το επόμενο
κελί επαναλαμβάνει την εκτίμηση για 60 τυχαίες πραγματοποιήσεις των φορτίων και των
σφαλμάτων μέτρησης και υπολογίζει το τετραγωνικό μέσο σφάλμα των τάσεων και των ρευμάτων
για τέσσερις περιπτώσεις: ψευδομετρήσεις από προφίλ με απόκλιση 40%, καλύτερα προφίλ με
απόκλιση 20%, αθροίσματα έξυπνων μετρητών ανά υποσταθμό ΜΤ/ΧΤ με σφάλμα 4% και,
επιπλέον, τις τάσεις που μετρούν οι έξυπνοι μετρητές, ανηγμένες στη ΜΤ με σφάλμα 1%.

```{code-cell} python
PERIPTOSEIS = {
    "ψευδομετρήσεις, απόκλιση 40%": dict(),
    "ψευδομετρήσεις, απόκλιση 20%": dict(sigma_pseudo=0.2),
    "έξυπνοι μετρητές: P, Q": dict(metrites=True),
    "έξυπνοι μετρητές: P, Q και V": dict(metrites=True, tasi=True),
}
N_MC = 60
sfalmata = {}
print(f"{'':29s}{'σφάλμα τάσης (%)':>20s}{'σφάλμα ρεύματος (A)':>23s}")
print(f"{'':29s}{'RMS':>10s}{'μέγιστο':>10s}{'RMS':>12s}{'μέγιστο':>11s}")
for onoma, kw in PERIPTOSEIS.items():
    rng = np.random.default_rng(2026)
    ev, ei = [], []
    for _ in range(N_MC):
        r = ektimisi(rng, **kw)
        ev.append(r["V_est"] - r["V"])
        ei.append((r["I_est"] - r["I"]) * I_B)
    sfalmata[onoma] = (np.array(ev), np.array(ei))
    ev, ei = sfalmata[onoma]
    print(f"{onoma:29s}{100 * np.sqrt((ev ** 2).mean()):10.2f}"
          f"{100 * np.abs(ev).max():10.2f}{np.sqrt((ei ** 2).mean()):12.1f}"
          f"{np.abs(ei).max():11.0f}")
```

Με τις ψευδομετρήσεις των προφίλ οι τάσεις εκτιμώνται με τετραγωνικό μέσο σφάλμα 0,3% και
μέγιστο πάνω από 1%, ενώ τα ρεύματα των κλάδων με σφάλμα 8 A κατά μέσο όρο και έως 26 A, σε
κλάδους με ρεύμα 30 έως 160 A. Η βελτίωση των προφίλ στο 20% υποδιπλασιάζει το σφάλμα των
ρευμάτων. Τα αθροίσματα των έξυπνων μετρητών, που αντικαθιστούν τις ψευδομετρήσεις με
σχεδόν πραγματικές μετρήσεις, μειώνουν το σφάλμα των ρευμάτων στο 1 A, δηλαδή καθιστούν
γνωστή τη φόρτιση κάθε τμήματος της γραμμής, ενώ οι τάσεις των μετρητών μειώνουν και το
σφάλμα των τάσεων στο 0,18%, το οποίο πλέον καθορίζεται από την ακρίβεια της μέτρησης της
τάσης του ζυγού ΜΤ. Το σχήμα που ακολουθεί δείχνει το τετραγωνικό μέσο σφάλμα της τάσης
κάθε κόμβου και το σφάλμα του ρεύματος κάθε κλάδου για τις τέσσερις περιπτώσεις. Ο κώδικας
του κελιού αφορά μόνο τη σχεδίαση και εμφανίζεται στην ηλεκτρονική έκδοση.

```{code-cell} python
:tags: [hide-input]
# --- σχήμα: σφάλματα εκτίμησης ανά κόμβο και ανά κλάδο ---
MAVRO, KOKKINO, GKRI, ANOIXTO = "#1f2a33", "#8f2622", "#5b6b78", "#9aa7b2"
XROMATA = [GKRI, ANOIXTO, KOKKINO, MAVRO]
fig, ax = plt.subplots(1, 2, figsize=(7.4, 3.2))
w = 0.2
for k, (onoma, (ev, ei)) in enumerate(sfalmata.items()):
    rms_v = 100 * np.sqrt((ev ** 2).mean(0))
    rms_i = np.sqrt((ei ** 2).mean(0))
    ax[0].bar(np.arange(NB) + (k - 1.5) * w, rms_v, w, color=XROMATA[k],
              label=onoma)
    ax[1].bar(np.arange(1, NB) + (k - 1.5) * w, rms_i, w, color=XROMATA[k])
ax[0].set_xlabel("κόμβος")
ax[0].set_ylabel("RMS σφάλμα τάσης (%)")
ax[0].set_xticks(range(NB))
ax[1].set_xlabel("κλάδος (κόμβος λήψης)")
ax[1].set_ylabel("RMS σφάλμα ρεύματος (A)")
ax[1].set_xticks(range(1, NB))
ax[0].legend(fontsize=7.5, frameon=False, loc="upper left")
for a in ax:
    a.grid(alpha=0.3, axis="y")
fig.tight_layout()
```

### Παραμετρική διερεύνηση με ολισθητές (εκτίμηση κατάστασης)

Το κελί που ακολουθεί επαναλαμβάνει την ανάλυση Monte Carlo για επιλεγόμενη απόκλιση των
προφίλ φορτίου, σφάλμα των έξυπνων μετρητών και σφάλμα της μέτρησης τάσης του ζυγού ΜΤ, και
σχεδιάζει το πραγματικό και το εκτιμώμενο προφίλ τάσης μιας πραγματοποίησης, κοινής για τις
δύο περιπτώσεις, με σκιασμένη ζώνη γύρω από την εκτίμηση εύρους ίσου με το τετραγωνικό μέσο
σφάλμα κάθε κόμβου.

```{code-cell} python
:tags: [hide-input]
import os

# Κατά την παραγωγή του βιβλίου (BOOK_BUILD=1) το κελί εκτελείται χωρίς
# ολισθητές, ώστε το PDF να περιέχει το γράφημα. Στον φυλλομετρητή το
# ipywidgets εγκαθίσταται κατά την εκτέλεση.
OLISTHITES = os.environ.get("BOOK_BUILD") != "1"
if OLISTHITES:
    try:
        import ipywidgets as widgets
    except ModuleNotFoundError:
        try:
            import micropip
            await micropip.install("ipywidgets")
            import ipywidgets as widgets
        except Exception as exc:
            OLISTHITES = False
            print("Οι ολισθητές δεν είναι διαθέσιμοι:", exc)


def diereynisi(sigma_pseudo=40.0, sigma_sm=4.0, sigma_v0=0.2, n_mc=30):
    kw = dict(sigma_pseudo=sigma_pseudo / 100, sigma_sm=sigma_sm / 100,
              sigma_v0=sigma_v0 / 100)
    fig, ax = plt.subplots(figsize=(7.4, 3.4))
    for metrites, xr, lab in ((False, GKRI, "ψευδομετρήσεις"),
                              (True, KOKKINO, "έξυπνοι μετρητές P, Q")):
        rng = np.random.default_rng(5)
        ev = []
        for _ in range(n_mc):
            r = ektimisi(rng, metrites, **kw)
            ev.append(r["V_est"] - r["V"])
        rms = np.sqrt((np.array(ev) ** 2).mean(0))
        # πραγματοποίηση για το σχήμα: ο ίδιος σπόρος δίνει την ίδια πραγματική
        # κατάσταση και στις δύο περιπτώσεις· η ζώνη ±RMS σχεδιάζεται γύρω από
        # την εκτίμηση και δείχνει πού αναμένεται να βρίσκεται η πραγματική τάση
        r = ektimisi(np.random.default_rng(7), metrites, **kw)
        ax.fill_between(range(NB), r["V_est"] - rms, r["V_est"] + rms,
                        color=xr, alpha=0.25)
        ax.plot(range(NB), r["V_est"], "o--", color=xr, ms=4, lw=1.2,
                label=f"{lab}: RMS {100 * np.sqrt((rms ** 2).mean()):.2f} %")
    ax.plot(range(NB), r["V"], "k-", lw=1.8, label="πραγματικές τάσεις")
    ax.set_xlabel("κόμβος")
    ax.set_ylabel("τάση (p.u.)")
    ax.set_xticks(range(NB))
    ax.grid(alpha=0.3)
    ax.legend(fontsize=8, frameon=False)
    fig.tight_layout()
    plt.show()


if OLISTHITES:
    stil = {"description_width": "230px"}
    diataxi = widgets.Layout(width="560px")

    def olisthitis(timi, elax, megist, vima, perigrafi, morfi):
        return widgets.FloatSlider(
            value=timi, min=elax, max=megist, step=vima,
            description=perigrafi, readout_format=morfi,
            continuous_update=False, style=stil, layout=diataxi)

    _ = widgets.interact(
        diereynisi,
        sigma_pseudo=olisthitis(40.0, 10.0, 60.0, 5.0,
                                "απόκλιση προφίλ φορτίου (%)", ".0f"),
        sigma_sm=olisthitis(4.0, 1.0, 20.0, 1.0,
                            "σφάλμα έξυπνων μετρητών (%)", ".0f"),
        sigma_v0=olisthitis(0.2, 0.1, 1.0, 0.1,
                            "σφάλμα τάσης ζυγού ΜΤ (%)", ".1f"),
        n_mc=widgets.fixed(30),
    )
else:
    diereynisi()
```

### Προτεινόμενες ασκήσεις (εκτίμηση κατάστασης)

- **`metrisi("Pf", 4, …)`**: αφαίρεση των μετρήσεων του τηλεχειριζόμενου διακόπτη. Πόσο
  αυξάνεται το σφάλμα των ρευμάτων των κλάδων 4 έως 6 και της διακλάδωσης 9–11;
- **`PROFIL`**: διπλασιασμός του φορτίου του κόμβου 11. Μεταβάλλεται η ακρίβεια της
  εκτίμησης στο άκρο της διακλάδωσης; Γιατί η παρατηρησιμότητα δεν επηρεάζεται;
- **`metrisi("V", n, …)`**: τάσεις έξυπνων μετρητών μόνο στους κόμβους 8 και 11, στα άκρα
  των διακλαδώσεων, χωρίς αθροίσματα ισχύος. Αρκούν για να μειώσουν το σφάλμα των τάσεων;
- Μετρήσεις μέτρου ρεύματος: προσθήκη στην `h_metriseis` του είδους `"I"` με
  $h = |\bar{I}_n|$ και χρήση του αντί για τη ροή ισχύος στον διακόπτη. Τι παρατηρείται στη
  σύγκλιση; Η μέτρηση του μέτρου του ρεύματος δεν καθορίζει την κατανομή της ροής σε ενεργή
  και άεργη ισχύ, οπότε η εκτίμηση γίνεται ασθενώς προσδιορισμένη και συγκλίνει αργά.

## Αυτόματη αποκατάσταση και δείκτες αξιοπιστίας

Το παράδειγμα εφαρμόζει την ενότητα [«Αυτόματη αποκατάσταση της τροφοδότησης»](#sec:flisr)
και τους δείκτες της ενότητας [«Αξιοπιστία τροφοδότησης»](#sec:reliability) στις δύο
γραμμές που απεικονίζει το [](#fig:flisr). Κάθε γραμμή έχει τέσσερα τμήματα με διακόπτες φορτίου
μεταξύ τους και οι δύο γραμμές συνδέονται στα άκρα τους μέσω ΚΑ. Ο
[](#tab-grammes-flisr) δίνει για κάθε τμήμα το μήκος $L$, το πλήθος των καταναλωτών $N$, το
φορτίο αιχμής $P$ και τον συντελεστή ισχύος $\cos\varphi$. Οι εναέριες γραμμές ΜΤ παθαίνουν τυπικά 0,1 έως 0,2 μόνιμα
σφάλματα ανά χιλιόμετρο και έτος· εδώ λαμβάνονται 0,12, η επισκευή διαρκεί 4 ώρες και οι
χειροκίνητοι χειρισμοί εντοπισμού, απομόνωσης και επανατροφοδότησης 1 ώρα, ενώ η αυτόματη
αποκατάσταση ολοκληρώνεται σε 2 λεπτά, κάτω από το όριο των 3 λεπτών των διακοπών μακράς
διάρκειας.

:::{table} Τα τμήματα των γραμμών Α και Β.
:label: tab-grammes-flisr

| Τμήμα | $L_{\mathrm{A}}$ (km) | $N_{\mathrm{A}}$ | $P_{\mathrm{A}}$ (kW) | $\cos\varphi_{\mathrm{A}}$ | $L_{\mathrm{B}}$ (km) | $N_{\mathrm{B}}$ | $P_{\mathrm{B}}$ (kW) | $\cos\varphi_{\mathrm{B}}$ |
|:---:|---:|---:|---:|:---:|---:|---:|---:|:---:|
| 1 | 3 | 900 | 1500 | 0,92 | 3 | 800 | 1400 | 0,92 |
| 2 | 4 | 600 | 1100 | 0,92 | 4 | 700 | 1200 | 0,92 |
| 3 | 5 | 450 | 800 | 0,90 | 4 | 500 | 900 | 0,90 |
| 4 | 4 | 350 | 700 | 0,90 | 5 | 300 | 600 | 0,90 |
:::

Για σφάλμα στο τμήμα $k$ της γραμμής Α, ο διακόπτης ισχύος της γραμμής ανοίγει και όλοι οι
καταναλωτές της διακόπτονται. Χωρίς διακόπτες τμημάτων, όλοι περιμένουν την επισκευή. Με
διακόπτες, οι καταναλωτές των τμημάτων ανάντη του $k$ επανατροφοδοτούνται από τον
υποσταθμό και εκείνοι των τμημάτων κατάντη από τη γραμμή Β, μετά τον χρόνο των χειρισμών,
ενώ οι καταναλωτές του τμήματος $k$ περιμένουν την επισκευή. Οι δείκτες της [](#eq:saidi)
προκύπτουν με άθροιση σε όλα τα τμήματα, με συχνότητα σφαλμάτων ανάλογη του μήκους τους.

```{code-cell} python
import numpy as np
import matplotlib.pyplot as plt

# --- τμήματα: (μήκος km, καταναλωτές, φορτίο kW, cos φ) ---
GRAMMI_A = [(3.0, 900, 1500, 0.92), (4.0, 600, 1100, 0.92),
            (5.0, 450, 800, 0.90), (4.0, 350, 700, 0.90)]
GRAMMI_B = [(3.0, 800, 1400, 0.92), (4.0, 700, 1200, 0.92),
            (4.0, 500, 900, 0.90), (5.0, 300, 600, 0.90)]
LAMDA = 0.12            # μόνιμα σφάλματα ανά km και έτος
T_EPISK = 4.0           # διάρκεια επισκευής (h)
T_XEIR = 1.0            # χειροκίνητη απομόνωση και επανατροφοδότηση (h)
T_AYT = 2 / 60          # αυτόματη αποκατάσταση (h)
T_MAKRA = 3 / 60        # όριο διακοπών μακράς διάρκειας (h)


def deiktes(grammi, aytomatismos, epanatrofodotisi=None):
    """SAIFI (διακοπές/έτος) και SAIDI (min/έτος) της γραμμής.

    aytomatismos: 'κανένας', 'χειροκίνητος' ή 'FLISR'.
    epanatrofodotisi(k): τμήματα κατάντη του k που μπορεί να αναλάβει η
    γειτονική γραμμή· τα υπόλοιπα περιμένουν την επισκευή. None: όλα.
    """
    N = sum(t[1] for t in grammi)
    t_xeir = T_XEIR if aytomatismos == "χειροκίνητος" else T_AYT
    xoris = aytomatismos == "κανένας"
    saifi = saidi = 0.0
    for k, (L, _, _, _) in enumerate(grammi):
        lam = LAMDA * L               # σφάλματα του τμήματος k ανά έτος
        if epanatrofodotisi is None:
            anal = range(k + 1, len(grammi))
        else:
            anal = epanatrofodotisi(k)
        for j, (_, n, _, _) in enumerate(grammi):
            if xoris or j == k or (j > k and j not in anal):
                t = T_EPISK + (0.0 if xoris else t_xeir)
            else:
                t = t_xeir
            if t >= T_MAKRA:          # μόνο οι διακοπές μακράς διάρκειας
                saifi += lam * n / N
                saidi += lam * n * t / N
    return saifi, saidi * 60


print("αυτοματισμός     SAIFI (1/έτος)   SAIDI (min)   CAIDI (min)")
for a in ("κανένας", "χειροκίνητος", "FLISR"):
    f, d = deiktes(GRAMMI_A, a)
    print(f"{a:14s}   {f:8.2f}        {d:7.0f}       {d / f:7.0f}")
```

Χωρίς διακόπτες τμημάτων κάθε σφάλμα διακόπτει όλη τη γραμμή για τη διάρκεια της
επισκευής: ο SAIFI είναι 1,9 διακοπές ανά καταναλωτή και έτος και ο SAIDI 461 λεπτά. Οι
χειροκίνητοι χειρισμοί δεν μεταβάλλουν τον SAIFI, αφού όλοι οι καταναλωτές εξακολουθούν να
διακόπτονται για περισσότερο από 3 λεπτά, αλλά υποδιπλασιάζουν τον SAIDI, επειδή τα τρία
από τα τέσσερα τμήματα επανατροφοδοτούνται μετά από 1 ώρα αντί για 4. Η αυτόματη
αποκατάσταση μειώνει επιπλέον τον SAIFI στο ένα τέταρτο, επειδή οι διακοπές των 2 λεπτών
δεν προσμετρώνται, και τον SAIDI στα 110 λεπτά, που είναι η συμβολή μόνο των καταναλωτών
του τμήματος με το σφάλμα. Ο CAIDI, η μέση διάρκεια μιας διακοπής, επανέρχεται στις 4 ώρες,
επειδή οι μόνες διακοπές που απομένουν είναι εκείνες της επισκευής.

Η επανατροφοδότηση από τη γραμμή Β προϋποθέτει ότι η Β αντέχει το πρόσθετο φορτίο. Το
επόμενο κελί επιλύει τη ροή ισχύος της ενωμένης γραμμής με σάρωση, για σφάλμα σε κάθε τμήμα
της Α, θεωρώντας το φορτίο κάθε τμήματος συγκεντρωμένο στο άκρο του και αγωγό 95 ACSR,
και ελέγχει την ελάχιστη τάση και το μέγιστο ρεύμα. Ως όριο τάσης λαμβάνεται το 0,95 p.u.
της κανονικής λειτουργίας της ΜΤ και, για την έκτακτη κατάσταση της αποκατάστασης, το
0,90 p.u.

```{code-cell} python
R_KM, X_KM, I_MAX = 0.215, 0.334, 448           # 95 ACSR
U0 = 20e3


def rois_grammis(tmimata, u0=U0):
    """Σάρωση για γραμμή με το φορτίο κάθε τμήματος στο άκρο του.

    Επιστρέφει τις πολικές τάσεις των κόμβων (V) και τα ρεύματα των
    τμημάτων (A).
    """
    n = len(tmimata)
    S = np.array([P * 1e3 * complex(1, np.tan(np.arccos(pf)))
                  for _, _, P, pf in tmimata])
    Z = np.array([complex(R_KM, X_KM) * L for L, _, _, _ in tmimata])
    V = np.full(n + 1, u0 + 0j)
    for _ in range(30):
        I = np.zeros(n, dtype=complex)
        for k in range(n - 1, -1, -1):
            I[k] = np.conj(S[k] / (np.sqrt(3) * V[k + 1]))
            if k + 1 < n:
                I[k] += I[k + 1]
        V_neo = V.copy()
        for k in range(n):
            V_neo[k + 1] = V_neo[k] - np.sqrt(3) * Z[k] * I[k]
        if np.max(np.abs(V_neo - V)) < 1e-6:
            break
        V = V_neo
    return np.abs(V), np.abs(I)


def elegxos(k, plithos):
    """Η Β τροφοδοτεί και τα plithos τελευταία τμήματα της Α.

    Το σφάλμα είναι στο τμήμα k. Επιστρέφει την ελάχιστη τάση (p.u.) και
    το μέγιστο ρεύμα (A) της ενωμένης γραμμής.
    """
    enomeni = GRAMMI_B + list(reversed(GRAMMI_A[k + 1:]))[:plithos]
    V, I = rois_grammis(enomeni)
    return V.min() / U0, I.max()


def analipsi(k, v_min=0.90):
    """Τμήματα κατάντη του k που αναλαμβάνει η Β εντός ορίων, από το άκρο."""
    for plithos in range(len(GRAMMI_A) - k - 1, -1, -1):
        v, i = elegxos(k, plithos)
        if v >= v_min and i <= I_MAX:
            return range(len(GRAMMI_A) - plithos, len(GRAMMI_A))
    return range(0)


V_A, I_A = rois_grammis(GRAMMI_A)
print(f"κανονική λειτουργία: V_min = {V_A.min() / U0:.3f} p.u., "
      f"I_max = {I_A.max():.0f} A\n")
print("σφάλμα   τμήματα της Α που αναλαμβάνει η Β   V_min (p.u.)   I_max (A)")
for k in range(4):
    v, i = elegxos(k, 3 - k)
    sxolio = "" if v >= 0.95 else "  < 0,95" if v >= 0.90 else "  < 0,90"
    print(f"τμήμα {k + 1}  {3 - k:^33d}   {v:^12.3f}   {i:6.0f}{sxolio}")
```

Στην κανονική λειτουργία κάθε γραμμή έχει ελάχιστη τάση 0,97 p.u. και ρεύμα 132 A. Για
σφάλμα στο τμήμα 3 ή 4 η επανατροφοδότηση είναι εντός ορίων. Για σφάλμα στο τμήμα 2, η
γραμμή Β με δύο πρόσθετα τμήματα φθάνει τα 0,934 p.u., αποδεκτά μόνο ως έκτακτη κατάσταση,
και για σφάλμα στο τμήμα 1 τα 0,900 p.u., στο όριο. Το ρεύμα παραμένει μακριά από το θερμικό
όριο του αγωγού: στις μακριές αγροτικές γραμμές η επανατροφοδότηση περιορίζεται από την
τάση, όπως και η ικανότητα υποδοχής παραγωγής (Κεφάλαιο 5). Το επόμενο κελί επαναλαμβάνει
τους δείκτες με τον περιορισμό τάσης και σχεδιάζει τη σύγκριση.

```{code-cell} python
print("όριο τάσης   αυτοματισμός     SAIFI   SAIDI (min)")
apot_deikton = {}
for v_min, lab in ((0.90, "0,90"), (0.95, "0,95")):
    for a in ("κανένας", "χειροκίνητος", "FLISR"):
        f, d = deiktes(GRAMMI_A, a, lambda k: analipsi(k, v_min))
        apot_deikton[(lab, a)] = (f, d)
        print(f"  {lab}        {a:14s}  {f:5.2f}   {d:7.0f}")
```

```{code-cell} python
:tags: [hide-input]
# --- σχήμα: SAIDI ανά βαθμό αυτοματισμού και τάσεις επανατροφοδότησης ---
MAVRO, KOKKINO, GKRI = "#1f2a33", "#8f2622", "#5b6b78"
fig, ax = plt.subplots(1, 2, figsize=(7.4, 3.2),
                       gridspec_kw={"width_ratios": [1, 1.3]})
aytom = ("κανένας", "χειροκίνητος", "FLISR")
x = np.arange(3)
for j, (lab, xr) in enumerate((("0,90", MAVRO), ("0,95", KOKKINO))):
    saidi = [apot_deikton[(lab, a)][1] for a in aytom]
    ax[0].bar(x + (j - 0.5) * 0.36, saidi, 0.36, color=xr,
              label=f"όριο τάσης {lab} p.u.")
ax[0].set_xticks(x, aytom, fontsize=8.5)
ax[0].set_ylabel("SAIDI (min ανά καταναλωτή και έτος)")
ax[0].legend(fontsize=8, frameon=False)
ax[0].grid(alpha=0.3, axis="y")
# προφίλ τάσης της ενωμένης γραμμής για σφάλμα σε κάθε τμήμα της Α
for k, xr in zip(range(4), (MAVRO, KOKKINO, GKRI, "#9aa7b2")):
    enomeni = GRAMMI_B + list(reversed(GRAMMI_A[k + 1:]))
    V, _ = rois_grammis(enomeni)
    mikos = np.r_[0, np.cumsum([t[0] for t in enomeni])]
    ax[1].plot(mikos, V / U0, "o-", color=xr, ms=3.5, lw=1.4,
               label=f"σφάλμα στο τμήμα {k + 1}")
for v, ls in ((0.95, "--"), (0.90, ":")):
    ax[1].axhline(v, color=GKRI, lw=0.9, ls=ls)
ax[1].axvline(16, color=GKRI, lw=0.9, ls="-.")
ax[1].annotate("ΚΑ", (15.5, 0.985), fontsize=8.5, ha="right", color=GKRI)
ax[1].set_xlabel("απόσταση από τον υποσταθμό Β (km)")
ax[1].set_xlim(-1, 36)
ax[1].set_ylabel("τάση (p.u.)")
ax[1].legend(fontsize=7.5, frameon=False, loc="upper right")
ax[1].grid(alpha=0.3)
fig.tight_layout()
```

Με το όριο έκτακτης κατάστασης 0,90 p.u. όλες οι επανατροφοδοτήσεις είναι εφικτές και οι
δείκτες συμπίπτουν με τους αρχικούς. Με το όριο 0,95 p.u. τα τμήματα κατάντη ενός σφάλματος
στα τμήματα 1 ή 2 δεν μπορούν να αναληφθούν πλήρως από τη Β, οπότε περιμένουν την επισκευή:
ο SAIDI της αυτόματης αποκατάστασης αυξάνεται από 110 σε 173 λεπτά και ο SAIFI από 0,46 σε
0,71, ενώ ο SAIDI των χειροκίνητων χειρισμών από 225 σε 287 λεπτά. Η ικανότητα
των γειτονικών γραμμών είναι επομένως εξίσου σημαντική με τον αυτοματισμό: ο διαχειριστής
σχεδιάζει τις γραμμές ώστε στην κανονική λειτουργία να φορτίζονται στο ήμισυ περίπου της
ικανότητάς τους, για να μπορούν να αναλάβουν τις γειτονικές τους.

### Παραμετρική διερεύνηση με ολισθητές (αξιοπιστία)

Το κελί που ακολουθεί υπολογίζει τους δείκτες για επιλεγόμενη συχνότητα σφαλμάτων,
διάρκεια επισκευής και χρόνο χειροκίνητων χειρισμών, και σχεδιάζει τη συμβολή κάθε τμήματος
στον SAIDI.

```{code-cell} python
:tags: [hide-input]
import os

OLISTHITES = os.environ.get("BOOK_BUILD") != "1"
if OLISTHITES:
    try:
        import ipywidgets as widgets
    except ModuleNotFoundError:
        try:
            import micropip
            await micropip.install("ipywidgets")
            import ipywidgets as widgets
        except Exception as exc:
            OLISTHITES = False
            print("Οι ολισθητές δεν είναι διαθέσιμοι:", exc)


def diereynisi_axiopistias(lamda=0.12, t_episk=4.0, t_xeir=1.0, v_min=0.90):
    global LAMDA, T_EPISK, T_XEIR
    LAMDA, T_EPISK, T_XEIR = lamda, t_episk, t_xeir

    def anal(k):
        return analipsi(k, v_min)

    fig, ax = plt.subplots(figsize=(7.4, 3.2))
    for j, (a, xr) in enumerate(zip(("κανένας", "χειροκίνητος", "FLISR"),
                                    (GKRI, KOKKINO, MAVRO))):
        f, d = deiktes(GRAMMI_A, a, anal)
        # συμβολή των σφαλμάτων κάθε τμήματος στον SAIDI
        symvoli = []
        for k in range(4):
            mono = [(L if i == k else 0.0, n, P, pf)
                    for i, (L, n, P, pf) in enumerate(GRAMMI_A)]
            symvoli.append(deiktes(mono, a, anal)[1])
        ax.bar(np.arange(4) + (j - 1) * 0.27, symvoli, 0.27, color=xr,
               label=f"{a}: SAIFI {f:.2f}, SAIDI {d:.0f} min")
    ax.set_xticks(range(4), [f"σφάλμα στο τμήμα {k + 1}" for k in range(4)],
                  fontsize=8.5)
    ax.set_ylabel("συμβολή στον SAIDI (min)")
    # χώρος για το υπόμνημα πάνω από τις στήλες, για κάθε τιμή των ολισθητών
    ax.set_ylim(0, 1.5 * max(p.get_height() for p in ax.patches))
    ax.legend(fontsize=8, frameon=False, loc="upper right")
    ax.grid(alpha=0.3, axis="y")
    fig.tight_layout()
    plt.show()
    LAMDA, T_EPISK, T_XEIR = 0.12, 4.0, 1.0


if OLISTHITES:
    stil = {"description_width": "230px"}
    diataxi = widgets.Layout(width="560px")

    def olisthitis(timi, elax, megist, vima, perigrafi, morfi):
        return widgets.FloatSlider(
            value=timi, min=elax, max=megist, step=vima,
            description=perigrafi, readout_format=morfi,
            continuous_update=False, style=stil, layout=diataxi)

    _ = widgets.interact(
        diereynisi_axiopistias,
        lamda=olisthitis(0.12, 0.04, 0.30, 0.02,
                         "σφάλματα ανά km και έτος", ".2f"),
        t_episk=olisthitis(4.0, 1.0, 8.0, 0.5,
                           "διάρκεια επισκευής (h)", ".1f"),
        t_xeir=olisthitis(1.0, 0.25, 3.0, 0.25,
                          "χειροκίνητοι χειρισμοί (h)", ".2f"),
        v_min=olisthitis(0.90, 0.85, 0.97, 0.01,
                         "όριο τάσης επανατροφοδότησης", ".2f"),
    )
else:
    diereynisi_axiopistias()
```

### Προτεινόμενες ασκήσεις (αξιοπιστία)

- **`GRAMMI_A`**: διαχωρισμός του τμήματος 1, που έχει τους περισσότερους καταναλωτές, σε
  δύο τμήματα με έναν πρόσθετο τηλεχειριζόμενο διακόπτη. Πόσο μειώνεται ο SAIDI με FLISR;
  Πού είναι προτιμότερο να τοποθετηθεί ένας επιπλέον διακόπτης;
- **`T_AYT`**: αυτόματη αποκατάσταση σε 5 λεπτά, πάνω από το όριο των 3 λεπτών. Πώς
  μεταβάλλονται ο SAIFI και ο SAIDI; Γιατί το όριο των διακοπών μακράς διάρκειας επηρεάζει
  τόσο έντονα τους δείκτες;
- **`GRAMMI_B`**: υπογειοποίηση της γραμμής Β με καλώδιο 3×240 Al XLPE ($r$ = 0,162,
  $x$ = 0,115 Ω/km, $I_{\max}$ = 410 A) και συχνότητα σφαλμάτων 0,03 ανά km και έτος.
  Μεταβάλλεται η δυνατότητα επανατροφοδότησης της Α;
- Μονάδα παραγωγής 2 MW στο τμήμα 4 της Α: αν παραμένει συνδεδεμένη κατά την
  επανατροφοδότηση από τη Β, πώς επηρεάζει την τάση της ενωμένης γραμμής; Γιατί οι
  προστασίες απαιτούν την αποσύνδεσή της πριν από τους χειρισμούς;

(ex-phase-id)=
## Αναγνώριση φάσης καταναλωτών ΧΤ από έξυπνους μετρητές

Η φάση σύνδεσης κάθε μονοφασικού καταναλωτή συχνά δεν είναι καταγεγραμμένη σωστά, λόγω
αλλαγών κατά τις επισκευές, ενώ η γνώση της είναι προϋπόθεση για την εξισορρόπηση των φάσεων
και για την τριφασική εκτίμηση κατάστασης. Το παράδειγμα την αναγνωρίζει από τις χρονοσειρές
τάσης των έξυπνων μετρητών σε μια γραμμή ΧΤ 400/230 V με 30 μονοφασικούς
καταναλωτές, τρεις σε καθέναν από δέκα κόμβους ανά 35 m. Οι
καταναλωτές κατανέμονται τυχαία στις τρεις φάσεις και το 30% διαθέτουν φωτοβολταϊκά στέγης
3 kW· η φάση σύνδεσής τους είναι άγνωστη στον διαχειριστή. Για μία εβδομάδα παράγονται
συνθετικά προφίλ ζήτησης ανά 15 λεπτά και υπολογίζονται οι τάσεις των καταναλωτών με
τριφασικό μοντέλο τεσσάρων αγωγών: κάθε τμήμα της γραμμής έχει σύνθετη αντίσταση φάσης και
ουδετέρου, το ρεύμα του ουδετέρου μετατοπίζει το ουδέτερο σημείο, η τάση της ΜΤ μεταβάλλεται
στον χρόνο και ο μετασχηματιστής 20/0,4 kV, 250 kVA, προκαλεί πτώση τάσης ανά φάση ανάλογη
του ρεύματός της. Οι μετρητές καταγράφουν τη μέση τάση κάθε 15λέπτου με σφάλμα 0,2% και
ανάλυση 0,1 V.

```{code-cell} python
import numpy as np
import matplotlib.pyplot as plt

rng = np.random.default_rng(3)
N_K, N_KOM = 30, 10              # καταναλωτές, κόμβοι
R_F, X_F = 0.32, 0.08           # Ω/km αγωγού φάσης
R_N, X_N = 0.32, 0.02           # Ω/km ουδετέρου
L_KOM = 0.035                    # km μεταξύ κόμβων
U_F = 230.0
kombos = np.repeat(np.arange(1, N_KOM + 1), 3)  # 3 καταναλωτές ανά κόμβο
fasi_pragm = rng.integers(0, 3, N_K)           # πραγματική φάση (άγνωστη)
exei_pv = rng.random(N_K) < 0.3                # 30% με φωτοβολταϊκά 3 kW

# --- 15λεπτα προφίλ μιας εβδομάδας ---
T = 7 * 96
t = np.arange(T) % 96 / 4                      # ώρα της ημέρας
vasi = (0.35 + 0.25 * np.exp(-((t - 8) / 1.5) ** 2)
        + 0.6 * np.exp(-((t - 20) / 2.5) ** 2))  # οικιακό προφίλ (kW)
iliofaneia = np.where(np.abs(t - 13) < 7,
                      np.cos((t - 13) / 7 * np.pi / 2), 0.0) ** 2
P = np.empty((N_K, T))
for k in range(N_K):
    # τυχαία χρήση συσκευών γύρω από το οικιακό προφίλ
    P[k] = rng.uniform(0.6, 1.8) * vasi * rng.gamma(2.0, 0.5, T)
    if exei_pv[k]:
        P[k] -= 3.0 * iliofaneia * rng.uniform(0.7, 1.0, T)
Q = 0.3 * np.abs(P)                            # cos φ ≈ 0,95

# --- τάσεις: μοντέλο τεσσάρων αγωγών με μετατόπιση ουδετέρου ---
a = np.exp(1j * 2 * np.pi / 3)
# η τάση ΜΤ μεταβάλλεται αργά και κοινά στις τρεις φάσεις: τυχαίος
# περίπατος και ημερήσιος κύκλος
d_mt = (0.01 * np.cumsum(rng.standard_normal(T)) / np.sqrt(T)
        + 0.01 * np.cos(2 * np.pi * (t - 15) / 24))
# Μ/Σ 250 kVA με u_k = 4%: 0,0256 Ω ανά φάση στα 0,4 kV
Z_TR = 0.04 * 0.4 ** 2 / 0.25 * np.exp(1j * np.radians(75))
Zf, Zn = complex(R_F, X_F) * L_KOM, complex(R_N, X_N) * L_KOM
V = np.empty((N_K, T))                    # τάσεις καταναλωτών (V)
V_yp = np.empty((3, T))                   # τάσεις φάσεων στον ζυγό ΧΤ
V_akro = np.empty((3, T), dtype=complex)  # φασικές τάσεις στο άκρο
I_yp = np.empty((3, T))                   # ρεύματα φάσεων (A)
for i in range(T):
    # ρεύματα των καταναλωτών και των φάσεων στον υποσταθμό
    I_k = np.conj((P[:, i] + 1j * Q[:, i]) * 1e3 / U_F)
    I_f0 = np.array([I_k[fasi_pragm == f].sum() for f in range(3)])
    E = U_F * (1 + d_mt[i]) * np.array([1, a ** 2, a]) - Z_TR * I_f0
    Vf = np.tile(E, (N_KOM + 1, 1)).astype(complex)  # τάσεις φάσεων ανά κόμβο
    Vn = np.zeros(N_KOM + 1, dtype=complex)          # τάση ουδετέρου
    for s in range(1, N_KOM + 1):
        kat = kombos >= s                           # καταναλωτές κατάντη
        If = np.array([I_k[kat & (fasi_pragm == f)].sum() for f in range(3)])
        Vn[s] = Vn[s - 1] + Zn * If.sum()           # ρεύμα ουδετέρου = −ΣI_f
        Vf[s] = Vf[s - 1] - Zf * If
    V[:, i] = np.abs(Vf[kombos, fasi_pragm] - Vn[kombos])
    V_yp[:, i] = np.abs(Vf[0])
    V_akro[:, i] = Vf[N_KOM] - Vn[N_KOM]
    I_yp[:, i] = np.abs(I_f0)
# οι μετρήσεις: σφάλμα 0,2% και ανάλυση 0,1 V
V_metr = np.round(V * (1 + 0.002 * rng.standard_normal(V.shape)), 1)

print("φάση  καταναλωτές  φωτοβολταϊκά  μέση ζήτηση (kW)  I_max (A)  "
      "τάσεις (V)")
for f in range(3):
    m = fasi_pragm == f
    taseis = f"{V[m].min():.0f}–{V[m].max():.0f}"
    print(f"{'abc'[f]:>4s}  {m.sum():11d}  {exei_pv[m].sum():12d}  "
          f"{P[m].sum(0).mean():16.1f}  {I_yp[f].max():9.0f}  {taseis:>10s}")
```

Η τυχαία κατανομή δίνει 12, 11 και 7 καταναλωτές στις τρεις φάσεις, οπότε η φάση a
φορτίζεται διπλάσια από τη φάση c και οι τάσεις της πέφτουν έως τα 209 V τις βραδινές ώρες,
ενώ στις άλλες φάσεις παραμένουν πάνω από 220 V. Το σχήμα που ακολουθεί δείχνει τις τάσεις
τριών καταναλωτών του τελευταίου κόμβου, έναν ανά φάση, για δύο ημέρες. Η ομοιότητα των
χρονοσειρών της ίδιας φάσης και η διαφορά τους από τις άλλες είναι η βάση της αναγνώρισης.

```{code-cell} python
:tags: [hide-input]
# --- σχήμα: τάσεις τριών καταναλωτών του τελευταίου κόμβου ---
MAVRO, KOKKINO, GKRI = "#1f2a33", "#8f2622", "#5b6b78"
XR_F = (KOKKINO, MAVRO, GKRI)
fig, ax = plt.subplots(figsize=(7.4, 3.0))
ores = np.arange(T) / 4
for k in np.where(kombos == N_KOM)[0]:
    ax.plot(ores[:192], V_metr[k, :192], color=XR_F[fasi_pragm[k]], lw=1.2,
            label=f"καταναλωτής {k}, φάση {'abc'[fasi_pragm[k]]}"
                  + (", φωτοβολταϊκό" if exei_pv[k] else ""))
ax.set_xlabel("ώρα (δύο πρώτες ημέρες)")
ax.set_ylabel("τάση μετρητή (V)")
ax.set_xticks(range(0, 49, 6))
ax.set_ylim(208, 241)
ax.grid(alpha=0.3)
ax.legend(fontsize=8, frameon=False, ncol=3, loc="lower center")
fig.tight_layout()
```

Η πρώτη ιδέα είναι η συσχέτιση της τάσης κάθε μετρητή με τις τάσεις των τριών φάσεων στον
ζυγό ΧΤ του υποσταθμού, όπου υποτίθεται ότι υπάρχει μέτρηση. Οι χρονοσειρές έχουν όμως μια
ισχυρή κοινή συνιστώσα, τις μεταβολές της τάσης της ΜΤ, η οποία συσχετίζει όλες τις
χρονοσειρές μεταξύ τους ανεξάρτητα από τη φάση, και αφαιρείται με τη μορφή της μέσης τιμής
των τριών φάσεων ή όλων των μετρητών σε κάθε 15λεπτο. Ακόμη και έτσι, οι αποκλίσεις των
τάσεων του υποσταθμού καθορίζονται κυρίως από τη φάση με τις μεγαλύτερες μεταβολές φορτίου
και η σύζευξη των φάσεων μέσω του ουδετέρου περιπλέκει τα πρόσημα, οπότε η άμεση
αντιστοίχιση αποτυγχάνει σε πολλούς καταναλωτές. Αντίθετα, η συσχέτιση των μετρητών
*μεταξύ τους* είναι ευκρινής: οι καταναλωτές της ίδιας φάσης μοιράζονται την πτώση
τάσης της φάσης τους και συσχετίζονται ισχυρά.

```{code-cell} python
def kentr(x):
    """Χρονοσειρές με μηδενική μέση τιμή και μοναδιαία νόρμα ανά γραμμή."""
    x = x - x.mean(axis=-1, keepdims=True)
    return x / np.linalg.norm(x, axis=-1, keepdims=True)


# μετρήσεις των τάσεων των τριών φάσεων στον υποσταθμό
V_yp_m = V_yp * (1 + 0.002 * rng.standard_normal(V_yp.shape))
# αφαίρεση της κοινής συνιστώσας: μέση τιμή των φάσεων και των μετρητών
# σε κάθε 15λεπτο
V_yp_d = V_yp_m - V_yp_m.mean(axis=0)
V_metr_d = V_metr - V_metr.mean(axis=0)

# (α) άμεση συσχέτιση κάθε μετρητή με τις τρεις φάσεις του υποσταθμού
C_yp = kentr(V_metr_d) @ kentr(V_yp_d).T                   # 30 × 3
fasi_a = C_yp.argmax(axis=1)
print(f"άμεση αντιστοίχιση: ορθή φάση για "
      f"{np.mean(fasi_a == fasi_pragm):.0%} των καταναλωτών")

# (β) συσχέτιση των μετρητών μεταξύ τους
C_kk = kentr(V_metr_d) @ kentr(V_metr_d).T                 # 30 × 30
idia = fasi_pragm[:, None] == fasi_pragm[None, :]
ektos_diag = ~np.eye(N_K, dtype=bool)
print(f"μέση συσχέτιση μετρητών της ίδιας φάσης: "
      f"{C_kk[idia & ektos_diag].mean():.2f}, "
      f"διαφορετικής φάσης: {C_kk[~idia].mean():.2f}")
```

Η άμεση αντιστοίχιση βρίσκει τη σωστή φάση μόνο για το 40% των καταναλωτών, ενώ η μέση
συσχέτιση μεταξύ μετρητών της ίδιας φάσης είναι 0,90 και μεταξύ διαφορετικών φάσεων −0,46.
Η αναγνώριση γίνεται επομένως σε δύο βήματα. Πρώτα οι μετρητές ομαδοποιούνται σε τρεις
ομάδες με βάση τη συσχέτιση μεταξύ τους, με τον αλγόριθμο $k$-means στις κανονικοποιημένες
χρονοσειρές· επειδή ο αλγόριθμος μπορεί να καταλήξει σε τοπικό ελάχιστο, εκτελείται με δέκα
διαφορετικές αρχικοποιήσεις και κρατείται η λύση με το μικρότερο άθροισμα των τετραγωνικών
αποστάσεων από τα κέντρα των ομάδων. Στη συνέχεια οι ομάδες αντιστοιχίζονται στις φάσεις με το
*ισοζύγιο ισχύος*: το άθροισμα της ισχύος των μετρητών κάθε ομάδας πρέπει να ακολουθεί
το ρεύμα της αντίστοιχης φάσης στον πίνακα ΧΤ του υποσταθμού. Επειδή όλα τα φορτία ακολουθούν
το ίδιο ημερήσιο προφίλ, συσχετίζονται οι μεταβολές από 15λεπτο σε 15λεπτο, οι οποίες
οφείλονται στις τυχαίες εναλλαγές των συσκευών κάθε καταναλωτή, και επιλέγεται, από τις έξι
δυνατές αντιστοιχίσεις, εκείνη με τη μέγιστη συνολική συσχέτιση. Αν δεν υπάρχει μέτρηση στον
υποσταθμό, αρκεί να είναι γνωστή η φάση ενός μόνο καταναλωτή κάθε ομάδας, π.χ. από τις τρεις
φασικές τάσεις ενός τριφασικού καταναλωτή ή από επαλήθευση από συνεργείο.

```{code-cell} python
from itertools import permutations
from scipy.cluster.vq import kmeans2

X = kentr(V_metr_d)
# k-means με δέκα αρχικοποιήσεις· κρατείται η λύση με το μικρότερο
# άθροισμα των τετραγωνικών αποστάσεων από τα κέντρα των ομάδων
lyseis = []
for sporos in range(10):
    kentra, om = kmeans2(X, 3, minit="++", seed=sporos)
    athroisma = sum(((X[om == g] - kentra[g]) ** 2).sum() for g in range(3))
    lyseis.append((athroisma, sporos, om))
omada = min(lyseis, key=lambda lysi: lysi[:2])[2]
# ισοζύγιο ισχύος: μεταβολές της ισχύος κάθε ομάδας έναντι των μεταβολών
# του ρεύματος κάθε φάσης, που μετράται στον υποσταθμό
P_om = np.array([P[omada == g].sum(0) for g in range(3)])
I_yp_m = I_yp * (1 + 0.005 * rng.standard_normal(I_yp.shape))
C_om = kentr(np.diff(P_om, axis=1)) @ kentr(np.diff(I_yp_m, axis=1)).T
antistoixisi = max(permutations(range(3)),
                   key=lambda p: sum(C_om[g, p[g]] for g in range(3)))
fasi_b = np.array([antistoixisi[g] for g in omada])
print("συσχετίσεις μεταβολών ισχύος ομάδων και ρευμάτων φάσεων (a, b, c):")
for g in range(3):
    print(f"  ομάδα {g}: {np.round(C_om[g], 2)}  →  "
          f"φάση {'abc'[antistoixisi[g]]}, {np.sum(omada == g)} καταναλωτές")
print(f"ομαδοποίηση: ορθή φάση για {np.mean(fasi_b == fasi_pragm):.0%} "
      f"των καταναλωτών")
for k in np.where(fasi_b != fasi_pragm)[0]:
    print(f"  λάθος: καταναλωτής {k} στον κόμβο {kombos[k]}, πραγματική φάση "
          f"{'abc'[fasi_pragm[k]]}, εκτιμώμενη {'abc'[fasi_b[k]]}")
```

Οι συσχετίσεις των μεταβολών είναι σαφείς, άνω του 0,6 για τη σωστή φάση και κοντά στο μηδέν
για τις άλλες, και η μέθοδος αναγνωρίζει σωστά τη φάση 29 από τους 30 καταναλωτές. Ο μόνος
που ταξινομείται λάθος βρίσκεται στον πρώτο κόμβο, όπου η πτώση τάσης της γραμμής είναι
ελάχιστη και η τάση του καθορίζεται κυρίως από την πτώση τάσης στον μετασχηματιστή και από τη
μετατόπιση του ουδετέρου· οι καταναλωτές κοντά στον υποσταθμό είναι οι δυσκολότεροι για τη
μέθοδο, η οποία στηρίζεται στη διάκριση των πτώσεων τάσης των φάσεων. Το σχήμα που ακολουθεί
δείχνει τον πίνακα συσχέτισης των μετρητών, με τους καταναλωτές ταξινομημένους κατά την
πραγματική φάση: τα τρία διαγώνια μπλοκ είναι οι φάσεις. Στη δεξιά πλευρά σχεδιάζεται ο
συντελεστής ασυμμετρίας της τάσης στο άκρο της γραμμής, ο οποίος υπολογίζεται από τις
συμμετρικές συνιστώσες των φασικών τάσεων του τελευταίου κόμβου (Κεφάλαιο 5), μαζί με το
όριο 2% του EN 50160.

```{code-cell} python
:tags: [hide-input]
# --- σχήμα: πίνακας συσχέτισης και ασυμμετρία στο άκρο ---
Tinv = np.array([[1, 1, 1], [1, a, a ** 2], [1, a ** 2, a]]) / 3
V012 = Tinv @ V_akro
VUF = 100 * np.abs(V012[2]) / np.abs(V012[1])
seira = np.argsort(fasi_pragm, kind="stable")
fig, ax = plt.subplots(1, 2, figsize=(7.4, 3.3),
                       gridspec_kw={"width_ratios": [1, 1.4]})
im = ax[0].imshow(C_kk[np.ix_(seira, seira)], cmap="RdGy_r", vmin=-1, vmax=1)
oria = np.cumsum([np.sum(fasi_pragm == f) for f in range(3)])
for o in oria[:-1]:
    ax[0].axhline(o - 0.5, color=MAVRO, lw=0.8)
    ax[0].axvline(o - 0.5, color=MAVRO, lw=0.8)
thesi = oria - np.diff(np.r_[0, oria]) / 2
ax[0].set_xticks(thesi, ["φάση a", "φάση b", "φάση c"], fontsize=8.5)
ax[0].set_yticks(thesi, ["a", "b", "c"], fontsize=8.5)
cb = fig.colorbar(im, ax=ax[0], fraction=0.046, pad=0.04)
cb.set_label("συσχέτιση", fontsize=8.5)
ax[1].plot(ores, VUF, color=KOKKINO, lw=0.9)
ax[1].axhline(2.0, color=GKRI, lw=0.9, ls="--")
ax[1].annotate("όριο EN 50160", (0.5, 2.05), fontsize=8.5, color=GKRI)
ax[1].set_xlabel("ώρα της εβδομάδας")
ax[1].set_ylabel("VUF στο άκρο της γραμμής (%)")
ax[1].set_ylim(0, 2.4)
ax[1].grid(alpha=0.3)
fig.tight_layout()
print(f"VUF: μέση τιμή {VUF.mean():.2f} %, 95ο εκατοστημόριο "
      f"{np.percentile(VUF, 95):.2f} %, μέγιστη {VUF.max():.2f} %")
```

Παρά την άνιση κατανομή των καταναλωτών, ο συντελεστής ασυμμετρίας στο άκρο της γραμμής
παραμένει κάτω από 1%, επειδή η γραμμή είναι κοντή και οι πτώσεις τάσης μικρές· η ασυμμετρία
εκδηλώνεται εδώ κυρίως ως διαφορά της στάθμης της τάσης μεταξύ των φάσεων, με τη φάση a
να πλησιάζει το κατώτατο όριο του EN 50160 και τη φάση c να παραμένει κοντά στην ονομαστική.
Με γνωστή πλέον τη φάση κάθε καταναλωτή, ο διαχειριστής μπορεί να μεταφέρει δύο ή τρεις
καταναλωτές από τη φάση a στη φάση c και να μειώσει την πτώση τάσης και τις απώλειες, ή να
εντοπίσει σε ποια φάση πρέπει να συνδεθούν τα επόμενα φωτοβολταϊκά ή φορτιστές.

### Προτεινόμενες ασκήσεις (αναγνώριση φάσης)

- **`V_metr`**: μετρητές με ανάλυση 1 V αντί για 0,1 V (`np.round(…, 0)`) ή σφάλμα 1%. Πώς
  μεταβάλλεται η συσχέτιση μεταξύ των μετρητών και η ακρίβεια της ομαδοποίησης;
- **`T`**: δεδομένα μίας μόνο ημέρας αντί για μία εβδομάδα. Αρκούν για την αναγνώριση;
- **`exei_pv`**: διείσδυση φωτοβολταϊκών 70%. Οι μεσημεριανές ανυψώσεις της τάσης
  βελτιώνουν ή χειροτερεύουν την αναγνώριση;
- Εξισορρόπηση: μεταφορά των καταναλωτών της φάσης a με τη μεγαλύτερη ζήτηση στη φάση c, με
  αλλαγή της `fasi_pragm`, και επανυπολογισμός των τάσεων, των ρευμάτων του υποσταθμού και
  των απωλειών της γραμμής ($\sum R I^2$ ανά τμήμα και φάση, μαζί με τον ουδέτερο).

## Τριφασική εκτίμηση κατάστασης σε γραμμή ΧΤ

Το παράδειγμα εφαρμόζει την τριφασική εκτίμηση κατάστασης της ενότητας [«Εκτίμηση κατάστασης
στα δίκτυα διανομής»](#sec:dsse) σε μια ασύμμετρα φορτισμένη γραμμή ΧΤ 400/230 V και τη
συγκρίνει με την εκτίμηση ενός μονοφασικού ισοδυνάμου ορθής ακολουθίας. Η γραμμή
([](#fig-grammi-xt-3f)) έχει μήκος 400 m σε οκτώ τμήματα των 50 m, με σύνθετη αντίσταση
ορθής ακολουθίας
$z_1 = 0\text{,}32 + \mathrm{j}0\text{,}08$ Ω/km και ομοπολικής $z_0 = 4z_1$ λόγω της
επιστροφής του ρεύματος από τον ουδέτερο, και τροφοδοτείται από μετασχηματιστή 20/0,4 kV,
400 kVA, $u_k = 4\%$. Ο πίνακας φάσεων κάθε τμήματος σχηματίζεται από τις $z_1$ και $z_0$ με
την [](#eq:zabc-sym), με τον ουδέτερο γειωμένο σε κάθε κόμβο. Στη γραμμή συνδέονται 15
μονοφασικοί καταναλωτές και ένας τριφασικός. Έξι καταναλωτές της φάσης a έχουν μονοφασικά
φωτοβολταϊκά 5 kW και ένας της φάσης c φωτοβολταϊκό 3 kW, οπότε το μεσημέρι η φάση a εγχέει
ισχύ προς τον υποσταθμό, ενώ οι φάσεις b και c απορροφούν.

:::{figure} figures/lv3f-example.svg
:label: fig-grammi-xt-3f
:width: 100%

Η γραμμή ΧΤ του παραδείγματος με τη φάση σύνδεσης των καταναλωτών και τις μετρήσεις της
εκτίμησης κατάστασης.
:::

Το πρώτο κελί ορίζει τη γραμμή και υπολογίζει την πραγματική κατάσταση με τριφασική ροή ισχύος σάρωσης προς τα πίσω και προς τα
εμπρός, στην οποία οι τάσεις και τα ρεύματα κάθε κόμβου και κλάδου είναι διανύσματα τριών
φάσεων και οι σύνθετες αντιστάσεις πίνακες 3×3.

```{code-cell} python
import numpy as np
import matplotlib.pyplot as plt
from scipy.stats import chi2

U_F = 230.0                        # ονομαστική φασική τάση (V)
a = np.exp(2j * np.pi / 3)
ORTHI = np.array([1, a ** 2, a])   # ορθή διαδοχή των φάσεων a, b, c
N = 8                              # κόμβοι 1…N ανά 50 m· κόμβος 0: πίνακας ΧΤ
L_TM = 0.05                        # μήκος τμήματος (km)
# Μ/Σ 400 kVA, u_k = 4%: σύνθετη αντίσταση ανά φάση στην πλευρά ΧΤ (Ω)
Z_MS = 0.04 * 400 ** 2 / 400e3 * np.exp(1j * np.radians(75))
# τάσεις χωρίς φορτίο: ζυγός ΜΤ 1,005 p.u. και λήψη +2,5%
E_MS = 1.03 * U_F * ORTHI


def pinakas_fasewn(z1, z0):
    """Πίνακας φάσεων 3×3 συμμετρικής γραμμής από τις z1 και z0."""
    zs, zm = (z0 + 2 * z1) / 3, (z0 - z1) / 3
    return zm * np.ones((3, 3)) + (zs - zm) * np.eye(3)


# γραμμή ΧΤ (Ω/km): ορθή και ομοπολική ακολουθία
Z1_KM = 0.32 + 0.08j
Z0_KM = 4 * Z1_KM                  # επιστροφή από τον ουδέτερο
Z_TM = pinakas_fasewn(Z1_KM, Z0_KM) * L_TM

# καταναλωτές το μεσημέρι: (κόμβος, φάσεις, P kW, Q kvar, φωτοβολταϊκό kW)
KATANALOTES = [
    (1, "a", 0.8, 0.2, 0), (1, "b", 0.6, 0.2, 0), (2, "c", 0.5, 0.1, 0),
    (2, "a", 0.4, 0.1, 5), (3, "b", 0.9, 0.3, 0), (3, "a", 0.3, 0.1, 5),
    (4, "c", 0.7, 0.2, 3), (4, "abc", 3.0, 1.0, 0), (5, "a", 0.4, 0.1, 5),
    (5, "b", 0.6, 0.2, 0), (6, "c", 0.5, 0.1, 0), (6, "a", 0.3, 0.1, 5),
    (7, "b", 0.8, 0.2, 0), (7, "a", 0.4, 0.1, 5), (8, "c", 0.6, 0.2, 0),
    (8, "a", 0.5, 0.1, 5),
]


def egxyseis_3f(katanalotes, pv=1.0):
    """Καθαρές εγχύσεις (VA) ανά κόμβο και φάση· pv: κλίμακα παραγωγής."""
    s = np.zeros((N + 1, 3), dtype=complex)
    for n, fas, P, Q, P_pv in katanalotes:
        for f in fas:
            s[n, "abc".index(f)] += (pv * P_pv - P - 1j * Q) * 1e3 / len(fas)
    return s


def rentmata(V, Z_tm):
    """Ρεύματα των τμημάτων (προς τον κόμβο n) από τις τάσεις των κόμβων."""
    Y = np.linalg.inv(Z_tm)
    I = np.zeros((N + 1, 3), dtype=complex)
    for n in range(1, N + 1):
        I[n] = Y @ (V[n - 1] - V[n])
    return I


def rof_isxyos_3f(s, Z_tm, tol=1e-9):
    """Τριφασική ροή ισχύος με σάρωση προς τα πίσω και προς τα εμπρός."""
    V = np.tile(E_MS, (N + 1, 1))
    for _ in range(100):
        I_eg = np.conj(s / V)                  # ρεύματα έγχυσης
        I = np.zeros((N + 2, 3), dtype=complex)
        for n in range(N, 0, -1):              # προς τα πίσω: ρεύματα
            I[n] = I[n + 1] - I_eg[n]
        V_neo = np.empty_like(V)
        V_neo[0] = E_MS - Z_MS * I[1]          # πτώση τάσης στον Μ/Σ
        for n in range(1, N + 1):              # προς τα εμπρός: τάσεις
            V_neo[n] = V_neo[n - 1] - Z_tm @ I[n]
        if np.max(np.abs(V_neo - V)) < tol:
            # αναφορά γωνιών: φάση a του κόμβου 0
            return V_neo * np.exp(-1j * np.angle(V_neo[0, 0]))
        V = V_neo
    raise RuntimeError("η ροή ισχύος δεν συγκλίνει")


def vuf(V):
    """Συντελεστής ασυμμετρίας |V2|/|V1| (%) από τις φασικές τάσεις."""
    V1 = (V[..., 0] + a * V[..., 1] + a ** 2 * V[..., 2]) / 3
    V2 = (V[..., 0] + a ** 2 * V[..., 1] + a * V[..., 2]) / 3
    return 100 * np.abs(V2) / np.abs(V1)


V_pr = rof_isxyos_3f(egxyseis_3f(KATANALOTES), Z_TM)
print("κόμβος   Va (V)   Vb (V)   Vc (V)   VUF (%)")
for n in range(N + 1):
    print(f"{n:6d}  {abs(V_pr[n, 0]):7.1f}  {abs(V_pr[n, 1]):7.1f}  "
          f"{abs(V_pr[n, 2]):7.1f}  {vuf(V_pr[n]):8.2f}")
```

Η τάση της φάσης a αυξάνεται κατά μήκος της γραμμής και φθάνει τα 255 V στο άκρο, πάνω από
το ανώτατο όριο των 253 V (+10%) του EN 50160, ενώ οι τάσεις των φάσεων b και c μειώνονται
στα 228 και 235 V. Στην ανύψωση της φάσης a συμβάλλει, εκτός από την αντίστροφη ροή της, και
η αμοιβαία σύζευξη των φάσεων: το ρεύμα του ουδετέρου, που οφείλεται κυρίως στα φορτία των
φάσεων b και c, προκαλεί στον ουδέτερο πτώση τάσης η οποία, μέσω των μη διαγώνιων στοιχείων
$z_m = z_1$ του πίνακα φάσεων, αυξάνει περαιτέρω την τάση της φάσης a. Ο συντελεστής
ασυμμετρίας φθάνει το 1,5% στο άκρο, κάτω από το όριο του 2%· η ασυμμετρία εκδηλώνεται και
εδώ κυρίως ως διαφορά της στάθμης της τάσης μεταξύ των φάσεων.

Οι μετρήσεις είναι οι τάσεις των τριών φάσεων στον πίνακα ΧΤ του υποσταθμού (τυπική απόκλιση
0,2%) και η ενεργή και η άεργη ισχύς κάθε φάσης στην αναχώρηση της γραμμής (1%) και, από τους
έξυπνους μετρητές όλων των καταναλωτών, η ενεργή και η άεργη ισχύς (1%) και η τάση κάθε φάσης
τους (0,5%). Οι μετρήσεις ισχύος των καταναλωτών της ίδιας φάσης ενός κόμβου αθροίζονται σε
μία μέτρηση έγχυσης, με άθροισμα των διακυμάνσεων, και στις φάσεις χωρίς καταναλωτή
χρησιμοποιούνται εικονικές μετρήσεις μηδενικής έγχυσης· συνολικά προκύπτουν $m = 75$
μετρήσεις. Το διάνυσμα κατάστασης περιλαμβάνει τα μέτρα των τάσεων των τριών φάσεων σε όλους
τους κόμβους και τις γωνίες τους στους κόμβους 1 έως 8, δηλαδή $n = 51$ μεταβλητές. Οι
γωνίες του πίνακα ΧΤ λαμβάνονται ως αναφορά, 0, −120° και 120°, επειδή η σχετική γωνία των
φάσεων στην αρχή της γραμμής επηρεάζει τις μετρήσεις μόνο μέσω της αμοιβαίας σύζευξης των
φάσεων και είναι πρακτικά μη παρατηρήσιμη από μετρήσεις μέτρων τάσης και ισχύος. Το
μονοφασικό ισοδύναμο χρησιμοποιεί τις ίδιες μετρήσεις με τον τρόπο που θα τις χρησιμοποιούσε
ένα μοντέλο ορθής ακολουθίας: μία τάση ανά κόμβο, στην οποία αντιστοιχίζονται οι τάσεις όλων
των μετρητών του κόμβου ανεξάρτητα από τη φάση τους, και έγχυση ανά φάση ίση με το ένα τρίτο
της συνολικής έγχυσης του κόμβου.

Η εκτίμηση γίνεται με τη μέθοδο Gauss--Newton της [](#eq:dsse-wls) και αριθμητικό ιακωβιανό
πίνακα, όπως στο πρώτο παράδειγμα, αλλά κάθε βήμα λύνεται με ανάλυση QR του σταθμισμένου
ιακωβιανού πίνακα αντί για τις κανονικές εξισώσεις. Οι εικονικές μετρήσεις, με τυπική
απόκλιση 1 W, έχουν βάρη κατά πολλές τάξεις μεγέθους μεγαλύτερα από τις άλλες μετρήσεις και
ο πίνακας κέρδους $\mathbf{G}$ γίνεται κακής κατάστασης (ill-conditioned), ενώ ο ορθογώνιος
μετασχηματισμός διατηρεί την αριθμητική ακρίβεια. Μετά τη σύγκλιση υπολογίζονται η τιμή
$J(\hat{\mathbf{x}})$ για τον έλεγχο $\chi^2$, οι τυπικές αποκλίσεις της εκτίμησης από τον
πίνακα συνδιακύμανσης $\mathbf{G}^{-1}$ της [](#eq:covx) και τα κανονικοποιημένα υπόλοιπα της
[](#eq:normres), όπως ορίζονται στο Κεφάλαιο 1.

```{code-cell} python
TH_0 = np.angle(ORTHI)             # γωνίες αναφοράς του πίνακα ΧΤ


def h_3f(x, eidi, Z_tm):
    """Συναρτήσεις μετρήσεων του τριφασικού μοντέλου, με
    x = [θ των κόμβων 1…N και των φάσεων a, b, c,
         V των κόμβων 0…N και των φάσεων a, b, c]."""
    th = np.r_[TH_0, x[:3 * N]].reshape(N + 1, 3)
    V = x[3 * N:].reshape(N + 1, 3) * np.exp(1j * th)
    I = rentmata(V, Z_tm)
    I_eg = np.vstack([I[1:], np.zeros(3)]) - I   # εξερχόμενο − εισερχόμενο
    S_eg = V * np.conj(I_eg)                     # εγχύσεις ανά κόμβο, φάση
    S_f = V[0] * np.conj(I[1])                   # ροή από τον πίνακα ΧΤ
    timi = {"V": np.abs(V), "P": S_eg.real, "Q": S_eg.imag,
            "Pf": np.tile(S_f.real, (N + 1, 1)),
            "Qf": np.tile(S_f.imag, (N + 1, 1))}
    return np.array([timi[eidos][n, f] for eidos, n, f in eidi])


def gauss_newton(h, x0, z, sigma, tol=1e-7):
    """Σταθμισμένα ελάχιστα τετράγωνα με αριθμητική ιακωβιανή. Επιστρέφει
    την εκτίμηση, τις τυπικές αποκλίσεις της, το J(x) και τα
    κανονικοποιημένα υπόλοιπα. Τα βήματα λύνονται με ανάλυση QR του
    σταθμισμένου ιακωβιανού, αριθμητικά ευσταθέστερη από τις κανονικές
    εξισώσεις όταν οι εικονικές μετρήσεις έχουν πολύ μεγάλα βάρη."""
    x = x0.copy()
    for _ in range(50):
        hx = h(x)
        H = np.empty((len(z), len(x)))
        for j in range(len(x)):
            e = np.zeros(len(x))
            e[j] = 1e-5 * max(1.0, abs(x[j]))
            H[:, j] = (h(x + e) - h(x - e)) / (2 * e[j])
        Q, R_q = np.linalg.qr(H / sigma[:, None])    # W^½ H = Q R_q
        dx = np.linalg.solve(R_q, Q.T @ ((z - hx) / sigma))
        x += dx
        if np.max(np.abs(dx)) < tol:
            r = (z - h(x)) / sigma
            # G⁻¹ = R_q⁻¹ R_q⁻ᵀ και Ω_ii / σ_i² = 1 − ‖Q_i‖²
            sx = np.linalg.norm(np.linalg.inv(R_q), axis=1)
            rN = r / np.sqrt(np.maximum(1 - (Q ** 2).sum(1), 1e-12))
            return x, sx, np.sum(r ** 2), rN
    raise RuntimeError("η εκτίμηση δεν συγκλίνει")


def metriseis(V, katanalotes, rng, pv=1.0, kalypsi=1.0, s_mt=0.01,
              s_v=0.005, s_ps=0.5, mitroo=None):
    """Μετρήσεις με θόρυβο. Πίνακας ΧΤ: V, P, Q ανά φάση. Έξυπνοι
    μετρητές: P, Q (s_mt) και V (s_v) ανά φάση· οι καταναλωτές χωρίς
    μετρητή (1 − kalypsi) δίνουν ψευδομετρήσεις ισχύος (s_ps) χωρίς τάση.
    Εικονικές μηδενικές εγχύσεις στις φάσεις χωρίς καταναλωτή. mitroo:
    οι φάσεις των καταναλωτών κατά το μητρώο, αν διαφέρουν από τις
    πραγματικές."""
    eidi, z, sg = [], [], []

    def nea(eidos, n, f, timi, sigma):
        eidi.append((eidos, n, f))
        z.append(timi + sigma * rng.standard_normal())
        sg.append(sigma)

    S_f = V[0] * np.conj(rentmata(V, Z_TM)[1])
    for f in range(3):
        nea("V", 0, f, abs(V[0, f]), 0.002 * abs(V[0, f]))
        nea("Pf", 0, f, S_f[f].real, 0.01 * abs(S_f[f]))
        nea("Qf", 0, f, S_f[f].imag, 0.01 * abs(S_f[f]))
    # έγχυση κάθε κόμβου και φάσης: άθροισμα των μετρήσεων των
    # καταναλωτών της, με άθροισμα των διακυμάνσεων των σφαλμάτων
    s_m, var = np.zeros((N + 1, 3), complex), np.zeros((N + 1, 3))
    me_metriti = rng.random(len(katanalotes)) < kalypsi
    mitroo = mitroo or [k[1] for k in katanalotes]
    for (n, fas, P, Q, P_pv), fas_m, mm in zip(katanalotes, mitroo,
                                               me_metriti):
        sig = s_mt if mm else s_ps
        for f, f_m in zip(fas, fas_m):
            k, k_m = "abc".index(f), "abc".index(f_m)
            s_k = (pv * P_pv - P - 1j * Q) * 1e3 / len(fas)
            s_m[n, k_m] += s_k * (1 + sig * rng.standard_normal())
            var[n, k_m] += (sig * abs(s_k)) ** 2
            if mm:
                nea("V", n, k_m, abs(V[n, k]), s_v * abs(V[n, k]))
    for n in range(1, N + 1):
        for k in range(3):
            sig = max(np.sqrt(var[n, k]), 1.0)    # 1 W: εικονική μέτρηση
            eidi += [("P", n, k), ("Q", n, k)]
            z += [s_m[n, k].real, s_m[n, k].imag]
            sg += [sig, sig]
    return eidi, np.array(z), np.array(sg)


def ektimisi_3f(eidi, z, sg, Z_tm):
    """Τριφασική εκτίμηση: φασικές τάσεις, τυπικές αποκλίσεις των μέτρων
    τους, J και κανονικοποιημένα υπόλοιπα."""
    x0 = np.r_[np.tile(TH_0, N), np.full(3 * N + 3, U_F)]  # επίπεδη
    x, sx, J, rN = gauss_newton(lambda x: h_3f(x, eidi, Z_tm), x0, z, sg)
    th = np.r_[TH_0, x[:3 * N]].reshape(N + 1, 3)
    V = x[3 * N:].reshape(N + 1, 3) * np.exp(1j * th)
    return V, sx[3 * N:].reshape(N + 1, 3), J, rN


def ektimisi_1f(eidi, z, sg, z1_km=Z1_KM):
    """Μονοφασικό ισοδύναμο: ισορροπημένο μοντέλο ορθής ακολουθίας με μία
    τάση ανά κόμβο. Οι τάσεις των μετρητών όλων των φάσεων θεωρούνται
    τάσεις του κόμβου και οι εγχύσεις μοιράζονται εξίσου στις φάσεις."""
    Zt = z1_km * L_TM
    e1, z1, s1 = [], [], []
    for (eidos, n, f), zi, si in zip(eidi, z, sg):
        if eidos == "V":
            e1.append(("V", n, f))
            z1.append(zi)
            s1.append(si)
    for eidos in ("Pf", "Qf", "P", "Q"):
        for n in range(N + 1):
            idx = [i for i, e in enumerate(eidi) if e[:2] == (eidos, n)]
            if idx:
                e1.append((eidos, n, None))
                z1.append(z[idx].sum() / 3)
                s1.append(np.sqrt((sg[idx] ** 2).sum()) / 3)

    def h_1f(x):
        V = x[N:] * np.exp(1j * np.r_[0.0, x[:N]])
        I = np.r_[0.0, (V[:-1] - V[1:]) / Zt]
        S_eg = V * np.conj(np.r_[I[1:], 0.0] - I)
        S_f = V[0] * np.conj(I[1])
        timi = {"V": np.abs(V), "P": S_eg.real, "Q": S_eg.imag,
                "Pf": np.full(N + 1, S_f.real),
                "Qf": np.full(N + 1, S_f.imag)}
        return np.array([timi[eidos][n] for eidos, n, _ in e1])

    x0 = np.r_[np.zeros(N), np.full(N + 1, U_F)]
    x, _, J, rN = gauss_newton(h_1f, x0, np.array(z1), np.array(s1))
    return x[N:], J, rN, e1


rng = np.random.default_rng(6)
eidi, z, sg = metriseis(V_pr, KATANALOTES, rng)
V3, sV3, J3, rN3 = ektimisi_3f(eidi, z, sg, Z_TM)
V1, J1, rN1, eidi_1 = ektimisi_1f(eidi, z, sg)
b3, b1 = len(z) - (6 * N + 3), len(eidi_1) - (2 * N + 1)
print(f"μετρήσεις {len(z)}, μεταβλητές κατάστασης {6 * N + 3}\n")
print(f"{'':22s}{'J(x)':>8s}{'m − n':>7s}{'χ² 95%':>8s}{'max r_N':>9s}")
for onoma, J, b, rN in (("τριφασικό μοντέλο", J3, b3, rN3),
                        ("μονοφασικό ισοδύναμο", J1, b1, rN1)):
    print(f"{onoma:22s}{J:8.1f}{b:7d}{chi2.ppf(0.95, b):8.1f}"
          f"{np.abs(rN).max():9.1f}")
print("\nκόμβος 8            Va (V)  Vb (V)  Vc (V)  VUF (%)")
print(f"πραγματικές         {abs(V_pr[N, 0]):6.1f}  {abs(V_pr[N, 1]):6.1f}  "
      f"{abs(V_pr[N, 2]):6.1f}  {vuf(V_pr[N]):7.2f}")
print(f"τριφασική εκτίμηση  {abs(V3[N, 0]):6.1f}  {abs(V3[N, 1]):6.1f}  "
      f"{abs(V3[N, 2]):6.1f}  {vuf(V3[N]):7.2f}")
print(f"μονοφασικό ισοδύναμο{V1[N]:6.1f}  {V1[N]:6.1f}  {V1[N]:6.1f}")
```

Η τριφασική εκτίμηση δίνει $J(\hat{\mathbf{x}}) = 19\text{,}9$, κοντά στην αναμενόμενη τιμή
$m - n = 24$ και κάτω από το όριο 36,4 του ελέγχου $\chi^2$ με πιθανότητα 95%, και μέγιστο
κανονικοποιημένο υπόλοιπο 2,3· οι μετρήσεις είναι συνεπείς με το μοντέλο. Οι τάσεις του
άκρου εκτιμώνται με σφάλμα κάτω από 0,3 V και η υπέρταση της φάσης a εντοπίζεται. Ο
συντελεστής ασυμμετρίας, που υπολογίζεται από τους εκτιμώμενους φασιθέτες, είναι 1,41% έναντι
1,50%: η τάση αρνητικής ακολουθίας, περίπου 3,6 V, είναι συγκρίσιμη με τα σφάλματα των μέτρων
και των γωνιών των τάσεων, οπότε εκτιμάται με μικρότερη σχετική ακρίβεια από τις ίδιες τις
τάσεις. Το μονοφασικό ισοδύναμο δίνει $J(\hat{\mathbf{x}}) \approx 1000$, περίπου τριάντα
φορές πάνω από το όριο, και μέγιστο κανονικοποιημένο υπόλοιπο 12,7. Ο έλεγχος $\chi^2$
ανιχνεύει επομένως την ασυνέπεια όπως θα ανίχνευε ένα χονδροειδές σφάλμα, αλλά η αιτία δεν
είναι κάποια εσφαλμένη μέτρηση· είναι το μοντέλο. Η εκτιμώμενη τάση του άκρου, 240,3 V, είναι
περίπου ο μέσος όρος των τριών φάσεων: το ισορροπημένο μοντέλο αναπαριστά μόνο τη μέση
στάθμη της τάσης και αποκρύπτει τόσο την υπέρταση της φάσης a κατά 15 V όσο και τη χαμηλή
τάση της φάσης b. Το σχήμα που ακολουθεί δείχνει τα προφίλ τάσης ανά φάση και τα
κανονικοποιημένα υπόλοιπα των μετρήσεων τάσης των έξυπνων μετρητών στα δύο μοντέλα.

```{code-cell} python
:tags: [hide-input]
# --- σχήμα: προφίλ τάσης ανά φάση και κανονικοποιημένα υπόλοιπα ---
MAVRO, KOKKINO, GKRI, ANOIXTO = "#1f2a33", "#8f2622", "#5b6b78", "#9aa7b2"
XR_F = (KOKKINO, MAVRO, GKRI)
apostasi = 50 * np.arange(N + 1)
fig, ax = plt.subplots(1, 2, figsize=(7.4, 3.3),
                       gridspec_kw={"width_ratios": [1.25, 1]})
for f in range(3):
    ax[0].plot(apostasi, np.abs(V_pr[:, f]), "o", mfc="white",
               color=XR_F[f], ms=5)
    ax[0].plot(apostasi, np.abs(V3[:, f]), "-", color=XR_F[f], lw=1.4,
               label=f"φάση {'abc'[f]}")
ax[0].plot(apostasi, V1, "--", color=ANOIXTO, lw=2.2,
           label="μονοφασικό ισοδύναμο")
ax[0].plot([], [], "o", mfc="white", color=MAVRO, ms=5,
           label="πραγματικές τάσεις")
ax[0].axhline(253, color=KOKKINO, lw=0.9, ls=":")
ax[0].annotate("253 V (+10%)", (5, 253.6), fontsize=8, color=KOKKINO)
ax[0].set_xlabel("απόσταση από τον πίνακα ΧΤ (m)")
ax[0].set_ylabel("φασική τάση (V)")
ax[0].set_ylim(210, 262)
ax[0].legend(fontsize=7.5, frameon=False, ncol=2, loc="lower left")
# κανονικοποιημένα υπόλοιπα των μετρήσεων τάσης των μετρητών
for model, rN, ei, sx in (("τριφασικό", rN3, eidi, "o"),
                          ("μονοφασικό", rN1, eidi_1, "s")):
    for i, (eidos, n, f) in enumerate(ei):
        if eidos == "V" and n > 0:
            ax[1].plot(n + (0.15 if sx == "s" else -0.15), rN[i], sx,
                       ms=4.5, color=XR_F[f],
                       mfc=XR_F[f] if sx == "s" else "white")
ax[1].plot([], [], "o", mfc="white", color=MAVRO, ms=4.5,
           label="τριφασικό μοντέλο")
ax[1].plot([], [], "s", color=MAVRO, ms=4.5, label="μονοφασικό ισοδύναμο")
for y in (-3, 3):
    ax[1].axhline(y, color=GKRI, lw=0.9, ls="--")
ax[1].set_xlabel("κόμβος του μετρητή")
ax[1].set_ylabel("κανονικοποιημένο υπόλοιπο τάσης")
ax[1].set_xticks(range(1, N + 1))
ax[1].set_ylim(-17, 21)
ax[1].legend(fontsize=7.5, frameon=False, loc="upper left")
for a_ in ax:
    a_.grid(alpha=0.3)
fig.tight_layout()
```

Στο τριφασικό μοντέλο τα κανονικοποιημένα υπόλοιπα είναι μικρά και τυχαία. Στο μονοφασικό
ισοδύναμο είναι θετικά σε όλους τους μετρητές της φάσης a, αρνητικά στη φάση b και αυξάνονται
κατά μήκος της γραμμής, όσο αποκλίνουν οι τάσεις των φάσεων. Ένα συστηματικό μοτίβο
υπολοίπων, ομαδοποιημένο κατά φάση, χαρακτηρίζει σφάλμα μοντέλου και όχι μεμονωμένες
εσφαλμένες μετρήσεις, οπότε η απόρριψη μετρήσεων με το κριτήριο του μεγίστου
κανονικοποιημένου υπολοίπου δεν θα διόρθωνε την εκτίμηση· θα αφαιρούσε διαδοχικά τις
μετρήσεις που αποκαλύπτουν την ασυμμετρία. Αντίστοιχα μεγάλα υπόλοιπα εμφανίζονται και στο
τριφασικό μοντέλο όταν η φάση σύνδεσης ενός καταναλωτή στο μητρώο είναι λανθασμένη, γι' αυτό
η αναγνώριση της φάσης του προηγούμενου παραδείγματος είναι προϋπόθεση της τριφασικής
εκτίμησης.

### Παραμετρική διερεύνηση με ολισθητές (τριφασική εκτίμηση)

Το κελί που ακολουθεί επαναλαμβάνει την εκτίμηση για επιλεγόμενη παραγωγή των φωτοβολταϊκών,
ποσοστό καταναλωτών με έξυπνο μετρητή και λόγο $z_0/z_1$ στο μοντέλο του εκτιμητή, ενώ η
πραγματική γραμμή έχει πάντοτε $z_0 = 4z_1$. Οι καταναλωτές χωρίς έξυπνο μετρητή εισάγονται
με ψευδομετρήσεις ισχύος από προφίλ, με τυπική απόκλιση 50% και χωρίς μέτρηση τάσης. Το
γράφημα δείχνει τις πραγματικές τάσεις, την τριφασική εκτίμηση με ζώνη $\pm 3\sigma$ από τον
πίνακα $\mathbf{G}^{-1}$ και το μονοφασικό ισοδύναμο, και ο τίτλος τις τιμές
$J(\hat{\mathbf{x}})$ των δύο μοντέλων με τα όρια του ελέγχου $\chi^2$. Η ζώνη αβεβαιότητας
διευρύνεται όσο μειώνεται η κάλυψη με μετρητές. Με λανθασμένο λόγο $z_0/z_1$, αντίθετα, η
εκτίμηση αποκλίνει από τις πραγματικές τάσεις χωρίς να διευρύνεται η ζώνη, επειδή ο
$\mathbf{G}^{-1}$ περιγράφει μόνο την επίδραση των σφαλμάτων μέτρησης και όχι των σφαλμάτων
του μοντέλου, τα οποία αποκαλύπτει μόνο ο έλεγχος $\chi^2$. Χωρίς παραγωγή των
φωτοβολταϊκών η ασυμμετρία είναι μικρή και το μονοφασικό ισοδύναμο περνά τον έλεγχο.

```{code-cell} python
:tags: [hide-input]
import os

# Κατά την παραγωγή του βιβλίου (BOOK_BUILD=1) το κελί εκτελείται χωρίς
# ολισθητές, ώστε το PDF να περιέχει το γράφημα. Στον φυλλομετρητή το
# ipywidgets εγκαθίσταται κατά την εκτέλεση.
OLISTHITES = os.environ.get("BOOK_BUILD") != "1"
if OLISTHITES:
    try:
        import ipywidgets as widgets
    except ModuleNotFoundError:
        try:
            import micropip
            await micropip.install("ipywidgets")
            import ipywidgets as widgets
        except Exception as exc:
            OLISTHITES = False
            print("Οι ολισθητές δεν είναι διαθέσιμοι:", exc)


def diereynisi_3f(pv=100.0, kalypsi=100.0, z0_z1=4.0):
    V = rof_isxyos_3f(egxyseis_3f(KATANALOTES, pv / 100), Z_TM)
    rng = np.random.default_rng(6)
    eidi, z, sg = metriseis(V, KATANALOTES, rng, pv=pv / 100,
                            kalypsi=kalypsi / 100)
    # μοντέλο του εκτιμητή: z0/z1 πιθανώς διαφορετικό από το πραγματικό
    Z_ekt = pinakas_fasewn(Z1_KM, z0_z1 * Z1_KM) * L_TM
    V3, sV3, J3, _ = ektimisi_3f(eidi, z, sg, Z_ekt)
    V1, J1, _, e1 = ektimisi_1f(eidi, z, sg)
    orio3 = chi2.ppf(0.95, len(z) - (6 * N + 3))
    orio1 = chi2.ppf(0.95, len(e1) - (2 * N + 1))
    fig, ax = plt.subplots(figsize=(7.4, 3.4))
    for f in range(3):
        ax.fill_between(apostasi, np.abs(V3[:, f]) - 3 * sV3[:, f],
                        np.abs(V3[:, f]) + 3 * sV3[:, f], color=XR_F[f],
                        alpha=0.2, lw=0)
        ax.plot(apostasi, np.abs(V3[:, f]), "-", color=XR_F[f], lw=1.4,
                label=f"φάση {'abc'[f]}, εκτίμηση ± 3σ")
        ax.plot(apostasi, np.abs(V[:, f]), "o", mfc="white", color=XR_F[f],
                ms=5)
    ax.plot(apostasi, V1, "--", color=ANOIXTO, lw=2.2,
            label="μονοφασικό ισοδύναμο")
    ax.plot([], [], "o", mfc="white", color=GKRI, ms=5,
            label="πραγματικές τάσεις")
    ax.axhline(253, color=KOKKINO, lw=0.9, ls=":")
    ax.annotate("253 V (+10%)", (5, 253.6), fontsize=8, color=KOKKINO)
    ax.set_xlabel("απόσταση από τον πίνακα ΧΤ (m)")
    ax.set_ylabel("φασική τάση (V)")
    ax.set_ylim(205, 265)
    ax.set_title(f"J(x) τριφασικού μοντέλου {J3:.0f} (όριο {orio3:.0f}), "
                 f"μονοφασικού ισοδυνάμου {J1:.0f} (όριο {orio1:.0f})",
                 fontsize=9)
    ax.grid(alpha=0.3)
    ax.legend(fontsize=8, frameon=False, ncol=2, loc="lower left")
    fig.tight_layout()
    plt.show()


if OLISTHITES:
    stil = {"description_width": "260px"}
    diataxi = widgets.Layout(width="590px")

    def olisthitis(timi, elax, megist, vima, perigrafi, morfi):
        return widgets.FloatSlider(
            value=timi, min=elax, max=megist, step=vima,
            description=perigrafi, readout_format=morfi,
            continuous_update=False, style=stil, layout=diataxi)

    _ = widgets.interact(
        diereynisi_3f,
        pv=olisthitis(100.0, 0.0, 120.0, 10.0,
                      "παραγωγή φωτοβολταϊκών (%)", ".0f"),
        kalypsi=olisthitis(100.0, 20.0, 100.0, 10.0,
                           "κάλυψη με έξυπνους μετρητές (%)", ".0f"),
        z0_z1=olisthitis(4.0, 1.0, 6.0, 0.5,
                         "λόγος z0/z1 στο μοντέλο του εκτιμητή", ".1f"),
    )
else:
    diereynisi_3f()
```

### Προτεινόμενες ασκήσεις (τριφασική εκτίμηση)

- **`mitroo`**: ο καταναλωτής με φωτοβολταϊκό του κόμβου 7 είναι καταχωρισμένος στο μητρώο
  στη φάση b αντί για την a (`mitroo = [k[1] for k in KATANALOTES]`, `mitroo[13] = "b"` και
  κλήση της `metriseis` με `mitroo=mitroo`). Ανιχνεύεται το σφάλμα από τον έλεγχο $\chi^2$;
  Δείχνει το μέγιστο κανονικοποιημένο υπόλοιπο τον κόμβο 7;
- **Μοντέλο του εκτιμητή**: εκτίμηση με `pinakas_fasewn(Z1_KM, Z1_KM) * L_TM`, δηλαδή με
  $z_0 = z_1$ και χωρίς αμοιβαία σύζευξη των φάσεων, και με $z_0 = 3z_1$. Πόσο αυξάνεται το
  $J(\hat{\mathbf{x}})$ και πόσο αποκλίνουν οι εκτιμώμενες τάσεις του άκρου;
- **Τάσεις των μετρητών**: αφαίρεση των μετρήσεων `"V"` των έξυπνων μετρητών από τις `eidi`,
  `z` και `sg`. Εξακολουθεί η τριφασική εκτίμηση να εντοπίζει την υπέρταση της φάσης a; Τι
  δείχνει το αποτέλεσμα για τη σχετική σημασία του μοντέλου και του πλήθους των μετρήσεων;
- **`vuf`**: υπολογισμός του συντελεστή ασυμμετρίας κάθε κόμβου από τους εκτιμώμενους
  φασιθέτες `V3` και σύγκριση με τις πραγματικές τιμές, για κάλυψη με μετρητές 100% και 50%.
