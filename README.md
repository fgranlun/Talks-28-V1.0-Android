# Talks-28-V1.0-Android

# TALKRYPTOSYSTEM 28

Okomprimerat ljud över flerfaldigt krypterad länk som app för Android och som program för Windows (se kravspec längst ned)

## Va?

Du känner till appen Signal va? Den krypterar chattar och samtal. Det gör TALKS-28 också, fast med flera olika kryptoalgoritmer (samtliga standardiserade) i följd. Den sammantagna krypteringsgraden är kvant- och, med största sannolikhet, AGI-säker. I högsta möjliga ljudkvalitet dessutom! Säkrare blir inte civila kryptografiska system!

TALKS-28 finns att ladda ned för Android-OS samt Windows 10/11. Datorversionen är helt kompatibel med mobilversionen; bägge versionerna kan tala med varandra. Vill du spela in ljud i studiokvalitet är sannolikt datorversionen att föredra med tanke på att du där sannolikt har fler USB-portar, bättre utbud av mikrofondrivrutiner och så vidare.

## Kostar det något?

Nä, i princip inte. Programmen är gratis att använda. För att i någon mån kontrollera mängden trafik används licensnycklar. En nyckel är förinlagd i programmet, och med den kan du använda TALKS-28 både på dator och mobil i flera timmar med helt okomprimerat ljud. Men om du använder appen för att sända tv-ljudet från vardagsrummet till sovrummet i full PCM-kvalitet i dagar i sträck så går hela systemet i konkurs.

Du får gärna använda programvaran på just det absurda sättet, men i så fall får du betala för en egen nyckel. En funktion för att specialbeställa nycklar är inbyggd, men tanken är att det här ska fungera gratis för 99,9 % av alla som använder programmet. Datagränsen, som alltså är kostnadsfri, nollställs en gång i veckan.

Kan du anföra särskilt behjärtansvärda skäl, som att du är jobbar i en krigszon och behöver kunna prata om hemligheter för din egen eller andras säkerhet, ja, då löser vi det utan kostnad.

## Funktioner

- Ring med TALKS-nummer, engångskod, QR-kod eller IP-adress
- Ett TALKS-nummer och en licensnyckel medföljer
- Krypterad applikationsexklusiv telefonbok
- Okomprimerat ljud är förvalt, 24 bitar och 48 kHz, ca 2,5-3 Mbit/s
- Ljudkompression (Opus i olika bitrates) - men bara fegisar väljer bort studiokvalitet!
- Kontrollordsfunktion som garanterar att länken inte är avlyssnad
- Möjlighet att dölja sin IP-adress helt, och inga andra användaruppgifter lagras
- Svenska är huvudspråket. AI-översättningar för engelska, tyska och franska ingår

## Kryptering

| | Normal | Utökad |
|-|-|-|
| Nyckelutbyte | CPace (ristretto255), ML-KEM-1024 | CPace (ristretto255), ML-KEM-1024, X-Wing (ML-KEM-768 och X25519), FrodoKEM-1344 |
| Ljud | ChaCha20-Poly1305 | AES-256-GCM, ChaCha20-Poly1305 och AEGIS-256 i tre lager |
| Nyckellängd, ljud | 256 bitar | 256 bitar per lager |
| Nyckelhärledning | HKDF-SHA-512 | HMAC-SHA3-512 och BLAKE2b |
| Nyckelbyte | varje minut | varje minut, och nytt nyckelutbyte var tionde minut |

Telefonboken är krypterad med XChaCha20-Poly1305 (256 bitar).

Algoritmerna kommer från libsodium, OpenSSL och Bouncy Castle. Protokollet ("Budkavle 2" eller BK-2) som binder ihop dem är egenutvecklat.

## OS-Krav

- Minst Android 10 (mobilappen)
- 64-bitars ARM-processor (i princip samtliga mobiltelefoner på marknaden)
- Windows 11 eller 64-bitars Windows 10 från och med build 1903

## Övrigt

- TALKS-28 är inte kompatibelt med TALKS-27 på grund av nytt kryptoprotokoll (BK-1 vs BK-2)

## SKÄRMBILDER

<img width="250" alt="tmp-1798586080370_10801920" src="https://github.com/user-attachments/assets/e7812541-0057-451e-a4f1-097c08f38725" /> <img width="250" alt="tmp-1798586080234_10801920" src="https://github.com/user-attachments/assets/09472423-c032-4b88-a12f-142c4da3a761" /> 
 <img width="250" alt="tmp-1798586080405_10801920" src="https://github.com/user-attachments/assets/b30f77b4-3f8b-4964-8c24-de0c9bf77a89" /> <img width="250" alt="tmp-1798586080269_10801920" src="https://github.com/user-attachments/assets/286e32f6-d508-46b2-bb96-2b18dd3123f2" /> <img width="250" alt="Screenshot_20261230-002334" src="https://github.com/user-attachments/assets/041c1640-c1be-4664-b687-3f0d5255dbfd" /> <img width="250" alt="tmp-1798586825766_10801920" src="https://github.com/user-attachments/assets/71cfb67b-83a8-40fc-a55d-71c96d463385" /> <img width="759" alt="TALKS-28_win1" src="https://github.com/user-attachments/assets/3f63d9ef-138e-47d1-bc4c-772e8af031d7" />


[Fredrik Granlund](mailto:strike96@protonmail.com)



