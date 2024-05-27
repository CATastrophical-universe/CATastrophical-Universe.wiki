# Kūrėjai
Šį projektą kūrė IFF-2/6 grupės studentai:
* Arnas Galeckas
* Matas Reikartas
* Liudvikas Andriuškevičius
* Algimantas Vėževičius

# Projekto aprašymas
CATastrophical Universe - 2D pūzlių žaidimas. Šiame žaidime žaidėjas turi keliauti pro dvi visatas, keisdamasis pro kurią keliauja, jog galėtų apeiti tam tikras kliūtis ir pasiekti lygio galo tašką.

# Techninis aprašymas
Žaidimas buvo kurtas naudojantis "Unity" žaidimų varikliu. Projekto valdymui, komandos darbui naudota "Jira", bendravimui "Discord", versijų kontroliavimui "GitHub".

Pagrindinis reikalavimas - sukurti funkcionalų žaidimų, kurį klientas galėtų įsijungti ir žaisti. Šiame žaidime turėtų būti bent įprasto judėjimo mechanika, jog žaidėjas galėtų keliauti pro visatas.

Pagrindinės įgyvendintos techninės užduotys:
* Pagrindinius meniu su Play, Load, Settings ir Quit mygtukais
* Nustatymuose galima reguliuoti garsą bei vaizdo kokybę
* Žaidėjo judėjimo mechanikos
* Kameros sekimo mechanikos
* Taškų rinkimo mechanizmas
* Lygio finišo taškas atsirakina tik priklausomai nuo surinktų taškų
* Saugojimo sistema
* Aplinkos kontroleriai (pvz: oras ar šviesa)

# Vartotojo dokumentacija
## Žaidimo pradžia
<img src="https://github.com/CATastrophical-universe/CATastrophical-Universe/assets/60313619/3b51ec0a-f09c-484a-9d5a-53595f54adba" align="left" height="350" width="600" hspace="50" />

* Play - žaidėjui yra įjungiamas jo paskutinis išsaugotas lygis. Kitu atveju, jei nėra rasta jokio išsaugoto lygio, interpretuojama jog žaidėjas žaidžia pirmą kartą ir yra užkraunamas Tutorial lygis
* Load - žaidėjui yra dudamas pasirinkimas kokį lygi norės žaisti. Tačiau jis gali pasirinkti tiktai iš atsirakintų lygių. Atsirakinti lygį = pereiti lygį. Šis pasirinkimas duodamas žaidėjams, kurie nori dar kartą žaisti kokį nors lygį
* Settings - duodama nustatymų pasirinkimų lentelė
* Quit - žaidimas yra uždaromas

<br><br><br><br>

## Nustatymai
<img src="https://github.com/CATastrophical-universe/CATastrophical-Universe/assets/60313619/067a7d51-6b00-49c0-96fd-a3d4a03f7dc5" align="left" height="350" width="600" hspace="50" />

* Graphics Quality - nustatymas, kuris reguliajo kokiomis grafikomis žaidėjas žais žaidimą
* Music Volume - muzikos garso aukštumo nustatymas
* SFX Volume - garso efektų aukštumo nustatymas
* Master Volume - bendrai visų garso nustatymų sujungimas

<br><br><br><br><br><br><br><br>

## Kontrolės

<center>

| Kontrolė | Veiksmas | Tutorial Pavyzdys |
|---|---|---|
| `A` | Eiti į Kairę | <img src="https://github.com/CATastrophical-universe/CATastrophical-Universe/assets/60313619/796bae0e-fd72-498e-881e-544ace3514a2" height="350" width="600" /> |
| `D` | Eiti į Dešinę | <img src="https://github.com/CATastrophical-universe/CATastrophical-Universe/assets/60313619/213c43d8-6936-48e9-9209-4f43e751c948" height="350" width="600" /> |
| `Space` | Pašokti į viršų | <img src="https://github.com/CATastrophical-universe/CATastrophical-Universe/assets/60313619/1b6e0e62-fdee-43bd-988e-253140754e70" height="350" width="600" /> |
| `Mouse 0` | Teleportuotis | <img src="https://github.com/CATastrophical-universe/CATastrophical-Universe/assets/60313619/a12f3412-007a-42fd-a5ef-4703eb2602c2" height="350" width="600" /> |

</center>

## Tikslas
Žaidimo tikstlas yra surinkti pakankamai taškų, arba žaidime žuvų, ir atrakinti finišo tašką.
<img src="https://github.com/CATastrophical-universe/CATastrophical-Universe/assets/60313619/06a8045b-5b47-4f06-b458-f36285e2a23e" align="right" />
<br>
<p>Nesurinkus pakankamai žūvų finišo taškas bus ir atrodys užrakintas:</p>

![Screenshot_110](https://github.com/CATastrophical-universe/CATastrophical-Universe/assets/60313619/d80220db-1d39-42d8-9af9-f4fde84ebc3c)

<p>Tačiau surinkus visas šias lygyje skirtas žuvis, finišo taškas bus matomas ir veikiantis:

![Screenshot_111](https://github.com/CATastrophical-universe/CATastrophical-Universe/assets/60313619/f4ad015b-6f54-4acb-bd30-f0132f6ea361)

## Galvosūkiai
Lygiuose bus tam tikros kliūtis kurios kliudys toliau eiti. Tam reikės panaudoti katinuko galią - Teleportaciją. Su šia galia, žaidėjas nukeliaus į kitą visatą, kurioje galės praeiti pro trukdžiusią kliūtį.

Taip pat žuvytės nevisada bus matomose vietose. Lygiai turi tam tikras paslėptas vietas, kurias žaidėjui reikės atrasti.

<img src="https://github.com/CATastrophical-universe/CATastrophical-Universe/assets/60313619/a4d29a7c-091f-4c84-a2ac-81a5fc3ae484" height="350" width="580" align="left" /> <img src="https://github.com/CATastrophical-universe/CATastrophical-Universe/assets/60313619/75cd0146-2645-48bb-b555-1323a7429652" height="350" width="580" align="right" />