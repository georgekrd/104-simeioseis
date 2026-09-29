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

Τα παραδείγματα εφαρμόζουν αριθμητικά τις έννοιες του κεφαλαίου. Το πρώτο προσομοιώνει μια ημέρα
λειτουργίας ενός υποσταθμού ΥΤ/ΜΤ και εξετάζει την ανταλλαγή άεργης ισχύος με το σύστημα
μεταφοράς χωρίς έλεγχο, με τοπικό έλεγχο και με συντονισμένη ρύθμιση από τον διαχειριστή
του ΔΔΗΕ. Το δεύτερο υπολογίζει την περιοχή ευελιξίας ενός δικτύου ΜΤ στο σημείο σύνδεσης με το
σύστημα μεταφοράς, με γραμμικό προγραμματισμό και με τυχαία δειγματοληψία. Το τρίτο υπολογίζει
τα όρια της προεπιλογής δικτύου για προσφορές ευελιξίας με στατικό και με δυναμικό τρόπο. Το
τέταρτο συγκρίνει τα σχήματα συντονισμού στην ενεργοποίηση ευελιξίας για την εξισορρόπηση, όταν
στο δίκτυο διανομής υπάρχει συμφόρηση.

:::{tip} Διαδραστική εκτέλεση
Όπως και στα παραδείγματα των προηγούμενων κεφαλαίων, στην ηλεκτρονική έκδοση των σημειώσεων
τα κελιά εκτελούνται στον φυλλομετρητή, ενώ στο PDF εμφανίζονται τα αποτελέσματα με τις
προεπιλεγμένες τιμές. Ο πυρήνας Python ενεργοποιείται με το κουμπί **έναρξης περιβάλλοντος
υπολογισμού** και τα κελιά κάθε παραδείγματος εκτελούνται με τη σειρά, επειδή χρησιμοποιούν
συναρτήσεις και μεταβλητές που ορίζονται στα προηγούμενα κελιά. Το τρίτο παράδειγμα
χρησιμοποιεί το δίκτυο και τις συναρτήσεις του δεύτερου· τα υπόλοιπα είναι ανεξάρτητα.

Οι παράμετροι μεταβάλλονται με τους **ολισθητές** των υποενοτήτων «Παραμετρική διερεύνηση με
ολισθητές» ή με το κουμπί **ανοίγματος σε Jupyter**, το οποίο φορτώνει τη σελίδα ως
σημειωματάριο με δυνατότητα πλήρους επεξεργασίας του κώδικα.
:::

## Άεργη ισχύς στο σημείο σύνδεσης υποσταθμού ΥΤ/ΜΤ

Το παράδειγμα εφαρμόζει την ενότητα [«Άεργη ισχύς και τάση στο σημείο
σύνδεσης»](#sec:interface-q) στον υποσταθμό ΥΤ/ΜΤ του τέταρτου παραδείγματος του Κεφαλαίου 5, με
μετασχηματιστή 150/21 kV, 40 MVA, την ενεργή γραμμή Α, με τρεις φωτοβολταϊκούς σταθμούς 4 MW,
και την παθητική γραμμή Π ([](#fig-ypostathmos-q)). Οι υπόλοιπες γραμμές του υποσταθμού
παριστάνονται στον ζυγό ΜΤ με ισοδύναμο φορτίο 16 MW αιχμής με $\cos\varphi$ = 0,97 και με την
άεργη ισχύ των υπόγειων καλωδίων τους, 2,4 Mvar στην ονομαστική τάση, όση παράγουν περίπου 60 km
καλωδίων XLPE των 20 kV. Στον ζυγό ΜΤ υπάρχουν επίσης δύο συστοιχίες πυκνωτών των 2,4 Mvar και
το ΣΑΤΥΦ τον διατηρεί στο 1,03 p.u. Η ισχύς στο σημείο σύνδεσης μετράται στην πλευρά των 150 kV,
ως εισαγωγή από το σύστημα μεταφοράς, και περιλαμβάνει τις απώλειες του μετασχηματιστή, ο οποίος
ανήκει στο δίκτυο διανομής. Με μέγιστη ικανότητα εισαγωγής 40 MW, ο ΔΣΜΗΕ απαιτεί, όπως
επιτρέπει το άρθρο 15 του DCC, να μην εξάγεται άεργη ισχύς όταν η ενεργή ισχύς είναι κάτω από 10
MW.

:::{figure} figures/ex-connection-q.svg
:label: fig-ypostathmos-q
:width: 100%

Ο υποσταθμός ΥΤ/ΜΤ του παραδείγματος με το σημείο σύνδεσης στην πλευρά ΥΤ, τις συστοιχίες
πυκνωτών και τις γραμμές Α και Π.
:::

Η ημέρα προσομοιώνεται ανά 15 λεπτά σε τρεις περιπτώσεις. Στην περίπτωση (α), χωρίς έλεγχο, οι
πυκνωτές είναι συνεχώς σε λειτουργία και οι σταθμοί λειτουργούν με μοναδιαίο συντελεστή ισχύος.
Στην (β), με τοπικό έλεγχο, ένας ρυθμιστής άεργης ισχύος συνδέει τόσες βαθμίδες πυκνωτών όσες
καλύπτει η άεργη ισχύς που απορροφά ο ζυγός ΜΤ, και οι σταθμοί εφαρμόζουν τη χαρακτηριστική Q(V)
του Κεφαλαίου 5 με $V_3$ = 1,035 και $V_4$ = 1,05 p.u. Στη (γ), με συντονισμένη ρύθμιση, ο
διαχειριστής του ΔΔΗΕ επιλέγει τις βαθμίδες των πυκνωτών και την άεργη ισχύ των σταθμών ώστε η
άεργη ισχύς στο σημείο σύνδεσης να ακολουθεί την τιμή που ζητά ο ΔΣΜΗΕ, με τις τάσεις της
διανομής εντός 0,95–1,05 p.u. Ο ΔΣΜΗΕ ζητά απορρόφηση 3 Mvar τη νύχτα, όταν οι τάσεις του
συστήματος μεταφοράς είναι υψηλές, έγχυση 2 Mvar στη βραδινή αιχμή, 18:00–22:00, και απορρόφηση
1 Mvar τις υπόλοιπες ώρες. Η άεργη ισχύς κάθε σταθμού περιορίζεται στο 44% της ονομαστικής
φαινόμενης ισχύος του μετατροπέα, 1,94 Mvar, και διατίθεται μόνο όσο ο σταθμός παράγει, εκτός αν
ο μετατροπέας μπορεί να λειτουργεί ως STATCOM και τη νύχτα.

```{code-cell} python
import numpy as np
import matplotlib.pyplot as plt
from scipy.optimize import linprog

S_B, U_B = 10e6, 20e3
Z_B = U_B ** 2 / S_B                    # 40 Ω
AGOGOI_MT = {"95 ACSR": (0.215, 0.334), "50 ACSR": (0.404, 0.386)}
# κόμβοι: 0 ζυγός ΥΤ (σημείο σύνδεσης), 1 ζυγός ΜΤ, 2–5 γραμμή Α, 6–9 γραμμή Π
KLADOI = [(0, 1, None, None),
          (1, 2, 5.0, "95 ACSR"), (2, 3, 5.0, "95 ACSR"),
          (3, 4, 5.0, "95 ACSR"), (4, 5, 5.0, "95 ACSR"),
          (1, 6, 4.0, "50 ACSR"), (6, 7, 4.0, "50 ACSR"),
          (7, 8, 4.0, "50 ACSR"), (8, 9, 4.0, "50 ACSR")]
N = 10
X_T = 0.15 * S_B / 40e6                 # Μ/Σ 40 MVA, u_k = 15%
Z_T = complex(X_T / 30, X_T)            # X/R = 30
GONEAS = {t: f for f, t, _, _ in KLADOI}
Z = {t: (complex(*AGOGOI_MT[a]) * L / Z_B if a else Z_T)
     for f, t, L, a in KLADOI}
P_FORTIO = {2: 0.8, 3: 0.8, 4: 0.8, 5: 0.8, 6: 0.6, 7: 0.6, 8: 0.6, 9: 0.6}
TAN_F = np.tan(np.arccos(0.95))
PV = {3: 4.0, 4: 4.0, 5: 4.0}           # MW, μετατροπείς 4,4 MVA
S_PV, Q_PV = 1.1, 0.44
P_ISOD, COS_ISOD = 16.0, 0.97           # ισοδύναμο φορτίο των άλλων γραμμών
Q_KALOD = 2.4                           # Mvar καλωδίων στην ονομαστική τάση
Q_PYKN = 2.4                            # Mvar ανά βαθμίδα πυκνωτών, δύο βαθμίδες
V_MT = 1.03                             # τάση του ζυγού ΜΤ (ΣΑΤΥΦ)
P_MAX_EIS = 40.0                        # MW, μέγιστη ικανότητα εισαγωγής


def vathos(n):
    d = 0
    while n != 0:
        n, d = GONEAS[n], d + 1
    return d


def diadromi(n):
    p = set()
    while n > 1:                        # μόνο κλάδοι ΜΤ: ο ζυγός ΜΤ είναι σταθερός
        p.add(n)
        n = GONEAS[n]
    return p


PROS_TA_PISO = [n for n in sorted(range(2, N), key=lambda n: -vathos(n))]
PROS_TA_EMPROS = PROS_TA_PISO[::-1]
# αντίδραση των κοινών διαδρομών από τον ζυγό ΜΤ προς κάθε κόμβο και κάθε σταθμό
X_PV = np.array([[sum(Z[i].imag for i in diadromi(n) & diadromi(m)) for m in PV]
                 for n in range(N)])


def sarosi_mt(s_inj, b, tol=1e-10):
    """Σάρωση με την τάση του ζυγού ΜΤ σταθερή στο V_MT και εγκάρσια
    αγωγιμότητα b (p.u.) καλωδίων και πυκνωτών στον ζυγό. Επιστρέφει τις
    τάσεις και την ισχύ P_TD + jQ_TD στην πλευρά ΥΤ (p.u., εισαγωγή)."""
    V = np.full(N, V_MT, dtype=complex)
    for _ in range(100):
        S = np.zeros(N, dtype=complex)
        for n in PROS_TA_PISO:
            S[n] -= s_inj[n]
            S[GONEAS[n]] += S[n] + Z[n] * abs(S[n] / V[n]) ** 2
        V_neo = V.copy()
        for n in PROS_TA_EMPROS:
            V_neo[n] = V_neo[GONEAS[n]] - Z[n] * np.conj(S[n] / V[n])
        if np.max(np.abs(V_neo - V)) < tol:
            break
        V = V_neo
    S_mt = S[1] - s_inj[1] - 1j * b * V_MT ** 2   # ισχύς από τον μετασχηματιστή
    return V_neo, S_mt + Z_T * abs(S_mt / V_MT) ** 2


def profil(t):
    """Συντελεστές φορτίου και διαθέσιμης φωτοβολταϊκής παραγωγής την ώρα t."""
    def kampana(t0, w):                 # περιοδική με περίοδο 24 h
        return np.exp(-(((t - t0 + 12) % 24 - 12) / w) ** 2)
    f_l = (0.55 + 0.25 * kampana(13, 3.5) + 0.45 * kampana(21, 2.5)
           - 0.15 * kampana(4, 2.5))
    f_pv = 0.9 * np.where(np.abs(t - 13) < 6.5,
                          np.cos((t - 13) / 6.5 * np.pi / 2), 0.0) ** 1.5
    return f_l, f_pv


def Q_aitima(t):
    """Άεργη ισχύς Q_TD που ζητά ο ΔΣΜΗΕ (Mvar, θετική = απορρόφηση)."""
    if t < 6 or t >= 23:
        return 3.0
    if 18 <= t < 22:
        return -2.0
    return 1.0
```

Το επόμενο κελί υπολογίζει τις τρεις περιπτώσεις. Στην (β) το σημείο ισορροπίας της Q(V)
βρίσκεται με επανάληψη με απόσβεση και στη συνέχεια ο ρυθμιστής συνδέει όσες βαθμίδες καλύπτει η
άεργη ισχύς του ζυγού ΜΤ, μαζί με την απορρόφηση των σταθμών. Οι πυκνωτές δεν επηρεάζουν την
Q(V), επειδή η τάση του ζυγού ΜΤ είναι σταθερή. Στη (γ), για κάθε συνδυασμό βαθμίδων πυκνωτών,
ένα γραμμικό πρόβλημα βελτιστοποίησης ελαχιστοποιεί την απόκλιση $|Q - Q^{\mathrm{ref}}|$ της
άεργης ισχύος στο σημείο σύνδεσης από το αίτημα του ΔΣΜΗΕ, με τις τάσεις γραμμικοποιημένες με
τους συντελεστές ευαισθησίας $X_{nm}/V_n$ της [](#eq:sens-path), και επιλέγεται ο καλύτερος
συνδυασμός. Η γραμμικοποίηση επαναλαμβάνεται μία φορά γύρω από τη λύση, ώστε η ακριβής ροή
ισχύος να τηρεί τα όρια τάσης, και ο περιορισμός του DCC τίθεται με μεγάλο κόστος παραβίασης,
ώστε το πρόβλημα να έχει πάντοτε λύση.

```{code-cell} python
def egxyseis(t):
    f_l, f_pv = profil(t)
    s = np.zeros(N, dtype=complex)
    for n, P in P_FORTIO.items():
        s[n] -= f_l * P * complex(1, TAN_F) * 1e6 / S_B
    s[1] -= f_l * P_ISOD * complex(1, np.tan(np.arccos(COS_ISOD))) * 1e6 / S_B
    P_pv = np.array([f_pv * P for P in PV.values()])
    for k, n in enumerate(PV):
        s[n] += P_pv[k] * 1e6 / S_B
    return s, P_pv


def ikanotita_Q(P_pv, q_nyxta):
    S_n = S_PV * np.array(list(PV.values()))
    q = np.minimum(Q_PV * S_n, np.sqrt(np.maximum(S_n ** 2 - P_pv ** 2, 0.0)))
    return np.where((P_pv > 0) | q_nyxta, q, 0.0)


def me_Q(s, q):
    s = s.copy()
    for k, n in enumerate(PV):
        s[n] += 1j * q[k] * 1e6 / S_B
    return s


def periptosi_a(t):
    s, _ = egxyseis(t)
    V, S = sarosi_mt(s, (Q_KALOD + 2 * Q_PYKN) * 1e6 / S_B)
    return V, S, 2, np.zeros(len(PV))


def periptosi_b(t, V3=1.035, V4=1.05):
    s, P_pv = egxyseis(t)
    b_kal = Q_KALOD * 1e6 / S_B
    q_max = ikanotita_Q(P_pv, False)
    q = np.zeros(len(PV))
    for _ in range(300):                # Q(V): οι πυκνωτές δεν επηρεάζουν τις τάσεις,
        V, S = sarosi_mt(me_Q(s, q), b_kal)  # επειδή η τάση του ζυγού ΜΤ είναι σταθερή
        Vm = np.array([abs(V[n]) for n in PV])
        q_neo = -q_max * np.clip((Vm - V3) / (V4 - V3), 0, 1)
        if np.max(np.abs(q_neo - q)) < 1e-6:
            break
        q = 0.7 * q + 0.3 * q_neo
    # άεργη ισχύς που απορροφά ο ζυγός ΜΤ χωρίς πυκνωτές, μαζί με την απορρόφηση
    # των σταθμών· συνδέονται όσες βαθμίδες απορροφώνται πλήρως στην τάση V_MT
    q_mt = (S.imag - (Z_T * abs(S) ** 2).imag) * S_B / 1e6
    n_b = int(np.clip(np.floor(q_mt / (Q_PYKN * V_MT ** 2)), 0, 2))
    V, S = sarosi_mt(me_Q(s, q), b_kal + n_b * Q_PYKN * 1e6 / S_B)
    return V, S, n_b, q


def periptosi_g(t, q_nyxta=False):
    s, P_pv = egxyseis(t)
    q_max = ikanotita_Q(P_pv, q_nyxta)
    q_ref = Q_aitima(t)
    kalyteri = None
    for n_b in (0, 1, 2):
        b = (Q_KALOD + n_b * Q_PYKN) * 1e6 / S_B
        q = np.zeros(len(PV))
        for _ in range(2):                  # δύο γραμμικοποιήσεις
            V, S = sarosi_mt(me_Q(s, q), b)
            Vm = np.abs(V)
            P_TD, Q_TD = S.real * S_B / 1e6, S.imag * S_B / 1e6
            G = X_PV / Vm[:, None] * 1e6 / S_B      # ΔV ανά Mvar έγχυσης
            m = len(PV)
            # μεταβλητές: q+ (m), q- (m), e, u· q = q+ - q-
            c = np.r_[np.full(2 * m, 0.01), 1.0, 10.0]
            A, b_ub = [], []
            for n in range(2, N):
                g = np.r_[G[n], -G[n], 0.0, 0.0]
                A += [g, -g]
                b_ub += [1.05 - Vm[n] + G[n] @ q, Vm[n] - 0.95 - G[n] @ q]
            ena = np.r_[np.ones(m), -np.ones(m), 0.0, 0.0]
            # |Q_TD - Σ(q - q_k) - Q_ref| <= e
            A += [-ena - np.r_[np.zeros(2 * m), 1.0, 0.0],
                  ena - np.r_[np.zeros(2 * m), 1.0, 0.0]]
            b_ub += [q_ref - Q_TD - q.sum(), Q_TD + q.sum() - q_ref]
            if P_TD < 0.25 * P_MAX_EIS:           # DCC: όχι εξαγωγή, Q + u >= 0
                A.append(ena - np.r_[np.zeros(2 * m), 0.0, 1.0])
                b_ub.append(Q_TD + q.sum())
            oria = [(0, qm) for qm in q_max] * 2 + [(0, None), (0, None)]
            lysi = linprog(c, A_ub=np.array(A), b_ub=np.array(b_ub), bounds=oria,
                           method="highs")
            q = lysi.x[:m] - lysi.x[m:2 * m]
        V, S = sarosi_mt(me_Q(s, q), b)
        kostos = abs(S.imag * S_B / 1e6 - q_ref) + 0.01 * np.abs(q).sum()
        if kalyteri is None or kostos < kalyteri[0] - 1e-9:
            kalyteri = (kostos, V, S, n_b, q)
    return kalyteri[1:]


T = np.arange(0, 24, 0.25)
APOT = {"(α) χωρίς έλεγχο": [periptosi_a(t) for t in T],
        "(β) τοπικός έλεγχος": [periptosi_b(t) for t in T],
        "(γ) συντονισμένη ρύθμιση": [periptosi_g(t) for t in T],
        "(γ) με Q τη νύχτα": [periptosi_g(t, True) for t in T]}
Q_REF = np.array([Q_aitima(t) for t in T])
print(f"{'περίπτωση':26s}{'P (MW)':>13s}{'Q (Mvar)':>15s}{'εξαγωγή':>9s}"
      f"{'|Q-Qref|':>10s}{'V_max':>7s}{'V_min':>7s}")
for onoma, apot in APOT.items():
    P = np.array([a[1].real for a in apot]) * S_B / 1e6
    Q = np.array([a[1].imag for a in apot]) * S_B / 1e6
    V = np.array([np.abs(a[0][2:]) for a in apot])
    exagogi = np.sum((P < 0.25 * P_MAX_EIS) & (Q < -0.01)) / 4
    print(f"{onoma:26s}{P.min():6.1f} – {P.max():4.1f}{Q.min():7.1f} – {Q.max():4.1f}"
          f"{exagogi:7.2f} h{np.abs(Q - Q_REF).mean():10.2f}{V.max():7.3f}{V.min():7.3f}")
```

Χωρίς έλεγχο (α) ο υποσταθμός εξάγει άεργη ισχύ σχεδόν όλη την ημέρα, έως 4,9 Mvar, και επί
12,25 ώρες με ενεργή ισχύ κάτω από 10 MW, κατά παράβαση της απαίτησης του ΔΣΜΗΕ. Η εξαγωγή
οφείλεται στις συστοιχίες πυκνωτών, που διαστασιολογήθηκαν για την αιχμή, και στα καλώδια, ενώ
επιπλέον η τάση της γραμμής Α φθάνει το 1,082 p.u. το μεσημέρι. Ο τοπικός έλεγχος (β) εξαλείφει
και τα δύο προβλήματα: οι πυκνωτές αποσυνδέονται όταν η άεργη ισχύς του ζυγού ΜΤ δεν τους
δικαιολογεί, και η Q(V) περιορίζει την τάση στο 1,045 p.u. Η άεργη ισχύς στο σημείο σύνδεσης δεν
ελέγχεται όμως ως μέγεθος, αλλά προκύπτει από τις επιμέρους δράσεις, από 0,1 έως 3,9 Mvar, με
μέση απόκλιση 1,74 Mvar από το αίτημα του ΔΣΜΗΕ. Την ημέρα η απορρόφηση των σταθμών για τη
ρύθμιση της τάσης της γραμμής Α, έως 2,8 Mvar το μεσημέρι, αυξάνει την άεργη ισχύ στο σημείο
σύνδεσης, έως ότου ο ρυθμιστής συνδέσει την επόμενη βαθμίδα, οπότε η $Q_{\mathrm{TD}}$
μεταβάλλεται πριονωτά μεταξύ 0,2 και 2,8 Mvar. Η μεγαλύτερη απόκλιση εμφανίζεται στη βραδινή
αιχμή, κατά την οποία το δίκτυο απορροφά έως 3,9 Mvar, ενώ ο ΔΣΜΗΕ ζητά έγχυση 2 Mvar. Η
συντονισμένη ρύθμιση (γ) ακολουθεί το αίτημα κατά τη διάρκεια της ημέρας, επειδή η άεργη ισχύς
των σταθμών ρυθμίζεται συνεχώς και καλύπτει το βήμα των βαθμίδων των πυκνωτών, π.χ. στις 09:30 ο
διαχειριστής του ΔΔΗΕ συνδέει μία βαθμίδα και οι σταθμοί απορροφούν 1,9 Mvar, ώστε η απορρόφηση
στο σημείο σύνδεσης να είναι 1 Mvar, όσο ζητά ο ΔΣΜΗΕ, έναντι 2,75 Mvar στη (β). Όταν οι σταθμοί
δεν παράγουν, το μόνο μέσο είναι οι πυκνωτές, οπότε στις 03:00 η απορρόφηση είναι 0,25 Mvar
έναντι 3 Mvar του αιτήματος και στις 20:00 η έγχυση 0,55 έναντι 2 Mvar· η μέση απόκλιση της
ημέρας είναι 0,81 Mvar. Αν οι μετατροπείς μπορούν να λειτουργούν ως STATCOM και τη νύχτα, η
απόκλιση μηδενίζεται πρακτικά, με τις τάσεις της διανομής πάντοτε εντός ορίων. Το σχήμα που
ακολουθεί δείχνει επάνω, για κάθε περίπτωση, τα σημεία λειτουργίας ανά 15 λεπτά στο επίπεδο
$P_{\mathrm{TD}}$–$Q_{\mathrm{TD}}$, με τη ζώνη στην οποία ο ΔΣΜΗΕ απαγορεύει την εξαγωγή, και
κάτω την $Q_{\mathrm{TD}}$ κατά τη διάρκεια της ημέρας.

```{code-cell} python
:tags: [hide-input]
# --- σχήμα: σημεία λειτουργίας ανά περίπτωση στο επίπεδο P_TD–Q_TD και άεργη ισχύς ανά ώρα ---
MAVRO, KOKKINO, GKRI, ANOIXTO = "#1f2a33", "#8f2622", "#5b6b78", "#9aa7b2"
XROMATA = {"(α) χωρίς έλεγχο": ANOIXTO, "(β) τοπικός έλεγχος": GKRI,
           "(γ) συντονισμένη ρύθμιση": KOKKINO, "(γ) με Q τη νύχτα": MAVRO}
GRAMMES = {"(α) χωρίς έλεγχο": "-", "(β) τοπικός έλεγχος": "-",
           "(γ) συντονισμένη ρύθμιση": "-", "(γ) με Q τη νύχτα": "--"}
fig = plt.figure(figsize=(7.4, 6.6), layout="constrained")
gs = fig.add_gridspec(3, 2, height_ratios=[1, 1, 1.25])
ax_pq = [fig.add_subplot(gs[i, j]) for i in range(2) for j in range(2)]
ax_t = fig.add_subplot(gs[2, :])
T24 = np.r_[T, 24.0]                    # η ημέρα κλείνει στην τιμή των 00:00
for k, (onoma, apot) in enumerate(APOT.items()):
    P = np.array([a[1].real for a in apot]) * S_B / 1e6
    Q = np.array([a[1].imag for a in apot]) * S_B / 1e6
    xr, a = XROMATA[onoma], ax_pq[k]
    a.fill_between([0, 0.25 * P_MAX_EIS], -7, 0, color="#f7efee", lw=0)
    a.axvline(0.25 * P_MAX_EIS, color=KOKKINO, lw=0.8, ls=":")
    a.plot(np.r_[P, P[0]], np.r_[Q, Q[0]], color=xr, lw=0.9, alpha=0.45)
    a.plot(P, Q, "o", ms=4, color=xr, mec="white", mew=0.6)
    a.set_title(onoma, fontsize=10, loc="left")
    a.set_xlim(0, 24)
    a.set_ylim(-7, 5)
    a.set_xticks(range(0, 25, 4))
    a.set_yticks(range(-6, 5, 2))
    a.tick_params(labelsize=9, labelleft=(k % 2 == 0), labelbottom=(k >= 2))
    if k >= 2:
        a.set_xlabel(r"ενεργή ισχύς $P_{\mathrm{TD}}$ (MW)")
    if k % 2 == 0:
        a.set_ylabel(r"$Q_{\mathrm{TD}}$ (Mvar)")
    ax_t.plot(T24, np.r_[Q, Q[0]], GRAMMES[onoma], color=xr, lw=1.5, label=onoma)
ax_pq[0].text(0.4, -6.7, "όχι εξαγωγή κάτω\nαπό 25% (DCC)", fontsize=8, color=KOKKINO,
              va="bottom")
ax_t.step(T24, np.r_[Q_REF, Q_REF[0]], where="post", color=KOKKINO, lw=0.9, ls=":",
          label="αίτημα ΔΣΜΗΕ")
ax_t.set_xlim(0, 24)
ax_t.set_xticks(range(0, 25, 2))
ax_t.set_ylim(-6, 5)
ax_t.set_xlabel("ώρα")
ax_t.set_ylabel(r"άεργη ισχύς $Q_{\mathrm{TD}}$ (Mvar)")
ax_t.tick_params(labelsize=9)
ax_t.legend(fontsize=9, frameon=False, ncol=3, loc="lower center", bbox_to_anchor=(0.5, 1.0))
for a in ax_pq + [ax_t]:
    a.axhline(0, color=GKRI, lw=0.6)
    a.grid(alpha=0.3)
```

### Παραμετρική διερεύνηση με ολισθητές (άεργη ισχύς στο σημείο σύνδεσης)

Το κελί που ακολουθεί επαναλαμβάνει την ημερήσια προσομοίωση, ανά 30 λεπτά, για επιλεγόμενη
άεργη ισχύ των καλωδίων, τάση του ζυγού ΜΤ και ικανότητα άεργης ισχύος των μετατροπέων, με ή
χωρίς λειτουργία STATCOM τη νύχτα. Η αύξηση των καλωδίων, όπως σε μια αστική περιοχή με
υπογειοποίηση, αυξάνει την εξαγωγή της περίπτωσης (β) τη νύχτα, ενώ η τάση του ζυγού ΜΤ
μετατοπίζει την άεργη ισχύ των καλωδίων και των πυκνωτών, που μεταβάλλεται με το τετράγωνο της
τάσης.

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
MAVRO, KOKKINO, GKRI, ANOIXTO = "#1f2a33", "#8f2622", "#5b6b78", "#9aa7b2"


def diereynisi_aergis(q_kalod=2.4, v_mt=1.03, q_pv=0.44, q_nyxta=False):
    global Q_KALOD, V_MT, Q_PV
    arxikes = (Q_KALOD, V_MT, Q_PV)
    Q_KALOD, V_MT, Q_PV = q_kalod, v_mt, q_pv
    try:
        t_ = np.arange(0, 24, 0.5)
        apot = {"(β) τοπικός έλεγχος": [periptosi_b(t) for t in t_],
                "(γ) συντονισμένη ρύθμιση": [periptosi_g(t, q_nyxta) for t in t_]}
    finally:
        Q_KALOD, V_MT, Q_PV = arxikes
    q_ref = np.array([Q_aitima(t) for t in t_])
    fig, ax = plt.subplots(figsize=(7.4, 3.4))
    titlos = []
    for (onoma, a), xr in zip(apot.items(), (GKRI, KOKKINO)):
        P = np.array([x[1].real for x in a]) * S_B / 1e6
        Q = np.array([x[1].imag for x in a]) * S_B / 1e6
        V = max(np.abs(x[0][2:]).max() for x in a)
        exag = np.sum((P < 0.25 * P_MAX_EIS) & (Q < -0.01)) / 2
        ax.plot(np.r_[t_, 24.0], np.r_[Q, Q[0]], color=xr, lw=1.4, label=onoma)
        titlos.append(f"{onoma[:3]} εξαγωγή {exag:.1f} h, απόκλιση "
                      f"{np.abs(Q - q_ref).mean():.2f} Mvar, V_max {V:.3f}")
    ax.step(np.r_[t_, 24.0], np.r_[q_ref, q_ref[0]], where="post", color=KOKKINO, lw=0.8,
            ls=":", label="αίτημα ΔΣΜΗΕ")
    ax.axhline(0, color=GKRI, lw=0.7)
    ax.set_xlim(0, 24)
    ax.set_xticks(range(0, 25, 4))
    ax.set_xlabel("ώρα")
    ax.set_ylabel(r"άεργη ισχύς $Q_{\mathrm{TD}}$ (Mvar)")
    ax.set_title("\n".join(titlos), fontsize=8)
    y0, y1 = ax.get_ylim()
    ax.set_ylim(y0, y1 + 0.3 * (y1 - y0))   # χώρος για το υπόμνημα
    ax.legend(fontsize=8, frameon=False, ncol=3, loc="upper center")
    ax.grid(alpha=0.3)
    fig.tight_layout()
    plt.show()


if OLISTHITES:
    stil = {"description_width": "230px"}
    diataxi = widgets.Layout(width="560px")

    def olisthitis(timi, elax, megist, vima, perigrafi, morfi=".2f"):
        return widgets.FloatSlider(
            value=timi, min=elax, max=megist, step=vima,
            description=perigrafi, readout_format=morfi,
            continuous_update=False, style=stil, layout=diataxi)

    _ = widgets.interact(
        diereynisi_aergis,
        q_kalod=olisthitis(2.4, 0.0, 6.0, 0.2, "άεργη ισχύς καλωδίων (Mvar)", ".1f"),
        v_mt=olisthitis(1.03, 1.00, 1.05, 0.01, "τάση ζυγού ΜΤ (p.u.)"),
        q_pv=olisthitis(0.44, 0.0, 0.6, 0.02, "άεργη ισχύς μετατροπέων (ανά S_n)"),
        q_nyxta=widgets.Checkbox(value=False, description="STATCOM τη νύχτα",
                                 style=stil, layout=diataxi),
    )
else:
    diereynisi_aergis()
```

### Προτεινόμενες ασκήσεις (άεργη ισχύς στο σημείο σύνδεσης)

- **`Q_aitima`**: ο ΔΣΜΗΕ ζητά απορρόφηση 5 Mvar τη νύχτα. Μπορεί ο διαχειριστής του ΔΔΗΕ να την
  προσφέρει με λειτουργία STATCOM τη νύχτα, χωρίς παραβίαση των ορίων τάσης της γραμμής Α;
- **`periptosi_b`**: χαρακτηριστική cosφ(P) με $\cos\varphi$ = 0,95 επαγωγικό στην ονομαστική
  ισχύ αντί για Q(V). Πώς μεταβάλλεται η $Q_{\mathrm{TD}}$ το μεσημέρι;
- Πηνίο αντιστάθμισης: πηνίο 3 Mvar στον ζυγό ΜΤ, σε λειτουργία μεταξύ 00:00 και 06:00, ως
  εναλλακτική της λειτουργίας STATCOM τη νύχτα. Πόση άεργη ισχύς αποδίδει στην τάση του ζυγού
  και πώς συγκρίνεται με τη λύση των μετατροπέων;
- **`P_MAX_EIS`**: μέγιστη ικανότητα εισαγωγής 60 MW. Σε πόσες ώρες εφαρμόζεται τότε η απαίτηση
  μηδενικής εξαγωγής και πώς επηρεάζεται η περίπτωση (β);

## Περιοχή ευελιξίας δικτύου ΜΤ στο σημείο σύνδεσης

Το παράδειγμα εφαρμόζει την ενότητα [«Περιοχή ευελιξίας στο σημείο σύνδεσης»](#sec:flex-area)
στο δίκτυο 33 κόμβων του Κεφαλαίου 5 ([](#fig-diktyo-33-perioxi)). Στο δίκτυο προστίθενται
τέσσερις φωτοβολταϊκοί σταθμοί 1 MW στα άκρα των διακλαδώσεων, στους κόμβους 18, 22, 25 και 33,
με μετατροπείς 1,1 MVA και άεργη ισχύ έως 44% της ονομαστικής φαινόμενης ισχύος, όπως στην
κατηγορία Β του IEEE 1547, ένας σταθμός αποθήκευσης 0,8 MW με μετατροπέα 0,8 MVA στον κόμβο 30
και ευέλικτα φορτία στους κόμβους 24 και 25, τα οποία μπορούν να μειωθούν έως 40% με σταθερό
συντελεστή ισχύος. Το σημείο λειτουργίας είναι το μεσημέρι μιας ηλιόλουστης ημέρας, με φορτίο
60% της αιχμής και παραγωγή 80% της ονομαστικής, χωρίς άεργη ισχύ των μονάδων, και το ΣΑΤΥΦ
διατηρεί τον ζυγό ΜΤ στο 1,0 p.u. Τα όρια λειτουργίας είναι 0,95–1,05 p.u. για τις τάσεις, κατά
τον επιμερισμό της ενότητας [«Λειτουργικά όρια τάσης και επιμερισμός
τους»](#sec:v-limits-split), και 4,5 MVA για την αναχώρηση της γραμμής από τον υποσταθμό. Η
γραμμή τροφοδοτείται από δικό της μετασχηματιστή ΥΤ/ΜΤ, του οποίου οι απώλειες αγνοούνται, οπότε
η ισχύς στο σημείο σύνδεσης ταυτίζεται με την ισχύ που απορροφά η γραμμή από τον ζυγό ΜΤ. Το
πρώτο κελί ορίζει το δίκτυο και τη ροή ισχύος, όπως στο Κεφάλαιο 5, και τους πίνακες των κοινών
διαδρομών της [](#eq:lindistflow-closed).

:::{figure} figures/ex-flex-33.svg
:label: fig-diktyo-33-perioxi
:width: 100%

Το δίκτυο 33 κόμβων με τους ευέλικτους πόρους του παραδείγματος.
:::

```{code-cell} python
import numpy as np
import matplotlib.pyplot as plt
from scipy.optimize import linprog

# --- δίκτυο 33 κόμβων: (από, προς, R Ω, X Ω, P kW, Q kvar) ---
# τα P και Q είναι το φορτίο του κόμβου «προς»
BW33 = [
    (1, 2, 0.0922, 0.0470, 100, 60), (2, 3, 0.4930, 0.2511, 90, 40),
    (3, 4, 0.3660, 0.1864, 120, 80), (4, 5, 0.3811, 0.1941, 60, 30),
    (5, 6, 0.8190, 0.7070, 60, 20), (6, 7, 0.1872, 0.6188, 200, 100),
    (7, 8, 0.7114, 0.2351, 200, 100), (8, 9, 1.0300, 0.7400, 60, 20),
    (9, 10, 1.0440, 0.7400, 60, 20), (10, 11, 0.1966, 0.0650, 45, 30),
    (11, 12, 0.3744, 0.1238, 60, 35), (12, 13, 1.4680, 1.1550, 60, 35),
    (13, 14, 0.5416, 0.7129, 120, 80), (14, 15, 0.5910, 0.5260, 60, 10),
    (15, 16, 0.7463, 0.5450, 60, 20), (16, 17, 1.2890, 1.7210, 60, 20),
    (17, 18, 0.7320, 0.5740, 90, 40), (2, 19, 0.1640, 0.1565, 90, 40),
    (19, 20, 1.5042, 1.3554, 90, 40), (20, 21, 0.4095, 0.4784, 90, 40),
    (21, 22, 0.7089, 0.9373, 90, 40), (3, 23, 0.4512, 0.3083, 90, 50),
    (23, 24, 0.8980, 0.7091, 420, 200), (24, 25, 0.8960, 0.7011, 420, 200),
    (6, 26, 0.2030, 0.1034, 60, 25), (26, 27, 0.2842, 0.1447, 60, 25),
    (27, 28, 1.0590, 0.9337, 60, 20), (28, 29, 0.8042, 0.7006, 120, 70),
    (29, 30, 0.5075, 0.2585, 200, 600), (30, 31, 0.9744, 0.9630, 150, 70),
    (31, 32, 0.3105, 0.3619, 210, 100), (32, 33, 0.3410, 0.5302, 60, 40),
]
U_B, S_B = 12.66e3, 100e6
Z_B = U_B ** 2 / S_B
N = 33
GONEAS = {t - 1: f - 1 for f, t, *_ in BW33}  # δείκτες κόμβων από το 0
Z = {t - 1: complex(r, x) / Z_B for f, t, r, x, *_ in BW33}
S_FORTIO = np.zeros(N, dtype=complex)          # φορτία αιχμής (p.u.)
for f, t, r, x, p, q in BW33:
    S_FORTIO[t - 1] = complex(p, q) * 1e3 / S_B


def vathos(n):
    d = 0
    while n != 0:
        n, d = GONEAS[n], d + 1
    return d


def diadromi(n):
    p = set()
    while n != 0:
        p.add(n)
        n = GONEAS[n]
    return p


PROS_TA_PISO = sorted(range(1, N), key=lambda n: -vathos(n))
PROS_TA_EMPROS = PROS_TA_PISO[::-1]
DIADROMES = {n: diadromi(n) for n in range(N)}
# αντίσταση και αντίδραση των κοινών διαδρομών R_nm, X_nm (p.u.)
R_K = np.array([[sum(Z[i].real for i in DIADROMES[n] & DIADROMES[m])
                 for m in range(N)] for n in range(N)])
X_K = np.array([[sum(Z[i].imag for i in DIADROMES[n] & DIADROMES[m])
                 for m in range(N)] for n in range(N)])


def sarosi(s_inj, v0=1.0, tol=1e-10):
    """Ροή ισχύος με σάρωση προς τα πίσω και προς τα εμπρός.

    s_inj: καθαρές εγχύσεις ανά κόμβο (p.u.)· v0: τάση του κόμβου 1. Το S[0]
    είναι η ισχύς που απορροφά το δίκτυο από τον ζυγό ΜΤ και το S[n] η ροή
    του κλάδου που τροφοδοτεί τον κόμβο n.
    """
    V = np.full(N, v0, dtype=complex)
    for _ in range(100):
        S = np.zeros(N, dtype=complex)
        for n in PROS_TA_PISO:
            S[n] -= s_inj[n]
            S[GONEAS[n]] += S[n] + Z[n] * abs(S[n] / V[n]) ** 2
        V_neo = V.copy()
        for n in PROS_TA_EMPROS:
            V_neo[n] = V_neo[GONEAS[n]] - Z[n] * np.conj(S[n] / V[n])
        if np.max(np.abs(V_neo - V)) < tol:
            return V_neo, S
        V = V_neo
    raise RuntimeError("η σάρωση δεν συγκλίνει")
```

Το επόμενο κελί ορίζει τις μονάδες και υπολογίζει την περιοχή. Οι μεταβλητές του γραμμικού
προβλήματος βελτιστοποίησης είναι η ενεργή και η άεργη ισχύς των φωτοβολταϊκών σταθμών και του
σταθμού αποθήκευσης και το ποσοστό μείωσης των ευέλικτων φορτίων. Η ικανότητα κάθε μετατροπέα
και το όριο της αναχώρησης προσεγγίζονται με την [](#eq:flex-polygon) για $K = 16$, και για κάθε
κατεύθυνση $\theta$ επιλύεται η [](#eq:flex-support) με $\alpha = \cos\theta$,
$\beta = \sin\theta$ και τη γραμμικοποίηση της [](#eq:flex-lin).

```{code-cell} python
# --- ΔΕΠ (κόμβοι με την αρίθμηση 1…33 του δικτύου) ---
PV = {18: 1.0, 22: 1.0, 25: 1.0, 33: 1.0}      # MW
S_PV = 1.1                                    # MVA ανά MW
Q_PV = 0.44                                   # |Q| ≤ 0,44 S_n (κατηγορία Β)
BAT = {30: 0.8}                               # MW και MVA
EF = {24: 0.4, 25: 0.4}                       # μέγιστη μείωση φορτίου (κλάσμα)
S_KEFALI = 4.5                                # MVA, όριο της αναχώρησης
K_POL = 16
GONIES = 2 * np.pi * (np.arange(K_POL) + 0.5) / K_POL


def egxyseis(f_fortiou, f_pv):
    """Εγχύσεις (p.u.) του σημείου λειτουργίας: φορτία και παραγωγή χωρίς Q."""
    s = -f_fortiou * S_FORTIO.copy()
    for k, P in PV.items():
        s[k - 1] += f_pv * P * 1e6 / S_B
    return s


def perioxi(f_fortiou=0.6, f_pv=0.8, v0=1.0, v_min=0.95, v_max=1.05,
            me_apothikeysi=True, n_kat=72):
    """Όριο της περιοχής ευελιξίας (P_TD, Q_TD) με γραμμικό προγραμματισμό.

    Οι τάσεις γραμμικοποιούνται γύρω από το σημείο λειτουργίας με τους
    συντελεστές ευαισθησίας R_nm/V_n και X_nm/V_n. Επιστρέφει λεξικό με τα
    σημεία του ορίου και τα στοιχεία της γραμμικοποίησης.
    """
    meta = [("pv_p", k) for k in PV] + [("pv_q", k) for k in PV]
    if me_apothikeysi:
        meta += [("ap_p", k) for k in BAT] + [("ap_q", k) for k in BAT]
    meta += [("ef", k) for k in EF]
    nv = len(meta)
    s_v = egxyseis(f_fortiou, f_pv)
    V, S = sarosi(s_v, v0)
    Vm = np.abs(V)
    Ap, Aq = np.zeros((N, nv)), np.zeros((N, nv))
    x0, kato, ano = np.zeros(nv), np.zeros(nv), np.zeros(nv)
    for j, (eidos, k) in enumerate(meta):
        n = k - 1
        if eidos == "pv_p":
            Ap[n, j] = 1.0
            x0[j] = ano[j] = f_pv * PV[k] * 1e6 / S_B
        elif eidos == "pv_q":       # χωρίς παραγωγή, χωρίς άεργη ισχύ
            Aq[n, j] = 1.0
            ano[j] = Q_PV * S_PV * PV[k] * 1e6 / S_B if f_pv > 0 else 0.0
            kato[j] = -ano[j]
        elif eidos in ("ap_p", "ap_q"):
            (Ap if eidos == "ap_p" else Aq)[n, j] = 1.0
            ano[j] = BAT[k] * 1e6 / S_B
            kato[j] = -ano[j]
        else:                       # μείωση του φορτίου κατά d με σταθερό cos φ
            Ap[n, j] = f_fortiou * S_FORTIO[n].real
            Aq[n, j] = f_fortiou * S_FORTIO[n].imag
            ano[j] = EF[k]
    jx = {m: j for j, m in enumerate(meta)}
    # τάσεις: V_n ≈ V_n0 + Σ (R_nm ΔP_m + X_nm ΔQ_m) / V_n0
    G = (R_K @ Ap + X_K @ Aq) / Vm[:, None]
    A_ub, b_ub = [], []
    for n in range(1, N):
        A_ub += [G[n], -G[n]]
        b_ub += [v_max - Vm[n] + G[n] @ x0, Vm[n] - v_min - G[n] @ x0]

    def kyklos(jp, jq, Sn):         # εγγεγραμμένο πολύγωνο του κύκλου S_n
        for a in GONIES:
            grammi = np.zeros(nv)
            grammi[jp], grammi[jq] = np.cos(a), np.sin(a)
            A_ub.append(grammi)
            b_ub.append(Sn * np.cos(np.pi / K_POL))

    for k, P in PV.items():
        kyklos(jx[("pv_p", k)], jx[("pv_q", k)], S_PV * P * 1e6 / S_B)
    if me_apothikeysi:
        for k, P in BAT.items():
            kyklos(jx[("ap_p", k)], jx[("ap_q", k)], P * 1e6 / S_B)
    # P_TD, Q_TD και ροή της αναχώρησης: μεταβάλλονται κατά -Σ ΔP, -Σ ΔQ
    cP, cQ = -Ap.sum(axis=0), -Aq.sum(axis=0)
    for a in GONIES:
        A_ub.append(np.cos(a) * cP + np.sin(a) * cQ)
        b_ub.append(S_KEFALI * 1e6 / S_B * np.cos(np.pi / K_POL)
                    - np.cos(a) * (S[1].real - cP @ x0)
                    - np.sin(a) * (S[1].imag - cQ @ x0))
    A_ub, b_ub = np.array(A_ub), np.array(b_ub)
    oria = list(zip(kato, ano))
    simeia = []
    for th in np.linspace(0, 2 * np.pi, n_kat, endpoint=False):
        lysi = linprog(-(np.cos(th) * cP + np.sin(th) * cQ), A_ub=A_ub,
                       b_ub=b_ub, bounds=oria, method="highs")
        if lysi.status != 0:
            return None
        dx = lysi.x - x0
        simeia.append((S[0].real + cP @ dx, S[0].imag + cQ @ dx, lysi.x))
    return dict(simeia=simeia, meta=meta, Ap=Ap, Aq=Aq, x0=x0, kato=kato,
                ano=ano, s_v=s_v, V=V, S=S, v0=v0, v_min=v_min, v_max=v_max,
                A_ub=A_ub, b_ub=b_ub, cP=cP, cQ=cQ)


def evros_Q(r, P):
    """Ελάχιστη και μέγιστη Q_TD (Mvar) για δεδομένη ενεργή ισχύ P (MW)."""
    b_eq = [P * 1e6 / S_B - r["S"][0].real + r["cP"] @ r["x0"]]
    Q = []
    for prosimo in (1, -1):
        lysi = linprog(prosimo * r["cQ"], A_ub=r["A_ub"], b_ub=r["b_ub"],
                       A_eq=[r["cP"]], b_eq=b_eq,
                       bounds=list(zip(r["kato"], r["ano"])), method="highs")
        Q.append((r["S"][0].imag + r["cQ"] @ (lysi.x - r["x0"])) * S_B / 1e6)
    return Q


def akrivis(r, x):
    """Ακριβής ροή ισχύος για τις ρυθμίσεις x των μονάδων."""
    dx = x - r["x0"]
    s = r["s_v"] + r["Ap"] @ dx + 1j * (r["Aq"] @ dx)
    return sarosi(s, r["v0"])


def deigmata(r, plithos=1500, sporos=1):
    """Τυχαίες ρυθμίσεις των μονάδων εντός των ικανοτήτων τους και έλεγχος
    των ορίων με την ακριβή ροή ισχύος."""
    rng = np.random.default_rng(sporos)
    meta = r["meta"]
    apot = []
    for _ in range(plithos):
        x = rng.uniform(r["kato"], r["ano"])
        for j, (eidos, k) in enumerate(meta):      # περιορισμός του κύκλου S_n
            if eidos in ("pv_q", "ap_q"):
                jp = meta.index(("pv_p" if eidos == "pv_q" else "ap_p", k))
                Sn = (S_PV * PV[k] if eidos == "pv_q" else BAT[k]) * 1e6 / S_B
                q_max = np.sqrt(max(Sn ** 2 - x[jp] ** 2, 0.0))
                x[j] = np.clip(x[j], -q_max, q_max)
        V, S = akrivis(r, x)
        Vm = np.abs(V[1:])
        entos = (Vm.min() >= r["v_min"] and Vm.max() <= r["v_max"]
                 and abs(S[1]) * S_B / 1e6 <= S_KEFALI)
        apot.append((S[0].real * S_B / 1e6, S[0].imag * S_B / 1e6, entos))
    return np.array(apot)


mesimeri = perioxi()
P_o = np.array([s[0] for s in mesimeri["simeia"]]) * S_B / 1e6
Q_o = np.array([s[1] for s in mesimeri["simeia"]]) * S_B / 1e6
P_TD, Q_TD = mesimeri["S"][0].real * S_B / 1e6, mesimeri["S"][0].imag * S_B / 1e6
print(f"σημείο λειτουργίας: P = {P_TD:.2f} MW, Q = {Q_TD:.2f} Mvar, τάσεις "
      f"{np.abs(mesimeri['V']).min():.3f}–{np.abs(mesimeri['V']).max():.3f} p.u.")
print(f"περιοχή: P από {P_o.min():.2f} έως {P_o.max():.2f} MW, "
      f"Q από {Q_o.min():.2f} έως {Q_o.max():.2f} Mvar")
Q_kato, Q_ano = evros_Q(mesimeri, P_TD)
print(f"στο P = {P_TD:.2f} MW: Q από {Q_kato:.2f} έως {Q_ano:.2f} Mvar")
# επαλήθευση των σημείων του ορίου με την ακριβή ροή ισχύος
elegxos = []
for P, Q, x in mesimeri["simeia"]:
    V, S = akrivis(mesimeri, x)
    elegxos.append((np.abs(V[1:]).min(), np.abs(V[1:]).max(),
                    abs(S[0].real - P) * S_B / 1e6, abs(S[0].imag - Q) * S_B / 1e6))
elegxos = np.array(elegxos)
print(f"ακριβής ροή ισχύος στο όριο: τάσεις {elegxos[:, 0].min():.3f}–"
      f"{elegxos[:, 1].max():.3f} p.u., σφάλμα P έως {elegxos[:, 2].max():.2f} MW "
      f"και Q έως {elegxos[:, 3].max():.2f} Mvar")
dm = deigmata(mesimeri)
print(f"δειγματοληψία: {dm[:, 2].mean():.0%} των δειγμάτων εντός ορίων, "
      f"P από {dm[dm[:, 2] > 0, 0].min():.2f} έως {dm[dm[:, 2] > 0, 0].max():.2f} MW")
```

Το μεσημέρι το δίκτυο εξάγει 0,91 MW προς το σύστημα μεταφοράς και απορροφά 1,43 Mvar, με τάσεις
0,994–1,019 p.u. Η περιοχή ευελιξίας εκτείνεται από −1,92 έως 3,06 MW και από −1,40 έως 4,16
Mvar. Η εξαγωγή ενεργής ισχύος μπορεί να αυξηθεί κατά 1 MW, με εκφόρτιση του σταθμού αποθήκευσης
και μείωση των φορτίων, ή να μετατραπεί σε εισαγωγή έως 3 MW, με περικοπή της παραγωγής και
φόρτιση του σταθμού. Στην ενεργή ισχύ του σημείου λειτουργίας η άεργη ισχύς μπορεί να κυμανθεί
από έγχυση 1,40 έως απορρόφηση 4,16 Mvar, δηλαδή το δίκτυο μπορεί να προσφέρει στον ΔΣΜΗΕ
περίπου ±2,8 Mvar γύρω από το σημείο λειτουργίας χωρίς μεταβολή της ενεργής ισχύος. Η επαλήθευση
με την ακριβή ροή ισχύος δίνει τάσεις 0,945–1,050 p.u. στα σημεία του ορίου και σφάλμα της
ισχύος στο σημείο σύνδεσης έως 0,21 MW, δηλαδή η γραμμικοποίηση υποεκτιμά την πτώση τάσης στα
σημεία μεγάλης εισαγωγής. Η τυχαία δειγματοληψία, με 1500 ροές ισχύος, καλύπτει μόνο το
εσωτερικό της περιοχής, από −1,44 έως 2,21 MW.

```{code-cell} python
:tags: [hide-input]
# --- σχήμα: περιοχή ευελιξίας το μεσημέρι και το βράδυ ---
MAVRO, KOKKINO, GKRI, ANOIXTO = "#1f2a33", "#8f2622", "#5b6b78", "#9aa7b2"
vradi = perioxi(f_fortiou=0.8, f_pv=0.0, v0=1.03)
fig, ax = plt.subplots(1, 2, figsize=(7.4, 3.4), sharey=True)
entos = dm[:, 2] > 0.5
ax[0].plot(dm[~entos, 0], dm[~entos, 1], ".", color="#dfe6ed", ms=2.5,
           label="δείγματα εκτός ορίων")
ax[0].plot(dm[entos, 0], dm[entos, 1], ".", color=ANOIXTO, ms=2.5,
           label="δείγματα εντός ορίων")
ax[0].fill(P_o, Q_o, fill=False, ec=KOKKINO, lw=1.6, label="γραμμικός προγραμματισμός")
ax[0].plot(P_TD, Q_TD, "o", color=MAVRO, ms=5, label="σημείο λειτουργίας")
ax[0].set_title("μεσημέρι", fontsize=9)
ax[0].set_ylim(-2.2, 7.2)            # χώρος για το υπόμνημα
for r, xr, et in ((mesimeri, KOKKINO, "μεσημέρι"), (vradi, MAVRO, "βράδυ")):
    P = np.array([s[0] for s in r["simeia"]]) * S_B / 1e6
    Q = np.array([s[1] for s in r["simeia"]]) * S_B / 1e6
    ax[1].fill(P, Q, fill=False, ec=xr, lw=1.6, label=et)
    ax[1].plot(r["S"][0].real * S_B / 1e6, r["S"][0].imag * S_B / 1e6, "o",
               color=xr, ms=5)
ax[1].set_title("δύο σημεία λειτουργίας", fontsize=9)
for a in ax:
    a.axhline(0, color=GKRI, lw=0.7)
    a.axvline(0, color=GKRI, lw=0.7)
    a.set_xlabel(r"ενεργή ισχύς $P_{\mathrm{TD}}$ (MW)")
    a.grid(alpha=0.3)
ax[0].set_ylabel(r"άεργη ισχύς $Q_{\mathrm{TD}}$ (Mvar)")
ax[0].legend(fontsize=7, frameon=False, loc="upper left", ncol=2)
ax[1].legend(fontsize=8, frameon=False, loc="upper left", ncol=2)
fig.tight_layout()
```

Το σχήμα δείχνει αριστερά την περιοχή του μεσημεριού μαζί με τα δείγματα και δεξιά τη
σύγκρισή της με την περιοχή του βραδιού, με φορτίο 80% της αιχμής, χωρίς φωτοβολταϊκή
παραγωγή και με τον ζυγό ΜΤ στο 1,03 p.u. Το εμβαδόν της περιοχής μειώνεται από 24,4 σε
2,1 MW·Mvar. Χωρίς παραγωγή δεν υπάρχει ενεργή ισχύς για περικοπή και οι φωτοβολταϊκοί
σταθμοί δεν διαθέτουν άεργη ισχύ, οπότε η ευελιξία περιορίζεται στον σταθμό αποθήκευσης και
στα ευέλικτα φορτία, από 2,02 έως 3,82 MW και από 0,99 έως 2,71 Mvar. Η περιοχή ευελιξίας
μεταβάλλεται επομένως με το σημείο λειτουργίας και ανανεώνεται με τις προβλέψεις φορτίου και
παραγωγής, όπως οι συντελεστές ευαισθησίας του Κεφαλαίου 5.

### Παραμετρική διερεύνηση με ολισθητές (περιοχή ευελιξίας)

Το κελί που ακολουθεί σχεδιάζει την περιοχή για επιλεγόμενο φορτίο, φωτοβολταϊκή
παραγωγή, τάση του ζυγού ΜΤ και ανώτατο όριο τάσης, με ή χωρίς τον σταθμό αποθήκευσης, μαζί
με 500 τυχαία δείγματα. Η αύξηση της παραγωγής μετατοπίζει την περιοχή προς την εξαγωγή και
τη διευρύνει, ενώ το αυστηρότερο όριο τάσης αποκόπτει πρώτα τις γωνίες της μεγάλης εξαγωγής
ενεργής και άεργης ισχύος.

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
MAVRO, KOKKINO, GKRI, ANOIXTO = "#1f2a33", "#8f2622", "#5b6b78", "#9aa7b2"


def diereynisi_perioxis(f_fortiou=0.6, f_pv=0.8, v0=1.0, v_max=1.05,
                        me_apothikeysi=True):
    r = perioxi(f_fortiou, f_pv, v0, v_max=v_max, me_apothikeysi=me_apothikeysi)
    fig, ax = plt.subplots(figsize=(7.4, 3.6))
    if r is None:
        ax.text(0.5, 0.5, "χωρίς εφικτό σημείο: το δίκτυο παραβιάζει τα όρια",
                ha="center", va="center", transform=ax.transAxes)
    else:
        d = deigmata(r, plithos=500)
        e = d[:, 2] > 0.5
        ax.plot(d[~e, 0], d[~e, 1], ".", color="#dfe6ed", ms=2.5)
        ax.plot(d[e, 0], d[e, 1], ".", color=ANOIXTO, ms=2.5)
        P = np.array([s[0] for s in r["simeia"]]) * S_B / 1e6
        Q = np.array([s[1] for s in r["simeia"]]) * S_B / 1e6
        ax.fill(P, Q, fill=False, ec=KOKKINO, lw=1.6)
        ax.plot(r["S"][0].real * S_B / 1e6, r["S"][0].imag * S_B / 1e6, "o",
                color=MAVRO, ms=5)
        emv = 0.5 * abs(P @ np.roll(Q, 1) - Q @ np.roll(P, 1))
        ax.set_title(f"P {P.min():.2f} έως {P.max():.2f} MW, Q {Q.min():.2f} έως "
                     f"{Q.max():.2f} Mvar, εμβαδόν {emv:.1f} MW·Mvar", fontsize=9)
    ax.axhline(0, color=GKRI, lw=0.7)
    ax.axvline(0, color=GKRI, lw=0.7)
    ax.set_xlabel(r"ενεργή ισχύς $P_{\mathrm{TD}}$ (MW)")
    ax.set_ylabel(r"άεργη ισχύς $Q_{\mathrm{TD}}$ (Mvar)")
    ax.grid(alpha=0.3)
    fig.tight_layout()
    plt.show()


if OLISTHITES:
    stil = {"description_width": "230px"}
    diataxi = widgets.Layout(width="560px")

    def olisthitis(timi, elax, megist, vima, perigrafi, morfi=".2f"):
        return widgets.FloatSlider(
            value=timi, min=elax, max=megist, step=vima,
            description=perigrafi, readout_format=morfi,
            continuous_update=False, style=stil, layout=diataxi)

    _ = widgets.interact(
        diereynisi_perioxis,
        f_fortiou=olisthitis(0.6, 0.3, 1.0, 0.05, "φορτίο (ποσοστό αιχμής)"),
        f_pv=olisthitis(0.8, 0.0, 1.0, 0.05, "παραγωγή (ποσοστό ονομαστικής)"),
        v0=olisthitis(1.0, 0.97, 1.05, 0.01, "τάση ζυγού ΜΤ (p.u.)"),
        v_max=olisthitis(1.05, 1.02, 1.10, 0.01, "ανώτατο όριο τάσης (p.u.)"),
        me_apothikeysi=widgets.Checkbox(value=True, description="σταθμός αποθήκευσης",
                                        style=stil, layout=diataxi),
    )
else:
    diereynisi_perioxis()
```

### Προτεινόμενες ασκήσεις (περιοχή ευελιξίας)

- **`Q_PV`**: άεργη ισχύς έως 0,60 της ονομαστικής φαινόμενης ισχύος αντί για 0,44. Πόσο
  διευρύνεται η περιοχή κατά τον άξονα της άεργης ισχύος και ποιοι περιορισμοί δεσμεύουν τώρα;
- **`BAT`**: δεύτερος σταθμός αποθήκευσης 0,8 MW στον κόμβο 18. Πώς μεταβάλλεται η περιοχή και
  γιατί η θέση του σταθμού έχει σημασία για τις τάσεις;
- **`perioxi`**: επανάληψη της γραμμικοποίησης γύρω από το σημείο του ορίου που βρίσκει κάθε
γραμμικό πρόβλημα βελτιστοποίησης, έως ότου η ακριβής ροή ισχύος τηρεί τα όρια τάσης. Πόσο
μικραίνει η περιοχή;
- Χρονική σύζευξη: σταθμός αποθήκευσης με ενέργεια 1,6 MWh, δηλαδή δύο ωρών στην ονομαστική
  ισχύ. Για πόση διάρκεια μπορεί να διατηρηθεί η ακραία εξαγωγή της περιοχής;

## Στατική και δυναμική προεπιλογή δικτύου

Το παράδειγμα εφαρμόζει την υποενότητα [«Στατική και δυναμική προεπιλογή
δικτύου»](#sec:prequal-dynamic) στο δίκτυο 33 κόμβων του προηγούμενου παραδείγματος
([](#fig-diktyo-33-prosfores)), με τους ίδιους φωτοβολταϊκούς σταθμούς, χωρίς άεργη ισχύ, για
μια ηλιόλουστη ημέρα με φορτίο από 45% της αιχμής τη νύχτα έως 85% στις 20:30. Το ΣΑΤΥΦ διατηρεί
τον ζυγό ΜΤ στο 1,02 p.u. και τον ανυψώνει έως 1,04 p.u. στη βραδινή αιχμή. Τρεις πάροχοι
υποβάλλουν προσφορές ενέργειας εξισορρόπησης: ένας σταθμός αποθήκευσης 1 MW στον κόμβο 18, με
ανοδική προσφορά, δηλαδή εκφόρτιση, και καθοδική, δηλαδή φόρτιση, ένας σταθμός φόρτισης
ηλεκτρικών οχημάτων στον κόμβο 33, με καθοδική προσφορά 1 MW, δηλαδή αύξηση της φόρτισης, και ο
φωτοβολταϊκός σταθμός του κόμβου 25, με καθοδική προσφορά, δηλαδή περικοπή της παραγωγής. Για
κάθε ώρα ο διαχειριστής του ΔΔΗΕ υπολογίζει από την πρόβλεψη του σημείου λειτουργίας τη μέγιστη
ενεργοποίηση κάθε προσφοράς που δεν παραβιάζει τα όρια 0,95–1,05 p.u. των τάσεων και το όριο της
αναχώρησης, με τους συντελεστές ευαισθησίας της [](#eq:prequal-limit). Η στατική προεπιλογή
ορίζει ένα όριο για όλη την ημέρα, το μικρότερο από τα ωριαία όρια του δικτύου, ενώ η δυναμική
εφαρμόζει το όριο κάθε ώρας.

:::{figure} figures/ex-prequal-33.svg
:label: fig-diktyo-33-prosfores
:width: 100%

Το δίκτυο 33 κόμβων με τις προσφορές ευελιξίας του παραδείγματος.
:::

```{code-cell} python
WRES = np.arange(24) + 0.5


def profil_imeras(t):
    """Συντελεστές φορτίου και διαθέσιμης φωτοβολταϊκής παραγωγής την ώρα t."""
    f_l = (0.45 + 0.20 * np.exp(-((t - 13) / 3.5) ** 2)
           + 0.40 * np.exp(-((t - 20.5) / 2.5) ** 2))
    f_pv = np.where(np.abs(t - 13) < 6.5,
                    np.cos((t - 13) / 6.5 * np.pi / 2), 0.0) ** 1.5
    return f_l, f_pv


def v0_satyf(t, anypsosi=0.02):
    """Τάση του ζυγού ΜΤ: το ΣΑΤΥΦ την ανυψώνει στη βραδινή αιχμή."""
    return 1.02 + anypsosi * np.exp(-((t - 20.5) / 2.5) ** 2)


# προσφορές: (όνομα, κόμβος, κατεύθυνση +1 ανοδική / -1 καθοδική,
# μέγεθος σε MW ή None για την περικοπή της διαθέσιμης παραγωγής)
PROSFORES_PE = [("ΣΑ18↑", 18, +1, 1.0), ("ΣΑ18↓", 18, -1, 1.0),
                ("ΗΟ33↓", 33, -1, 1.0), ("ΦΒ25↓", 25, -1, None)]


def orio_diktyou(kombos, kat, V, S, v_min=0.95, v_max=1.05):
    """Μέγιστη ενεργοποίηση (MW) χωρίς παραβίαση των ορίων, με τις τάσεις
    γραμμικοποιημένες γύρω από το σημείο λειτουργίας."""
    n = kombos - 1
    Vm = np.abs(V[1:])
    s = kat * R_K[1:, n] / Vm * 1e6 / S_B           # ΔV (p.u.) ανά MW
    a = np.inf
    if np.any(s > 0):
        a = min(a, np.min((v_max - Vm[s > 0]) / s[s > 0]))
    if np.any(s < 0):
        a = min(a, np.min((Vm[s < 0] - v_min) / -s[s < 0]))
    # αναχώρηση: |S_1 - kat·a| ≤ S_KEFALI, όπου S_1 η ροή της (MW, Mvar)
    S1 = S[1] * S_B / 1e6
    b = -2 * kat * S1.real
    c = abs(S1) ** 2 - S_KEFALI ** 2
    a = min(a, (-b + np.sqrt(max(b ** 2 - 4 * c, 0.0))) / 2)
    return max(a, 0.0)


def proepilogi(v_min=0.95, v_max=1.05, anypsosi=0.02, f_pv_max=1.0):
    """Ωριαία όρια του δικτύου και όρια της στατικής και της δυναμικής
    προεπιλογής (MW) για τις προσφορές της ημέρας."""
    orio = np.zeros((len(PROSFORES_PE), 24))
    megethos = np.zeros_like(orio)
    taseis = np.zeros((24, 2))
    for h, t in enumerate(WRES):
        f_l, f_pv = profil_imeras(t)
        f_pv = f_pv_max * f_pv
        V, S = sarosi(egxyseis(f_l, f_pv), v0_satyf(t, anypsosi))
        taseis[h] = np.abs(V).min(), np.abs(V).max()
        for i, (onoma, k, kat, m) in enumerate(PROSFORES_PE):
            megethos[i, h] = f_pv * PV[k] if m is None else m
            orio[i, h] = orio_diktyou(k, kat, V, S, v_min, v_max)
    dynamiki = np.minimum(orio, megethos)
    statiki = np.zeros_like(orio)
    for i in range(len(PROSFORES_PE)):
        yparxei = megethos[i] > 1e-6
        if yparxei.any():
            statiki[i] = np.minimum(orio[i, yparxei].min(), megethos[i])
    return dict(orio=orio, megethos=megethos, dynamiki=dynamiki,
                statiki=statiki, taseis=taseis)


def fanos(r):
    """Φωτεινός σηματοδότης ανά προσφορά και ώρα: 0 μη διαθέσιμη προσφορά,
    1 πράσινο (πλήρης ενεργοποίηση), 2 πορτοκαλί (περιορισμένη), 3 κόκκινο."""
    yparxei = r["megethos"] > 1e-6
    k = np.zeros(r["megethos"].shape, dtype=int)
    k[yparxei] = 2
    k[yparxei & (r["dynamiki"] > 0.999 * r["megethos"])] = 1
    k[yparxei & (r["dynamiki"] < 0.01)] = 3
    return k


ANO = [i for i, p in enumerate(PROSFORES_PE) if p[2] > 0]
KATO = [i for i, p in enumerate(PROSFORES_PE) if p[2] < 0]
r_pe = proepilogi()
f_pe = fanos(r_pe)
print(f"τάσεις της ημέρας χωρίς ενεργοποιήσεις: {r_pe['taseis'][:, 0].min():.3f}–"
      f"{r_pe['taseis'][:, 1].max():.3f} p.u.")
print(f"{'προσφορά':10s}{'στατικό όριο':>14s}{'ενέργεια (MWh)':>32s}"
      f"{'ώρες':>16s}")
print(f"{'':10s}{'(MW)':>14s}{'στατική':>11s}{'δυναμική':>10s}{'πλήρης':>9s}"
      f"{'πρ/πορ/κόκ':>16s}")
for i, (onoma, k, kat, m) in enumerate(PROSFORES_PE):
    print(f"{onoma:10s}{r_pe['statiki'][i].max():14.2f}"
          f"{r_pe['statiki'][i].sum():11.1f}{r_pe['dynamiki'][i].sum():10.1f}"
          f"{r_pe['megethos'][i].sum():9.1f}{np.sum(f_pe[i] == 1):8d}/"
          f"{np.sum(f_pe[i] == 2):2d}/{np.sum(f_pe[i] == 3):2d}")
for et, idx in (("ανοδική", ANO), ("καθοδική", KATO)):
    print(f"{et} ενέργεια: στατική {r_pe['statiki'][idx].sum():.1f} MWh, "
          f"δυναμική {r_pe['dynamiki'][idx].sum():.1f} MWh")
```

Χωρίς ενεργοποιήσεις οι τάσεις της ημέρας κυμαίνονται από 0,970 έως 1,050 p.u. Το μεσημέρι
η φωτοβολταϊκή παραγωγή φέρνει τις τάσεις στο ανώτατο όριο, ενώ στη βραδινή αιχμή οι τάσεις
στο τέλος των γραμμών πέφτουν στο 0,97 p.u. παρά την ανύψωση του ζυγού ΜΤ. Η ανοδική προσφορά
του σταθμού αποθήκευσης αυξάνει τις τάσεις και περιορίζεται σε όλες τις ώρες από το ανώτατο
όριο τάσης: τη νύχτα επιτρέπονται 0,95 MW, από 12:00 έως 14:00 καμία ενεργοποίηση και μόνο
στη βραδινή αιχμή ολόκληρη η προσφορά. Επειδή το μικρότερο ωριαίο όριο είναι μηδέν, η στατική
προεπιλογή αποκλείει την προσφορά για όλη την ημέρα, ενώ η δυναμική διαθέτει 16,0 από τις
24 MWh της. Οι καθοδικές προσφορές του σταθμού αποθήκευσης και του σταθμού φόρτισης μειώνουν
τις τάσεις και περιορίζονται από το κατώτατο όριο, κυρίως στη βραδινή αιχμή. Η στατική
προεπιλογή τις περιορίζει στα όρια της ώρας 20:00–21:00, 0,28 και 0,54 MW, ενώ η δυναμική
τις διαθέτει πλήρως για 8 και 10 ώρες γύρω από το μεσημέρι, με 15,8 και 20,7 MWh αντί για
6,8 και 12,9 MWh. Η περικοπή της φωτοβολταϊκής παραγωγής δεν περιορίζεται, επειδή μειώνει τις
τάσεις τις ώρες που αυτές είναι υψηλές· το όριό της, από το κατώτατο όριο τάσης ή από το όριο
της αναχώρησης, υπερβαίνει πάντοτε τη διαθέσιμη παραγωγή. Συνολικά η δυναμική προεπιλογή
διαθέτει στον ΔΣΜΗΕ 16,0 MWh ανοδικής και 43,7 MWh καθοδικής ενέργειας, έναντι μηδενικής
ανοδικής και 26,9 MWh καθοδικής με τη στατική.

Τα όρια υπολογίζονται για κάθε προσφορά χωριστά, γύρω από το προβλεπόμενο σημείο λειτουργίας,
οπότε η ταυτόχρονη ενεργοποίηση των δύο καθοδικών προσφορών, οι οποίες μοιράζονται το ίδιο
περιθώριο τάσης, περιορίζεται από την [](#eq:prequal-joint). Το σχήμα που ακολουθεί δείχνει
επάνω την κατάσταση κάθε προσφοράς ανά ώρα με τα χρώματα του φωτεινού σηματοδότη, πράσινο όταν η
προσφορά ενεργοποιείται πλήρως, πορτοκαλί όταν περιορίζεται και κόκκινο όταν αποκλείεται, και
κάτω τη συνολική ανοδική και καθοδική ευελιξία που διατίθεται στον ΔΣΜΗΕ ανά ώρα με τις δύο
μεθόδους.

```{code-cell} python
:tags: [hide-input]
# --- σχήμα: φωτεινός σηματοδότης ανά προσφορά και ώρα, διαθέσιμη ευελιξία ---
from matplotlib.colors import ListedColormap
from matplotlib.patches import Patch

MAVRO, KOKKINO, GKRI, ANOIXTO = "#1f2a33", "#8f2622", "#5b6b78", "#9aa7b2"
PRASINO, PORTOKALI, KENO = "#6a8f5f", "#c9973a", "#eef2f6"


def sxedio_proepilogis(r):
    fig, ax = plt.subplots(2, 1, figsize=(7.4, 4.6), sharex=True,
                           gridspec_kw={"height_ratios": [1, 1.5]})
    ores = np.arange(25)
    ax[0].pcolormesh(ores, np.arange(len(PROSFORES_PE) + 1), fanos(r),
                     cmap=ListedColormap([KENO, PRASINO, PORTOKALI, KOKKINO]),
                     vmin=-0.5, vmax=3.5, edgecolors="white", linewidth=0.8)
    ax[0].set_yticks(np.arange(len(PROSFORES_PE)) + 0.5)
    ax[0].set_yticklabels([p[0] for p in PROSFORES_PE])
    ax[0].invert_yaxis()
    ax[0].tick_params(length=0)
    for s in ax[0].spines.values():
        s.set_visible(False)
    ax[0].legend(handles=[Patch(color=PRASINO, label="πλήρης"),
                          Patch(color=PORTOKALI, label="περιορισμένη"),
                          Patch(color=KOKKINO, label="αποκλεισμός"),
                          Patch(fc=KENO, ec=ANOIXTO, label="χωρίς προσφορά")],
                 ncol=4, fontsize=8, frameon=False, loc="lower center",
                 bbox_to_anchor=(0.5, 1.0))
    for idx, xr, et in ((ANO, KOKKINO, "ανοδική"), (KATO, MAVRO, "καθοδική")):
        for eidos, gr in (("dynamiki", "-"), ("statiki", "--")):
            y = r[eidos][idx].sum(axis=0)
            ax[1].step(ores, np.append(y, y[-1]), where="post", color=xr, ls=gr,
                       lw=1.5 if gr == "-" else 1.2,
                       label=f"{et}, {'δυναμική' if gr == '-' else 'στατική'}")
    ax[1].set_xlim(0, 24)
    ax[1].set_ylim(-0.1, 4.4)
    ax[1].set_xticks(range(0, 25, 4))
    ax[1].set_xlabel("ώρα")
    ax[1].set_ylabel("διαθέσιμη ευελιξία (MW)")
    ax[1].legend(fontsize=8, frameon=False, ncol=2, loc="upper left")
    ax[1].grid(alpha=0.3)
    fig.tight_layout()
    return fig


sxedio_proepilogis(r_pe);
```

### Παραμετρική διερεύνηση με ολισθητές (προεπιλογή δικτύου)

Το κελί που ακολουθεί επαναλαμβάνει τον υπολογισμό για επιλεγόμενο περιθώριο ασφαλείας στα
όρια τάσης, ανύψωση της τάσης του ζυγού ΜΤ στη βραδινή αιχμή, μέγιστη φωτοβολταϊκή παραγωγή
της ημέρας και ανώτατο όριο τάσης και σχεδιάζει το όριο κάθε προσφοράς ανά ώρα με τη στατική
και με τη δυναμική προεπιλογή. Το περιθώριο ασφαλείας στενεύει τη ζώνη 0,95–1,05 p.u. και από
τις δύο πλευρές και περιορίζει πρώτα τη στατική προεπιλογή, ενώ σε μια συννεφιασμένη ημέρα το
μεσημεριανό όριο της ανοδικής προσφοράς χαλαρώνει.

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
from matplotlib.lines import Line2D

MAVRO, KOKKINO, GKRI, ANOIXTO = "#1f2a33", "#8f2622", "#5b6b78", "#9aa7b2"


def diereynisi_proepilogis(perithorio=0.0, anypsosi=0.02, f_pv_max=1.0, v_max=1.05):
    r = proepilogi(v_min=0.95 + perithorio, v_max=v_max - perithorio,
                   anypsosi=anypsosi, f_pv_max=f_pv_max)
    fig, ax = plt.subplots(figsize=(7.4, 3.6))
    ores = np.arange(25)
    xromata = (KOKKINO, MAVRO, GKRI, ANOIXTO)
    for i, (onoma, k, kat, m) in enumerate(PROSFORES_PE):
        for eidos, gr in (("dynamiki", "-"), ("statiki", "--")):
            y = r[eidos][i]
            ax.step(ores, np.append(y, y[-1]), where="post", color=xromata[i], ls=gr,
                    lw=1.6 if gr == "-" else 1.1)
    stoixeia = [Line2D([], [], color=xr, lw=1.6, label=p[0])
                for xr, p in zip(xromata, PROSFORES_PE)]
    stoixeia += [Line2D([], [], color=MAVRO, lw=1.6, label="δυναμική"),
                 Line2D([], [], color=MAVRO, lw=1.1, ls="--", label="στατική")]
    ax.legend(handles=stoixeia, fontsize=8, frameon=False, ncol=3, loc="upper center")
    ax.set_xlim(0, 24)
    ax.set_ylim(-0.05, 1.6)
    ax.set_xticks(range(0, 25, 4))
    ax.set_xlabel("ώρα")
    ax.set_ylabel("όριο ενεργοποίησης (MW)")
    ax.set_title(f"ανοδική: στατική {r['statiki'][ANO].sum():.1f}, δυναμική "
                 f"{r['dynamiki'][ANO].sum():.1f} MWh · καθοδική: στατική "
                 f"{r['statiki'][KATO].sum():.1f}, δυναμική "
                 f"{r['dynamiki'][KATO].sum():.1f} MWh", fontsize=8)
    ax.grid(alpha=0.3)
    fig.tight_layout()
    plt.show()


if OLISTHITES:
    stil = {"description_width": "230px"}
    diataxi = widgets.Layout(width="560px")

    def olisthitis(timi, elax, megist, vima, perigrafi, morfi=".2f"):
        return widgets.FloatSlider(
            value=timi, min=elax, max=megist, step=vima,
            description=perigrafi, readout_format=morfi,
            continuous_update=False, style=stil, layout=diataxi)

    _ = widgets.interact(
        diereynisi_proepilogis,
        perithorio=olisthitis(0.0, 0.0, 0.02, 0.005, "περιθώριο ασφαλείας (p.u.)", ".3f"),
        anypsosi=olisthitis(0.02, 0.0, 0.03, 0.005, "ανύψωση τάσης το βράδυ (p.u.)", ".3f"),
        f_pv_max=olisthitis(1.0, 0.2, 1.0, 0.05, "παραγωγή (ποσοστό ονομαστικής)"),
        v_max=olisthitis(1.05, 1.03, 1.10, 0.01, "ανώτατο όριο τάσης (p.u.)"),
    )
else:
    diereynisi_proepilogis()
```

### Προτεινόμενες ασκήσεις (προεπιλογή δικτύου)

- **`orio_diktyou`**: ο σταθμός αποθήκευσης απορροφά 0,5 Mvar κατά την εκφόρτιση, όπως στον
  έλεγχο τάσης του Κεφαλαίου 5. Προσθέστε τον όρο $X_{nm}\Delta Q_m$ στους συντελεστές
  ευαισθησίας. Πόσο αυξάνεται το μεσημεριανό όριο της ανοδικής προσφοράς;
- **`PROSFORES_PE`**: ο σταθμός αποθήκευσης μετακινείται στον κόμβο 6, κοντά στον υποσταθμό.
  Πώς μεταβάλλονται τα όρια των προσφορών του και γιατί;
- Κοινό όριο: με γραμμικό προγραμματισμό, υπολογίστε ανά ώρα τη μέγιστη συνολική ενεργοποίηση
  των προσφορών ΣΑ18↓ και ΗΟ33↓ όταν ενεργοποιούνται ταυτόχρονα. Πόσο απέχει από το άθροισμα
  των χωριστών ορίων;
- Σφάλμα πρόβλεψης: στη βραδινή αιχμή το φορτίο είναι κατά 10% μεγαλύτερο από την πρόβλεψη.
  Παραβιάζει η ενεργοποίηση της ΗΟ33↓ στο δυναμικό της όριο τα όρια τάσης, με την ακριβή ροή
  ισχύος; Πόσο περιθώριο ασφαλείας απαιτείται;

## Σχήματα συντονισμού στην ενεργοποίηση ευελιξίας

Το παράδειγμα εφαρμόζει τις ενότητες [«Ευελιξία των ΔΕΠ για τον ΔΣΜΗΕ: προεπιλογή και
ενεργοποίηση»](#sec:prequal) και [«Σχήματα συντονισμού»](#sec:coord-schemes) σε ένα απλό μοντέλο
([](#fig-montelo-sximaton)). Ο ΔΣΜΗΕ χρειάζεται ενέργεια εξισορρόπησης, και ο διαχειριστής
του ΔΔΗΕ λειτουργεί δύο δίκτυα, Δ1 και Δ2, που τροφοδοτούνται από διαφορετικούς υποσταθμούς
ΥΤ/ΜΤ. Στο Δ1 η γραμμή Λ συνδέει με τον υποσταθμό μια περιοχή με φωτοβολταϊκούς σταθμούς και
έναν σταθμό αποθήκευσης, και η αντίστροφη ροή της το μεσημέρι δεν πρέπει να υπερβαίνει τα 10 MW.
Οι ανοδικές προσφορές ([](#tab-prosfores)) πίσω από τη γραμμή Λ αυξάνουν την αντίστροφη ροή της
και οι καθοδικές τη μειώνουν, ενώ οι προσφορές του Δ2 και η προσφορά ΦΟ, κοντά στον υποσταθμό
του Δ1, δεν την επηρεάζουν.

:::{figure} figures/ex-coord-model.svg
:label: fig-montelo-sximaton
:width: 100%

Το μοντέλο του παραδείγματος: προσφορές του συστήματος μεταφοράς και των δικτύων Δ1 και Δ2 και
η γραμμή Λ.
:::

:::{table} Προσφορές ενέργειας εξισορρόπησης του παραδείγματος.
:label: tab-prosfores

| Προσφορά | Θέση | Κατεύθυνση | Ποσότητα (MW) | Τιμή (€/MWh) |
|:---|:---|:---|---:|---:|
| Μ1↑ / Μ1↓ | σύστημα μεταφοράς | ανοδική / καθοδική | 40 / 40 | 95 / 15 |
| Μ2↑ / Μ2↓ | σύστημα μεταφοράς | ανοδική / καθοδική | 20 / 20 | 80 / 25 |
| ΣΑ↑ / ΣΑ↓ | Δ1, πίσω από τη Λ (αποθήκευση) | ανοδική / καθοδική | 8 / 8 | 50 / 30 |
| ΦΒ↓ | Δ1, πίσω από τη Λ (περικοπή) | καθοδική | 6 | 40 |
| ΦΟ↑ | Δ1, κοντά στον υποσταθμό | ανοδική | 4 | 65 |
| ΣΕ↑ / ΣΕ↓ | Δ2 (σωρευτική εκπροσώπηση) | ανοδική / καθοδική | 10 / 5 | 60 / 35 |
:::

Συγκρίνονται τέσσερα σχήματα. Στα τρία πρώτα ο διαχειριστής του ΔΔΗΕ αντιμετωπίζει πρώτα τη δική
του συμφόρηση με αντισταθμιστική ανακατανομή και ο ΔΣΜΗΕ καλύπτει στη συνέχεια την ανάγκη του με
τις υπόλοιπες προσφορές. Στο **κεντρικό σχήμα χωρίς όρια** ο ΔΣΜΗΕ αγνοεί τη γραμμή Λ. Στο
**κεντρικό σχήμα με στατική προεπιλογή** οι ανοδικές προσφορές πίσω από τη Λ έχουν αποκλειστεί,
επειδή στη δυσμενέστερη κατάσταση η γραμμή είναι υπερφορτισμένη. Στο **τοπικό σχήμα** ο
διαχειριστής του ΔΔΗΕ προωθεί στον ΔΣΜΗΕ τις υπόλοιπες προσφορές με όριο ίσο με το περιθώριο που
απομένει στη γραμμή Λ. Στο **κοινό σχήμα** οι ανάγκες των δύο διαχειριστών καλύπτονται με μία
βελτιστοποίηση, με τον περιορισμό της γραμμής. Εξετάζονται τρεις περιπτώσεις: (Α) ανοδική ανάγκη
30 MW με αρχική ροή 12 MW στη Λ, δηλαδή συμφόρηση που η ανάγκη του ΔΣΜΗΕ επιδεινώνει· (Β)
καθοδική ανάγκη 20 MW με την ίδια συμφόρηση, την οποία η ανάγκη του ΔΣΜΗΕ βοηθά να αρθεί· (Γ)
ανοδική ανάγκη 30 MW με αρχική ροή 7 MW, δηλαδή χωρίς συμφόρηση.

```{code-cell} python
import numpy as np
import matplotlib.pyplot as plt
from scipy.optimize import linprog

# προσφορές: (όνομα, θέση, κατεύθυνση +1 ανοδική / -1 καθοδική, MW, €/MWh)
# θέση: "Μ" σύστημα μεταφοράς, "Δ1-Λ" δίκτυο Δ1 πίσω από τη γραμμή Λ,
# "Δ1" δίκτυο Δ1 κοντά στον υποσταθμό, "Δ2" δίκτυο Δ2
PROSFORES = [
    ("Μ1↑", "Μ", +1, 40, 95), ("Μ1↓", "Μ", -1, 40, 15),
    ("Μ2↑", "Μ", +1, 20, 80), ("Μ2↓", "Μ", -1, 20, 25),
    ("ΣΑ↑", "Δ1-Λ", +1, 8, 50), ("ΣΑ↓", "Δ1-Λ", -1, 8, 30),
    ("ΦΒ↓", "Δ1-Λ", -1, 6, 40),
    ("ΦΟ↑", "Δ1", +1, 4, 65),
    ("ΣΕ↑", "Δ2", +1, 10, 60), ("ΣΕ↓", "Δ2", -1, 5, 35),
]
ONOMATA = [p[0] for p in PROSFORES]
TIMES = np.array([p[4] for p in PROSFORES], float)
KATEYTH = np.array([p[2] for p in PROSFORES], float)
# μεταβολή της αντίστροφης ροής της Λ ανά MW ενεργοποίησης
STI_LAMBDA = np.array([p[2] if p[1] == "Δ1-Λ" else 0.0 for p in PROSFORES])
F_MAX = 10.0                             # MW, όριο της γραμμής Λ


def energopoiisi(anagki, f0, ano, me_grammi=False):
    """Ενεργοποιήσεις ελάχιστου κόστους.

    anagki: καθαρή ανοδική ανάγκη (MW, αρνητική για καθοδική)· f0: ροή της
    Λ πριν από τις ενεργοποιήσεις· ano: άνω όριο κάθε προσφοράς (MW)·
    me_grammi: αν τηρείται το όριο της Λ. Επιστρέφει ενεργοποιήσεις, κόστος
    και ροή της Λ.
    """
    lysi = linprog(TIMES, A_eq=[KATEYTH], b_eq=[anagki],
                   A_ub=[STI_LAMBDA] if me_grammi else None,
                   b_ub=[F_MAX - f0] if me_grammi else None,
                   bounds=[(0, a) for a in ano], method="highs")
    if lysi.status != 0:
        raise RuntimeError("χωρίς εφικτή λύση")
    x = lysi.x
    return x, TIMES @ x, f0 + STI_LAMBDA @ x


def sximata(anagki, f0):
    oles = np.array([p[3] for p in PROSFORES], float)
    # αντισταθμιστική ανακατανομή του διαχειριστή του ΔΔΗΕ (σχήματα 1–3):
    # καθαρή μεταβολή μηδέν, μόνο με προσφορές των δικτύων διανομής
    dianomi = np.array([0.0 if p[1] == "Μ" else p[3] for p in PROSFORES])
    if f0 > F_MAX:
        xd, kd, fd = energopoiisi(0.0, f0, dianomi, me_grammi=True)
    else:
        xd, kd, fd = np.zeros(len(PROSFORES)), 0.0, f0
    ypoloipo = oles - xd
    apot = {}
    x, k, f = energopoiisi(anagki, fd, ypoloipo)
    apot["κεντρικό χωρίς όρια"] = (kd + k, f, xd + x)
    # στατική προεπιλογή: αποκλείονται οι ανοδικές προσφορές πίσω από τη Λ
    statiki = np.where(STI_LAMBDA > 0, 0.0, ypoloipo)
    x, k, f = energopoiisi(anagki, fd, statiki)
    apot["κεντρικό με στατική προεπιλογή"] = (kd + k, f, xd + x)
    # τοπικό: δυναμικό όριο ίσο με το περιθώριο της Λ μετά την ανακατανομή
    dynamiki = np.where(STI_LAMBDA > 0, np.minimum(ypoloipo, max(F_MAX - fd, 0.0)),
                        ypoloipo)
    x, k, f = energopoiisi(anagki, fd, dynamiki)
    apot["τοπικό"] = (kd + k, f, xd + x)
    # κοινό: μία βελτιστοποίηση με το όριο της Λ
    x, k, f = energopoiisi(anagki, f0, oles, me_grammi=True)
    apot["κοινό"] = (k, f, x)
    return apot


PERIPTOSEIS = {"Α: ανοδική 30 MW, ροή Λ 12 MW": (30.0, 12.0),
               "Β: καθοδική 20 MW, ροή Λ 12 MW": (-20.0, 12.0),
               "Γ: ανοδική 30 MW, ροή Λ 7 MW": (30.0, 7.0)}
APOT_SX = {}
for onoma, (anagki, f0) in PERIPTOSEIS.items():
    APOT_SX[onoma] = sximata(anagki, f0)
    print(onoma)
    for sxima, (kostos, f, x) in APOT_SX[onoma].items():
        energ = ", ".join(f"{ONOMATA[i]} {v:.0f}" for i, v in enumerate(x) if v > 1e-6)
        print(f"  {sxima:31s}{kostos:7.0f} €  ροή Λ {f:5.1f} MW  [{energ}]")
```

Στην περίπτωση Α ο διαχειριστής του ΔΔΗΕ άρει πρώτα τη συμφόρηση με φόρτιση του σταθμού
αποθήκευσης κατά 2 MW και ισόποση ανοδική ενεργοποίηση στο Δ2, με κόστος 180 €. Στο κεντρικό
σχήμα χωρίς όρια ο ΔΣΜΗΕ επιλέγει στη συνέχεια την εκφόρτιση του ίδιου σταθμού κατά 8 MW, τη
φθηνότερη ανοδική προσφορά. Ο σταθμός λαμβάνει έτσι αντίθετες εντολές και η ροή της Λ φθάνει τα
18 MW, 80% πάνω από το όριο· το κόστος των 2120 € είναι το χαμηλότερο μόνο επειδή αγνοεί τον
περιορισμό. Τα άλλα τρία σχήματα δίνουν το ίδιο κόστος, 2360 €: κάθε ανοδική ενεργοποίηση πίσω
από τη Λ θα απαιτούσε ισόποση καθοδική στην ίδια περιοχή, η οποία δεν προσφέρει τίποτα στο
ισοζύγιο. Στην περίπτωση Β οι ανάγκες των δύο διαχειριστών έχουν την ίδια κατεύθυνση. Στα τρία
πρώτα σχήματα η φόρτιση του σταθμού αντισταθμίζεται με ανοδική ενεργοποίηση στο Δ2, ενώ στο
κοινό σχήμα μετρά στην καθοδική ανάγκη του ΔΣΜΗΕ, οπότε το κόστος μειώνεται από 480 σε 330 €,
κατά 31%. Στην περίπτωση Γ η γραμμή Λ έχει περιθώριο 3 MW. Η στατική προεπιλογή αποκλείει την
εκφόρτιση του σταθμού επειδή στη δυσμενέστερη κατάσταση η γραμμή είναι υπερφορτισμένη, και
κοστίζει 2140 €, ενώ το τοπικό και το κοινό σχήμα αξιοποιούν το περιθώριο και κοστίζουν
2050 €. Το κεντρικό σχήμα χωρίς όρια ενεργοποιεί και τα 8 MW και υπερφορτίζει τη γραμμή στα
15 MW. Το σχήμα που ακολουθεί συνοψίζει το κόστος και τη ροή της γραμμής Λ.

```{code-cell} python
:tags: [hide-input]
# --- σχήμα: κόστος ανά σχήμα συντονισμού και ροή της γραμμής Λ ---
MAVRO, KOKKINO, GKRI, ANOIXTO = "#1f2a33", "#8f2622", "#5b6b78", "#9aa7b2"
XR_SX = (ANOIXTO, GKRI, KOKKINO, MAVRO)
fig, ax = plt.subplots(1, 2, figsize=(7.4, 3.4))
platos = 0.2
for j, (periptosi, apot) in enumerate(APOT_SX.items()):
    for i, (sxima, (kostos, f, x)) in enumerate(apot.items()):
        thesi = j + (i - 1.5) * platos
        yperf = f > F_MAX + 1e-6
        ax[0].bar(thesi, kostos, platos, color=XR_SX[i], hatch="///" if yperf else None,
                  edgecolor="white")
        ax[1].bar(thesi, f, platos, color=XR_SX[i], hatch="///" if yperf else None,
                  edgecolor="white")
ax[1].axhline(F_MAX, color=KOKKINO, lw=1.0, ls="--")
ax[1].annotate("όριο Λ", (1.55, F_MAX + 0.4), fontsize=8, color=KOKKINO)
for a, ylab in zip(ax, ("κόστος ενεργοποίησης (€)", "ροή της γραμμής Λ (MW)")):
    a.set_xticks(range(3))
    a.set_xticklabels(["Α", "Β", "Γ"])
    a.set_xlabel("περίπτωση")
    a.set_ylabel(ylab)
    a.grid(alpha=0.3, axis="y")
ax[0].set_ylim(0, 3400)
from matplotlib.patches import Patch
ax[0].legend([Patch(color=xr) for xr in XR_SX], list(apot), fontsize=7, frameon=False,
             loc="upper left", ncol=2)
fig.tight_layout()
```

Οι διαγραμμισμένες στήλες δηλώνουν υπέρβαση του ορίου της γραμμής Λ. Το παράδειγμα δείχνει
τα τρία ζητήματα της ενότητας [«Ευελιξία των ΔΕΠ για τον ΔΣΜΗΕ: προεπιλογή και
ενεργοποίηση»](#sec:prequal): τη σύγκρουση, όταν η ενεργοποίηση για τον ΔΣΜΗΕ προκαλεί
συμφόρηση στη διανομή, τη συνέργεια, όταν οι ανάγκες των δύο διαχειριστών συμπίπτουν, και την
απώλεια ευελιξίας από τη στατική προεπιλογή.

### Παραμετρική διερεύνηση με ολισθητές (σχήματα συντονισμού)

Το κελί που ακολουθεί υπολογίζει τα τέσσερα σχήματα για επιλεγόμενη ανάγκη του ΔΣΜΗΕ, αρχική
ροή και όριο της γραμμής Λ και τιμή της ανοδικής προσφοράς του σταθμού αποθήκευσης. Όσο
φθηνότερη είναι η προσφορά, τόσο μεγαλύτερη είναι η υπέρβαση στο κεντρικό σχήμα χωρίς όρια και
τόσο μεγαλύτερο το κόστος της στατικής προεπιλογής.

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
MAVRO, KOKKINO, GKRI, ANOIXTO = "#1f2a33", "#8f2622", "#5b6b78", "#9aa7b2"


def diereynisi_sximaton(anagki=30.0, f0=12.0, f_max=10.0, timi_sa=50.0):
    global F_MAX
    arxiko_orio, arxiki_timi = F_MAX, TIMES[ONOMATA.index("ΣΑ↑")]
    F_MAX = f_max
    TIMES[ONOMATA.index("ΣΑ↑")] = timi_sa
    try:
        apot = sximata(anagki, f0)
    except RuntimeError:
        apot = None
    finally:
        F_MAX = arxiko_orio
        TIMES[ONOMATA.index("ΣΑ↑")] = arxiki_timi
    fig, ax = plt.subplots(figsize=(7.4, 3.2))
    if apot is None:
        ax.text(0.5, 0.5, "οι προσφορές δεν επαρκούν για την ανάγκη", ha="center",
                transform=ax.transAxes)
    else:
        for i, (sxima, (kostos, f, x)) in enumerate(apot.items()):
            yperf = f > f_max + 1e-6
            ax.barh(i, kostos, color=(ANOIXTO, GKRI, KOKKINO, MAVRO)[i],
                    hatch="///" if yperf else None, edgecolor="white")
            ax.text(kostos, i, f"  {kostos:.0f} €, ροή Λ {f:.1f} MW", va="center",
                    fontsize=8)
        ax.set_yticks(range(4))
        ax.set_yticklabels(list(apot))
        ax.set_xlim(0, 1.6 * max(v[0] for v in apot.values()) + 1)
    ax.set_xlabel("κόστος ενεργοποίησης (€)")
    ax.grid(alpha=0.3, axis="x")
    fig.tight_layout()
    plt.show()


if OLISTHITES:
    stil = {"description_width": "230px"}
    diataxi = widgets.Layout(width="560px")

    def olisthitis(timi, elax, megist, vima, perigrafi, morfi=".0f"):
        return widgets.FloatSlider(
            value=timi, min=elax, max=megist, step=vima,
            description=perigrafi, readout_format=morfi,
            continuous_update=False, style=stil, layout=diataxi)

    _ = widgets.interact(
        diereynisi_sximaton,
        anagki=olisthitis(30, -30, 40, 2, "ανάγκη ΔΣΜΗΕ (MW, + ανοδική)"),
        f0=olisthitis(12, 4, 16, 0.5, "αρχική ροή της Λ (MW)", ".1f"),
        f_max=olisthitis(10, 6, 14, 0.5, "όριο της Λ (MW)", ".1f"),
        timi_sa=olisthitis(50, 20, 100, 5, "τιμή ΣΑ↑ (€/MWh)"),
    )
else:
    diereynisi_sximaton()
```

### Προτεινόμενες ασκήσεις (σχήματα συντονισμού)

- **`energopoiisi`**: στο κοινό σχήμα το `linprog` επιστρέφει στο `lysi.ineqlin.marginals` την
  οριακή τιμή του περιορισμού της γραμμής Λ. Υπολογίστε τη στις περιπτώσεις Α και Γ και
  ερμηνεύστε τη ως τιμή της συμφόρησης ανά MW.
- **`sximata`**: στο κεντρικό σχήμα χωρίς όρια, απαγόρευση στον ΔΣΜΗΕ να ενεργοποιήσει προς
  την αντίθετη κατεύθυνση πόρο που ενεργοποίησε ο διαχειριστής του ΔΔΗΕ. Πόσο μειώνεται η
  υπέρβαση της γραμμής Λ στην περίπτωση Α;
- Συμφόρηση εισαγωγής: το βράδυ η Λ μεταφέρει 12 MW προς την περιοχή, με όριο 10 MW, οπότε
  ανακουφίζεται από τις ανοδικές προσφορές πίσω από αυτήν. Τροποποιήστε το πρόσημο της
  `STI_LAMBDA` και επαναλάβετε τις περιπτώσεις Α και Β. Ποια περίπτωση είναι τώρα σύγκρουση και
  ποια συνέργεια;
- **`PROSFORES`**: διπλασιασμός της ποσότητας της προσφοράς ΦΒ↓. Αλλάζει το αποτέλεσμα του
  κοινού σχήματος στην περίπτωση Α και γιατί;
