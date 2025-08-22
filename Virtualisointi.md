# Virtualisointiympäristöt
Työasemiin asennettiin virtualisointia varten Microsoft Hyper-V ja VMWare Workstation Pro.

## Hyper-V
Hyper-V otettiin käyttöön lisäämällä siihen liittyvät Windows ominaisuudet (feature) ohjauspaneelin avulla: `Control Panel - Programs and Features`

<img width="465" height="299" alt="image" src="https://github.com/user-attachments/assets/08045ef1-4d62-482d-85cc-daa7b9398d76" />

Valitsemalla Hyper-V valintaruudun asennetaan kaikki komponentit:

<img width="415" height="368" alt="image" src="https://github.com/user-attachments/assets/94db5eb1-178b-4cca-bfcf-8c813b43ff9c" />

## Hyper-V-hallintaoikeudet
Jotta tietokoneen käyttäjät pääsevät luomaan uusia Hyper-V-järjestelmiä, heille on annettava oikeudet käyttää Hyper-V Manager -sovellusta. Se tehdään lisäämällä käyttäjä paikalliseen `Hyper-V Administrators`-käyttäjäryhmään. Jos halutaan, että kaikki toimialueen käyttäjät saavat luoda ja konfiguroida virtuaalikoneita, lisätään toimialueen `Domain Users`-ryhmä paikallisen `Hyper-V Administrators`-ryhmän jäseneksi. Asetus tehdään seuraavasti:

Avaa `Control Panel` ja sieltä `User Accounts`.

<img width="786" height="340" alt="image" src="https://github.com/user-attachments/assets/34114dc3-9e88-4f1e-8081-78ee4657673d" />

Paina `Manage User Accounts`, siirry `Advanced`-välilehdelle ja paina `Advanced`-painiketta. Avautuvasta ikkunasta valitaan `Hyper-V Managers-ryhmä`:

<img width="923" height="545" alt="image" src="https://github.com/user-attachments/assets/bee0d2c9-e60e-47cc-9905-3c8d624902bb" />

Ryhmän avaamisen jälkeen painetaan `Add...`-painiketta ja lisätään toimialueesta (Location starasoft.intra) `Domain Users`-ryhmä. Lisäksi lisätään paikallinen asennusksessa käytetty tunnus ryhmään.